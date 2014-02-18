**Document Version:** 0.0 **Edited By:** Nicola **Date:** 18.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html

## §1 Introduction

An address in in LoP-RAN designates in a unique way a node but it also defines the path to reach the node. In this way the nodes don't need to keep a routing table. A side effect is that if the network structure changes the address will change, this is not an issue though for the intended use of it in LoP-RAN.

## Address

An address is a string of bits of a predefined length. The actual numerical length in bits, known as ADDRESS_LEN depends on the specific LoP-RAN deployment, we will discuss here the general form with specific examples where appropriate. Each node is assigned an address during registration with the inner node and cannot be decided by the outer node nor it can be fixed.

An address has the following structure:

![Address Structure](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressStructure.png)

The **Address Map** is a sequence long ADDRESS_LEN/4 bits and contains a description of the width of the address at each DAP. A 1 indicates 8 bits and 0 4 bits.

Following are ADDRESS_LEN bits of the actual **ADDRESS**. Bits in the address refer to increasing DAPs starting from the lsb with DAP=1. As shown in the more detailed diagram below:

![Address Detail](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/AddressStructureDetail.png)

