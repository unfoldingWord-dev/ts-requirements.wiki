This is the protocol for communication between instances (peers) of translationStudio.


####Version 2
This protocol uses the JSON format for transferring metadata between peers.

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
There are two stages in establishing a connection between peers. The first stage during the initial contact is insecure. The second and last stage during which identities are shared and request are made is secure.

**insecure**

1. receive the broadcast presence of a peer on the network.
2. establish a TCP connection with the peer using information found in it's broadcast
3. exchange encryption keys. TODO: implement Diffie-Hellman key exchange.

**secure**

4. exchange identities and device info.
5. send and receive requests

##Broadcasting Presence
The presence of a peer is shared with peers on the network by sending a UDP packet to the network broadcast address. This packet is re-sent at scheduled intervals so that new peers joining the network will be able to see the presence of the broadcasting peer.

```
{
  "version":2, -- the P2P protocol version
  "port":5665 -- the TCP port the client service is listening on.
}
```

##Sharing Encryption Keys
After a connection has been established between peers their public RSA keys should be exchanged so that subsequent communication remains secure.

The exchanged keys should be newly generated and used for that session only.

```
{
  "key": "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCqGKukO1De7zhZj6+H0qtjTkVxwTCpvKe4eCZ0FPqri0cb2JZfXJ/DgYSF6vUpwmJG8wVQZKjeGcjDOL5UlsuusFncCzWBQ7RKNUSesmQRMSGkVb1/3j+skZ6UtW+5u09lHNsj6tQ51s1SPrCBkedbNf0Tp0GbMJDyR4e9T04ZZwIDAQAB"
}
```

Once keys have been exchanged the peers must encrypt all subsequent communication.

##Sharing Identity
After a secure connection has been established between two peers their identities are exchanged which provides the information necessary to display the newly connected peer on the users's device (otherwise we'd have to use IP addresses).

```
{
   "name": "Jon Doe" -- the public name/alias chosen by the peer
   "device": "tablet|phone|desktop", -- the type of device the peer is using
   "id": "AAEE4A3DEFAF7EEAEC558161184D6287BE72D282BB54D6C0F81290971EB45BAA" -- the SHA-256 hash of the peer's device id
}
```

The `name` and `device` fields are used in the UI when displaying connected peers. The `id` field is used to identify and remember friendly peers (peer's the user has chosen to trust).

##Requests
Peers may make requests of one another which may be optionally fulfilled by the requestee.

All requests should be made on the TCP connection established earlier (see Establishing a Connection).

###Sending
The generic form of a request is as follows:

```
{
   "request": "target-translation", -- the request type
   "uuid": "qk4917vmuod6308w", -- The unique id for this request
   "context": { } -- any optional data necessary to provide sufficient context for the request
}
```

The `request` field contains the type of request that should be fulfilled by the requestee. The `uuid` is a Universally Unique IDentifier based on [RFC 4122](http://www.ietf.org/rfc/rfc4122.txt). For Android implementations you may reference [java.util.UUID](http://developer.android.com/reference/java/util/UUID.html).

###Responding
When responding to a request the peer should always include the request type and `uuid` of the original request.

```
{
   "request": "target-translation", -- same request type given by the requester
   "uuid": "qk4917vmuod6308w", -- same uuid given by the requester
   "context": { } -- any optional data necessary to provide sufficient context for the response
}
```

It should be specifically stated that both requests and responses to requests are structurally and informationally identical except for the `context` field.

##Encrypting Messages
Asymmetric encryption is only designed for encrypting data smaller than it's key size. In order to support transferring larger sets of data we first encrypt the data with a randomly generated AES & HMAC key then encrypt the generated key with the public RSA key we have on record for the receiving peer. The newly encrypted data and key are sent together to the receiving peer who will be able to decrypt the AES & HMAC key using their private key and then decrypt the message contents.

Example:
```
// payload
{
   "request": "target-translation",
   "uuid": "qk4917vmuod6308w",
   "context": { ...some important context information.. }
}

// randomly generate AES & HMAC key and encrypt content

{
  "key": "q0SolXcd4EdDQndZb96nwVdjyvHJOqt+E5BvVy1BoyP4HTi8g+GuT1ML1a5PZkSb8qFw9n1E1d6Ux4Uk1Bpn/a+uWYNT7Pogoq2DyhKDGUsmiIPa9WAaY5H9d4dumiTkkxyHIrWxqDPFkw8cTqNz0Svarz9+F6oVOv9aJcWdOjQtZzz87hpLLOSGpg2cMkbIG69KjYTiqv4iadyDSh7o64OxlSUJSnZ8J1YNSW81BmE6yFBW0pNSbXnh7aA+Obt/13Nmp2WDPnZTKLHv0fOpVhOYaAXC/K5jHF9NI41TrI5wy3RAJlKjmzqWBp8LaFhdGYo7+OSo/fnb3gYjHkpyjQ==",
  "body": "f99bace4b6443bef7da7f594ec78b57dc66bc308ce3946fbe34afed6eaac4767"
}
```

