**Document Version:** 0.0 **Edited By:** Nicola **Date:** 12.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##Descripton

## AT Commands

### ATNT?

### ATDAP?

### ATAP1

### ATTX

ATTX aa.aa.aa.aa message

**aa.aa.aa.aa** is the destination address. Nodes with a DAP!=0 can only send to 00.00.00.00 (inbound traffic to the AP).

### ATRX


ATRX aa.aa.aa.aa message

**aa.aa.aa.aa** is the sender address. Nodes with a DAP!=0 will only receive messages from 00.00.00.00 (outbound traffic from the AP).


### ATDI