# Bright-Tech Protocol

Summary of what I've learnt so far .... all numbers on this page are in HEX format

## General Message Format

    <start> <addr> <length> <command> [data ...] <checksum 2 bytes>

*  `<start>` = 0x02
*  `<address>` = ASCII address 0x31 - 0x3? '1'-'F'? as set by dip switch
*  `<length>` = length message - 3  (start and 2 bytes of checksum not included)
*  `<command>` = command
*  `[data ...]` = (optional) data content and additional commands like text sections
   * text sections start with E5 or E4
   * text sections must contain Y,X,Font, .. ASCII data ..
   * text section ends when a new section starts (another E5,E4) or FE which signals end of all text
*  `<checksum 2 bytes>` = see below, all bytes from address to end of data are used to calculate 2 single byte check sums

The address is use by the controller to select each display in the network, and the display replies using its address in a similar message.

**Messages sent to display appear to wipe off after about 1 minute if the controller stops talking to the display, redrawing the same message will not cause the flips to move again but the LEDs will blink and that is undesirable. But polling the display at a regular interval every 20 seconds appears to keep the image in place without the horrible blink effect.**

## Break Condition

A break condition can be used the 'clear the bus' and probably resets the receiver in each display, this can be signalled from the controller with

    00 00

## Checksum

After disassembling the EPROM the 2 check sums are calculated as follows ....

    start condition (0x02) is ignored
    for all bytes in the message (except the CRC of course) ...
    
    message to CRC is in msg[]    

    /* initial seed */
    uint8_t csum0 = 0x9C;
    uint8_t csum1 = 0x26;

    msg[2]=sizeof(msg)-3;  // calculate size to save having to work it out by hand
    /* calculate */
    for (int i = 1; i < (sizeof(msg)-3) <; i++)
    {
        csum0 ^= msg[i];
        csum0 = (csum0 >> 1) ^ (csum0 & 0x01? 0x95 : 0);

        csum1 ^= msg[i];
        csum1 = (csum1 << 1) ^ (csum1 & 0x80? 0x65 : 0);
    }
    /* append CRC into last 2 bytes */
    msg[sizeof(msg)-2]=csum0;
    msg[sizeof(msg)-1]=csum1;


## Commands

So far I have guessed/worked out the following

#### E0 Display Idle/Ready
This is the response when the display is idle and 'ready'. It is the reply to the E1 message after the display has finished power up cycle or is 'holding' an image but it is not the response when it draws a new image (see E8). I have found that newer LED display break never produce this message although the controller is polling ... this looks like an error in the LED signs, they probably ought to reply.

    02 31 04 E0 00 90 1A      - display 1 response to poll 

The '00' byte has no meaning and appears to be hard coded in the assembler (I had thought it might be additional status information)

#### E1 Poll Display, and Keep Alive

Allows controller to Poll display and ask if for a status response. Older flip dot display respect this command and send a reply, newer LED ones do not.

I don't expect the display will ever generate this command

so far I've captured and confirmed the poll of display address 1-3

    02 31 03 E1 D5 13
    02 32 03 E1 F0 0B
    02 33 03 E1 0A 03

All of the displays will eventually wipe clear unless they are polled to keep them alive, I recommend about every 20 seconds is sufficient. 

#### E2 unknown
#### E3 unknown
#### E4 unknown
#### E5 Send Text data to display

