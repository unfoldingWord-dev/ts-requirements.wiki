This is the protocol for communication between instances of translationStudio.

Modes of Operation
---
Clients may control how their presence on the network is shared for increased privacy.

####Normal Mode
When a device is active on the network it's presence is visible so that other devices can connect to it. Services running in the background during this mode are:

* broadcaster
* listener
* server
* client

####Silent Mode
When a device is active on the network it's presence is hidden to prevent other devices from connecting to it. When a silent device initiates contact with another device it's presence will be shared with that device. Services running in the background during this mode are:

* listener
* server
* client

##Services
Network operations are broken up into several different services.

* broadcaster - displays the device presence on the network.
* listener - looks for visible devices
* server - responds to requests from other devices
* client - initiates requests to other devices
