# Protocol Analysis 

## Confirm Findings

so I had a few examples of transmissions on the RS485 bus (see Matts page) ... I've added some notes to those transactions (these are in decimal I'll be using hex after this ... )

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

given the poll for 3 displays (front side rear) differs only in address but the last 2 bytes vary so much I assume this is a checksum, will need to reverse engineer this (found a trick to get past it read on ...)

I used the messages above and a terminal program to address my display and confirmed it all operated as expected producing the same replies

Like Matt I can send the long message string to my very small display and see the first part 'La' of the destination 'Langstone Business' 'Park' '9' which is clearly ascii encoded in the message:

    ascii dump of long message:
    <STX>1'åå œª9ä (¦Langstone Businessä(N¦Parkþ˜¼L <ENQ>

This displays immediately the message is received, so I edit 'La' to 'Ab' and send the message again ... it is ignored as I would expect since the checksum is wrong so how am I going to get past this hurdle ?


## Getting past bad checksum 

So Matt gave us the clue but he did not make it clear how he got his own string on the display 

So here is a real find ... it looks like there might be a 'feature' (bug) in the display firmware we can exploit !

After playing around some more I discover how he did it and I'll make it clearer to understand ...

If you send a message with a bad checksum **and then 'poll'** the display it shows the message you sent last (ignoring the checksum it seems)

    I'll mix ascii and HEX just so strings are clearer I hope this help
    
    <STX>1'åå œª9ä (¦Langstone Businessä(N¦Parkþ˜¼L <ENQ>      - message displayed
    
    <STX>1'åå œª9ä (¦ROBgstone Businessä(N¦Parkþ˜¼L <ENQ>      - nothing ;-(
    
    but ...
    <STX>1'åå œª9ä (¦ROBgstone Businessä(N¦Parkþ˜¼L <ENQ>      - (nothing .. but wait ...)
    02 31 03 E1 D5 13                                             - (poll ... and message above is processed) 

So we have a way past the problem, simply get the length right insert 2 bytes at the end (does not matter what they are) and then poll to get the effect!

**This only works with the old flip dot display, the LED one I have now acquired and tried this with fails**

TODO: reverse engineer the check sum so that we don't have to do this, more effort is going towards this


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


## Additional data sets 

a work in progress area ...

Just to increase my data set (maybe help crack checksum?) I flipped my display address to 2 and 3 edited the messages I was sending and repeated some simple tests

    display address 1:
    02 31 03 E1 D5 13                                      poll
    02 31 04 E0 00 90 1A                                   response idle
    02 31 27 E5 E5 20 9C AA 39 E4 20 28 A6 4C 61 6E 67     send big message
                73 74 6F 6E 65 20 42 75 73 69 6E 65 73 
                73 E4 28 4E A6 50 61 72 6B FE 98 BC
    02 31 03 E8 44 01                                      response update
    02 31 15 E5 E5 20 28 A6 6D 61 74 74 73 63 6F 64 65     send my message
                2E 63 6F 6D FE 98 BC 
    02 31 03 E1 D5 13                                      poll to update
    02 31 03 E8 44 01                                      response update
    02 31 03 E1 D5 13                                      poll 
    02 31 04 E0 00 90 1A                                   response idle
    
    
    display address 2:
    02 32 03 E1 F0 0B                                       Poll
    02 32 04 E0 00 17 2A                                    response idle
    02 32 27 E5 E5 20 9C AA 39 E4 20 28 A6 4C 61 6E 67      send big original message
                73 74 6F 6E 65 20 42 75 73 69 6E 65 73 
                73 E4 28 4E A6 50 61 72 6B FE 98 BC 
    02 32 03 E1 F0 0B                                       poll to cause update
    02 32 03 E8 61 19                                       response update  
    02 32 17 E5 E4 20 20 A0 52 4F 42 45 52 54 E4 27 20      send my message
                A0 52 6F 62 65 72 74 FE FF FF 
    02 32 03 E1 F0 0B                                       poll to cause update
    02 32 03 E8 61 19                                       response update
    02 32 03 E1 F0 0B                                       poll
    02 32 04 E0 00 17 2A                                    response idle
    02 32 03 E1 F0 0B 
    02 32 04 E0 00 17 2A 

    display address 3:

    02 33 03 E1 0A 03                                       poll
    02 33 04 E0 00 6A 3A                                    response idle
    02 33 27 E5 E5 20 9C AA 39 E4 20 28 A6 4C 61 6E 67      send big mesage
                73 74 6F 6E 65 20 42 75 73 69 6E 65 73 
                73 E4 28 4E A6 50 61 72 6B FE 98 BC
    02 33 03 E1 0A 03                                       poll to update
    02 33 03 E8 9B 11                                       response update
    02 33 17 E5 E4 20 20 A0 52 4F 42 45 52 54 E4 27 20      send my message
                A0 52 6F 62 65 72 74 FE FF FF 
    02 33 03 E1 0A 03                                       poll to update
    02 33 03 E8 9B 11                                       response update
    02 33 03 E1 0A 03                                       poll
    02 33 04 E0 00 6A 3A                                    response idle
    02 33 03 E1 0A 03 
    02 33 04 E0 00 6A 3A 