This command starts a text drawing session on the display, it should be followed a number of Text Sections (don't know how many 1 to 3 work maybe more?) FE signals the end of this command and then the final checksum should be added. 

    02 31 xx E5 [text section] [text section] FE cs cs
    
    xx = length of entire packet - 3 (start and 2 CRC not included)
    cs = checksum bytes

#### E6 unknown
#### E7 unknown
#### E8 Display Refresh

This appears to be the response when the display is/has run a successful draw cycle. It is received as a response to a valid draw command 

    02 31 03 E8 44 01

## Text Section

A text section is defined with 4 byte header followed by ASCII data, there is no length parameter a new text section will be detected by a new header or end of text/command marker FE. This suggest the font is limited probably 00-7F (full range to be determined), 

    [text section] [text section] FE
    [ t y x f [ASCII data] ]
    
    t = text mode so far testing E0-EF
    y = offset 0x20 = top pixel, ignored in some cases (auto centre) off screen offset are valid
    x = offset 0x20 = left pixel, ignored in some cases (auto centre) off screen offset are valid
    f = font to use


### text mode

So far I've only managed to reverse engineer a few of the text modes and I notice some of them behave differently based on the ASCII data length (when short it causes auto centre and best font selection to fit). Some might also 'add to' the display while other 'blank then write' this might be to allow things like only single line refresh on 2 line display?

    E0 see below
    E1 see below
    E2 did something display ended up blank
    E3 did something? ended up blank but only that line (after a 2 line test)
    E4  E5 draw text these appear to have the same effect or the difference is subtle ?  draw text at location using font.
    E6 dont know
    E7 native mode? ignore x y f use auto select and centre font for default message 
       e.g. 'out of service' sent to any display will work (withing its limits of size) ?
    E8 dont know
    E9 wiped everything off whole display (had 2 lines defined)??? but later draw remembers what was 'not displayed' ??
      maybe some sort of additive draw into frame?
    ea ?
    eb ?
    ec ?
    ed ?
    ee ?
    ef ?



### Text Offsets

Offsets in x and y probably have an upper limit so as not to be mistaken for control character codes so maybe 00-C0 ? I don't think they made displays of 200 wide?

in some cases drawing offsets are simply ignored and everything centres automatically

### Text Fonts

The display has 16 inbuilt fonts I've discovered so far ... 
all of them are proportional spaced, but that only really shows in the lower case characters, now that I have and LED and the flip dot I can see fonts are different (might also be different per customers ROMs?)


           Flip dot              LED 
      a0 = 5x7 (4x7 lower)       4x7 all case
      a1 = 10x14                 10x14           - both with lowercase top justify 
      a2 = 10x16 bold            10x16 bold
      a3 = 8x16                  8x16            - both lower case 7x16'ish
      a4 = 7x12 bold             7x12
      a5 = 6x7 bold              6x7 bold
      a6 = 6x14 / 7x14           5x7             - led lower case top justify
      a7 = 5x8  / 4x8            4x7             - led lower case top justify
      a8 =          symbols small  - see below
      a9 =           symbols big   - see below
      aa = 7x16                  7x16
      ab = 5x11                  5x12
      ac = 6x11 bold             6x11 bold
      ad = FLIP 10x14 offset ascii added 18 0x12 to character values 'R' -> 'd'
      ad =            LED        10x16
      ae = FLIP 10x16 offset ascii added 15 0x19 to character value 'R' -> 'k'
      ae =            LED        10x16
      af = garbage on screen most pixels on 

#### ASCII character set

To Be Determined .... 

So far it seems most characters ' ' 0x20 to '~' 0x7E are supported, so thats upper, lower case and pretty much all symbols are supported in all fonts
 

Will test what characters are available in the fonts and describe or photo the symbols, first test of some large symbols tells me they are much larger than my display can do ... I will need to adjust the offsets to see them in segments



from a manual on bright tech programmer software ... symbols I might expect to find are 
* steam train    0130
* steam locomotive
* train carriage
* high speed train left
* high speed train right
* high speed train carraige
* disabled
* no smoking
* sailing boat
* car farry
* aeroplane
* school type 1
* school type 2
* 1 col space
* 2 col space
* 3 col space
* 4 col space      0148

### Symbol Fonts

I have stepped through some of the character codes in the symbol fonts .... and have found the following symbols and tried to explain each one, characters not listed are untested yet or blank. I have pretty much stepped through upper and lower case alphabet in full

Small symbol font A8:

    41 'A' telephone
    42 'B' up arrow / unfilled triangle pointing up ?
    43 'C' British rail symbol 
    4D 'M' inverted M museum symbol?
    53 'S' small 'fs' symbol not sure what for
    54 'T' telephone symbol
    65 'V' via symbol
    61 'a' small airplane symbol
    64 'd' single dot no spacing centre of character
    76 'v' 'volvo' as a word
    77 'w' 'volvo' again but shifted down a little?

Large symbols font A9:

    41 'A' large aeroplane symbol
    42 'B' massive airplane with 'airport' written through it (to big for my display)
    43 'C' large BR symbol (to big for my display)
    44 'D' double left arrow coach symbol?
    45 'E' rail station sign (too big for my display)
    46 'F' parent with child symbol
    47 'G' steam train symbol
    48 'H' train with tender? or a truck?
    49 'I' tennis ball symbol
    4A 'J' musical note symbol
    4B 'K' tree symbol (maybe xmas tree)
    4C 'L' two thin parallel lines at bottom of screen?
    4D 'M' inverted M  maybe for museum


## Bitmap mode

Sorry cant find a direct bitmap mode yet ... but I am still experimenting