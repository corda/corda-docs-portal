---
date: '2020-04-07T12:00:00Z'
menu:
  corda-enterprise-4-15:
    parent: corda-enterprise-4-15-corda-nodes-configuring
tags:
- messaging
title: Networking and messaging
weight: 1400
---


# Networking and messaging

Corda uses AMQP/1.0 over TLS between nodes which is currently implemented using Apache Artemis, an embeddable message
queue broker. Building on established MQ protocols gives us features like persistence to disk, automatic delivery
retries with backoff and dead-letter routing, security, large message streaming and so on.

Artemis is hidden behind a thin interface that also has an in-memory only implementation suitable for use in
unit tests and visualisation tools.

There are multiple ways of interacting with the network. When writing an application you typically won’t use the
messaging subsystem directly. Instead you will build on top of the [flow framework]({{< relref "flow-state-machines.md" >}}),
which adds a layer on top of raw messaging to manage multi-step flows and let you think in terms of identities
rather than specific network endpoints.



## Network map service

Supporting the messaging layer is a network map service, which is responsible for tracking public nodes on the network.

Nodes have an internal component, the network map cache, which contains a copy of the network map (which is backed up in the database
to persist that information across the restarts in case the network map server is down). When a node starts up its cache
fetches a copy of the full network map (from the server or from filesystem for development mode). After that it polls on
regular time interval for network map and applies any related changes locally.
Nodes do not automatically deregister themselves, so (for example) nodes going offline briefly for maintenance are retained
in the network map, and messages for them will be queued, minimising disruption.
If a node is registered but not started and the service goes down before the first start of the node, the node will fail to restart.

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
queue (for example, two flows on the same node communicating with each other).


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

The node configuration option [`tlsVersions`]({{< relref "node/setup/corda-configuration-fields.md#tlsversions" >}}) sets the TLS versions that the node allows. It is a list of strings. The allowed values are `"TLSv1.3"` and `"TLSv1.2"`, and the default is both:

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

The bridge log line for each P2P connection ends with the protocol, the cipher suite and the key exchange group:

```
Handshake completed with subject: O=Bank B, L=New York, C=US, requested server name: ..., protocol: TLSv1.3, cipher suite: TLS_AES_256_GCM_SHA384, named group: unknown.
```

The node's embedded Artemis broker logs each inbound handshake. The time and the address in this example vary:

```
SSL handshake completed in 12ms with /10.0.0.5:51234, protocol: TLSv1.3, cipher suite: TLS_AES_256_GCM_SHA384, named group: unknown
```

