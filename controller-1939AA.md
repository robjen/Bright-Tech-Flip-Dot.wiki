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