so this gives 10 unique valid messages so far ....


    02 32 27 E5 E5 20 9C AA 39 E4 20 28 A6 4C 61 6E 67      send big original message
                73 74 6F 6E 65 20 42 75 73 69 6E 65 73 
                73 E4 28 4E A6 50 61 72 6B FE 98 BC 
    02 31 03 E1 D5 13                                       poll
    02 32 03 E1 F0 0B                                       Poll
    02 33 03 E1 0A 03                                       poll
    02 31 04 E0 00 90 1A                                    response idle
    02 32 04 E0 00 17 2A                                    response idle
    02 33 04 E0 00 6A 3A                                    response idle
    02 31 03 E8 44 01                                       response update
    02 32 03 E8 61 19                                       response update
    02 33 03 E8 9B 11                                       response update

on advice from a more maths person I'm going to write the code to brute-force find another dozen messages with the correct checksum (construct short message roll through all 65535 combinations of checksum value looking for display to reply with E8 - busy drawing as I would expect it to,  yes I know it might yield more than one valid checksum value ...)

additional data set by brute force ...

    BIT walk :
    02 31 0C E5 E5 20 20 A0 40 40 40 40 FE 17 21 
    02 31 0C E5 E5 20 20 A0 40 40 40 41 FE C8 25 
    02 31 0C E5 E5 20 20 A0 40 40 40 42 FE 82 29 
    02 31 0C E5 E5 20 20 A0 40 40 40 44 FE 16 31 
    02 31 0C E5 E5 20 20 A0 40 40 40 48 FE 15 01 
    02 31 0C E5 E5 20 20 A0 40 40 41 40 FE ED 29 
    02 31 0C E5 E5 20 20 A0 40 40 42 40 FE C8 31 
    02 31 0C E5 E5 20 20 A0 40 40 44 40 FE 82 01 
    02 31 0C E5 E5 20 20 A0 40 40 48 40 FE 16 61 
    02 31 0C E5 E5 20 20 A0 40 41 40 40 FE 6A 31
    02 31 0C E5 E5 20 20 A0 40 42 40 40 FE ED 01 
    02 31 0C E5 E5 20 20 A0 40 44 40 40 FE C8 61 
    02 31 0C E5 E5 20 20 A0 40 48 40 40 FE 82 A1 
    02 31 0C E5 E5 20 20 A0 41 40 40 40 FE BC 01 
    02 31 0C E5 E5 20 20 A0 42 40 40 40 FE 6A 61 
    02 31 0C E5 E5 20 20 A0 44 40 40 40 FE ED A1 
    02 31 0C E5 E5 20 20 A0 48 40 40 40 FE C8 44 
    
    step through values 0-80:
    02 31 0C E5 E5 20 20 A0 00 40 40 40 FE 15 A6 
    02 31 0C E5 E5 20 20 A0 01 40 40 40 FE BE 86 
    02 31 0C E5 E5 20 20 A0 02 40 40 40 FE 68 E6 
    02 31 0C E5 E5 20 20 A0 03 40 40 40 FE C3 C6 
    02 31 0C E5 E5 20 20 A0 04 40 40 40 FE EF 26 
    02 31 0C E5 E5 20 20 A0 05 40 40 40 FE 44 06 
    02 31 0C E5 E5 20 20 A0 06 40 40 40 FE 92 66 
    02 31 0C E5 E5 20 20 A0 07 40 40 40 FE 39 46 
    02 31 0C E5 E5 20 20 A0 08 40 40 40 FE CA C3 
    02 31 0C E5 E5 20 20 A0 09 40 40 40 FE 61 E3 
    02 31 0C E5 E5 20 20 A0 0A 40 40 40 FE B7 83 
    02 31 0C E5 E5 20 20 A0 0B 40 40 40 FE 1C A3 
    02 31 0C E5 E5 20 20 A0 0C 40 40 40 FE 30 43 
    D missing? try that again ?
    02 31 0C E5 E5 20 20 A0 0E 40 40 40 FE 4D 03 
    02 31 0C E5 E5 20 20 A0 0F 40 40 40 FE E6 23 
    02 31 0C E5 E5 20 20 A0 10 40 40 40 FE 80 6C 
    02 31 0C E5 E5 20 20 A0 11 40 40 40 FE 2B 4C 
    02 31 0C E5 E5 20 20 A0 12 40 40 40 FE FD 2C 
    02 31 0C E5 E5 20 20 A0 13 40 40 40 FE 56 0C 
    02 31 0C E5 E5 20 20 A0 14 40 40 40 FE 7A EC 
    02 31 0C E5 E5 20 20 A0 15 40 40 40 FE D1 CC
    02 31 0C E5 E5 20 20 A0 16 40 40 40 FE 07 AC
    02 31 0C E5 E5 20 20 A0 17 40 40 40 FE AC 8C
    02 31 0C E5 E5 20 20 A0 18 40 40 40 FE 5F 09
    02 31 0C E5 E5 20 20 A0 19 40 40 40 FE F4 29
    02 31 0C E5 E5 20 20 A0 1A 40 40 40 FE 22 49
    02 31 0C E5 E5 20 20 A0 1B 40 40 40 FE 89 69
    02 31 0C E5 E5 20 20 A0 1C 40 40 40 FE A5 89
    02 31 0C E5 E5 20 20 A0 1D 40 40 40 FE 0E A9
    02 31 0C E5 E5 20 20 A0 1E 40 40 40 FE D8 C9
    02 31 0C E5 E5 20 20 A0 1F 40 40 40 FE 73 E9
    02 31 0C E5 E5 20 20 A0 20 40 40 40 FE 14 57
    02 31 0C E5 E5 20 20 A0 21 40 40 40 FE BF 77
    02 31 0C E5 E5 20 20 A0 22 40 40 40 FE 69 17
    02 31 0C E5 E5 20 20 A0 23 40 40 40 FE C2 37
    02 31 0C E5 E5 20 20 A0 24 40 40 40 FE EE D7
    02 31 0C E5 E5 20 20 A0 25 40 40 40 FE 45 F7
    02 31 0C E5 E5 20 20 A0 26 40 40 40 FE 93 97
    02 31 0C E5 E5 20 20 A0 27 40 40 40 FE 38 B7
    02 31 0C E5 E5 20 20 A0 28 40 40 40 FE CB 32
    02 31 0C E5 E5 20 20 A0 29 40 40 40 FE 60 12
    02 31 0C E5 E5 20 20 A0 2A 40 40 40 FE B6 72
    02 31 0C E5 E5 20 20 A0 2B 40 40 40 FE 1D 52
    02 31 0C E5 E5 20 20 A0 2C 40 40 40 FE 31 B2
    02 31 0C E5 E5 20 20 A0 2D 40 40 40 FE 9A 92
    02 31 0C E5 E5 20 20 A0 2E 40 40 40 FE 4C F2
    02 31 0C E5 E5 20 20 A0 2F 40 40 40 FE E7 D2
    02 31 0C E5 E5 20 20 A0 30 40 40 40 FE 81 9D
    02 31 0C E5 E5 20 20 A0 31 40 40 40 FE 2A BD
    
    rest are coming soon ... 
