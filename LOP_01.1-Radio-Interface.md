**Document Version:** 0.2 **Edited By:** Nicola **Date:** 12.02.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html

## §1 Definitions

LoP-RAN is a Radio Access Netwrok and, as such, is not designed to provide connectivity among all nodes of the network but rather to allow all nodes to access a common resource to which and from which to receive and deliver data.

LoP-RAN is an highly self organizing network in which nodes place themselves in a tree with an origin in the node holding the shared resource, known as the Access Point. The nodes organize themselves the sharing of radio resources with no need of previous knowledge of other nodes in the network. The picture below depicts a generic portion of the network and is used to define some terminology relative to a given node in the network (depicted in black):

![Network Topology](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/NetworkTopology.png)

Any arbitrary node in the network will have:

* At most one **Inner Node** that is a node that is more near to the shared resource (AP). All messages towards the AP will be routed towards the inner node and all messages destined either to this node or other outer nodes will come from the inner node. A node with no inner node is disconnected from the network, will not accept connections from outer nodes, and will constantly look for a node to connect to. The bidirectional link connecting a node to its inner node is referred to as the **Inner Link**.

* At most MAX_OUT_NEIGHBOURS **Outer Nodes** that is nodes that are connected to the node in order to access  the shared resource. The amount of outer nodes of each given node is limited to MAX_OUT_NEIGHBOURS in order to preserve node resources. The bidirectional link connecting a node to its outer node is referred to as the **Outer Link**. Clearly this same link represents the Inner Link for the outer node.

* A **DAP** that is the Distance from Access Point. DAP increases moving towards outer nodes and indicates the number of hops that separate a node from the AP. This has nothing to do with physical distance, just with hops count. There is a maximum extension of the network that limits DAP to MAX_DAP. MAX_DAP and MAX_OUT_NEIGHBOURS limit the maximum theoretical amount of nodes in the network.

* An **ADD** that is an Address. Addresses in LoP-RAN are self routing, that is they contain all the information needed to to route a message to and from such an address, in this way nodes don't need to store and maintain routing tables. The actual length of the address depends on MAX_OUT_NEIGHBOURS and MAX_DAP and is documented in the addressing section. The addresses in the example picture are based on a MAX_OUT_NEIGHBOURS=4 and MAX_DAP=8.

## §2 Physical Layer (L1)

### §2.1 TDMA 

LoP-RAN makes use of TDMA (Time Division Multiple Access) to share the common radio resource among nodes.Each given radio channel is divided into logical channels, each logical channel has a specific purpose. The diagram below depicts the TDMA scheme for the allocation of logical channels.

![TDMA](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/TDMA.png)

The diagram below depicts the timings in different phases of a node activity:

![Link Timings](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/InnerOuterLinkTimings.png)

The slots are not in scale to allow better visibility, in truth the node is idle most of the time.

The following logical channels are defined:


| Channel  |         Name           | SLOT# | Outbound pipe  | Inbound pipe  |
| --- | --- | --- | --- | --- |
| BCH      | Broadcast Channel      | 0      | 50.00.00.00.00          | none                 |
| ACH      | Access Channel         | 1      | 50.00.00.01.00          | 51.00.00.01.00          |
| CCH      | Communication Channel  | 2 -> SLOTS_COUNT-2    | 50.00.00.02.slot  | 51.00.00.02.slot  |
| SCH      | Service Channel  | SLOTS_COUNT-1    | 50.00.00.03.00  | 51.00.00.03.00  |

### §2.2 MAC Address Hopping

Time division would suffice to define logical channels, anyhow misbehaving (out of sync) nodes could bring in spurious data in the legitimate transmitting node data stream. To reduce the inter-slot interference LoP-RAN makes use of an hopping scheme of the pipes offered by the Physical layer. The NRF24L01+ offers addressable pipes, these pipes are not parallel so they don't completely remove issues with interference. By using a different pipe address for each slot LoP-RAN prevents data from an out of sync slot to end up in a different slot stream. The pipes hopping scheme uses the pipes addresses shown in the table above.

### §2.3 Frequency reuse

