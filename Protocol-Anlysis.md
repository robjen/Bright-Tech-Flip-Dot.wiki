# Protocol Analysis 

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

# Getting past bad checksum 

So here is a real find ... it looks like there might be a 'feature' (bug) in the display firmware we can exploit !

After playing around some more I discover the following ....

If you send a message with a bad checksum and then 'poll' the display it shows the message you sent!  its like it has flushed the bad data or somehow the poll with a good check sum has completed the message process.
