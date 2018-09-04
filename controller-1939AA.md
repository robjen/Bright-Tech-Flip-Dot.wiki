# 1939AA controller

So having acquired one of these along with 2 more LED signs from eBay I hope this will help my efforts decoding the protocol further

![1939aa controller](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180903_092208.jpg) ![LED and controller](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180902_201826.jpg) 



They Came with some cables, but the smaller display had them cut off so I'm going to have to re-wire that one but where connectors are available they are as follows

![controller connector](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180903_092158.jpg)

![display power](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180903_092558.jpg) ![display data](https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/Images/IMG_20180903_104412.jpg)


luckily the controller I bought looks to have about 300'odd destinations and is set up to control 3 displays, so once i get everything wired I'll be sniffing the RS485 and seeing what I find

The controller like the displays wants about 24v but seems happy to run at 12, as do the LED signs (maybe the voltage range increased as LED need a lot less to drive)

The controller works but is seriously clumsy to use .... stuttering in key scanning and slow also shows error conditions a lot, I hope this will improve once i have 3 displays connected. If not then I would have hated to use this in the field!

some first things I've found out about the controller ....

    red enter key to set/do/display
    <clr> to clear
    <sft> switch function or shift key ? 
    <rt> (in my case first blank function key) the route number
         3 digits and alpha symbols use <sft> to switch to symbols
         routes in my controller seem to have fixed numbers
         that's probably why its blank on my unit

    <pl> 3 digit 'place' code
         my controller has 586 places but many are 'skip' i.e. blank
         if you enter place mode and set max <pl> 585 enter
         then <pl> <sft> key 8 will now step through all 
    
    <pre> fast presets 1-9

    <fnc> special functions 
          if it asks for a code .... 99999998 enter
          1: enable presets
          2: ?
          3: back light on/off
          4: download   - cant do this wont do this may wipe memory
          5: set code - reset access 4 digits 1234 enter ?
          6: devices and some sort of status (expects 3)
          7: ?
          8: some sort of diagnostics?

## Some thoughts about the controller ...

Its not very good ...

The user interface is clunky, and it fails to notice a button held for some times as if the CPU is busy somewhere else. when you have used it for a short while you soon adjust to the units 'rhythm' and you get to know when your button press might be ignored. That is just not good, as someone who develops embedded devices I can tell you this is poor.

Looking at the RS485 output ...

Well the LED screens are not helping, they only respond to an active draw message E5 with the E8 reply, they fail to ever reply when they 'polled' with E1 so the controller wastes time polling 3 times then then drawing anyway

The controller seems to mess up its own output slipping a bit or a whole byte every now and again, it recognises that and sends again? but really it should not do that its a low baud rate no excuse for that

The controller itself seems to have some backward compatibility issues ... it polls the flip dot I have and sometimes allows time for the reply and at other times starts broadcasting over the reply as if it was not even bothered about it (see above about LED screens ... that fail to answer for a poll, that has probably rotted the software in the device). so reply and command overlap and the controller has to send again.

Overall its a mess, and error light often flickers and lights on the controller and the message display boards take a while to settle down. Even then they tend to 'glitch' as they redraw probably because the controller lost its way and sent everything again.

I can see this was probably programmed by a smart guy who got a lot out of the processor (8051) and maybe he left the company as other products were made ... why the LED signs don't seem to follow what I've learnt about the dot signs with poll and reply I don't know, that is a backward step? The controller is now a mess of compromise with what looks like a sensible past and a present that does not follow the same standards. The worst is the user interface that will drive you mad.

Last thing I learnt is that the LED no longer contain the bug that lets you get past the incorrect CRC/checksum ... so now I have to crack that if I want to use those.

a pretty 'raw' hex file of the sniff of all the message is saved here:
https://github.com/robjen/Bright-Tech-Flip-Dot/blob/master/data/Controller_3dsisplay_all_places.txt

I've annotated one that is a multi screen display looking at working out how it does that, you can see how none of the LED signs respond to the 'poll' (31 = large LED, 32 = small LED, 33 = flipdot) and how sometimes the controller send data during a reply overlapping from the flip dot and how the controller messes up its own transmission and retries or simply just sends same message again showing how bad its firmware is !  (this is quiet short cable clean powered set up) 

I'll write a parse for that file at some point and produce a nicer output, but for now its a good data source

no sign of any bitmap writing to the displays so if thats even possible? I'll probably have to find that from a disassembly of the ROM
