---
title: Corda Enterprise Edition 4.14 release notes
date: '2025-03-19'

menu:
  corda-enterprise-4-14:
    identifier: corda-enterprise-4-14-release-notes
    parent: about-corda-landing-4-14-enterprise
    name: "Release notes"
tags:
- release
- notes
- enterprise

weight: 10
---

# Corda Enterprise Edition 4.14 release notes

## Corda Enterprise Edition 4.14.5 release notes

Corda Enterprise Edition 4.14.5 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
The Corda platform version is 161, the same as in 4.14.4. If you are upgrading from 4.14.3 or earlier, the platform version changes from 160 to 161, so you must drain the node of all flows before you upgrade. For details, see the upgrade recommendation in the Corda Enterprise Edition 4.14.4 release notes below.
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

### Fixed issues

* Fixed the JDK vulnerability CVE-2026-114938 in the Corda Enterprise Docker images. The vulnerability is in the JDK's HotSpot compiler and affects JDK 17.0.6 and later on x86-64 processors that support AVX-512 VBMI. The images previously used JDK 17.0.19 (Ubuntu and Alpine images). They now use JDK 17.0.21.1, which fixes it. If you run Corda on your own JDK 17 installation, upgrade it to 17.0.21.1 or later.
* The Network Builder tool built its node and notary images on a Corda image that used JDK 17.0.18. It now uses an image with JDK 17.0.21.1, which fixes CVE-2026-114938.
* Fixed an issue where flows restored from a checkpoint, for example after a node restart or a retry by the flow hospital, failed with an `IndexOutOfBoundsException` when OpenTelemetry was enabled with `spanStartEndEventsEnabled` set to `true`.
* Fixed an issue where a flow restored from a checkpoint failed with a `NullPointerException`, and was kept in the flow hospital instead of resuming, if a telemetry component was enabled on the node after the checkpoint was written.
* Fixed an issue where node registration with a Utimaco HSM failed with the error `B90C0103` when using newer Utimaco CryptoServer JCE drivers, which report a key that does not exist in this way. Corda Enterprise is now compiled and tested against version 6.3.0 of the Utimaco CryptoServer JCE provider. Corda does not include the provider: as before, obtain `CryptoServerJCE.jar` from Utimaco and place it in the node's `drivers` folder. The Utimaco configuration also has a new optional `additionalHosts` setting, which lists further addresses of the same HSM, or of other HSMs in the same cluster. When it is set, the driver reconnects automatically after an HSM restart or a network interruption. Use this setting with 6.x drivers.
* Artemis's built-in message duplicate detection, which had been turned off since Corda Enterprise Edition 4.13, is turned back on, as in Corda Enterprise Edition 4.12 and Corda Open Source Edition. The node's own de-duplication of messages was not affected.
* The Transaction Validator Utility now verifies transactions created before Corda 4, and transactions that spend their outputs, in the same way as a node. Previously, these transactions failed verification with an `UninitializedPropertyAccessException`.
* The Transaction Validator Utility now stops at the first transaction if the node's network parameters file is missing, as a node does at startup, instead of carrying on and reporting every remaining transaction as failed.
* Fixed an issue where the Transaction Validator Utility could fail to create its error zip file with a `ZipException: duplicate entry`, and error files could be lost. A failed zip no longer leaves a partial `.zip` file behind, and each failure's stack trace is now written to its `.txt` file once instead of three times.
* The Transaction Validator Utility's `--readers` help and its missing-index error message now recommend that you drop the `node_transactions` index used for parallel reading once you have finished using the utility, because the node does not use it.
* The following vulnerabilities have been addressed: the High severity JDK vulnerability in the Docker images, and the Critical vulnerabilities in dependencies. Other high, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability   | Severity | Component           | Fixed in     |
|-----------------|----------|---------------------|--------------|
| CVE-2026-114938 | High     | JDK (Docker images) | 17.0.21.1    |
| CVE-2026-110879 | Critical | Jackson             | 2.21.8       |
| CVE-2026-116539 | Critical | TCNative            | 2.0.84.Final |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.14.5. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.14.4 Enterprise | 4.14.5 Enterprise |
| ---------- | ---- | ----------------- | ----------------- |
| org.ow2.asm:asm | ASM | 9.5 | 9.11 |
| com.google.guava:guava | Guava | 33.1.0-jre | 33.7.2-jre |
| com.fasterxml.jackson.\* | Jackson | 2.21.7 | 2.21.8 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.38 | 12.0.39 |
| org.objenesis:objenesis | Objenesis | 3.3 (transitive) | 3.6 |
| io.opentelemetry:\* | OpenTelemetry | 1.63.0 | 1.67.0 |
| io.netty:netty-tcnative-\* | TCNative | 2.0.74.Final | 2.0.84.Final |

## Corda Enterprise Edition 4.14.4 release notes

Corda Enterprise Edition 4.14.4 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
**The Corda platform version has changed from 160 to 161 in this patch release. You must drain the node of all flows before you upgrade to Corda Enterprise Edition 4.14.4.**

The platform version has changed because the Quasar fix in this release changes the flow stack format. Checkpoints created by an earlier version of Corda are not compatible with 4.14.4, and the node rejects them on startup.

