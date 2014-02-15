**Document Version:** 0.0 **Edited By:** Nicola **Date:** 12.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##Descripton

A LoP-RAN node can be controlled trough a serial interface using a set of AT commands. These commands allow to check the status of the radio as well as to send and receive messages.

## AT Commands

### AT

The AT command has the sole purpose to test the node presence on a serial port. If the node is present and the control interface ready to serve the AT command will be answered by an OK.

### ATNT?

Checks if the the node is connected to a network. The response is a single digit value with the following meaning:

    **0**  The radio is isolated
    **1**  The radio is connected to a LoP-RAN network

No messages can be received before ATNT? returns 1. Example:

    ATNT?
    1
    OK


### ATDAP?

Returns the the DAP (Distance from Access Point) of the node.

### ATAP1

### ATTX

ATTX aa.aa.aa.aa message

**aa.aa.aa.aa** is the destination address. Nodes with a DAP!=0 can only send to 00.00.00.00 (inbound traffic to the AP).

### ATRX


ATRX aa.aa.aa.aa message

**aa.aa.aa.aa** is the sender address. Nodes with a DAP!=0 will only receive messages from 00.00.00.00 (outbound traffic from the AP).


### ATDI