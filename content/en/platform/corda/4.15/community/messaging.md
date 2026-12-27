---
aliases:
- /head/messaging.html
- /HEAD/messaging.html
- /messaging.html
date: '2020-04-07T12:00:00Z'
menu:
  corda-community-4-15:
    identifier: corda-community-4-15-messaging
    parent: corda-community-4-15-node-internals-index
    weight: 1020
tags:
- messaging
title: Networking and messaging
---


# Networking and messaging

Corda uses AMQP/1.0 over TLS between nodes which is currently implemented using Apache Artemis, an embeddable message
queue broker. Building on established MQ protocols gives us features like persistence to disk, automatic delivery
retries with backoff and dead-letter routing, security, large message streaming and so on.

Artemis is hidden behind a thin interface that also has an in-memory only implementation suitable for use in
unit tests and visualisation tools.

{{< note >}}
A future version of Corda will allow the MQ broker to be split out of the main node and run as a
separate server.

{{< /note >}}
There are multiple ways of interacting with the network. When writing an application you typically won’t use the
messaging subsystem directly. Instead you will build on top of the [flow framework]({{< relref "api-flows.md" >}}),
which adds a layer on top of raw messaging to manage multi-step flows and let you think in terms of identities
rather than specific network endpoints.



## Network Map service

Supporting the messaging layer is a network map service, which is responsible for tracking public nodes on the network.

Nodes have an internal component, the network map cache, which contains a copy of the network map (which is backed up in the database
to persist that information across the restarts in case the network map server is down). When a node starts up its cache
fetches a copy of the full network map (from the server or from filesystem for development mode). After that it polls on
regular time interval for network map and applies any related changes locally.
Nodes do not automatically deregister themselves, so (for example) nodes going offline briefly for maintenance are retained
in the network map, and messages for them will be queued, minimising disruption.

Additionally, on every restart and on daily basis nodes submit signed `NodeInfo` s to the map service. When network map gets
signed, these changes are distributed as new network data. `NodeInfo` republishing is treated as a heartbeat from the node,
based on that network map service is able to figure out which nodes can be considered as stale and removed from the network
map document after `eventHorizon` time.


## Message queues

The node makes use of various queues for its operation. The more important ones are described below. Others are used
for maintenance and other minor purposes.


* **`p2p.inbound.$identity`**:
The node listens for messages sent from other peer nodes on this queue. Only clients who are authenticated to be
nodes on the same network are given permission to send. Messages which are routed internally are also sent to this
queue (for example,  two flows on the same node communicating with each other).


* **`internal.peers.$identity`**:
These are a set of private queues only available to the node which it uses to route messages destined to other peers.
The queue name ends in the base 58 encoding of the peer’s identity key. There is at most one queue per peer. The broker
creates a bridge from this queue to the peer’s `p2p.inbound.$identity` queue, using the network map service to lookup the
peer’s network address.


* **`internal.services.$identity`**:
These are private queues the node may use to route messages to services. The queue name ends in the base 58 encoding
of the service’s owning identity key. There is at most one queue per service identity (but note that any one service
may have several identities). The broker creates bridges to all nodes in the network advertising the service in
question. When a session is initiated with a service counterparty the handshake is pushed onto this queue, and a
corresponding bridge is used to forward the message to an advertising peer’s p2p queue. Once a peer is picked the
session continues on as normal.


* **`rpc.server`**:
RPC clients send their requests here, and it’s only open for sending by clients authenticated as RPC users.


* **`rpc.client.$user.$random`**:
RPC clients are given permission to create a temporary queue incorporating their username (`$user`) and sole
permission to receive messages from it. RPC requests are required to include a random number (`$random`) from
which the node is able to construct the queue the user is listening on and send the response to that. This mechanism
prevents other users from being able listen in on the responses.




## TLS protocol versions

From Corda 4.15, a node allows TLS 1.3 alongside TLS 1.2. Earlier releases used TLS 1.2 only. This applies to:

* Peer-to-peer connections: the node's P2P acceptor and its outgoing bridges to peers.
* The node's own connections to its Artemis broker.
* The RPC port, when RPC TLS is enabled.

The version is negotiated for each connection:

* Two 4.15 nodes use TLS 1.3.
* A 4.15 node and a node of an earlier release use TLS 1.2, whichever of them opens the connection.

You can therefore upgrade the nodes of a network in any order, and you do not need to change the configuration.

The experimental Raft notary cluster communication and the deprecated test web server are not changed. They still use TLS 1.2.


### Cipher suites

* TLS 1.3 uses `TLS_AES_256_GCM_SHA384`, which is preferred, and `TLS_AES_128_GCM_SHA256`.
* TLS 1.2 uses `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` and `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`, as in earlier releases.


### Limiting the TLS versions

The node configuration option [`tlsVersions`]({{< relref "corda-configuration-fields.md#tlsversions" >}}) sets the TLS versions that the node allows. It is a list of strings. The allowed values are `"TLSv1.3"` and `"TLSv1.2"`, and the default is both:

```
tlsVersions = ["TLSv1.3", "TLSv1.2"]
```