Each node makes use of a pair of frequencies, one to communicate with the inner node, referred to as Fi, and one to communicate with the outer nodes, referred to as Fo. This avoids collisions in traffic since
while a node is communicating with its outer nodes its inner node may also be communicating, using different frequencies reduces the need to negotiate among each other time slots. As opposed
to traditional planned networks there is no fixed frequency reuse scheme in LoP-RAN, each node determines the frequency most suitable for operation based on environment monitoring and without
prior knowledge of the network structure and current status.

 
## §3 Data Link Layer (L2)

The Data Link Layer is concerned with providing communication on a direct link between two adjacent nodes. Additionally it guarantees the integrity of the data. LoP-RAN Data Link Layer extends  the features of the data link layer provided by the underlying RF chip and, in particular, it allows for a larger MTU and provides a duplexing support suitable to reduce power consumption. 

### Duplexing

When two nodes need to communicate, with the exception of operations on special broadcast channels in which only one node transmits, they need to agree on how to share the channel resource. Duplexing is done in TDD (Time Division Duplexing) and it's the outer node that always sends data first. The duplexing time is not fixed but the outbound traffic starts as soon as the inner node is done sending the inbound traffic. This further reduces power consumption as both nodes can go idle after the minimum time required by the transaction, which varies depending on the payload size and the signal quality.

![Duplexing Timings](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/Duplexing_Timing.png)

A RTX Guard period is introduced to leave time for the radios to switch from RX to TX mode without risking to lose the first part of the communication.

### L2-PDU

The L2-PDU structure is shown in the picture below.

![L2 PDU](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/L2PDU.png)

**Preamble** Is a fixed sequence of four bytes representing the value 0x55AA55AA. The preamble allows L2 to frame correctly messages coming from the underlying layer.

**Length** This is one byte representing the length of L2-PDU, expressed in bytes, including the preamble, this byte and all following data. The maximum length is limited to L2_MAX_PDU_SIZE bytes.

**L2-SDU** This is the SDU, the actual payload, carried on behalf of the higher layer. Length is variable. 

**CRC** This is an 8-bits CRC calculated on all the bytes in the PDU excluding the CRC itself. CRC is not mandatory in all versions of LoP-RAN.

While the RF chip provides already for preamble and CRC, LoP-RAN needs to introduce its own preamble and CRC. The preamble is needed to frame correctly the data stream since this will be made of several frames of the underlying layer. The CRC, for the same reason, is needed to ensure that all fragments of the frame are present. A short 8 bits CRC has been selected since the underlying layer provides already for data integrity, 8 bits have been deemed sufficient to detect the eventual absence of complete blocks of data.

## §4 Network Layer (L3)

The network layer is concerned with providing addressing and routing of messages between nodes in the netwok. Below are discussed all L3-PDUs grouped by logical channel on which they can be used. 

### §3.3 BCH

The BCH is the logical channel that provides the means for a node to:

* Discover an inner node
* Perform ranging 
* Perform sync with the inner node network time

The BCH is always broadcast by a node on every zero slot of its network time. The BCH timing is shown below.

![BCH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/BCH_Timing.png)

The node first broadcasts the BCHA with decreasing power, in 4 steps reporting the power level as an integer between 3 and 0. It then sends at full power, the BCHS.

**BCHA Datagram**

The BCHA has the following structure:

![BCH Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/BCHMessageStructure.png)


**POW**: Power used for this transmission, values are 0 to 4 with zero being the lowest power.

**DAP**: Distance from Access Point of the broadcasting node.

**FRAME**: Current inner node time Frame

**INFO**: Info field containing status information about the node.

|Bits|Value|
|----|-----|
|7-4 | Network type|
|3-1 | Not in use|
|0| Node Full|

**Bits 7-4** Indicate the type of network. The table below lists the defined network types:

|Bits 7-4|Network|
|----|-----|
|0000b | AlphaNet|
|0001b | LoP-RAN.a|

**Node Full** if set indicates that the node has reached the maximum number of outer links and invoking a registration on  the ACH would fail.

The purpose of the BCHA message is to allow a node to discover an inner node and to perform ranging. For this reason the message is sent four times with decreasing power. The receiver will know that it can use the lowest received power in order to talk to the inner node later on, because of the reciprocity of the radio channel this is a safe assumption.

Should a receiver receive a BCHS before receiving any BCHA message it could in theory synchronize to the network but it would have to use full power at all times, a much more robust client design would simply reject the sync message and wait for the next BCHA broadcast to perform ranging.


**BCHS Datagram**

The BCHS has the following structure:

![BCH Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/BCHSMessageStructure.png)

**OFF**: The offset, in mS, within the Frame at the moment of sending the message. This allows to more accurately sync the network time. The only uncertainty is the radio time which, for a message as short as the BCHS, in well below 1mS since re-transmission in case of error is not in use this represents a fix offset for all nodes.


### §3.4 ACH 

The ACH is the logical channel that provides the means for a node to:

* Inform an inner node about its presence
* Receive resource allocation masks to access the CCH

The ACH is located on every slot "1". The ACH timing is shown below:

![ACH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/ACH_Timing.png)

The RTX Guard period allows for a small safety margin in the alignment of the two nodes and prevents the outer node starting to transmit before the inner node has started listening. The sae guard perdiod is kept before the outbound traffic starts to allow enough time for the outer node to switch to receive mode.

The outer node first sends a REG message to which the inner node will reply with a REGACK containing the resources allocation map. 

**REG Datagram**

The REG has the following structure:

![REG Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/REGMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**POW**: Power used for this transmission, values are 0 to 4 with zero being the lowest power.

**TOKEN**: A random token to identify the REGACK as ours in case of multiple nodes registering.

The purpose of the REG message is to allow a node to let his presence known to an inner node and to have radio resources allocated to it in order to access the CCH. Power is included in this message so that also the inner node is made aware of the result of the ranging operation.

Should a node receive a REG message from two nodes with the same TOKEN both messages should be ignored as it would be impossible to direct the allocated radio resources to one specific node. The nodes will eventually repeat registration with a new random token.

**REGACK Datagram**

The REGACK has the following structure:

![REGACK Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/REGACKMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**TOKEN**: The random token send from the outer node with the REG

**RMBLOCK**: Resource Mask Block. The Block assigned for communication with the outer node. A value of -1 (0xFE) indicates any block

**RMFRAME**: Resource Mask Frame. The Frame assigned for communication with the outer node. A value of -1 (0xFE) indicates any block

**RMSLOT**: Resource Mask Frame. The Slot assigned for communication with the outer node. A value of -1 (0xFE) is invalid here as it would cover multiple slots.

**ALEN**: The length, in bytes of the address.

**ADDn**: The bytes of the address. This is a variable length address (VLA), see section on VLA for more information about addresses.

The purpose of the REGACK message is to provide the outer node with information about the radio resources that have been allocated to it. Once this information is known the outer node can access the CCH on the allotted resources.


### §3.5 CCH 
 
The CCH is the logical channel that provides the means for a node to:

* Deliver a message to an inner node
* Receive a message from an inner node

The CCH is located on every slot other than "0" and "1" of its inner node network time. The CCH timing is shown below:

![CCH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/CCH_Timing.png)

The RTX Guard period allows for a small safety margin in the alignment of the two nodes and prevents the outer node starting to transmit before the inner node has started listening. The sae guard perdiod is kept before the outbound traffic starts to allow enough time for the outer node to switch to receive mode.

The outer node first sends a MSGI message containing the eventual inbound message, if no message is available a zero length message will be transferred. The inner node will reply with a MSGO with an eventual outbound message. MSGO contains also the OFF portion of the current network time to allow continuous correction of clock drift on the outer node.
 

**MSGI Datagram**

The MSGI has the following structure:

![MSGI Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/MSGIMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**MSGILEN**: Total length of the inbound message.

**MSGDATA**: A string of MSGILEN bytes containing the actual inbound message.

The purpose of the MSGI message is to allow a node to deliver a message to an inner node. Even when no message needs to be delivered inbound a node should send a MSGI with a MSGILEN zero, this will allow the inner node to know when to send an eventual MSGO. It also works as a keep alive to let the inner node know that the outer node is still there.

**MSGO Datagram**

The MSGO has the following structure:

![MSGO Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/MSGOMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**OFF**: Current inner node network time OFF.

**MSGOLEN**: Total length of the outbound message.

**MSGDATA**: A string of MSGOLEN bytes containing the actual inbound message.

The purpose of the MSGO message is to allow a node to deliver a message to an outer node. Even when no message needs to be delivered outbound a node should send a MSGO with a MSGOLEN zero, this will work as a keep alive to let the outer node know that the inner node is still there. Addionally the presence of the current network time OFF allows the outer node to compensate at every frame for clock drift.
