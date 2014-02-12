**Document Version:** 0.1 **Edited By:** Nicola **Date:** 24.01.2014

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

At most one **Inner Node** A node that is more near to the shared resource (AP). All messages towards the AP will be routed towards the inner node and all messages destined either to this node or other outer nodes will come from the inner node. A node with no inner node is disconnected from the network, will not accept connections from outer nodes, and will constantly look for a node to connect to. The bidirectional link connecting a node to its inner node is referred to as the **Inner Link**.

At most MAX_NODE_SPLIT **Outer Nodes** A node that is connected to an inner node will start to accept outer nodes to provide them access to the shared resource. The amount of outer nodes of each given node is limited to MAX_NODE_SPLIT in order to preserve node resources, The bidirectional link connecting a node to its outer node is referred to as the **Outer Link**. Clearly this same link represents the Inner Link for the outer node.

A **DAP** that is the Distance from Access Point. DAP increases moving towards outer nodes and indicates the number of hops that separate a node from the AP. This has nothing to do with physical distance, just with hops count. There is a maximum extension of the network that limits DAP to MAX_DAP. MAX_DAP and MAX_NODE_SPLIT limit the maximum theoretical amount of nodes in the network.

An **ADD** that is an Address. Addresses in LoP-RAN are self routing, that is they contain all the information needed to to route a message to and from such an address, in this way nodes don't need to store and maintain routing tables. The actual length of the address depends on MAX_NODE_SPLIT and MAX_DAP and is documented in the addressing section. The addresses in the example picture are based on a MAX_NODE_SPLIT=4 and MAX_DAP=8.
 
## §2 L2 Data Link

LoP-RAN makes use of a combination of TDMA (Time Division Multiple Access) and FDMA (Frequency Division Multiple access) to share the common radio resource among nodes.Each given radio channel is divided into logical channels, each logical channel has a specific purpose. The diagram below depicts the TDMA scheme for the allocation of logical channels.

![Scheduling](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/Scheduling.png)

It should be noted the TDMA timing for the inner link and the outer link are different, so each node keeps to different TDMA current slot counters that are at a fixed offset. This is necessary as 
limitations in the PHY layer allow a node to only work on one frequency and communicate with one node at any given time, for this reason the offset between the inner link timing and outer link timing 
is introduced so that a node can access fixed slot logical channels such as the BCH and ACH while still serving its outer nodes on the same slots. The diagram below clarifies the relations between inner
link and outer link timings:

![Link Timings](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/InnerOuterLinkTimings.png)

The slots are not in scale to allow better visibility, in truth the node is idle most of the time between active slots.

Each node makes use of a pair of frequencies, one to communicate with the inner node, referred to as Fi, and one to communicate with the outer nodes, referred to as Fo. This avoids collisions in traffic since
while a node is communicating with its outer nodes its inner node may also be communicating, using different frequencies reduces the need to negotiate among each other time slots. As opposed
to traditional planned networks there is no fixed frequency reuse scheme in LoP-RAN, each node determines the frequency most suitable for operation based on environment monitoring and without
prior knowledge of the network structure and current status.

The following logical channels are defined:


| Channel  |         Name           | Time Mask  | Outbound pipe  | Inbound pipe  |
| --- | --- | --- | --- | --- |
| BCH      | Broadcast Channel      | *:*:0      | 50.00.00.00.00          | none                 |
| ACH      | Access Channel         | *:0:1      | 50.00.00.01.00          | 51.00.00.01.00          |
| CCH      | Communication Channel  | *:*:2-5    | 50.block.frame.slot.00  | 51.block.frame.slot.01  |



### Address Hopping

Time division would suffice to define logical channels, anyhow misbehaving (out of sync) nodes could bring in spurious data in the legitimate transmitting node data stream. It should be remembered on this topic that the underlying radio technology has an MTU size of 32 bytes, so while the single packet is guaranteed not to be corrupted multiple transmitters could manage to get some of their packets interleaved with another node packets. This would cause the message to be discarded as their CRCs wouldn't match. To minimize these occurrences we take advantage of another feature of the underlying RF technology that are pipes. Pipes addresses provide a message filtering so that a radio configured on a certain pipe address only receives and acknowledges messages destined to that pipe. We leverage this to filter messages based on the current radio time by using different addresses for the inbound and outbound pipe depending on the current network time. In other words this is considered as an "address hopping" scheme to minimize interference from nodes out of sync operating on slots not assigned to them.

