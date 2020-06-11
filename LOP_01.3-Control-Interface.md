**Document Version:** 0.1 **Edited By:** Nicola **Date:** 11.06.2020

    Copyright (C)  2020 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


## Description

An LoP-RAN node can be controlled through a serial interface using a set of AT commands. These commands allow to check the status of the radio as well as to send and receive messages. The following table summarizes all available AT commands, they are detailed one by one in the following chapter.

| Command  | Description           |
| --- | --- | 
|AT|Tests device presence.|
|ATID?|Gets and id of the device.|
|ATNT?|Gets the network status.|
|ATIPW?|Gets the power used on the inbound link.|
|ATDAP?|Get the DAP (Distance from Access Point).|
|ATADD?|Gets the address assigned to this node.|
|ATAPn|Sets this node to act as an Access Point.|
|ATTX|Sends a message.|
|ATRX|Notifies the reception of a message.|
|ATRXn|Enables and disables message reception notifications.|
|ATRX?|Retrieves pending messages in the receive buffer.|
|ATDIn|Enables and disables diagnostic messages.|
|ATONL?|Gets the ONL (Outer Neighbours List).|
|ATSCANn|Enables and disables scanner mode.|
|ATCFGR aaa cnt?|Reads cnt EEPROM configuration registers.|
|ATCFGW aaa vvv|Writes a EEPROM configuration register.|

## AT Commands

### AT

The AT command has the sole purpose to test the node presence on a serial port. If the node is present, and the control interface ready to serve, the AT command will be answered by OK.

Example:
````
AT
OK
````

### ATID?

Returns information that identifies the device as an LoP node. The response starts always with the "LoP-RAN" string followed by the version of the radio firmware and various radio and network parameters.

Example for a node:
````
ATID?
LoP-RAN RadioFW 0.1
Radio:
  CH LO-HI:  49-54
  MTU:       128
  BCH:       0x5000000001LL
  ACH-I:     0x5100000100LL
  ACH-O:     0x5000000100LL
  RTX-GUARD: 2 mS
  SLOT-DUR:  15.0f mS
  FRAME-DUR: 150.0f mS
Network:
  AP:        NO
  NID:       5.5.5.5.5.5.5.5
  ONL-MAX:   8
  ONL-TTL:   1000 mS
  LKGCH:     51
  LINK:      UP
  NADD:      2
  DAP:       1
  ITXPW:     -6 dBm
OK
````

Example for an AP:
````
atid?
LoP-RAN RadioFW 0.1
Radio:
  CH LO-HI:  49-54
  MTU:       128
  BCH:       0x5000000001LL
  ACH-I:     0x5100000100LL
  ACH-O:     0x5000000100LL
  RTX-GUARD: 2 mS
  SLOT-DUR:  15.0f mS
  FRAME-DUR: 150.0f mS
Network:
  AP:        YES
  NID:       5.5.5.5.5.5.5.5
  ONL-MAX:   8
  ONL-TTL:   1000 mS
  CH:        51
OK
````

### ATNT?

Checks if the node is connected to a network. The response is a single-digit value with the following meaning:

| Value | Description           |
| --- | --- | 
|0|The radio is isolated.|
|1|The radio is connected to an LoP-RAN network.|


No messages can be received before ATNT? returns 1.

Example:
````
ATNT?
1
OK
````

### ATIPW?

Returns the signal power used on the inner link. The power is expressed as a single digit number with the following meaning:

| Value | Power   |
| --- | --- | 
|0|-18 dBm|
|1|-12 dBm|
|2|-6 dBm|
|4|0 dBm|

Example:
````
ATIPW?
0
OK
````

### ATDAP?

Returns the DAP (Distance from Access Point) of the node. DAP is 0 for the AP and increases moving outbound. Example:

    ATDAP?
    1
    OK

### ATADD?

Returns the address assigned to this node. The address is a single number of a variable number of digits. Example:

    ATADD?
    12
    OK

### ATAPn

Sets the node as an AP. This is a non-volatile setting, once you have set a node as AP it will act as an AP even after restart or power-cycle. To set a node as an AP n needs to be 1, setting n to zero will return the node to normal node status. Example:

    ATAP1
    OK


### ATTX

`ATTX [ADDRESS] [MESSAGE]`

Transmits a message. Nodes with a DAP>0 can only send inbound messages towards the AP, so the only valid address is 0. An example is shown below:

````
ATTX 0 This is a test message
OK
````

Message can contain any ASCII char except null (ASCII 0) and CR or LF (ASCII 10 and 13), either CR or LF indicate end of the message.

### ATRX

This ATRX is not a command sent from the node user but comes unsolicited from the node as soon as a new message is available. For the Access Point, it contains also the address from which the message was received. Example:

    ATRX 12 This is a test message
    

For other nodes, the address is not preset as the message can originate only from the Access Point. Example:

    ATRX This is a test message
   

### ATRXn

Enables or disables notification of received messages. To enable the notification n must be 1, to disable 0. 

Example:
````
ATRX0
OK
````

### ATRX?

Queries the notification of received message mode. The response will be either 0 or 1. 

Example:
````
ATRX0
OK
````

### ATRX

Retrieves eventually received messages. This command returns messages only if the notifications are disabled (ATRX0). 

Example:
````
ATRX
Test message
OK
````

On the AP the message is also preceded by the sender address.

Example:
````
ATRX
1 Test message
OK
````

### ATDIn

Enables or disables diagnostics messages. To enable diagnostic messages n must be set to 1, to disable to 0. For a complete list of diagnostic messages and their meaning see relevant document "Diagnostic Interface". Example:

    ATDI1
    OK

### ATONL?

Returns the ONL (Outer Neighbours List) that reports basic information about each outer node served by this node. Each node is represented in a line where the following values are reported separated by a comma:

    tx_power,slot,TTL,address

Example:

    ATONL?
    0,3,9720,12
    0,4,9745,13

### ATSCANn

Enables or disables scanner mode. To enable scanner mode n must be set to 1, to disable to 0. For a complete list of messages and their meaning see relevant document "Diagnostic Interface". *Note*: when the node is in scanner mode it will report all activity on a given channel but will not function anymore as a regular node. Example:

    ATSCAN1
    OK

### ATCFGR aaa cnt?

Reads "cnt" bytes of the configuration EEPROM. The address of the byte to read is given as a decimal number "aaa". Example:

    ATCFGR 512 5?
    36 45 12 0 0 
    OK

### ATCFGW aaa vvv

Writes one byte of the configuration EEPROM. The address of the byte to write is given as a decimal number "aaa" followed by a decimal value "vvv". Example:

    ATEEW 512 49
    OK