Before you apply this patch release, make sure there are no running, paused, or hospitalized flows on the node. Allow any remaining flows to complete, or safely kill them, before you upgrade. For more information, see [Drain the node]({{< relref "minor-version-node-upgrade.md#step-1-drain-the-node" >}}) and [Troubleshooting stuck flows]({{< relref "node/operating/monitoring-and-logging/diagnosing-stuck-flows.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

### Fixed issues

* Fixed an issue where the node scheduler could stop scheduling flows after a temporary failure to read scheduled states from the database. The scheduler now logs the error and retries after a short delay.
* Fixed an issue where `CashPaymentFlow` ignored the `anonymous` parameter when sending change back to the payer. Change is now sent to the well-known identity when `anonymous` is `false`.
* Restored the `sum` extension function for `Iterable<BigDecimal>` in `net.corda.core.internal`, so that contracts built against Corda 4.11 that use it continue to work.
* Upgraded Quasar to 0.9.3_r3 to fix a stack frame corruption issue that could occur when checkpointing flows. This changes the flow stack format, so the Corda platform version is now 161 (previously 160). See the important note in the upgrade recommendation.
* The Transaction Validator Utility now uses the database settings from the node configuration when it connects to the database.
* Improved the performance of the Transaction Validator Utility on large databases. The new `--readers` and `--verifiers` options control the number of database cursors and external verifier processes.
* The following Critical vulnerabilities in dependencies have been addressed. High, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-57822 | Artemis   |
| CVE-2026-57967 | Artemis   |
| CVE-2026-49364 | Artemis   |
| CVE-2026-75595 | Netty     |
| CVE-2026-71290 | Apache HttpClient |
| CVE-2026-84939 | FreeMarker |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.14.4. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.14.3 Enterprise | 4.14.4 Enterprise |
| ---------- | ---- | ----------------- | ----------------- |
| org.apache.activemq:artemis-\* | Artemis | 2.55.0 | 2.57.0 |
| org.bouncycastle:\*-lts8on | Bouncy Castle | 2.73.12 | 2.73.13 |
| com.fasterxml.jackson.\* | Jackson | 2.21.5 | 2.21.7 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.36 | 12.0.38 |
| io.netty:netty-\* | Netty | 4.1.136.Final | 4.1.138.Final |
| org.apache.qpid:proton-j | Proton-J | 0.34.1 | 0.35.0 |
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.18 | 1.3.7 |
| io.micrometer:micrometer-core | Micrometer | 1.16.6 | 1.17.1 |
| org.apache.zookeeper:zookeeper | ZooKeeper | 3.9.5 | 3.9.6 |
| org.jsoup:jsoup | jsoup | 1.23.1 | 1.23.2 |
| org.apache.httpcomponents.client5:httpclient5 | Apache HttpClient | 5.3 (transitive) | 5.6.4 |
| org.freemarker:freemarker | FreeMarker | 2.3.32 (transitive) | 2.3.35 |

## Corda Enterprise Edition 4.14.3 release notes

{{< note >}}
Corda Enterprise Edition 4.14.3 is no longer available for download. Use [Corda Enterprise Edition 4.14.4](#corda-enterprise-edition-4144-release-notes) or later, which includes all the fixes and dependency upgrades in 4.14.3.
{{< /note >}}

Corda Enterprise Edition 4.14.3 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

### Fixed issues

* The following Critical vulnerabilities in dependencies have been addressed. High, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-54512 | Jackson   |
| CVE-2026-58062| BouncyCastle |
| CVE-2026-8763 | BouncyCastle |
| CVE-2026-59650 | BouncyCastle |
| CVE-2026-54513 | BouncyCastle |
| CVE-2026-44249 | Netty     |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.14.3. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.14.2 Enterprise | 4.14.3 Enterprise |
| ---------- | ---- | ----------------- | ----------------- |
| org.apache.activemq:artemis-\* | Artemis | 2.52.0 | 2.55.0 |
| org.bouncycastle:\*-lts8on | Bouncy Castle | 2.73.9 | 2.73.12 |
| com.fasterxml.jackson.\* | Jackson | 2.18.6 | 2.21.5 |
| com.fasterxml.jackson.module:jackson-module-kotlin | Jackson for Kotlin | 2.17.2 | 2.19.4 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.33 | 12.0.36 |
| io.netty:netty-\* | Netty | 4.1.132.Final | 4.1.136.Final |
| org.apache.logging.log4j:\* | Log4j | 2.25.3 | 2.25.5 |
| org.apache.shiro:shiro-core | Shiro | 2.1.0 | 3.0.0 |
| org.hibernate:hibernate-\* | Hibernate | 5.6.14.Final | 5.6.15.Final |
| com.github.ben-manes.caffeine:caffeine | Caffeine | 3.1.8 | 3.2.3 |
| io.opentelemetry:\* | OpenTelemetry | 1.20.1 | 1.63.0 |
| io.opentelemetry.semconv:opentelemetry-semconv | OpenTelemetry SemConv | 1.20.1-alpha | 1.41.1 |
| com.azure:azure-identity | Azure Identity | 1.18.1 | 1.18.3 |
| com.azure.resourcemanager:azure-resourcemanager | Azure Resource Manager | 2.52.0 | 2.62.0 |
| org.apache.commons:commons-configuration2 | Commons Configuration2 | 2.11.0 | 2.15.0 |
| com.github.docker-java:docker-java | Docker Java | 3.6.0 | 3.7.0 |
| org.jsoup:jsoup | jsoup | - | 1.23.1 |
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.10 (transitive) | 1.2.18 |
| io.micrometer:micrometer-core | Micrometer | 1.16.5 (transitive) | 1.16.6 |
| com.azure:azure-security-keyvault-keys | Azure Key Vault Keys | - | 4.10.6 |
| org.apache.httpcomponents.core5:httpcore5-h2 | HttpCore5 H2 | - | 5.3.6 |

## Corda Enterprise Edition 4.14.2 release notes

Corda Enterprise Edition 4.14.2 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

### Fixed issues

* Revert the fix to handle stuck messages in Artemis. Previously on extremely rare occasions messages could become stuck in Artemis. This has now been resolved in Artemis.
* The following table shows the vulnerabilities addressed in this patch release.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-33870 | Netty     |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.14.2. Dependencies with unchanged versions are omitted.

| Dependency                          | Name    | Version |
|-------------------------------------|---------|--------|
| io.netty:netty-*                    | Netty   | 4.1.132.Final       |

## Corda Enterprise Edition 4.14.1 release notes

Corda Enterprise Edition 4.14.1 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

### Fixed issues

* Improved error reporting in RPCClientProxyHandler, for example when the user does not have sufficient permissions to perform an operation.
* The following table shows the vulnerabilities addressed in this patch release.

|Vulnerability| Component |
|-------------|-----------|
|CVE-2026-27446| Artemis   |
|CVE-2026-1605| Jetty     |
|CVE-2025-11143| Jetty     |
| CVE-2026-24400 | AssertJ   |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.14.1. Dependencies with unchanged versions are omitted.

| Dependency                          | Name           | Version       |
|-------------------------------------|----------------|---------------|
| com.fasterxml.jackson..*            | Jackson        | 2.18.6        |
| org.apache.activemq:artemis-*       | Artemis        | 2.52.0        |
| org.eclipse.jetty.ee10:jetty-ee10-* | Jetty          | 2.25.3        |

## Corda Enterprise Edition 4.14 release notes

The Corda Enterprise Edition 4.14 release introduces new functionality and third-party component upgrades.

## Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Upgrading a CorDapp or node]({{< relref "upgrading-index.md" >}}).

## Platform version change

Corda 4.14 uses platform version 160.

For more information about platform versions, see [Versioning]({{< relref "cordapps/versioning.md" >}}).

## New features, enhancements and restrictions

### Solana notary

Corda Enterprise 4.14 introduces the Solana notary, a new notary type that records notarisation results on the
[Solana](https://solana.com/) blockchain. The Solana notary enables CorDapps to perform atomic cross-chain operations — a Corda
transaction is only notarised if a corresponding Solana program instruction (such as an SPL token transfer) also
succeeds, and vice versa. This makes it possible to build use cases such as atomic delivery-versus-payment where a
Corda asset is exchanged for a Solana-based stablecoin in a single, indivisible operation.

For more information, see [Solana notary]({{< relref "notary/solana-notary.md" >}}).

### Notary instructions

Corda 4.14 introduces `NotaryInstruction`, an extensible mechanism for attaching additional directives to a
transaction that a specialised notary can act on during notarisation. Notary instructions are stored in a new
transaction component group (`NOTARY_INSTRUCTIONS_GROUP`), are covered by the transaction's Merkle tree, and are
available to contracts for verification.

New `TransactionBuilder` and `LedgerTransaction` APIs support notary instructions:

* `TransactionBuilder.addNotaryInstruction(instruction)` — attaches a notary instruction to the transaction being
  built.
* `LedgerTransaction.notaryInstructionsOfType<T>()` — retrieves all notary instructions of a given type, allowing
  contracts to verify them.

For backwards compatibility, standard notaries reject any transaction that contains notary instructions. Only
specialised notaries — such as the Solana notary — accept and process them.

## Known issues

### Solana notary

The Solana notary program only supports a maximum `StateRef` index of 127. However, this is currently not
checked and enforced in the platform when output states are created. CorDapps must ensure they do not create more
than 128 output states in a transaction.

## Third-party component upgrades

The following table lists the dependency version changes for 4.14 Enterprise Editions:

| Dependency                               | Name         | New Version             |
| ---------------------------------------- | ------------ | ----------------------- |
| org.apache.activemq:*                    | Artemis      | 2.44.0                  |
| org.apache.commons:commons-lang3         | Commons Lang | 3.19.0                  |
| org.glassfish.jersey.*                   | Jersey       | 3.1.11                  |
| org.apache.logging.log4j:*               | Log4J        | 2.25.1                  |
| io.netty:*                               | netty        | 4.1.128.Final           |
| io.netty:netty-tcnative-boringssl-static | tcnative     | 2.0.74.Final            |
