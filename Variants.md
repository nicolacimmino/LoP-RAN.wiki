**Document Version:** 0.0 **Edited By:** Nicola **Date:** 02.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##General


## Alpha

The Alpha variant, usually referred to also as the AlphaNet is a test variant of LoP-RAN that is not meant for production. It is mainly characterized by a small amount of slot of very long duration (100mS), this allows to easily intersperse the code with trace prints or other test arrangements without heavily interfering in timing. It also allows for larger clock drift due to high values of RTX_GUARD.

|**Radio Interface**||
|-----------|----------|
|CHANNELS|48-50 @ISM-2.4GHz|
|SLOT_DURATION|100mS|
|SLOTS_PER_FRAME|10|
|FRAME_DURATION|1000mS|
|RTX_GUARD|2mS|
|BIT_RATE|250kbps|
|**Network**||
|ADDRESS_LEN|16|
|ADDRESS_MAP|00101011b (0+4+4+8)|
|MAX_DAP|3|

## R0

The R0 variant, is the most basic deployment of LoP-RAN and is suitable for small home networks with a limited number of nodes, with a limit of 8 nodes per Access Point. It supports only the star access network topology and is particularly conceived for very low power consumption.

|**Radio Interface**||
|-----------|----------|
|CHANNELS|60-60 @ISM-2.4GHz|
|SLOT_DURATION|100mS|
|SLOTS_PER_FRAME|10|
|FRAME_DURATION|1000mS|
|RTX_GUARD|2mS|
|BIT_RATE|250kbps|
|**Network**||
|ADDRESS_LEN|16|
|ADDRESS_MAP|00101011b (0+4+4+8)|
|MAX_DAP|1|

