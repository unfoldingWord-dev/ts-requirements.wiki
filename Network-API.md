> This protocol will eventually morph into a mesh network.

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
We suggest breaking network operations up into several different services. Each service should run in the background on it's on thread.

* broadcaster - displays the peer's presence on the network via UDP.
* listener - looks for visible peers.
* server - responds to requests from peers.
* client - initiates requests to peers.

##Establishing a Connection
There are two stages in establishing a connection between peers. The first stage during the initial contact is insecure. The second and last stage during which identities are shared and request are made is secure.

**insecure**
> TODO: these insecure communications should be structured in requests instead of defining new data formats.

1. receive the broadcast presence of a peer on the network.
2. establish a TCP connection with the peer using information found in it's broadcast
3. exchange encryption keys.

>  NOTE: we could implement the Diffie-Hellman key exchange. This may not be necessary since we are using asymmetric keys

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
Peers may make requests of one another which may be optionally fulfilled by the requestee. Read more about requests in [[Network API Requests]].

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
Asymmetric encryption is only designed for encrypting data smaller than it's key size. In order to support transferring larger sets of data we first encrypt the data with a randomly generated AES & HMAC key then encrypt the generated key with the public RSA key we have on record for the receiving peer. The newly encrypted data and key are sent together to the receiving peer who will be able to decrypt the AES & HMAC key using their private key and then decrypt the payload.

####Examples:
> Note: the keys and encrypted content below are not real and won't match up if you try to duplicate this example.

payload
```
{
   "request": "target-translation",
   "uuid": "qk4917vmuod6308w",
   "context": { ...some important context information.. }
}
```

randomly generated AES & HMAC key
```
3r0RfCfwsV5N3079b6YS1g==:bJ9hXfmz4pRCnMslYt6PYgJe82AcYKwMAMYcTVc7Rsg=
```

content is encrypted
```
Cox+jDRV0xcBAfTDcKVP+Q==:V90aLrMAa2ew9hRYWAUAbz5rMUXuDBlwLGdOfA3IJqo=:K+XMQLAf5ErpQeYURFGT6l4BPS/U69izlmOvwbslyOeJ38tzHFef8olH67WX5IWD7k7mXvFgthWqQBXtKorS4Ph/qCGRr2JKh55NkEQXeeE=
```

AES & HMAC key is encrypted using public key and encoded as Base64 with no line wraps.
```
fJViMafRCl18ImFVio/Tsm6v7C2HogXOUwxnKehy6LguFL9YU7RxVDeqQ3YbDbRgmL94CVfErGbS7XxKemoyNAtqKkqFKhga9LdqNEOPDPKgquSMZP9MmhiIZGCNbx/3/bXaYdpqqCzo+ydX3FASLBN6lBaFFqAb4K/hvlN45kYKNIa2IaCgUarhueHcgfRaz/iknermIS2c3G5SQ57cC/nPiTiMTSWdbrJeRUAujYk6OEtbF4RTKt4WZtneXKWU4veyuxZeCCd3bTr1ZLSAOHwq2K7FG6eAi2wF7bAgtPai0zzx+/GqEEBLjE+OReM60hnPgn+a0tgtl3skwMY0Ow==
```

encrypted key and content are bundled into newly encrypted payload
```
{
  "key": "fJViMafRCl18ImFVio/Tsm6v7C2HogXOUwxnKehy6LguFL9YU7RxVDeqQ3YbDbRgmL94CVfErGbS7XxKemoyNAtqKkqFKhga9LdqNEOPDPKgquSMZP9MmhiIZGCNbx/3/bXaYdpqqCzo+ydX3FASLBN6lBaFFqAb4K/hvlN45kYKNIa2IaCgUarhueHcgfRaz/iknermIS2c3G5SQ57cC/nPiTiMTSWdbrJeRUAujYk6OEtbF4RTKt4WZtneXKWU4veyuxZeCCd3bTr1ZLSAOHwq2K7FG6eAi2wF7bAgtPai0zzx+/GqEEBLjE+OReM60hnPgn+a0tgtl3skwMY0Ow==",
  "payload": "Cox+jDRV0xcBAfTDcKVP+Q==:V90aLrMAa2ew9hRYWAUAbz5rMUXuDBlwLGdOfA3IJqo=:K+XMQLAf5ErpQeYURFGT6l4BPS/U69izlmOvwbslyOeJ38tzHFef8olH67WX5IWD7k7mXvFgthWqQBXtKorS4Ph/qCGRr2JKh55NkEQXeeE="
}
```

This may seem like overkill for small messages, but setting this standard allows the easy transmittal of larger data sets without needing to set special conditions.