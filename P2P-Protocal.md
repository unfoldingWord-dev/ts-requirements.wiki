This is the protocol for communication between instances (peers) of translationStudio.

Modes of Operation
---
Peers may control how their presence on the network is shared for increased privacy.

####Normal Mode
When a peer is active on the network it's presence is visible so that other peers can connect to it. Services running in the background during this mode are:

* broadcaster
* listener
* server
* client

####Silent Mode
When a peer is active on the network it's presence is hidden to prevent other peers from connecting to it. When a silent peer initiates contact with another peer it's presence will be shared. Services running in the background during this mode are:

* listener
* server
* client

##Services
Network operations are broken up into several different services.

* broadcaster - displays the peer's presence on the network via UDP.
* listener - looks for visible peers.
* server - responds to requests from peers.
* client - initiates requests to peers.

##Establishing a Connection
1. received the broadcast presence of a peer on the network.
1. establish a TCP connection with the peer using information found in it's broadcast
1. exchange encryption keys. TODO: implement Diffie-Hellman key exchange.
1. exchange identities and device info.
1. send and receive requests