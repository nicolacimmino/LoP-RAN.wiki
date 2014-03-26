## Point-to-Point

In point to point mode only two nodes are involved and they can simply exchange data among themselves. There is no provision for access to/from the internet and no routing to other nodes. While there are other solutions to look at to handle this simple case LoP-R(A)N still has benefits to offer even in this minimal configuration. Power saving surely is one as nodes can be in sleep most of the time and just wake up in sync only for the time needed to exchange data. Another benefit is the possibility to extend, in future, the application to a more complex network without need to change technology.

To establish a point to point connection the following must be satisfied:

* Both nodes are set to the same NID
* Only one of the two nodes is set as a network seed

## Star network

A start network allows every node in the network to talk to each other. A cluster of nodes gathers around a central node that acts as seed of the network.

## Tree network

A network in which all nodes can to talk to each other but not necessarily directly. The formation of the tree requires a seed node.

## Star access network

In a star access network, like in the start network, there is a seed node. This node provides access to an external service as, for instance, IP. While it's still possible for nodes to talk to each other directly the main purpose of an access network is to provide all nodes access to the shared resource hold by the seed node which, in this case, is known as an Access Point

## Tree access network

As in the tree network a tree is formed by nodes around a seed, known in this case as the Access Point. The access point provides for all nodes access to a shared service such as IP connectivity. While less performing than a star network, at least for leaf nodes, this type of network allows to extend the range of an Access Point.


## Types of nodes

### LoP-Radios

LoP-Radios are the most simple type of node available. They implement the all radio interface and can be embedded into any host application that supports serial communication. They can be controlled trough a simple AT interface trough which it's possible to send and receive data, in any of the mentioned network types, including IP traffic and others.

The host application needs to provide needed setup of the radio parameters trough the AT interface.

### Smart LoP nodes

A smart node doesn't need an host controller. It can be programmed to perform specific tasks at given times or to react to given commands sent to it. It provides:

* A scheduler capable of running specific tasks at a given interval (5 min to 24hrs in 5min steps)
* A set of programmable actions in reaction to sent data

Actions include:

* Read an analog or digital pin
* Set an analog or digital pin
* ? SPI display? Digital temp sensors?