The named group is the key exchange group of the connection. It is `unknown` on a node that uses the JVM TLS implementation, which cannot report it. See [Hybrid key exchange](#hybrid-key-exchange).

The broker writes this line at TRACE level, or at INFO level when the node is started with the system property `-Dnet.corda.node.services.messaging.nettyLogHandshake=true`.

The node's metrics have the same three values for each peer that the node has an outgoing bridge to, connected or not: `outbound.{legalIdentity}.TlsVersion`, `outbound.{legalIdentity}.TlsCipherSuite` and `outbound.{legalIdentity}.TlsKeyExchangeGroup`. See [P2P metrics]({{< relref "node/operating/monitoring-and-logging/node-metrics.md#p2p" >}}). A value is `not connected` while the node has no connection to the peer. If the node has several connections to one legal identity, for example to the members of a notary cluster, and they differ, the value lists what they use, for example `TLSv1.2, TLSv1.3`. The metrics cover the connections that the node makes itself, not the connections that peers make to the node, and not the connections of a Corda Firewall.

A Corda Firewall writes the same details into its log, for the connections it makes and for the connections that peers make to it. The log line of each successful connection ends with `protocol: ..., cipher suite: ..., named group: ...`, and the traffic statistics that the firewall logs at regular intervals count the successful connections of the interval by TLS version and by named group. See [auditServiceConfiguration]({{< relref "node/corda-firewall-configuration-fields.md#auditserviceconfiguration" >}}).


### Rejected client certificates with TLS 1.3

In TLS 1.3, a client's handshake finishes before the server has checked the client's certificate. This changes how a client of the Artemis broker, for example a node or the Corda Firewall that connects to an Artemis broker, fails when the broker rejects its certificate. The client no longer fails immediately with a "not connected" error. It fails after about 30 seconds with an `ActiveMQConnectionTimedOutException`:

```
Timed out waiting to receive cluster topology
```

The cause is the same as before: the broker does not trust the client's certificate.

Peer-to-peer bridge connections are not affected. They still report a rejected certificate as a failed handshake and back off as before.


### Corda Firewall

The Corda Firewall (bridge and float) has the same option, at the top level of `firewall.conf`: [`tlsVersions`]({{< relref "node/corda-firewall-configuration-fields.md#tlsversions" >}}), with the same values, the same default `["TLSv1.3", "TLSv1.2"]`, and the same validation. It applies to all of the firewall's TLS connections: to and from peers, to the Artemis broker, and the tunnel between the bridge and the float.

The bridge and the float each have their own `firewall.conf`. To limit both, set the option in both files. A 4.15 bridge and a float of an earlier release, or the other way round, negotiate TLS 1.2.


### RSA and P-384 TLS keys

On a node that uses the JVM TLS implementation (`useOpenSsl = false`, the default) and on the Corda Firewall, TLS keys sign through Corda's signing service, whether the key is in an HSM or in the key store file. TLS 1.3 requires an RSA key to sign with RSASSA-PSS. What happens depends on where the RSA key is:

* **RSA key in the key store file.** The node or firewall offers TLS 1.3, and the key signs with RSASSA-PSS. The key also signs with RSASSA-PSS in TLS 1.2 when the peer accepts that signature, and signs as before when it does not.
* **RSA key in an HSM.** The HSM is not asked for RSASSA-PSS. The node or firewall does not offer TLS 1.3 on the connections that use that key, and stays on TLS 1.2. For a node this covers all the connections that `tlsVersions` applies to, including the RPC port.
* **Float of a Corda Firewall.** The float gets the signatures for its TLS key from the bridge, so it follows the bridge. With an RSA key in the key store file of the bridge, peers connect to the float with TLS 1.3. With an RSA key in an HSM, the connections that peers make to the float stay on TLS 1.2. They also stay on TLS 1.2 when the bridge is of an earlier release than the float.

A node or firewall that stays on TLS 1.2 for this reason logs a warning that begins `TLSv1.3 is not offered on connections which use` and names the key alias. A node and a bridge log it at start-up. A float logs it for the connections that peers make to it when the bridge activates it, because the key comes from the bridge. No action is needed: peers keep connecting with TLS 1.2.

If a node is configured with `tlsVersions = ["TLSv1.3"]` only, it refuses to start. The error says to allow `TLSv1.2` as well or to use an ECDSA P-256 TLS key. A Corda Firewall with that setting logs the same error and does not use the key. A float does so when the bridge activates it, not when the float starts: the float process keeps running, does not become active, and accepts no connections from peers until its configuration is corrected and it is restarted.

ECDSA TLS keys on the P-256 curve, which are the default (`ECDSA_SECP256R1_SHA256`), are not affected. A node with `useOpenSsl = true` is not affected either.

{{< note >}}
A TLS key on the P-384 curve cannot be used with the JVM TLS implementation. Corda's signing service does not start with such a key, in the key store file or in an HSM.
{{< /note >}}


### The `useOpenSsl` option

A node with [`useOpenSsl = true`]({{< relref "node/setup/corda-configuration-fields.md#useopenssl" >}}) uses BoringSSL, which chooses the TLS 1.3 cipher suite itself and does not take Corda's list. Between two peers that both use `useOpenSsl = true`, the suite is typically `TLS_AES_128_GCM_SHA256`. When at least one side uses the JVM implementation, the suite is one of Corda's two TLS 1.3 suites, normally `TLS_AES_256_GCM_SHA384`.


### External Artemis brokers

For an external Artemis broker, the TLS versions that the broker side allows are those in its `broker.xml`. The node's `tlsVersions` option governs the node's side of that connection only.

From 4.15, the `broker.xml` that [`ha-utilities configure-artemis`]({{< relref "ha-utilities.md#artemis-configuration" >}}) generates has the following in its acceptor:

```
enabledCipherSuites=TLS_AES_256_GCM_SHA384,TLS_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256;enabledProtocols=TLSv1.3,TLSv1.2
```

Earlier versions of the tool generated:

```
enabledCipherSuites=TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256;enabledProtocols=TLSv1.2
```

A `broker.xml` generated by an earlier version of the tool keeps that broker on TLS 1.2 until you edit the acceptor line, or regenerate the file, and restart the broker. Upgraded nodes and firewalls keep working with such a broker over TLS 1.2, so the edit is optional.

To roll an external broker back to TLS 1.2, set `enabledProtocols=TLSv1.2` in the acceptor.


## Hybrid key exchange

A node with [`useOpenSsl = true`]({{< relref "node/setup/corda-configuration-fields.md#useopenssl" >}}) offers the hybrid key exchange group `X25519MLKEM768` on its TLS 1.3 connections, ahead of the classical groups. The group combines X25519 with the post-quantum algorithm ML-KEM-768, so that the keys of a connection stay secret even from someone who records the traffic and later has a quantum computer.

This protects only the P2P connections that use the group. It does not cover a connection that uses a classical group, and it does not cover the other connections of a node, which do not take their TLS settings from the node: connections to the database, to an HSM or a key vault, to ZooKeeper, to the SSH shell, and the connections inside an external Artemis cluster.

* Two nodes with `useOpenSsl = true` use the hybrid group on every P2P connection between them. The same holds for the node's own connections to its embedded Artemis broker.
* A connection with a peer that does not offer the group uses a classical group, as before. This covers a peer of an earlier release, and a peer that uses the JVM TLS implementation (`useOpenSsl = false`, the default) of a JDK without the group. At the time of this release, the TLS implementation of Java 17 does not have the hybrid group.

You do not need to configure anything, and nodes can be upgraded in any order.

The following do not use the hybrid group:

* The Corda Firewall, which always uses the JVM TLS implementation.
* The RPC port, which always uses the JVM TLS implementation.
* A node whose TLS versions are limited to TLS 1.2. The group exists in TLS 1.3 only.

The node and the firewall log at start-up whether the JVM TLS implementation offers the group. See [Checking the JVM TLS implementation](#checking-the-jvm-tls-implementation).


### Checking the key exchange group

The handshake log lines of the node end with the key exchange group of the connection, which they call the named group. See [Checking the negotiated version](#checking-the-negotiated-version) for where the lines are written. Between two nodes with `useOpenSsl = true`:

```
Handshake completed with subject: O=Bank B, L=New York, C=US, requested server name: ..., protocol: TLSv1.3, cipher suite: TLS_AES_128_GCM_SHA256, named group: X25519MLKEM768.
```

With a peer that does not offer the hybrid group, the line of a node with `useOpenSsl = true` ends with a classical group, for example `named group: X25519`. A node that uses the JVM TLS implementation writes `named group: unknown`, because that implementation cannot report the group.


### Checking the JVM TLS implementation

Connections that use the JVM TLS implementation offer the key exchange groups of the JDK that runs the node or the firewall. Corda does not choose these groups. The connections are the P2P connections of a node with `useOpenSsl = false`, the RPC port of every node, and the connections of the Corda Firewall. At the time of this release, the TLS implementation of Java 17 does not have the hybrid group. A JDK that has the group and enables it by default offers it on these connections without any Corda setting.

A node and a Corda Firewall check at start-up whether the TLS implementation of their JVM offers the hybrid group, and log the answer. The JDK vendor, the JDK version and the list of groups in this example vary:

```
The Java TLS engine of this JVM (Amazon.com Inc. 17.0.3) does not offer the hybrid named group X25519MLKEM768. No connection on this engine can use the group. Named groups offered: [x25519, secp256r1, secp384r1, secp521r1, x448, ffdhe2048, ffdhe3072, ffdhe4096, ffdhe6144, ffdhe8192].
```

On a JDK whose TLS implementation has the group, the line begins `The Java TLS engine of this JVM (...) offers the hybrid named group X25519MLKEM768 with TLSv1.3`.

Read the line as follows:

* It says what the JVM offers, not what a connection uses. A connection uses the hybrid group only if the peer offers it as well. The JVM TLS implementation cannot report the group of a connection, so the handshake log lines of these connections end with `named group: unknown`, whatever the check answers.
* The check changes nothing and refuses nothing. [`requireHybridKeyExchange`](#requiring-the-hybrid-group) applies to connections on the OpenSSL implementation only. For the JVM TLS implementation, see [Requiring the hybrid group on the JVM TLS implementation](#requiring-the-hybrid-group-on-the-jvm-tls-implementation).
* A node with `useOpenSsl = true` logs the line as well. For that node it describes the RPC port, not the P2P connections.
* A node or a firewall that is limited to TLS 1.2 logs that its JVM does not offer TLS 1.3, which the group needs.

To make the same check without starting the node, for example for another JDK or before you add a JVM argument, run the node subcommand `check-hybrid-key-exchange` in the node's directory:

```
java -jar corda.jar check-hybrid-key-exchange
```

It prints the line of the start-up check. The exit code is `0` if the JVM offers the hybrid group, and `1` if it does not or if the check failed. The command reads the TLS versions and the JVM arguments (`custom.jvmArgs`) from `node.conf`, so it answers for the node as it is configured. Without a `node.conf` it checks the default TLS versions and says so.

The Corda Firewall has the same subcommand, with the same exit codes. It reads `firewall.conf`, and it can be run next to a running firewall:

```
java -jar corda-firewall.jar check-hybrid-key-exchange
```

An RPC client application is a JVM of its own. It logs the same line once, when it first creates a `CordaRPCClient` with SSL options.

The check takes the JVM system property `jdk.tls.namedGroups` into account, which limits the groups that the JVM offers. If the property names no group that the JDK has, no TLS connection can be made with the JVM TLS implementation in that JVM, and the check logs a warning that begins `Could not check whether the Java TLS engine of this JVM`.


### Size of the first handshake message

With the hybrid group, the first message of a TLS handshake grows to about 1.5 KB and may no longer fit into one network packet. This does not wait for `requireHybridKeyExchange`: a node with `useOpenSsl = true` offers the hybrid group from Corda 4.15 on, and so does a node or Corda Firewall on a JDK whose TLS implementation has the group. Test the proxies and load balancers on the path between your node and its peers before you upgrade such a node, and before you move a node or firewall to such a JDK.


### Requiring the hybrid group

The node configuration option [`requireHybridKeyExchange`]({{< relref "node/setup/corda-configuration-fields.md#requirehybridkeyexchange" >}}) makes the node refuse every P2P connection that would not use the hybrid group. The default is `false`.

```
useOpenSsl = true
requireHybridKeyExchange = true
```

{{< warning >}}
A node with `requireHybridKeyExchange = true` can only communicate with peers that offer the hybrid group. A peer offers it if it allows TLS 1.3 and either has `useOpenSsl = true` or uses the TLS implementation of a JDK that has the group. Every other peer is refused, in both directions: peers of an earlier release, peers limited to TLS 1.2, and peers that use the TLS implementation of a JDK without the group, whether directly or behind a Corda Firewall. At the time of this release, the TLS implementation of Java 17 does not have the hybrid group. This includes the notaries of the network. Set the option only when every peer of the node, and every notary it uses, offers the hybrid group.
{{< /warning >}}

The option has these conditions, and the node does not start if one of them is not met:

* `useOpenSsl` must be `true`.
* [`tlsVersions`]({{< relref "node/setup/corda-configuration-fields.md#tlsversions" >}}) must include `"TLSv1.3"`.
* The node must use its embedded Artemis broker and its embedded bridge. With an external Artemis broker or a Corda Firewall, peers connect to that broker or firewall, which the option does not reach.

The option does not apply to the RPC port.

The node logs at start-up that it requires the group:

```
This node requires the hybrid key exchange group X25519MLKEM768 on its P2P connections ('requireHybridKeyExchange'). Peers which do not offer that group are refused.
```

When the node refuses an inbound connection, it logs an error that names the option. The addresses and the TLS error in this example vary:

```
TLS connection from /10.0.0.5:51234 to /10.0.0.7:10002 refused at its first message, while this node requires the hybrid key exchange group X25519MLKEM768 ('requireHybridKeyExchange'). The most likely cause is that the peer did not offer that group. A peer offers it with TLS 1.3, on the OpenSSL engine ('useOpenSsl') or on a JDK which has the group. TLS error: error:1000010a:SSL routines:OPENSSL_internal:NO_SHARED_GROUP
```

When an outbound connection of the node fails for this reason, the bridge logs an error that begins `TLS handshake with` and also names the option.

A refused peer sees a failed TLS handshake that does not name the reason. Its bridge tries once more after a second, then waits five minutes between attempts, and after five such attempts tries once a day, as it does when its certificate is rejected. A restart of the peer's node makes it try again at once.


### Requiring the hybrid group on the JVM TLS implementation

Corda has no option of its own that requires the hybrid group on connections that use the JVM TLS implementation. For now, the way to require it on those connections is the JVM system property `jdk.tls.namedGroups`, set to the hybrid group alone:

```
-Djdk.tls.namedGroups=X25519MLKEM768
```

Set the property as a JVM argument of the node or of the Corda Firewall. See [Setting JVM arguments]({{< relref "node/deploy/running-a-node.md#setting-jvm-arguments" >}}). The JVM then offers and accepts no other key exchange group, so a connection uses the hybrid group or fails.

{{< warning >}}
The property is a setting of the JVM, not of Corda, and it is not limited to connections with peers:

* Set it only on a JDK whose TLS implementation has the group: the start-up check, or the `check-hybrid-key-exchange` subcommand, must say that the JVM offers the hybrid group. See [Checking the JVM TLS implementation](#checking-the-jvm-tls-implementation). At the time of this release, the TLS implementation of Java 17 does not have the hybrid group. On a JDK without the group, the property stops every TLS connection that uses the JVM TLS implementation in that JVM, and the node does not start.
* It applies to every connection that the JVM TLS implementation makes or accepts in that JVM. Besides the P2P connections, this includes the RPC port and the HTTPS connections to the network map service. Other TLS connections that are made in the JVM are affected in the same way, for example a database connection over TLS or an HTTPS connection to a key vault. Each of them fails unless the other side offers the hybrid group.
* TLS 1.2 no longer works in that JVM, because the group exists in TLS 1.3 only. Peers of an earlier release and peers limited to TLS 1.2 are refused.

Set the property only when every peer of the node, every notary it uses, and every other TLS server and client of that JVM offers the hybrid group.
{{< /warning >}}

Corda does not report this setting:

* After a restart with the property, the line of the start-up check lists the hybrid group alone: `Named groups offered: [X25519MLKEM768]`.
* The handshake log lines still end with `named group: unknown`.
* No log line names the property when a connection is refused. The side that makes the connection logs a failed TLS handshake, for example `Handshake failure: Received fatal alert: unexpected_message`, and tries again later. The side that refuses an incoming connection can log nothing at the default log level.

The property does not change the P2P connections of a node with `useOpenSsl = true`: Corda gives those connections their own list of key exchange groups, and the property does not replace it. To require the group on them, use [`requireHybridKeyExchange`](#requiring-the-hybrid-group). The other TLS connections of such a node, for example RPC, use the JVM TLS implementation and follow the property.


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


*
    * Opens Acceptor configured with the doorman’s certificate in the trustStore and the node’s SSL certificate in the keyStore.


*
    * Opens “Admin” Acceptor configured with the doorman’s certificate in the trustStore and the node’s SSL certificate in the keyStore.
    * Opens “Client” Acceptor with the SSL settings configurable. This acceptor does not require SSL client-auth.


*
    * Connects to the P2P broker using the `SystemUsers/Node` user and the node’s keyStore and trustStore.
    * Connects to the “Admin” Acceptor of the RPC broker using the `SystemUsers/NodeRPC` user and the node’s keyStore and trustStore.


*
    * Connect to the “Client” Acceptor of the RPC broker using the username/password provided by the node’s admin. The client verifies the node’s certificate using a trustStore provided by the node’s admin.


*
    * Connect to the P2P broker using the `SystemUsers/Peer` user and a doorman signed certificate. The authentication is performed based on the root CA.
