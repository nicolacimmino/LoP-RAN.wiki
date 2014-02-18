**Document Version:** 0.0 **Edited By:** Nicola **Date:** 18.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html

## §1 Introduction

An address in in LoP-RAN designates in a unique way a node but it also defines the path to reach the node. In this way the nodes don't need to keep a routing table. A side effect is that if the network structure changes the address will change, this is not an issue though for the intended use of it in LoP-RAN.

## §2 Address

An address is a string of bits of a predefined length. The actual numerical length in bits, known as ADDRESS_LEN depends on the specific LoP-RAN deployment, we will discuss here the general form with specific examples where appropriate. Each node is assigned an address during registration with the inner node and cannot be decided by the outer node nor it can be fixed.

### Structure

An address has the following structure:

![Address Structure](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressStructure.png)

The **Address Map** is a sequence long ADDRESS_LEN/4 bits and contains a description of the width of the address at each DAP. A 1 indicates 8 bits and 0 4 bits.

Following are ADDRESS_LEN bits of the actual **ADDRESS**. Bits in the address refer to increasing DAPs starting from the lsb with DAP=1. 

The diagram below represents and example of address for a deployment with ADDRESS_LEN=32 and, consequently, an address map  bits long, the address reported as example is that of a node with DAP=3.

![Address Detail](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressStructureDetail.png)

If we consider the address map first, starting from m0 we see that the address portion relative to DAP=1 is 8 bits (m0 is 1). This means that the AP (DAP=0) can have maximum 256 outer nodes. The following bits, m1 and m2 are zero so this means that the address portion for DAP=2 and DAP=3 is 4 bits wide each, so nodes that DAP=1 and DAP=2 can have maximum 16 outer nodes.

Moving to the address bits a0-a7 amount to the "76" portion (node with DAP=1 portion of the address), a8-a11 account for the 6 and a12-a15 for the 2.  

### Notation

Addresses are represented, for human readability, in a dotted notation with figures on the right representing the address portion of the node with DAP=1 and increasing DAP towards the left. So, for isntance, a node with DAP=1 could have address 76, its outer node 6.76 and the outer node of this one 2.6.76.

Internally and on the radio interfaces addresses are always carried as simple bit streams along with the address map, without the address map it's not possible to decode an address represented as a bit stream.

On interfaces not meant for humans, such as AT commands for serial control of the radio, addresses are represented as a HEX ASCII strings to speed up command line parsing and in general simplify the handling.

## §3 Routing

Since LoP-RAN is always a tree network routing is involved only when delivering messages outbound, for inbound routing every node has only one inner link to choose from. In outbound message routing a node must always look at the portion of the address that corresponds to it's outer nodes DAP or, in other words to its DAP+1. Once the portion of the address is determined it will forward the message to the node that has this address. The process will repeat until the identified portion of address is zero, which means the message has reached its destination and should be exposed to the higher layer.

