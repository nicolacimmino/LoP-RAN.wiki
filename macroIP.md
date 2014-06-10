**Document Version:** 0.0 **Edited By:** Nicola **Date:** 03.03.2014

    Copyright (C)  2014 Nicola Cimmino.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    http://www.gnu.org/copyleft/fdl.html


##Introduction

LoP-RAN offers the means for any node in the network to be IP enabled and to be able to send and receive traffic from the internet. To simplify nodes and reduce both the power consumption and the resources needed LoP-RAN doesn't provide means to tunnel raw IP traffic since this approach would still require the node to build relatively complex data structures, calculate checksums and in general perform IP related maintenance tasks. The approach in LoP-RAN is to have an IP Gateway, sitting on the AP, and hence reachable by every node. The IP Gateway is controllable by means of macros that define common network operations, such as leasing an UP address from a DHCP server, sending a packet of data encapsulated in a UDP packet etc.

This approach simplifies greatly the operation of the nodes and delegates the heavy operations to the IP Gateway. As a drawback it only allows the defined network operations to be executed. A node, for instance, cannot open a RAW socket and implement a custom protocol unless an IP Gateway macro for that is defined first.

## Accessing the IP Gateway

The IP Gateway is available on the AP (node address=0) of the network. To communicate with the IP Gateway a node simply  needs to send macro invocations to node zero. It's possible to create LoP-RAN networks with IP Gateways also on different nodes, in those cases messages will have to be sent to those nodes, this is an uncommon configuration though. From the control interface a node can control the IP Gateway via normal TX commands, for instance:

    ATTX 0 \dhcp.lease\\
    OK

There is never a direct answer from the IP Gateway, the "OK" we receive just means the ATTX command was processed. If a macro should provide an answer it will come at a later time as an RX command, the control interface can be freely used meanwhile for any other command. The log below shows this:

    ATTX 0 \dhcp.lease\\
    OK
    ATNT?
    1
    ATPW?
    2
    ATRX 0 \dhcp.ip\192.168.0.10\\

In the example above the node's host application first requested a lease of an IP address from the IP Gateway. It then proceeded using the control interface to check network status and transmit power and, at some point, received a confirmation of a lease for IP address 192.168.0.10 trough an ATRX notification.
 
## Control Macros

A control macro for the IP Gateway has the general format:

    \[subsystem.]macro\param\param\...\param\\[payload]

**subsystem** the, optional, name of a sub system inside the IP gateway. Some macros are generic for the the IP Gateway and don't report a subsystem name. Subsystems examples are "dhcp", "icmp" etc. Subsystem here shouldn't be confused with protocol even though the name indicates basically both a protocol and a subsystem, "ICMP" for instance is to be intended as the "subsystem dealing with ICMP traffic".

**macro** the actual macro name. This normally is meaningless without the subsystem prefix. A complete macro name with subsystem could be, for instance "icmp.ping_response" which indicates a macro to respond to ping requests that will be handled by the "icmp" handling subsystem.

**params** any amount of parameters as required by the specific macro. Parameters cannot contain back slashes. There is no escape sequence defined for back slashes.

Every macro invocation is terminated by a double backslash after which a free format payload can be present if required by the macro. Payload can freely contain backslashes. For instance the below macro invocation to send a message trough UDP would be valid:

    \udp.send\192.168.0.10\4000\4000\\This is a test message with \ in it and it's correct.


### DHCP

The "dhcp" subsystem takes care to lease IP addresses on behalf of the node and to manage the lease afterwards. 

**IP Address Lease**

To lease an IP address a node will have to invoke the "dhcp.lease" macro which takes no arguments. When the lease operation will be completed the IP Gateway will reply reporting the leased IP address.

    \dhcp.lease\\

Later the IP Gateway will reply:    

    \dhcp.ip\192.168.0.10\\

### UDP

The "udp" subsystem takes care to handle UDP traffic. Nodes can send UDP packets and can also listen to UDP ports and receive incoming traffic.

**Sending a UDP packet**

To send a UDP packet the node does not need to lease an IP address, in contrast with what happens usually on a network. The reason for this is that every node entering LoP-RAN is placed virtually behind a NAT and can generate suurceIP-less traffic that will be SNATted to the address of the AP. This simplified mode of operation of course doesn't allow to receive data but is useful for nodes that just need to send out data. To send data, regardless of an IP lease having being obtained or not the following macro needs to be used:

    \udp.send\destination_ip\source_port\destination_port\\data to send

