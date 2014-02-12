**Document Version:** 0.0 **Edited By:** Nicola **Date:** 02.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##SCAN

A SCAN event is issued every time a node performs a scan on a new radio channel. The SCAN event reports the radio channel the scan is being performed on.

    SCAN,channel

**channel**: an integer between 0 and 127.


##BCHS



    BCHS,block,frame,channel,power
