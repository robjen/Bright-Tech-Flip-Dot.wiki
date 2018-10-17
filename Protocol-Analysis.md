# Protocol Analysis 

## Confirm Findings

So I had a few examples of transmissions on the RS485 bus (see Matts page) ... I've added some notes to those transactions (these are in decimal but I'll be using hex after this ... )

    0, 0,                                                            Break condition 
    2, 49,  3, 225, 213, 19,                                         Polling display 1
    2, 49,  3, 225, 213, 19, 
    2, 49,  3, 225, 213, 19, 
    2, 49,  3, 225, 213, 19, 
    2, 49,  3, 225, 213, 19, 
    2, 49,  3, 225, 213, 19, 
    2, 49,  3, 225, 213, 19, 
    2, 49,  4, 224,   0, 144, 26,                                    Response from display 1
    2, 49, 39, 229, 229,  32, 156, 170,  57, 228,  32,  40, 166,
                76,  97, 110, 103, 115, 116, 111, 110, 101,  32,
                66, 117, 115, 105, 110, 101, 115, 115, 228,  40,
                78, 166,  80,  97, 114, 107, 254, 152, 188,          Message sent to display 1

    2, 49,  3, 232,  68, 1,                                          Response from display 1
    2, 50,  3, 225, 240, 11,                                         Poll display 2
    2, 50,  3, 225, 240, 11, 
    2, 50,  3, 225, 240, 11, 
    2, 51,  3, 225,  10,  3,                                         Poll display 3
    2, 51,  3, 225,  10,  3, 
    2, 51,  3, 225,  10,  3



So I can start to see a clear pattern in this ....

    0x00,0x00 = break condition on the bus which is pretty logical to me

looking at the display poll messages coming from the controller I surmise the following :  

    2, 49,  3, 225, 213, 19,
    2, 50,  3, 225, 240, 11,
    2, 51,  3, 225,  10,  3,

    <start> <address> <length> <command> <checksum 2 bytes >

    0x02 = start condition on the bus / beginning of message
    <address> = ascii address of display, 0x31 = 49 = '1'  I confirmed this by changing dip switch in display
    <length> = message length to follow in bytes in this case 0x03
    <command> = assume this is command (see later)
    <checksum> = looks like 2 bytes check

Given the poll for 3 displays (front side rear) differs only in address but the last 2 bytes vary so much I assume this is a checksum, will need to reverse engineer this (found a trick to get past it read on ... also now now how to calculate the checksum having reverse engineered the code in ROM)

I used the messages above and a terminal program to address my display and confirmed it all operated as expected producing the same replies

Like Matt I can send the long message string to my very small display and see the first part 'La' of the destination 'Langstone Business' 'Park' '9' which is clearly ascii encoded in the message:

    ascii dump of long message:
    <STX>1'åå œª9ä (¦Langstone Businessä(N¦Parkþ˜¼L <ENQ>

This displays immediately the message is received, so I edit 'La' to 'Ab' and send the message again ... it is ignored as I would expect since the checksum is wrong so how am I going to get past this hurdle ?


## Getting past bad checksum (no longer necessary...)

So Matt gave us the clue but he did not make it clear how he got his own string on the display 

So here is a real find ... it looks like there is a 'feature' (bug) in the display firmware we can exploit !

After playing around and reading his page more closely I see how he did it and I'll make it clearer to understand ...

If you send a message with a bad checksum **and then 'poll'** the display it shows the message you sent last (ignoring the bad checksum in previous message)

    I'll mix ascii and HEX just so strings are clearer I hope this help
    
    <STX>1'åå œª9ä (¦Langstone Businessä(N¦Parkþ˜¼L <ENQ>      - message displayed
    
    <STX>1'åå œª9ä (¦ROBgstone Businessä(N¦Parkþ˜¼L <ENQ>      - nothing ;-(
    
    but ...
    <STX>1'åå œª9ä (¦ROBgstone Businessä(N¦Parkþ˜¼L <ENQ>      - (nothing .. but wait ...)
    02 31 03 E1 D5 13                                             - (poll ... and message above is processed) 

So we have a way past the problem, simply get the length right insert 2 bytes at the end (does not matter what they are) and then perform a poll to get the effect!

**This only works with the old flip dot display, the LED one I have tried this with LED signs and is fails to respond in the same way**

Break through .... I reverse engineered the ROM, decoded the assembler and found the CRC routine see [[protocol page|Bright-Tech-Protocol]]  go there now or carry on reading if you're interested in more details of the message format

Now, on to what I've learnt about the display message format

## Breaking down the Message format

So we have a great example in the large destination sign in the original capture which is meant to display something like this:

    Langstone Business    9
            Park


You will see how I got to that conclusion as I worked out the sections of the message. So far I only have one long valid message which with much experimentation I have broken down as follows