A source port "0" indicates to let the system use a free network port as source.

Example:

    \udp.send\192.168.0.10\0\4000\\sensor:3334 temp:24.3c hum:33%


**Receiving UDP traffic**

In order to receive UDP traffic the node must have first leased an IP addresss (see DHCP section). It can then invoke the "udp.listen" macro. From that moment on every packet that will be delivered to the node IP address on the given port will be forwarded to the node by means of a "udp.data" macro. The "udp.listen" has the following syntax:

    \udp.listen\port\\

While the "adp.data" macro has the following syntax:

    \udp.data\local_port\remote_ip_address\remote_port\\data

Example:

    \udp.listen\4000\\
    \udp.data\4000\192.168.0.20\5550\\test 1
    \udp.data\4000\192.168.0.20\5550\\test 2
    \udp.data\4000\192.168.0.20\5550\\test 3

### STUN

When a node gets an IP addressed leased this will normally be a private IP. This is good if the node needs to talk to other devices in the network. If the node needs to receive traffic from the public internet it will need to first find out its public transport address (address and port ) that corresponds to its local port. This can be achieved trough the STUN protocol. The IP Gateway can be instructed trough the macro "stun.discover" to discover the public transport address for a specified local port. The macro syntax is the following:

    \stun.discover\local_port\\

The reply has the following syntax:

    \stun.pubtrans\public_ip_address\public_port\\

For instance a node listening on a private IP on port 4000 could issue:

    \stun.discover\4000\\

And receive as reply:

    \stun.pubtrans\203.0.113.1\45530\\

This indicates that an host that wants to send UDP traffic from the public internet should do so by sending to address 203.0.113.1 and port 45530.

### ICMP

The "icmp" subsystem handles the ICMP traffic. In particular the ping request and replies.

**Ping Response**

When a ping is issued towards the IP address of the node the "icmp" subsystem delivers an "icmp.ping_request" macro to the node. The node has to then reply with a "icmp_ping_reply" macro. Since ping is an ancillary function of the network "icmp.ping_request" is not normally exposed to the LoP-RAN radio host application and is replied automatically from the node firmware, for some special application it's possible to disable the automatic reply in which case the host application will have to take care to reply every ping request. For details on how to disable the automatic ping reply see the node configuration documentation.

Format:

    \icmp.ping_request\seq_number\id\\
    \icmp.ping_response\seq_number\id\\

Example:

    \icmp.ping_request\1\1234\\
    \icmp.ping_response\1\1234\\

### HTTP

HTTP macros allow to perform HTTP GET requests and get the replies to the query. There is no provision at the moment for other HTTP methods.

**HTTP GET**

Format:

    \http.get\id\url\param\value\param\value....\param\value\\
    \http.response\id\status\\content

Example

    \http.get\123\coolapi.example.com\source\switch12\\
    \http.response\123\200\\OFF


### msgp2p

Macros for msgp2p allow to send and receive msgp2p meaages delegating the responsibility to take part in the actual p2p network activity to the AP. In this way the node can still be accessible trough msgp2p but doesn't have to participate in the resource consuming activities of the p2p network. For details about msgp2p see <https://github.com/nicolacimmino/msgp2p>.

**Register**

Before messages can be sent or received the node needs to register its presence in the msgp2p network providing the msgp2p unique identifier.

Format:

    \msgp2p.register\msgp2p_uid\\
    \msgp2p.ok\\

Example

    \msgp2p.register\ADTPPHNFX6U6QIW72P7GYB5CAEOBNN7CM\\
    \msgp2p.ok\\


**Send**

Once registration is successful messages can be sent to any node in the msgp2p network as long as their unique id is known.

Format:

    \msgp2p.send\remote_msgp2p_uid\\message body here
    \msgp2p.ok\\

Example

    \msgp2p.send\ADTPPHNFX6U6QIW72P7GYB5CAEOBNN7CM\\temp=22;hum=45
    \msgp2p.ok\\


**Receive**

Once registration is successful messages directed to the registered unique id will be delivered directly to the node.

Format:

    \msgp2p.msg\remote_msgp2p_uid\\message body here
    
Example

    \msgp2p.msg\ADTPPHNFX6U6QIW72P7GYB5CAEOBNN7CM\\temp=22;hum=45
    
