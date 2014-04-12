This document is complementary to LOP_01.1 Radio Interface and completes it by detailing how, each node, should use to interfaces described in LOP_01.1 to perform needed network operations.

###Frequency reuse planning

The current iteration of LoP-RAN doesn't provide for automatic frequency planning.

###Advertising presence

A node that has access to a common resource, in the access network scenario, or that is ready to accept connections is said to be acting as a network seed. A node acting as seed must advertise itself by broadcasting the BCH. Also nodes that are not acting as seed but have connected to a node with access to the seed must broadcast the BCH unless the maximum DAP has reached. In any case a node that broadcasts the BCH must also serve the ACH in order to accept into the network new nodes.

###Scanning

Once a node starts, unless it is a network seed, it needs to find one node that is the network seed or is connected to a seed. If the node has a way to store information when powered down it should ideally start to look for another node starting from the RF channel where it last found a valid inner node. It should then linger on a single RF channel for 1.3 times the duration of a radio frame before moving to the next frequency. This should maximize the chances to catch a BCH in the shortest time possible and prevents the possibility of the node scanning to sync on the silent part of the BCH slot and hence never catch a BCH broadcast.

###Network time synchronization

Once a node finds a valid BCH broadcast it will have to for a BCHS message and synchronize with the inner node time. This is achieved by knowing the slot in which the BCH is broadcast and using the OFF that is broadcast with the BCHS message.

Later on when network entry is completed the node should keep adjusting its internal clock at every accessed CCH slot by using the OFF value reported by the outbund CCH message. This reduces the chances of inter-slot interference due to clock drift and will also prevent the node to drift so much off that it would be forced to perform a new scan.

###Ranging

During the BCH broadcast the BCH message is repeated with decreasing power every time reporting the used transmit power. A node should note lowest power it could receive and, during network entry the node should request this power to be used to communicate, it should also use this power to communicate with the inner node. This reduces the iter-cell interference and the node power consumption. Ranging is not compulsory and nodes that expect high mobility could always request maximum power to avoid frequent renegotiation and network entry. 

###Inner node access

Once a node has identified an inner node it wants to connect to it will have to request access on the ACH. To avoid concurrency issues a node will generate a random token to be submitted with the request, an eventual ACK is to be considered only if it reports the same token, this prevents two nodes accepting the same response and hence, being assigned the same radio resources. Once the node has gained access to the network it will have a specific slot assigned to it and should transmit only on the allocated slot in order to communicate with the inner node.

- Local clock drift correction
- Network drop detection
-Inbound message routing
-Outbound message routing




scanning -> ranging -> sync -> network entry -> data exchange -> clock tune -+
                                                 ^                           |
                                                 +---------------------------+
												 
Node statuses: lone (DAP=0xFF),  relay (DAP>0x00 DAP<XMAX_ADRESS_SIZE), access point (DAP=0x00), Leaf? could be as relay with high bit set
												 
- Scanning

Scanning is the operation performed by a node to identify nodes in the surroundings that can be useful to reach an AP, in other words any node with a DAP != 0xFF.

Scanning starts always from the last good known channel sine there are greater possibilities to find a node there, for instance when a node resets. On each frequency
the node paused for a time of at least 150% of FRAME_DURATION.  If a BCH is detected ranging and sync (see relevant sections) begins, followed by a network entry on the ACH (see
network entry section), if the ranging, sync and network entry operations are not all successful the relevant channel has to be marked as out of order and skip in the following
scans until at least one successful network entry is performed.

- Ranging

Ranging is the operation that allows a node to use the minimum required power to communicate with another node. This is important both to reduce power consumption and to enhance reduce
interference to other nearby nodes, this in turn allows to use a frequency reuse scheme with less frequencies.

- Syncing

Synchronization between a node's clock and its inner node clock is needed in order to keep the TDMA functional. During the scanning when a BCH is found sync can be performed on the
BCHSYNC message of the BCH slot.  The BCHSYNC message contains the current network time including the OFF part, the receiving node needs to synchronize its internal clock to this time
as soon as the the BCHSYNC is received before access to the ACH channel is attempted. There is a certain uncertainty on timing sync given by the PHY layer time to assemble and disassemble the
data packet, the uncertainty though is the minimum achievable as in the BCH slot transmission is done without PHY layer ACKs and, consequently no retransmission.

Add graph showing timing uncertainty.

- Network entry

- Frequency reuse planning

LoP-RAN takes care automatically of frequency reuse planning with each node taking care to choose the best available frequency. After a successful network entry since the node DAP becomes less than 0XFF 
the node is also capable of serving other nodes and, hence, needs to broadcast its BCH. Before it can do this it needs to identify a frequency on which to broadcast. A node needs at this point to
make a first guess of a free channel. Node should use the formula CH=(DAP*10) mod 127 to get their first starting channel, even though other algorithms such as a random number between 0 and 127 could
also be acceptable. Once a starting frequency is established the node will listen into this frequency, using the PHY layer pipe addresses of a BCH channel for at least FRAME_DURATION, if no BCH channel
is identified and the PHY provided flags that indicates presence of some signal is not detected for the all period the channel is considered free and the BCH broadcast can start. If the channel doesn't
turn out to be free the attempt has to be repeated with the following channel. In the unlikely event that a node cannot identify any suitable frequency for its broadcast it will have to give up attempting 
broadcast and function only as a leaf node.