The list must not be empty and must not repeat a value. The node rejects any other value when it starts.

The option applies to the node's P2P connections, its connections to its Artemis broker, and its RPC port. RPC clients have no such option. A 4.15 `CordaRPCClient` offers both versions and the node's RPC port decides. An RPC client from an earlier release connects with TLS 1.2.

To restore the behaviour of earlier releases, for example to roll back, set the option to TLS 1.2 only and restart the node:

```
tlsVersions = ["TLSv1.2"]
```

{{< warning >}}
`tlsVersions = ["TLSv1.3"]` cuts the node off from every peer that has not been upgraded to Corda 4.15. Use it only when every peer and every RPC client of the node supports TLS 1.3.
{{< /warning >}}

When `tlsVersions` is set to something other than the default, the node logs the limit at start-up:

```
TLS connections of this node are limited to [TLSv1.2] by 'tlsVersions'. The default is [TLSv1.3, TLSv1.2].
```


### Checking the negotiated version

The bridge log line for each P2P connection ends with the protocol, the cipher suite and the named group, which is the key exchange group of the connection. The named group is always `unknown`, because the TLS implementation of Java 17 cannot report it:

```
Handshake completed with subject: O=Bank B, L=New York, C=US, requested server name: ..., protocol: TLSv1.3, cipher suite: TLS_AES_256_GCM_SHA384, named group: unknown.
```

The node's embedded Artemis broker logs each inbound handshake. The time and the address in this example vary:

```
SSL handshake completed in 12ms with /10.0.0.5:51234, protocol: TLSv1.3, cipher suite: TLS_AES_256_GCM_SHA384, named group: unknown
```

The broker writes this line at TRACE level, or at INFO level when the node is started with the system property `-Dnet.corda.node.services.messaging.nettyLogHandshake=true`.

The node's JMX metrics have the protocol, the cipher suite and the key exchange group for each peer that the node has an outgoing bridge to, connected or not: `net.corda:type=P2P,name=outbound.{legalIdentity}.TlsVersion`, `outbound.{legalIdentity}.TlsCipherSuite` and `outbound.{legalIdentity}.TlsKeyExchangeGroup`. `{legalIdentity}` is the legal name of the peer without spaces and equals signs and with dots for commas, for example `OBankB.LNewYork.CUS`. A value is `not connected` while the node has no connection to the peer, and the key exchange group is `unknown`, as in the log. If the node has several connections to one legal identity, for example to the members of a notary cluster, and they differ, the value lists what they use, for example `TLSv1.2, TLSv1.3`. The metrics cover the connections that the node makes itself, not the connections that peers make to the node.


### Rejected client certificates with TLS 1.3

In TLS 1.3, a client's handshake finishes before the server has checked the client's certificate. This changes how a client of the Artemis broker, for example a node that connects to an Artemis broker, fails when the broker rejects its certificate. The client no longer fails immediately with a "not connected" error. It fails after about 30 seconds with an `ActiveMQConnectionTimedOutException`:

```
Timed out waiting to receive cluster topology
```

The cause is the same as before: the broker does not trust the client's certificate.

Peer-to-peer bridge connections are not affected. They still report a rejected certificate as a failed handshake and back off as before.


## Hybrid key exchange

The TLS 1.3 key exchange group `X25519MLKEM768` is a hybrid group: it combines X25519 with the post-quantum algorithm ML-KEM-768. A node uses the TLS implementation of its JVM, so its connections offer the key exchange groups of the JDK that runs it. Corda does not choose these groups. At the time of this release, the TLS implementation of Java 17 does not have the hybrid group. The connections of a node on such a JDK use a classical group. A JDK that has the group and enables it by default offers it on these connections without any Corda setting.

The node checks at start-up whether the TLS implementation of its JVM offers the hybrid group, and logs the answer. The JDK vendor, the JDK version and the list of groups in this example vary:

```
The Java TLS engine of this JVM (Amazon.com Inc. 17.0.3) does not offer the hybrid named group X25519MLKEM768. No connection on this engine can use the group. Named groups offered: [x25519, secp256r1, secp384r1, secp521r1, x448, ffdhe2048, ffdhe3072, ffdhe4096, ffdhe6144, ffdhe8192].
```

On a JDK whose TLS implementation has the group, the line begins `The Java TLS engine of this JVM (...) offers the hybrid named group X25519MLKEM768 with TLSv1.3`.

Read the line as follows:

* It says what the JVM offers, not what a connection uses. A connection uses the hybrid group only if the peer offers it as well. The JVM TLS implementation cannot report the group of a connection, so the handshake log lines end with `named group: unknown`, whatever the check answers. See [Checking the negotiated version](#checking-the-negotiated-version).
* The check changes nothing and refuses nothing. The node has no option of its own that requires the hybrid group. See [Requiring the hybrid group](#requiring-the-hybrid-group).
* A node that is limited to TLS 1.2 logs that its JVM does not offer TLS 1.3, which the group needs.

To make the same check without starting the node, for example for another JDK or before you add a JVM argument, run the node subcommand `check-hybrid-key-exchange` in the node's directory:

```
java -jar corda.jar check-hybrid-key-exchange
```

It prints the line of the start-up check. The exit code is `0` if the JVM offers the hybrid group, and `1` if it does not or if the check failed. The command reads the TLS versions and the JVM arguments (`custom.jvmArgs`) from `node.conf`, so it answers for the node as it is configured. Without a `node.conf` it checks the default TLS versions and says so.

An RPC client application is a JVM of its own. It logs the same line once, when it first creates a `CordaRPCClient` with SSL options.

The check takes the JVM system property `jdk.tls.namedGroups` into account, which limits the groups that the JVM offers. If the property names no group that the JDK has, no TLS connection can be made in that JVM at all, and the check logs a warning that begins `Could not check whether the Java TLS engine of this JVM`.


### Requiring the hybrid group

Corda has no option of its own that requires the hybrid group. For now, the way to require it is the JVM system property `jdk.tls.namedGroups`, set to the hybrid group alone:

```
-Djdk.tls.namedGroups=X25519MLKEM768
```

Set the property as a JVM argument of the node. See [Setting JVM arguments]({{< relref "running-a-node.md#setting-jvm-arguments" >}}). The JVM then offers and accepts no other key exchange group, so a connection uses the hybrid group or fails.

{{< warning >}}
The property is a setting of the JVM, not of Corda, and it is not limited to connections with peers:

* Set it only on a JDK whose TLS implementation has the group: the start-up check, or the `check-hybrid-key-exchange` subcommand, must say that the JVM offers the hybrid group. At the time of this release, the TLS implementation of Java 17 does not have the hybrid group. On a JDK without the group, the property stops every TLS connection of that JVM, and the node does not start.
* It applies to every TLS connection that the JVM makes or accepts. Besides the P2P connections, this includes the RPC port and the HTTPS connections to the network map service. Other TLS connections that are made in the JVM are affected in the same way, for example a database connection over TLS. Each of them fails unless the other side offers the hybrid group.
* TLS 1.2 no longer works in that JVM, because the group exists in TLS 1.3 only. Peers of an earlier release and peers limited to TLS 1.2 are refused.

Set the property only when every peer of the node, every notary it uses, and every other TLS server and client of that JVM offers the hybrid group.
{{< /warning >}}

Corda does not report this setting:

* After a restart with the property, the line of the start-up check lists the hybrid group alone: `Named groups offered: [X25519MLKEM768]`.
* The handshake log lines still end with `named group: unknown`.
* No log line names the property when a connection is refused. The side that makes the connection logs a failed TLS handshake, for example `Handshake failure: Received fatal alert: unexpected_message`, and tries again later. The side that refuses an incoming connection can log nothing at the default log level.


## Security

Clients attempting to connect to the node’s broker fall in one of four groups:


* Anyone connecting with the username `SystemUsers/Node` or `SystemUsers/NodeRPC` is treated as the node hosting the brokers, or a logical
component of the node. The TLS certificate they provide must match the one broker has for the node. If that’s the case
they are given full access to all valid queues, otherwise they are rejected.
* Anyone connecting with the username `SystemUsers/Peer` is treated as a peer on the same Corda network as the node. Their
TLS root CA must be the same as the node’s root CA – the root CA is the doorman of the network and having the same root CA
implies we’ve been let in by the same doorman. If they are part of the same network then they are only given permission
to send to our `p2p.inbound.$identity` queue, otherwise they are rejected.
* Every other username is treated as a RPC user and authenticated against the node’s list of valid RPC users. If that
is successful then they are only given sufficient permission to perform RPC, otherwise they are rejected.
* Clients connecting without a username and password are rejected.

Artemis provides a feature of annotating each received message with the validated user. This allows the node’s messaging
service to provide authenticated messages to the rest of the system. For the first two client types described above the
validated user is the X.500 subject of the client TLS certificate. This allows the flow framework to authentically determine
the `Party` initiating a new flow. For RPC clients the validated user is the username itself and the RPC framework uses
this to determine what permissions the user has.

The broker also does host verification when connecting to another peer. It checks that the TLS certificate subject matches
with the advertised X.500 legal name from the network map service.


### Implementation details


* Opens Acceptor configured with the doorman’s certificate in the trustStore and the node’s SSL certificate in the keyStore.
* Opens “Admin” Acceptor configured with the doorman’s certificate in the trustStore and the node’s SSL certificate in the keyStore.
* Opens “Client” Acceptor with the SSL settings configurable. This acceptor does not require SSL client-auth.
* Connects to the P2P broker using the `SystemUsers/Node` user and the node’s keyStore and trustStore.
* Connects to the “Admin” Acceptor of the RPC broker using the `SystemUsers/NodeRPC` user and the node’s keyStore and trustStore.
* Connect to the “Client” Acceptor of the RPC broker using the username/password provided by the node’s admin. The client verifies the node’s certificate using a trustStore provided by the node’s admin.
* Connect to the P2P broker using the `SystemUsers/Peer` user and a doorman signed certificate. The authentication is performed based on the root CA.



