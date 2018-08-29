# Bright-Tech Protocol

Summary of what I've learnt so far ....

## General Message Format

    <start> <addr> <length> <command> [data ...] <checksum 2 bytes>

*  `<start>` = 0x02
*  `<address>` = ASCII address 0x31 - 0x39 '1'-'9' as set by dip swtich
*  `<length>` = length message following from this byte
*  `<command>` = command
*  `[data ...]` = (optional) data content and additional comamnds like text sections
*  `<checksum 2 bytes>` = yet to work out how to generate but have a work around

    0x00 0x00

## Checksum

see [[work around | Protocol-Analysis#getting-past-bad-checksum]] hope that might be able to crack how to calculate this in the future, for now poll the display after sending message

## Commands

So far I have guessed/worked out the following

## Text Section

Text sections seem to be described as follows

## Bitmap mode

Sorry cant find a direct bitmap mode yet ... but I am still experimenting