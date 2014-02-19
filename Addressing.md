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

![Addresses](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressingLayout.png)

### Structure

An address is a sequence of ADDRESS_LEN bits. The bit-stream is partitioned in address tokens according to an address map, each token is unique, in the network, among all nodes with the same DAP. The address map is never sent over the air, it's a fixed map that depends only on the network type.

Each couple of bits in the address map, starting from the lsb for DAP=1 and for growing DAPs towards the msb, indicate the token length for a give DAP. The following values are possible for the two bits:

| BITn+1 |         BITn           | Token size (bits) |
| --- | --- | --- ||
| 0      | 0      | 0 (no route)      |
| 0      | 1      | 2      |
| 1      | 0      | 4      |
| 1      | 1      | 8      |


The diagram below represents and example of address for a deployment with ADDRESS_LEN=16 and and address map as shown (00101011b). From the address mask the following is known:

 MAX_DAP=3 because the bits for DAP=4 (m6, m7) are both zero.
 Address tokens for DAP=1 are 8 bits long (m0, m1 are 11b).
 Address tokens for DAP=2,3 are 4 bits long (m2,m3 and m4,m5 are 10b).

![Address Detail](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressStructureDetail.png)

The address represented is for a DAP=3 node.

### Notation

Addresses are represented, for human readability, in a dotted notation with figures on the right representing the address portion of the node with DAP=1 and increasing DAP towards the left. So, for isntance, a node with DAP=1 could have address 76, its outer node 6.76 and the outer node of this one 2.6.76.

Internally and on the radio interfaces addresses are always carried as simple bit streams that can be interpreted in the correct token by knowing the address map.

On interfaces not meant for humans, such as AT commands for serial control of the radio, addresses are represented as a HEX ASCII strings to speed up command line parsing and in general simplify the handling.

## §3 Routing

Since LoP-RAN is always a tree network routing is involved only when delivering messages outbound, for inbound routing every node has only one inner link to choose from. In outbound message routing a node must always look at the portion of the address that corresponds to it's outer nodes DAP or, in other words to its DAP+1. Once the portion of the address is determined it will forward the message to the node that has this address. The process will repeat until the identified portion of address is zero, which means the message has reached its destination and should be exposed to the higher layer.

The example below presumes an AP that needs to send a message to 6.76, a node with DAP=2. The AP will have to forward the message to a suitable node with DAP=1 since it cannot communicate directly with a node with DAP=2. So it will look into the address map the bit corresponding to DAP=1 (m0) and since this is set to 1 it will know it has to look at the lower 8 bits of the address (a0-a7), these amount to 76 so it will forward the message to its outer node with address 76.

![Routing Example](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/RoutingDAP0.png)

Node 76 will receive the message and will start to look at the address map. Since this node has DAP=1 it needs to forward messages to nodes with DAP=2, it needs first to look at bit for DAP=1 in the address map that will tell it to ignore the first 8 bits of the address, it will then look at m1 that will tell it that the address is 4 bits wide. It will at this point take a8-a11 that amount to 6 and forward the message to it's outer node with address 6.

![Routing Example](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/RoutingDAP1.png)

Finally the next node, with a DAP=3 will receive the message. As the others it will proceed to scan the address map and learn from there that it needs to skip the lower 8+4 bits of the address, it will also learn that its outer node would have an address 4 bits long so it will take address bits a12 to a15. Sinnce these amount to zero the message has come to destination and should be presented to the upper layer in this node.

![Routing Example](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/RoutingDAP2.png)
