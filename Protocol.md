# Protocol

so I had a few examples of transmissions on the RS485 bus (see Matts page) ... I've added some notes to those transactions (these are in decimal I'll be using hex after this ... )

0, 0,  Break condition 
2, 49,  3, 225, 213, 19,      Polling display 1
2, 49,  3, 225, 213, 19, 
2, 49,  3, 225, 213, 19, 
2, 49,  3, 225, 213, 19, 
2, 49,  3, 225, 213, 19, 
2, 49,  3, 225, 213, 19, 
2, 49,  3, 225, 213, 19, 
2, 49,  4, 224,   0, 144, 26,    Response from display 1
2, 49, 39, 229, 229,  32, 156, 170,  57, 228,  32,  40, 166,
            76,  97, 110, 103, 115, 116, 111, 110, 101,  32,
            66, 117, 115, 105, 110, 101, 115, 115, 228,  40,
            78, 166,  80,  97, 114, 107, 254, 152, 188,     Message sent to display 1

2, 49,  3, 232,  68, 1,        Response from display 1

2, 50,  3, 225, 240, 11,    Poll display 2
2, 50,  3, 225, 240, 11, 
2, 50,  3, 225, 240, 11, 
2, 51,  3, 225,  10,  3,    Poll display 3
2, 51,  3, 225,  10,  3, 
2, 51,  3, 225,  10,  3



and I've worked harder at 