BCH and ACH are out of this scheme though as they are used before radio resources are assigned to the node, these channels work on known fixed addresses, with CCH being the only logical channel using address hopping.

The address hopping scheme for the CCH uses the following addresses:

    Outbound:   50.block.frame.slot.00
    Inbound: 51.block.frame.slot.01

Where **block**, **frame** and **slot** are the current network time.

The Data Link Layer is concerned with providing communication on a direct link between two adjacent nodes. Additionally it guarantees the integrity of the data. The PDU structure is shown in the picture below.

![L2 PDU](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/L2PDU.png)

**Preamble** Is a fixed squence of four bytes repesenting that value 0x55AA55AA. The preamble allows L2 to frame correctly messages coming from the undelying pysical layer.

**Lengrh** This is one byte representing the length of L2-PDU, expressed in bytes, including the preamble, this byte and all following. The maximum length is limited to L2_MAX_PDU_SIZE bytes.

**L2-SDU** This is the SDU, the actual payload, carried on behalf of the higher layer. Length is variable. 

**CRC** This is an 8-bits CRC calculated on all the bytes in the PDU excluding the CRC itself.


## §3 L3 Network

The network layer is concerned with providing addressing and routing of messages between nodes in the netwok.


### Scheduling

![Scheduling](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/Scheduling.png)

Since the radio channel is a shared resource to optimize the resource usage and reduce collisions a scheduling mechanism is adopted. The scheduler, which is a core function of every node, takes care to allocate the resources needed to communicate with the outer while minimizing the chances of collisions.

For this purpose a concept of **Radio Time** is introduced. Radio time is used to slice time into slots, each lasting 100mS. The slot is the smallest potion of radio time that can be allocated for a purpose. A sequence of 10 slots forms a frame and a sequence of ten frames forms a block. Every 6 blocks radio time resets back to 0:0:0.00.

Radio time is expressed in the form: **block:frame:slot.off**' with  0 <= block <= 5, 0 <= frame <= 9, 0 <= slot <= 9 and 0 <= frame <= 99

"Off" represents the offset, inside a slot expressed in mS.

When an outer node register with the inner node the latter assigns a radio time mask for the outer node. A time mask specifies which slots are available for the node to talk or to listen. The mask is in the same form as the time with "\*" indicating "any". In the picture right, for instance, the red slot corresponds to a time mask 0:0:3. In the same example blue corresponds to \*:0:5, or in other words any block frame 0 slot 5. Finally green corresponds to \*:\*:9 or any block, any frame slot 9. A mask \*:\*:\* is always invalid as it covers all time slots. 

![Resources Allocation](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/Scheduling_ResourceAllocation.png)

The chosen time mask extension has an impact on power consumption as well as on message transport lag.



## §5 BCH

The BCH is the logical channel that provides the means for a node to:

* Discover an inner node
* Perform ranging 
* Perform sync with the inner node network time

The BCH is always broadcast by a node on every zero slot of its network time. The BCH timing is shown below.

![BCH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/BCH_Timing.png)

The node first broadcasts the BCH message with decreasing power, in 4 steps reporting the power level as an integer between 3 and 0. It then waits around OFF=80 and sends, at full power, the BCHS (sync) message.

**§5.1 BCH SDU**

The BCH message has the following structure:

![BCH Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/BCHMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**POW**: Power used for this transmission, values are 0 to 4 with zero being the lowest power.

**BLOCK**: Current inner node time Block

**FRAME**: Current inner node time Frame

**DAP**: Distance from access point. This figure indicates the number of hops that separate this node from the access point.

The purpose of the BCH message is to allow a node to discover an inner node and expecially to perform ranging. For this reason the message is sent four times with decreasing power. The receiver will know that it can use the lowest received power in order to talk to the inner node later on, because of the reciprocity of the radio channel this is a safe assumption.

Should a receiver receive a BCHS before receiving any BCH message it could in theory synchronize to the network but it would have to use full power at all times, a much more robust client design would simply reject the sync message and wait for the next BCH broadcast to perform ranging.


**§5.2 BCHS SDU**

The BCHS message has the following structure:

![BCH Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/BCHSMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**BLOCK**: Current inner node time Block

**FRAME**: Current inner node time Frame

**OFF**: The offset, in mS, within the Frame at the moment of sending the message. This allows to more accurately sync the network time. The only uncertainty is the radio time which, for a message as short as the BCHS, in well below 1mS since re-transmission in case of error is not in use this represents a fix offset for all nodes.


## §6 ACH 

The ACH is the logical channel that provides the means for a node to:

* Inform an inner node about its presence
* Receive resource allocation masks to access the CCH

The ACH is located on every slot "1" of its inner node network time. The ACH timing is shown below:

![ACH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/ACH_Timing.png)

The RTX Guard period allows for a small safety margin in the alignment of the two nodes and prevents the outer node starting to transmit before the inner node has started listening. The sae guard perdiod is kept before the outbound traffic starts to allow enough time for the outer node to switch to receive mode.

The outer node first sends a REG message to which the inner node will reply with a REGACK containing the resources allocation map. 

** §6.1 REG Message**

The REG message has the following structure:

![REG Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/REGMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**POW**: Power used for this transmission, values are 0 to 4 with zero being the lowest power.

**TOKEN**: A random token to identify the REGACK as ours in case of multiple nodes registering.

The purpose of the REG message is to allow a node to let his presence known to an inner node and to have radio resources allocated to it in order to access the CCH. Power is included in this message so that also the inner node is made aware of the result of the ranging operation.

Should a node receive a REG message from two nodes with the same TOKEN both messages should be ignored as it would be impossible to direct the allocated radio resources to one specific node. The nodes will eventually repeat registration with a new random token.

** §6.2 REGACK Message**

The REGACK message has the following structure:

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


## CCH 

The CCH is the logical channel that provides the means for a node to:

* Deliver a message to an inner node
* Receive a message from an inner node

The CCH is located on every slot other than "0" and "1" of its inner node network time. The CCH timing is shown below:

![CCH Timing](https://github.com/nicolacimmino/LoP-RAN/raw/develop/Documentation/Diagrams/CCH_Timing.png)

The RTX Guard period allows for a small safety margin in the alignment of the two nodes and prevents the outer node starting to transmit before the inner node has started listening. The sae guard perdiod is kept before the outbound traffic starts to allow enough time for the outer node to switch to receive mode.

The outer node first sends a MSGI message containing the eventual inbound message, if no message is available a zero length message will be transferred. The inner node will reply with a MSGO with an eventual outbound message. MSGO contains also the OFF portion of the current network time to allow continuous correction of clock drift on the outer node.
 

**MSGI Message**

The MSGI message has the following structure:

![MSGI Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/MSGIMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**MSGILEN**: Total length of the inbound message.

**MSGDATA**: A string of MSGILEN bytes containing the actual inbound message.

The purpose of the MSGI message is to allow a node to deliver a message to an inner node. Even when no message needs to be delivered inbound a node should send a MSGI with a MSGILEN zero, this will allow the inner node to know when to send an eventual MSGO. It also works as a keep alive to let the inner node know that the outer node is still there.

**MSGO Message**

The MSGO message has the following structure:

![MSGO Message](https://raw.github.com/nicolacimmino/LoP-RAN/develop/Documentation/Diagrams/MSGOMessageStructure.png)

**PRE**: Preamble

**LEN**: Total message length including this byte and preamble

**OFF**: Current inner node network time OFF.

**MSGOLEN**: Total length of the outbound message.

**MSGDATA**: A string of MSGOLEN bytes containing the actual inbound message.

The purpose of the MSGO message is to allow a node to deliver a message to an outer node. Even when no message needs to be delivered outbound a node should send a MSGO with a MSGOLEN zero, this will work as a keep alive to let the outer node know that the inner node is still there. Addionally the presence of the current network time OFF allows the outer node to compensate at every frame for clock drift.
