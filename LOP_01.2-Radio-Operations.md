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
