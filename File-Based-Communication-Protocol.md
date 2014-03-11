This is just code name: FSCP, better name to be found.

## General

The purpose is to allow peers in a network to exchange data by building a layer on top of file system. Elements that convey information are:

* Folder name
* File name
* File content
* File creation/removal

Basic flow:

![Basic Flow](https://raw.github.com/nicolacimmino/iotp2p/develop/documentation/diagrams/General/iotp2p_btsync.png)

##Elements conveying information

**Folder Naming**

* Folders have a unique name that corresponds to each peer uniqe ID

* Every peer starts by pooling (or subscriving to OS events) for the folder corresponding to its own ID

Data is always written to the destination peer folder and read from own folder. For instance to talk to peer "4j3bf" we need to write a specially creafted file to folder "4j3bf".

**File naming**

The file name conveys information about the event that is taking place. The file name consists of various tokens that are separated by an "_". The name has the following syntax:

senderid_replyrequested_connectiontype.fbcp_direction

**senderid** is the unique identifier of the sender. This allows the recipient to reply as well as prevents synchronization issues if more peers are trying to talk to the same destination.

**replyrequested** is either "reply" or "noreply" depending if a reply is requested or not

**connectiontype** is either "volatile" if no frequent communication is expected or "permanent" if frequent communication is expected. This allows the peers to choose if a local copy of the remote peer folder should be preserved or not (doesn't apply to local or shared folders but can reduce clutter if used with BitTorrent Sync for instance).

**fbcp_direction** for now always fscp_oi (owner in) for data towards the owner. Allows flexibility in the future to create virtual communication channels to convey different information.

**File content**

The file content is the raw data that is to be sent to the other peer.

**File events**

Creation of a file acts as a paging request indicating data is available for the recipient.

Deletion of a file indicates an acknowledgment that data was received.

##Deployment

The protocol can be deployed over:

* Local file system for IPC 
* A locally shared folder trough, for instance, SMB
* Globally shared folders (e.g. trough BitTorrent sync)

Note: global sharing trouh BTSync is possible and scalable as BTSync allows to programmatically add monitored folders just by knowing their globally unique ID. So every AP doesn't need to map all existing folders, which wouldn't scale, but can map when needed only the folders related to the nodes involved currently in communication.

There is a replacement open source project for BTSync https://github.com/jewel/clearskies so when those guys get it stable the undelying network can be replaced easily.
