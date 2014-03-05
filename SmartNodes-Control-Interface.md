**Document Version:** 0.1 **Edited By:** Nicola **Date:** 05.03.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##Descripton

SmartNodes are LoP-RAN radios that can operate autonomously and don't require and host controller. They provide a configuration interface trough which actions can be performed at specific times or in response to either electrical events on the control pins or received radio commands. This document describes the commands available to program a SmartNode.

## Commands

| Command  | Description           |
| --- | --- | 
|AT|Tests device presence.|
|ATCRON?|Gets the list of current cron jobs.|
|ATCRON|Adds a crom job.|
|ATCRONDEL|Deletes a crom job.|
|ATTRIG?|Gets the list of current triggers.|
|ATTRIG|Adds a trigger.|
|ATTRIGDEL|Deletes a trigger.|


Asking a list of current crom jobs:

    ATCRON?
    1. * * /5 > \udp.send\0\myhome.example.com\4000\\sense=[A0]
    2. * /30 * > \udp.send\0\myhome.example.com\4000\\snese2=[A2]
    3. 2 00 00 > \udp.send\0\myhome.example.com\4000\\battery=[A1]


Adding or replacing a cron job:

    ATCRON 1. * * /5 > \udp.send\0\myhome.example.com\4000\\sense=[A0]
    OK

Deleting a cron job:

    ATCRONDEL 1
    OK

Getting a list of current triggers:

    ATTRIG?
    1. raw power_up D6 1
    2. udp 4000 power_up D6 1
    3. pin D7 \udp.send\0\myhome.example.com\4000\\alarm door open
   

 