* 02 start condition knew this already
* 31 address of display change your dip switches inside to 1 or alter this address
* 27 length, must be correct or display gets out of sync 
* E5 after length seems to be a 'command' to start this text display mode
* E5 or E4 are section headers there is no length in a section its ends on next section header or end of text data
  * need to work out why/if both of these are valid? maybe one means route number
* sections give position Y,X and a font selection before ASCII data
  * Y 0x20 is the top pixel of display, values lower than this do work with the text starting to draw off the display area. I'm not sure if there is an upper limit but I suspect there is as commands are high values > E0. There are times when Y is ignored (based on combination of font and or text data length the display auto centres things) 
  * X 0x20 is the left pixel of display, as with Y lower values work and again suspect an upper limit. again this can will be ignored with some fonts and messages length combinations)
  * font so far have found my display contains 16 fonts? some im not sure about yet
* ASCII data clearly visible upper and lower case and a lot of punctuation works
* FE seems to mean end of all text inserting this at any point means further sections are ignored
* checksum - if I could calculate this I'm pretty certain I could display anything immediately, but I have the workaround

so we get:

    Value   ASCII    Notes
    02               start
    31        1      display address '1'
    27               length of message ALL bytes after this one
    E5               Command - probably means 'text display'

    E5               text Section start ? not sure why this is E5 again ?
                     following sections are marked E4  maybe E5 = route number ?

    20               display offset Y  0x20 appears to be top pixel of display,
                     playing with this I could move this text section pixel by pixel
 
    9C               display offset X  0x20 appears to be very left pixel so this is far right
                     as above I could use this to move this text about pixel by pixel

    AA               font select, worked out a number of fonts the display contains
    39        9      ASCII data of text string

    E4               new test section start, why E4? dont know
    20               Y offset 0x20 = top of display
    28               X offset 0x28 = about 1 large character in from left edge (0x20)
    A6               Font
    4C        L      ASCII data ...
    61        a
    6E        n
    67        g
    73        s
    74        t
    6F        o
    6E        n
    65        e
    20       ' '
    42        B
    75        u
    73        s
    69        i
    6E        n
    65        e
    73        s
    73        s

    E4               new test section start
    28               Y offset (notice second line 8 pixels down from top 0x20)
    4E               X offset sort of central to previous section
    A6               font same as above
    50        P      ASCII data ...
    61        a
    72        r
    6B        k

    FE               END OF TEXT,  inserting this anywhere above end text input

    98               checksum
    BC               checksum


## Display your own messages

Taking all that I learnt from playing with the display and given the limitation of the small 20x14 display I have crafted the following message....
 
    02 31 17 E5 E4 20 20 A0 52 4F 42 45 52 54 E4 27 20 A0 52 6F 62 65 72 74 FE FF FF
                            R  O  B  E  R  T              R  o  b  e  r  t
    follow this with a 'poll'
    02 31 03 E1 D5 13

sending this gives:

![own message success](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180828_220835_sml.jpg)
Success! 

I can now send text to the display, I used upper and lower case so you can see its a proportional font, I can probably squeeze 4 well chosen characters per line or I could write 3 in a large font (its original purpose as a route number display)

if you go to the [[protocol page|Bright-Tech-Protocol]] I've documents everything I've found out so far 


## EPROM decoding ...

OK so finally managed to borrow an EPROM programmer/reader and pulled the binary from it

see https://github.com/robjen/Bright-Tech-Flip-Dot/tree/master/data for the files .bin .hex and disassembly

I'll annotate the disassembly as i start working it out

but so far .... 

### Checksum calculation

there is only one place serial buffer is read and so I've got the state-machine for receive and in that I can see the subroutine call for the checksum generation. I can see this called on receive and send so I have it !

It is 2 single byte strange checksum routines shifting and different polynomial, Why 2? well there might be better mathematician than me that could tell me why or they simply rolled 2 algorithms and hoped for the best that they would never repeat ?  


    Seed    R50=9c
            R51=26
    data arrives in r7
    and byte 0 received (02 start condition) is not passed through this 
    routine that’s when registers 50,51 get set, everything else including length goes through this 

    Address_6B6A:        // is this the check sum ....   
        clr         c                    clear carry
        mov         a,r7                      
        mov         B,r7
        xrl         a,Register_50        x-or  50 with received
        rrc         a                    rotate right lower bit into carry
        jnc         Address_6B76         no carry jump
        xrl         a,#0x95              x-or 95
        clr         c                    clear carry
    Address_6B76:
        mov         Register_50,a        save that byte
        mov         a,B                  recover the data again
        xrl         a,Register_51        x-or   51 with received
        rlc         a                    rotate left with carry 
        jnc         Address_6B81         no carry jump
        xrl         a,#0x65              x-or 65
    Address_6B81:
        mov         Register_51,a        save that byte
        mov         a,B                  put received byte back into a ?  - don’t care
        ret

See [[protocol page|Bright-Tech-Protocol]] for a short snippet of C code to do this


## Additional data sets 

a work in progress area ...

I was going to see what brute force might tell me, but now I'm working on assembler level!
