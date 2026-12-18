---
title: Corda Enterprise Edition 4.12 release notes
date: '2023-05-08'

menu:
  corda-enterprise-4-12:
    identifier: corda-enterprise-4-12-release-notes
    parent: about-corda-landing-4-12-enterprise
    name: "Release notes"
tags:
- release
- notes
- enterprise

weight: 10
---

# Corda Enterprise Edition 4.12 release notes

## Corda Enterprise Edition 4.12.15 release notes

Corda Enterprise Edition 4.12.15 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
The Corda platform version is 141, the same as in 4.12.13 and 4.12.14. If you are upgrading from 4.12.12-1 or earlier, the platform version changes from 140 to 141, so you must drain the node of all flows before you upgrade. For details, see the upgrade recommendation in the Corda Enterprise Edition 4.12.13 release notes below.
{{< /important >}}

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Fixed an issue where a node using a Thales Luna HSM kept using an HSM session that the HSM had dropped (`CKR_SESSION_HANDLE_INVALID`), so signing failed until the node was restarted. After a failed HSM operation, the node now reopens its Luna sessions and retries the operation once.
* Fixed an issue where every operation on a Thales Luna HSM logged in to the HSM again and looked up the partition and key, which took several round trips to the HSM. With a remote HSM, each signature took several seconds, and a node with its TLS key on the HSM could not start because its TLS connections to its own Artemis broker timed out. The node now reuses the HSM session, partition and keys until it next logs in.
* The Corda Network Builder now builds its node and notary images from the Corda Enterprise 4.12.14 Docker image, which runs on JDK 17.0.21.1. It previously used the Corda Enterprise 4.12.11 image, whose JDK has the vulnerability CVE-2026-114938.
* The Health Survey Tool now includes TCNative 2.0.84.Final, which fixes the Critical vulnerability CVE-2026-116539. The node has used this version since Corda Enterprise 4.12.14.
* The help for the Transaction Validator Utility's `--readers` option, and its error message when the index for parallel reading is missing, now advise you to drop the `node_transactions (status, timestamp, tx_id)` index once you have finished using the utility. The error message now also names all three columns of the index.
* The following vulnerabilities have been addressed: the Critical vulnerability in the Health Survey Tool, and the High severity vulnerabilities in dependencies. Medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability   | Severity | Component                     | Fixed in      |
|-----------------|----------|-------------------------------|---------------|
| CVE-2026-116539 | Critical | TCNative (Health Survey Tool) | 2.0.84.Final  |
| CVE-2026-142440 | High     | Netty                         | 4.1.139.Final |
| CVE-2026-142443 | High     | Netty                         | 4.1.139.Final |
| CVE-2026-142444 | High     | Netty                         | 4.1.139.Final |
| CVE-2026-142450 | High     | Netty                         | 4.1.139.Final |
| CVE-2026-142456 | High     | Netty                         | 4.1.139.Final |
| CVE-2026-145564 | High     | ClassGraph                    | 4.8.201       |
| CVE-2026-148633 | High     | FastInfoset                   | 2.1.2         |
| CVE-2026-54428  | High     | HttpCore5 H2                  | 5.4.4         |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.15. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.12.14 Enterprise | 4.12.15 Enterprise |
| ---------- | ---- | ------------------ | ------------------ |
| org.ow2.asm:asm | ASM | 9.11 | 9.11.1 |
| io.github.classgraph:classgraph | ClassGraph | 4.8.135 | 4.8.201 |
| com.sun.xml.fastinfoset:FastInfoset | FastInfoset | 1.2.15 (transitive) | 2.1.2 |
| org.apache.httpcomponents.core5:httpcore5-h2 | HttpCore5 H2 | 5.3.6 | 5.4.4 |
| io.netty:netty-\* | Netty | 4.1.138.Final | 4.1.139.Final |
| org.objenesis:objenesis | Objenesis | 3.3 (transitive) | 3.6 |

## Corda Enterprise Edition 4.12.14 release notes

Corda Enterprise Edition 4.12.14 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
The Corda platform version is 141, the same as in 4.12.13. If you are upgrading from 4.12.12-1 or earlier, the platform version changes from 140 to 141, so you must drain the node of all flows before you upgrade. For details, see the upgrade recommendation in the Corda Enterprise Edition 4.12.13 release notes below.
{{< /important >}}

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Fixed the JDK vulnerability CVE-2026-114938 in the Corda Enterprise Docker images. The vulnerability is in the JDK's HotSpot compiler and affects JDK 17.0.6 and later on x86-64 processors that support AVX-512 VBMI. The images previously used JDK 17.0.19 (Ubuntu and Alpine images). They now use JDK 17.0.21.1, which fixes it. If you run Corda on your own JDK 17 installation, upgrade it to 17.0.21.1 or later.
* Fixed an issue where flows restored from a checkpoint, for example after a node restart or a retry by the flow hospital, failed with an `IndexOutOfBoundsException` when OpenTelemetry was enabled with `spanStartEndEventsEnabled` set to `true`.
* Fixed an issue where a flow restored from a checkpoint failed with a `NullPointerException`, and was kept in the flow hospital instead of resuming, if a telemetry component was enabled on the node after the checkpoint was written.
* Fixed an issue where node registration with a Utimaco HSM failed with the error `B90C0103` when using newer Utimaco CryptoServer JCE drivers, which report a key that does not exist in this way. Corda Enterprise is now compiled and tested against version 6.3.0 of the Utimaco CryptoServer JCE provider. Corda does not include the provider: as before, obtain `CryptoServerJCE.jar` from Utimaco and place it in the node's `drivers` folder. The Utimaco configuration also has a new optional `additionalHosts` setting, which lists further addresses of the same HSM, or of other HSMs in the same cluster. When it is set, the driver reconnects automatically after an HSM restart or a network interruption. Use this setting with 6.x drivers.
* The Transaction Validator Utility now verifies transactions created before Corda 4, and transactions that spend their outputs, in the same way as a node. Previously, these transactions failed verification with an `UninitializedPropertyAccessException`.
* The Transaction Validator Utility now stops at the first transaction if the node's network parameters file is missing, as a node does at startup, instead of carrying on and reporting every remaining transaction as failed.
* Fixed an issue where the Transaction Validator Utility could fail to create its error zip file with a `ZipException: duplicate entry`, and error files could be lost. A failed zip no longer leaves a partial `.zip` file behind, and each failure's stack trace is now written to its `.txt` file once instead of three times.
* The following vulnerabilities have been addressed: the High severity JDK vulnerability in the Docker images, and the Critical vulnerabilities in dependencies. Other high, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability   | Severity | Component           | Fixed in     |
|-----------------|----------|---------------------|--------------|
| CVE-2026-114938 | High     | JDK (Docker images) | 17.0.21.1    |
| CVE-2026-110879 | Critical | Jackson             | 2.21.8       |
| CVE-2026-116539 | Critical | TCNative            | 2.0.84.Final |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.14. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.12.13 Enterprise | 4.12.14 Enterprise |
| ---------- | ---- | ------------------ | ------------------ |
| org.ow2.asm:asm | ASM | 9.5 | 9.11 |
| com.google.guava:guava | Guava | 33.1.0-jre | 33.7.2-jre |
| com.fasterxml.jackson.\* | Jackson | 2.21.7 | 2.21.8 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.38 | 12.0.39 |
| io.opentelemetry:\* | OpenTelemetry | 1.63.0 | 1.67.0 |
| io.netty:netty-tcnative-\* | TCNative | 2.0.74.Final | 2.0.84.Final |

## Corda Enterprise Edition 4.12.13 release notes

Corda Enterprise Edition 4.12.13 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
**The Corda platform version has changed from 140 to 141 in this patch release. You must drain the node of all flows before you upgrade to Corda Enterprise Edition 4.12.13.**

The platform version has changed because the Quasar fix in this release changes the flow stack format. Checkpoints created by an earlier version of Corda are not compatible with 4.12.13, and the node rejects them on startup.

Before you apply this patch release, make sure there are no running, paused, or hospitalized flows on the node. Allow any remaining flows to complete, or safely kill them, before you upgrade. For more information, see [Drain the node]({{< relref "minor-version-node-upgrade.md#step-1-drain-the-node" >}}) and [Troubleshooting stuck flows]({{< relref "node/operating/monitoring-and-logging/diagnosing-stuck-flows.md" >}}).
{{< /important >}}

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Fixed an issue where the node scheduler could stop scheduling flows after a temporary failure to read scheduled states from the database. The scheduler now logs the error and retries after a short delay.
* Fixed an issue where `CashPaymentFlow` ignored the `anonymous` parameter when sending change back to the payer. Change is now sent to the well-known identity when `anonymous` is `false`.
* Restored the `sum` extension function for `Iterable<BigDecimal>` in `net.corda.core.internal`, so that contracts built against Corda 4.11 that use it continue to work.
* Upgraded Quasar to 0.9.3_r3 to fix a stack frame corruption issue that could occur when checkpointing flows. This changes the flow stack format, so the Corda platform version is now 141 (previously 140). See the important note in the upgrade recommendation.
* The Transaction Validator Utility now uses the database settings from the node configuration when it connects to the database.
* Improved the performance of the Transaction Validator Utility on large databases. The new `--threadpool-size`, `--readers` and `--verifiers` options control the number of processing threads, database cursors and external verifier processes.
* The following Critical vulnerabilities in dependencies have been addressed. High, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-57967 | Artemis   |
| CVE-2026-49364 | Artemis   |
| CVE-2026-75595 | Netty     |
| CVE-2026-71290 | Apache HttpClient |
| CVE-2026-84939 | FreeMarker |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.13. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.12.12-1 Enterprise | 4.12.13 Enterprise |
| ---------- | ---- | ------------------ | ------------------ |
| org.apache.activemq:artemis-\* | Artemis | 2.55.0 | 2.57.0 |
| org.bouncycastle:\*-lts8on | Bouncy Castle | 2.73.12 | 2.73.13 |
| com.fasterxml.jackson.\* | Jackson | 2.21.5 | 2.21.7 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.36 | 12.0.38 |
| io.netty:netty-\* | Netty | 4.1.136.Final | 4.1.138.Final |
| org.apache.qpid:proton-j | Proton-J | 0.33.0 (transitive) | 0.35.0 |
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.18 (transitive) | 1.3.7 |
| io.micrometer:micrometer-core | Micrometer | 1.16.6 (transitive) | 1.17.1 |
| org.apache.zookeeper:zookeeper | ZooKeeper | 3.9.5 | 3.9.6 |
| org.jsoup:jsoup | jsoup | 1.23.1 | 1.23.2 |
| org.apache.httpcomponents.client5:httpclient5 | Apache HttpClient | 5.3 (transitive) | 5.6.4 |
| org.freemarker:freemarker | FreeMarker | 2.3.32 (transitive) | 2.3.35 |

## Corda Enterprise Edition 4.12.12-1 release notes

Corda Enterprise Edition 4.12.12-1 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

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

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.12-1. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.12.11 Enterprise | 4.12.12-1 Enterprise |
| ---------- | ---- | ------------------ | ------------------ |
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
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.10 (transitive) | 1.2.18 |
| io.micrometer:micrometer-core | Micrometer | 1.16.5 (transitive) | 1.16.6 |
| com.azure:azure-security-keyvault-keys | Azure Key Vault Keys | - | 4.10.6 |
| org.apache.httpcomponents.core5:httpcore5-h2 | HttpCore5 H2 | - | 5.3.6 |
| org.jsoup:jsoup | jsoup | - | 1.23.1 |

## Corda Enterprise Edition 4.12.11 release notes

Corda Enterprise Edition 4.12.11 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Revert the fix to handle stuck messages in Artemis. Previously on extremely rare occasions messages could become stuck in Artemis. This has now been resolved in Artemis.
* The following table shows the vulnerabilities addressed in this patch release.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-33870 | Netty     |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.11. Dependencies with unchanged versions are omitted.

| Dependency                          | Name    | Version |
|-------------------------------------|---------|--------|
| io.netty:netty-*                    | Netty   | 4.1.132.Final       |

## Corda Enterprise Edition 4.12.10 release notes

Corda Enterprise Edition 4.12.10 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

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

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.10. Dependencies with unchanged versions are omitted.

| Dependency                          | Name           | Version       |
|-------------------------------------|----------------|---------------|
| com.fasterxml.jackson..*            | Jackson        | 2.18.6        |
| org.apache.activemq:artemis-*       | Artemis        | 2.52.0        |
| org.eclipse.jetty.ee10:jetty-ee10-* | Jetty          | 2.25.3        |

## Corda Enterprise Edition 4.12.9 release notes

Corda Enterprise Edition 4.12.9 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Fixed an issue where the Transaction Validator Utility failed when the logs directory was a symbolic link.
* The Transacton Validator Utility now has an option to vary the number of threads it uses when processing transactions. See the --help option of the
  tool or [Transaction Validator Utility]({{< relref "node/operating/tvu/tvu-cli.md" >}}) for more details.
* The Transaction Validator Utility can now vary the location of its log file via a system property. See [Transaction Validator Utility]({{< relref "node/operating/tvu/tvu-cli.md" >}}) for more details.
* The RPC listener of a Corda node can now be protected from brute-force login attempts and abusive authentication activity. For details of this and how
to enable it see [rateLimit]({{< relref "node/setup/corda-configuration-fields.md#ratelimit" >}}).
* Quasar has been reverted back to version 0.9.0_r3. This being due to instrumentation issues being reported since version 4.12.6 when quasar was updated.
* Extra logging has been added if a node is unable to serialise an exception.

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.9. Dependencies with unchanged versions are omitted.

|Dependency|Name|Version|
|-----|-----|-----|
|org.glassfish.jersey.*|Jersey|2.21.0|
|org.assertj:assertj-core|AssertJ|3.27.7|
|io.netty:netty-*|Netty|4.1.130.Final|
|commons-io:commons-io|Commons IO|2.21.0|
|org.controlsfx:controlsfx|Controls FX|11.2.3|
|io.netty:netty-tcnative-*|TCNative|2.0.74.Final|
|org.apache.activemq:artemis-*|Artemis|2.44.0|
|org.apache.shiro:shiro-core|Shiro|2.1.0|
|com.azure:azure-identity|Azure Identity|1.18.1|
|org.apache.commons:commons-lang3|Commons Lang3|3.19.0|

## Corda Enterprise Edition 4.12.8 release notes

Corda Enterprise Edition 4.12.8 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

- Fixed an issue where the Transaction Builder was ignoring a missing class name with dots in the NoClassDefFoundError. Class names in this class can now be handled using either dots or slashes. <!-- ENT-14431 -->
- A number of dependencies have been upgraded; see [Third-party components upgrade]({{< relref "#third-party-components-upgrade" >}}) below. <!-- ENT-13054  - -->
- Fixed an issue with attachment handling by TransactionBuilder when searching for a missing class. This is now done as follows: <!-- ENT-14451 -->
  - Attachment lookup prioritization: TransactionBuilder now searches installed CorDapps first, falling back to the database only when needed. Only JDK 17–compatible attachments are considered. Legacy CorDapps never use database fallback.
  - Deterministic selection: Depending on the attachment type, attachments are now sorted by version (descending), ID (ascending), or insertion date (descending), ensuring consistent and predictable attachment resolution across nodes.
  For more information, see [How attachments are resolved]({{< relref "get-started/tutorials/supplementary-tutorials/tutorial-attachments.md#how-attachments-are-resolved" >}}).
- A regression was discovered in quasar 0.9.1_r3 which is used in 4.12.6 and 4.12.7. This has now been resolved. If you were previously considering upgrading to 4.12.6 or 4.12.7, then please instead upgrade to 4.12.8 where quasar 0.9.2_r3 is used. <!-- ENT-14477 -->
- The notary health check contract CorDapp is now signed by the R3 production key. Previously it was signed by the R3 developer key.

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Enterprise Edition 4.12.8. Dependencies with unchanged versions are omitted.

| Dependency                                           | 4.12.8 Enterprise |
|------------------------------------------------------|-------------------|
| co.paralleluniverse:quasar-core                      | 0.9.2_r3          |
| com.github.docker-java:docker-java                   | 3.6.0             |
| com.github.docker-java:docker-java-transport-httpclient5 | 3.6.0         |
| org.bouncycastle:*                                   | 2.73.9            |
| com.nimbusds:oauth2-oidc-sdk                         | 8.36.2            |
| com.nimbusds:nimbus-jose-jwt                         | 10.0.2            |
| org.apache.zookeeper:zookeeper                       | 3.9.4             |

## Corda Enterprise Edition 4.12.7 release notes

Corda Enterprise Edition 4.12.7 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

- The Corda [Network Builder]({{< relref "network-builder.md" >}}) now correctly deploys a Corda network via CLI in both Docker and Azure environments.
- Netty has been upgraded to 4.1.127.Final due to a vulnerability.

### Third-party components upgrade

The following table lists the dependency version changes between 4.12.6 and 4.12.7 Enterprise Editions. Dependencies with unchanged versions
are omitted.

Dependency                           | Name         | 4.12.6 Enterprise    | 4.12.7 Enterprise
-------------------------------------|--------------|----------------------|-------------------
io.netty:\*                          | Netty        | 4.1.122.Final        | 4.1.127.Final

## Corda Enterprise Edition 4.12.6 release notes

Corda Enterprise Edition 4.12.6 is a patch release of Corda Enterprise Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

- On extremely rare occasions, a message may get stuck in Artemis. This issue has been reported to the Artemis team. As a workaround, Corda now automatically detects when this happens and resends the message. <!-- ENT-12803 -->
- Previously, the wrong legacy [attachment]({{< relref "get-started/tutorials/supplementary-tutorials/tutorial-attachments.md" >}}) was being selected when searching for a missing class. Now, the legacy attachment JARs for any missing class must also be present in the `legacy-contracts` folder.

  In more detail: previously, the attachment storage table was searched for an attachment containing the missing class. The only check performed was to make sure this attachment was not also in the `cordapps` folder. If it was not in the `cordapps` folder, it was assumed it was a legacy attachment. But this ignores the fact that there could be multiple JDK17 attachments in the database (the same CorDapp but different versions), with only the latest one in the `cordapps` folder.

  Now, the attachments table is checked but filtered against the contents of the `legacy-contracts` folder. <!-- ENT-12595 -->

- `newrelic-api.jar` is no longer bundled within `corda.jar`. New Relic functionality is unchanged: if the New Relic library is present on the classpath and properly configured, metrics will still be reported as before. <!-- ENT-14070 -->

-  Previously, the flow *[recoverAllFinalityFlows]({{< relref "finality-flow-recovery.md" >}})* did not treat inactive flows as active. This behavior has been corrected. <!-- ENT-13814 -->

### Third-party components upgrade

The following table lists the dependency version changes between 4.12.5 and 4.12.6 Enterprise Editions. Dependencies with unchanged versions
are omitted.

 Dependency                          | Name         | 4.12.5 Enterprise    |  4.12.6 Enterprise
-------------------------------------|--------------|----------------------|---------------
org.apache.activemq:\*               | Artemis      |  2.36.0              |   2.42.0
commons-beanutils:commons-beanutils  | beanutils    |  1.9.4               |   1.11.0
org.apache.curator:\*                | Curator      |  5.6.0               |   5.9.0
com.github.docker-java:docker-java   | docker Java  |  3.2.5               |   3.5.3
org.apache.logging.log4j:\*          | Log4j        |  2.23.0              |   2.24.3
io.netty:\*                          | Netty        |  4.1.115.Final       |   4.1.122.Final
co.paralleluniverse:quasar           | Quasar       |  0.9.0_r3            |   0.9.1_r3
org.apache.shiro:\*                  | Shiro        |  1.10.0              |   1.13.0

## Corda Enterprise Edition 4.12.5 release notes

Corda Enterprise Edition 4.12.5 is a patch release of Corda Enterprise Edition focused on resolving issues.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

- In Corda 4.11 and earlier, when a node verified [contracts]({{< relref "cordapps/api-contracts.md" >}}), they were all verified within the Corda node process. This meant that any custom command line attributes defined on the node process via the capsule would be visible to contract verification; for example, system properties. In Corda 4.12, the 4.12 contracts are still verified in the Corda node process, but legacy (that is, 4.11 and earlier) contracts are now verified in the new external verifier process. This external verifier is a separate process, so it does not receive the custom command line attributes set on the Corda node process. To rectify this, a new configuration field has been defined to allow custom command line attributes to be passed to the external verifier process. This new configuration field is `custom.externalVerifierJvmArgs`.

  For more information, see the `custom` configuration field in [Configuration fields]({{< relref "node/setup/corda-configuration-fields.md#custom" >}}).

## Corda Enterprise Edition 4.12.4 release notes

Corda Enterprise Edition 4.12.4 is a patch release of Corda Enterprise Edition focused on upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Log4j has been downgraded from version 2.23.1 to 2.23.0 to avoid a defect in Log4j that could cause excessive messages to be written to the log file. This will be updated to a later version when a fixed Log4j is available.

### Third-party components upgrade

The following table lists the dependency version changes between 4.12.3 and 4.12.4 Enterprise Editions:

| Dependency                   | Name                | Version 4.12.3 Enterprise   | Version 4.12.4 Enterprise      |
|------------------------------|---------------------|-----------------------------|--------------------------------|
| io.netty:netty-buffer <br> io.netty:netty-codec* <br> io.netty:netty-common <br> io.netty:netty-handler* <br> io.netty:netty-resolver <br> io.netty:netty-transport* | Netty               | 4.1.109.Final         | 4.1.115.Final             |
| org.apache.logging.log4j:*   | Apache                | 2.23.1           | 2.23.0          |

## Corda Enterprise Edition 4.12.3 release notes

Corda Enterprise Edition 4.12.3 is a patch release of Corda Enterprise Edition focused on resolving issues.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* Fixed an issue where CorDapp builds may fail to build with the error `java.lang.NoSuchFieldError: id_ml_dsa_44`. This issue arose from a version mismatch in Bouncy Castle libraries. A new LTS version of Bouncy Castle introduced this field, and it was being picked up due to version ranges specified in the Bouncy Castle dependencies. The issue has now been resolved by locking the Bouncy Castle dependencies to a specific version within Corda.

* A `ClassNotFound` error, causing transaction verification to fail, does no longer occur when deserializing commands from a legacy transaction in the external verifier. This would sometimes happen because the class loader used during deserialization did not include any CorDapps and the missing class could not be auto-constructed. In cases where it did work, it was only because Corda managed to construct the missing class. This issue has now been resolved by ensuring that CorDapp classes are available during deserialization. Additionally, the external verifier's ability to auto-construct missing classes has been disabled.

* Transactions with the in-flight transaction state, introduced in Corda version 4.11 to support transaction recovery, are no longer included when the Ledger Graph CorDapp builds a transaction graph. Instead, the CorDapp now ignores any transactions with an in-flight status.

* The notary health check client tool now starts without any issues.

* The Transaction Validator Utility (TVU) with a provided reverification file accurately reports the number of discovered transactions, even when the provided reverification file includes blank lines.

## Corda Enterprise Edition 4.12.2 release notes

Corda Enterprise Edition 4.12.2 is a patch release of Corda Enterprise Edition focused on resolving issues.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Transaction Validator Utility updates

The following section describes the updated requirements for running the Transaction Validator Utility (TVU) and Corda 4.12 nodes. It clarifies and enhances the previous documentation. The current patch release documentation has been updated to reflect the following:

- **Legacy contracts directory:** The legacy contracts directory is no longer required when running the TVU or when running 4.12 nodes, provided all nodes on the network are version 4.12 nodes.
- **4.12 environment requirement:** You must run the TVU in a 4.12 environment (excluding the database). Specifically, the `cordapps` directory must contain only 4.12-compatible CorDapps. See point 1 below.
- **Purpose of legacy contracts directory:** The legacy contracts directory is now only needed for enabling 4.12 nodes to build transactions that include legacy contracts. This is only applicable in a mixed network of 4.12 nodes and pre-4.12 nodes.
- **Legacy JARs directory:** You may need to include a `legacy-jars` directory when running both the TVU and the node. See point 4 below for further details.

The purpose of the TVU is to mimic what a 4.12 node would do when verifying a legacy transaction, and report any errors found.

1. You must run the TVU in a 4.12 node directory, using the 4.11 database to be validated (or a database upgraded to 4.11). Ensure that the CorDapps directory contains 4.12 CorDapps, and include any pre-4.12 dependencies in the `legacy-jars` directory if required by existing contract attachments on the ledger (see point 4 below). Note that the `legacy-contracts` directory is not necessary.
2. If your network includes a mix of 4.12 nodes and pre-4.12 nodes, each 4.12 node must have a `legacy-contracts` directory containing pre-4.12 contract CorDapps. This allows 4.12 nodes to build transactions that include pre-4.12 contracts, enabling interoperability with pre-4.12 nodes. In this scenario, you may also need a `legacy-jars` directory - see point 4 below.
3. If your network consists solely of upgraded 4.12 nodes, there is no need for the `legacy-contracts` directory. The 4.12 nodes will create transactions without legacy contracts, which is fine as there are no pre-4.12 nodes in the network. In this scenario, since the ledger already contains pre-4.12 transactions, you may still need a `legacy-jars` directory - see point 4 below.
4. Pre-4.12 transactions are verified in an external verifier process when encountered. This process does not, by default, include all third-party libraries that shipped with Corda 4.11 and earlier, nor does it have the `drivers` directory on the classpath. If your contracts in the ledger attachments depend on such third-party libraries or any contents from the `drivers` directory in Corda 4.11 or earlier, you can place the necessary JAR files in a directory called `legacy-jars` within the node directory. Any JARs in this directory will be added to the classpath of the external verifier. The TVU will assist you in identifying and verifying the resolution of such issues.

### Fixed issues

* There is no need for the external verifier to use the `legacy-contracts` folder anymore. The external verifier verifies pre-4.12 transactions and now solely uses the database to retrieve the contract attachments.
* An open telemetry span has been added around the Send to Multiple Parties and Receive from Multiple Parties operations.
* Previously, the transaction builder would log any failed verification attempts when trying to add missing dependencies. Now, these failed attempts are no longer logged if they occur while determining the missing dependencies.
* This release contains AMQP serialisation performance improvements.
* It is now possible to create two nodes whose X.500 names have the same Organisation (O) field value but different Organisation Unit (OU) values when using the driver DSL for testing.
* There is no longer a memory leak when creating a series of mock networks for testing purposes.
* The transaction builder no longer attaches legacy attachments to a transaction if the minimum platform version is 140 (i.e., 4.12).
* If the expected subject name does not match the actual subject name and the Float disconnects, a warning is logged.
* The TVU now includes the CorDapps class loader when deserializing output states as part of its deserialization test. Additionally, the TVU now also includes the same set of add-opens options as the node.
* The TVU is no longer writing the JDK17 attachments to the database when verifying transactions.
* A memory leak in the TVU has been resolved.
* A null pointer exception from the TVU (when resolving some parent paths) has been resolved.
* The TVU is no longer raising an exception when outputting a JSON representation of another exception.
* The TVU now parses configuration files in the same way as the node.
* A new `legacy-jars` directory has been introduced to improve backward compatibility with earlier versions of Corda. See the description above and the upgrade guide for details.
* Contract JAR signing key rotation of R3-provided CorDapps is included in this patch release.

### Known issues

* The Finance Contracts CorDapp was inadvertently embedded in the Corda Enterprise 4.12 node JAR, causing issues with various tests and potentially affecting anyone using these contracts in transactions. If you are using the Finance CorDapp, R3 strongly recommends upgrading to this patch release, preferably before going live on version 4.12.

### Third party components upgrade

The following table lists the dependency version changes between 4.12.1 and 4.12.2 Enterprise Editions:

| Dependency                                     | Name                   | Version 4.12.1 Enterprise   | Version 4.12.2 Enterprise      |
|------------------------------------------------|------------------------|-----------------------------|--------------------------------|
| org.eclipse.jetty:*                            | Jetty                  | 12.0.7                      | 12.0.14                        |
| commons-io:commons-io                          | commons IO             | 2.7                         | 2.17.0                         |
| org.apache.commons:commons-configuration2      | commonsConfiguration2  | 2.10.1                      | 2.11.0                         |
| org.apache.sshd:sshd-common                    | sshd                   | 2.12.1                      | 2.13.2                         |
| org.apache.zookeeper:*                         | Zookeeper              | 3.8.3                       |  3.8.4                         |

## Corda Enterprise Edition 4.12.1 release notes

Corda Enterprise Edition 4.12.1 is a patch release of Corda Enterprise Edition focused on resolving issues.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 or below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Fixed issues

* `ReceiveFinalityFlow` was returning a transaction that was missing the notary signature. This has now been fixed. The returned transaction now includes the notary signature.
* `ReceiveTransactionFlow` was checking that the network parameters on the transaction existed before `ResolveTransactionFlow` was executed.
    This could cause a problem in certain scenarios; for example, when sending a top-level transaction to a new node in a migrated network, as the old network parameters would not exist on this new node. This has now been fixed.
* When resolving a party, in some code paths, `wellKnownPartyFromAnonymous` did not consider notaries from network parameters when trying to resolve an X.500 name. This scenario could occur when introducing a new node to a newly-migrated network as the new node would not have the old notary in its network map. This has now been fixed. Notaries from network parameters are now considered in the check.

## Corda Enterprise Edition 4.12 release notes

The Corda Enterprise Edition 4.12 release introduces upgrades to the Java and Kotlin versions, along with associated upgrade support. Apart from the features supporting the Java and Kotlin upgrade, no other major new features have been introduced. In this release, Java has been upgraded to Java 17 from Java 8 and Kotlin has been upgraded to Kotlin 1.9.20 from 1.2.71.

When a CorDapp(s) and a node are successfully upgraded to 4.12, you are able to seamlessly interoperate 4.12 and 4.11 (or earlier) nodes on the same network, including the existing transactions on the ledger.

Supporting new Java and Kotlin versions is a major feature, as we must also handle legacy contracts from existing backchains. The upgraded Java and Kotlin versions also have implications for CorDapp developers. Simply replacing the Corda JAR without introducing other changes is not possible.

### Upgrade recommendation

{{< important >}}
When upgrading a node to Corda 4.12, it is extremely important that you run the Transaction Validator Utility on your node database to verify that the transactions in the old node are compatible with 4.12 nodes.

To ensure compatibility of the transactions, you must also run the Transaction Validator Utility on any older nodes that are not being upgraded and will likely interact with any upgraded nodes.

For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "../enterprise/_index.md" >}}) as soon as possible. The latest Corda Enterprise release notes are on this page, and for the latest upgrade guide, refer to [Corda Enterprise Edition 4.11 to 4.12 upgrade guide]({{< relref "upgrade-guide.md" >}}).

The steps from this guide only work for direct upgrades from Corda 4.11 to 4.12. If you have any nodes on versions 4.10 and below, you must upgrade them to 4.11 first. To do that, consult the relevant release upgrade documentation.

### Platform version change

Corda 4.12 uses platform version 140.

For more information about platform versions, see [Versioning]({{< relref "cordapps/versioning.md" >}}).

### New features, enhancements and restrictions

#### Java and Kotlin upgrade

Corda 4.12 requires Java 17 and Kotlin 1.9.20. This means that you must recompile any legacy CorDapps written for 4.11 or earlier to work with Java 17 and Kotlin 1.9.20 to be compatible with Corda 4.12. These upgrades enhance the supportability and security of Corda.

#### Java 17 compatible releases of Corda SDKs

The base Corda package includes several SDKs and libraries. These SDKs and libraries are compatible with Java 17 and Kotlin 1.9.20:

| SDK/library               | Java 17 compatible release    |
|---------------------------|-------------------------------|
| corda-shell               | 4.12                          |
| r3-libs                   | 1.4                           |
| confidential-identities   | 1.2                           |
| accounts                  | 1.1                           |
| token-sdk                 | 1.3                           |
| reissue-cordapp           | 1.1                           |
| archiving                 | 1.2                           |
| ledger-graph              | 1.3                           |
| r3-tools                  | 4.12                          |

#### Collaborative Recovery removed

The Collaborative Recovery solution, along with the associated CorDapps (LedgerSync and LedgerRecover), is deprecated, and has been removed in Corda 4.12. You are now advised to use the new recovery tools introduced in version 4.11, as described in the [Corda Enterprise Edition 4.11 release notes]({{< relref "../../4.11/enterprise/release-notes-enterprise.md#corda-enterprise-edition-411-release-notes-1" >}}).

#### Transaction Validator Utility

Corda 4.12 introduces the Transaction Validator Utility (TVU), a tool that validates transactions committed to the database to avoid post-migration errors when upgrading to Corda 4.12. For more information, see [Transaction Validator Utility]({{< relref "node/operating/tvu/_index.md" >}}).

#### Support for signature constraints and AlwaysAcceptAttachmentConstraint only

Only CorDapps using signature constraints and AlwaysAcceptAttachmentConstraint are supported in Corda 4.12; hash constraints are not supported. Using signature constraints has been recommended in previous releases of Corda as it eases the CorDapp upgrade process. If you have any 4.11 CorDapps using hash constraints, you must migrate them to signature constraints on 4.11 before upgrading to 4.12. If you have 4.11 CorDapps using AlwaysAcceptAttachmentConstraint then these CorDapps can continue to use AlwaysAcceptAttachmentConstraint in 4.12.

#### Corda 4.11 and 4.12 CorDapps must be signed by the same set of keys

Once you have recompiled your 4.12 CorDapps for Java 17 and Kotlin 1.9.20, you must sign them using the same set of keys used by the 4.11 CorDapp.

#### Explicit contract upgrade is not supported

Explicit contract upgrade is not supported in Corda 4.12.

#### `toLedgerTransaction.verify` does not work for legacy transactions

You must review your CorDapps and check for any making the following calls:
* `SignedTransaction.toLedgerTransaction().verify()`
* `WireTransaction.toLedgerTransaction().verify()`
* `TransactionBuilder.toLedgerTransaction().verify()`

CorDapps that make the above calls will not work for legacy transactions. To make those CorDapps compatible, change them to `SignedTransaction.verify()`.

#### Corda node explorer not supported on Java 17

The node explorer has not been converted to use Java 17 and is not provided in the release packs. If you wish to use a node explorer, the only current option is to use a 4.11 node explorer and use it to connect to a 4.12 node.

#### Samples Kotlin and Java support

The following two public repositories provide various CorDapp samples (branch: release/4.12):
* [Samples Kotlin repository](https://github.com/corda/samples-kotlin/tree/release/4.12)
* [Samples Java repository](https://github.com/corda/samples-java/tree/release/4.12)

Most samples have been converted over to Java 17, Kotlin 1.9.20, and Gradle 7.6.4.

The samples have been written to work with Corda Open Source. To convert a sample to work with Corda Enterprise, then at a minimum you need to point to a repository where your enterprise artifacts are installed. Also, the artifact group name for ENT (`com.r3`) must be different from OS `(net.corda`). For example, switch `net.corda:corda-node-driver:4.12` (Corda OS) to `com.r3.corda:corda-node-driver:4.12` (Corda ENT).

The following dependencies have been used in samples and can be switched from Corda OS to Corda Enterprise:
* corda
* corda-confidential-identities
* corda-core-test-utils
* corda-finance-workflows
* corda-jackson
* corda-node
* corda-node-api
* corda-node-driver
* corda-rpc
* corda-shell
* corda-test-utils
* corda-testserver-impl

The samples listed below have been converted to and tested with Java 17 and Kotlin 1.9.20:

| CorDapp type       | CorDapp                              |
|--------------------|--------------------------------------|
| Accounts           | obligation-accounts                  |
|                    | sharestatewithaccount                |
|                    | supplychain                          |
|                    | worldcupticketbooking                |
| Advanced           | duediligence-cordapp                 |
|                    | negotiation-cordapp                  |
|                    | obligation-cordapp                   |
|                    | superyacht-cordapp                   |
|                    | syndicated-lending                   |
| Basic              | cordapp-example                      |
|                    | flow-database-access                 |
|                    | flow-http-access                     |
|                    | opentelemetry-cordapp-example        |
|                    | ping-pong                            |
|                    | tutorial-applestamp                  |
|                    | tutorial-jarsigning                  |
|                    | tutorial-networkbootrstrapper        |
| Features           | attachment-blacklist                 |
|                    | attachment-sendfile                  |
|                    | confidentialIdentity-whistleblower   |
|                    | contractsdk-recordplayers            |
|                    | cordaService-autopayroll             |
|                    | customlogging-yocordapp              |
|                    | customquery-carinsurance             |
|                    | dockerform-yocordapp                 |
|                    | encumbrance-avatar                   |
|                    | multioutput-transaction              |
|                    | notarychange-iou                     |
|                    | observableStates-tradereporting      |
|                    | oracle-primenumber                   |
|                    | postgres-cordapp                     |
|                    | queryableState-carinsurance          |
|                    | referenceStates-sanctionsBody        |
|                    | schedulableState-heartbeat           |
|                    | state-reissuance                     |
| Tokens             | bikemarket                           |
|                    | dollartohousetoken                   |
|                    | fungiblehousetoken                   |
|                    | stockpaydividend                     |
|                    | tokentofriend                        |

#### Kotlin and Java CorDapp templates

The following Kotlin and Java CorDapp templates have been converted to Java 17, Kotlin 1.9.20, and Gradle 7.6.4. They have been written to work with Corda Open Source Edition (branch: release/4.12):
* [Kotlin CorDapp template](https://github.com/corda/cordapp-template-kotlin/tree/release/4.12)
* [Java CorDapp template](https://github.com/corda/cordapp-template-java/tree/release/4.12)

#### No optional gateway plugins release pack

The optional gateway plugins release pack contains the flow and node management plugins used by the CENM gateway service. These plugins provide GUI-based flow and node management functionality. Since CENM has not yet been converted to use Java 17, these plugins are not included in the 4.12 release. Once CENM and plugins have been converted, they will be added in a future release. If you wish to use flow and node management functionality, you can obtain the plugins from the 4.11 `optional-gateway-plugins` release pack and use them with the CENM gateway service.

#### CorDapp using internal APIs or reflective access

If your CorDapp is using internal APIs or reflective access, then you may need to explicitly open the module on the command line. You can do this by adding one or more `–add-opens` options when starting Corda.

#### CENM compatibility

Except for exceptions stated in CENM release notes, this version of Corda is compatible with all currently released versions of CENM.

### Fixed issues

#### Thread.contextClassLoader set for resumed flow on node startup

Previously, if a flow was resuming on node startup, the thread context class loader was not set, potentially causing `ClassNotFound` issues for CorDapp classes. This has been fixed now.

### Known issues

#### Extra stack trace output when logging level is `TRACE`

If you start the node with log level set to trace via the command line option `--logging-level=TRACE`, then you will see some `Unable to format stack trace` outputs from Log4j caused by a bug in Artemis. These can be ignored and have no effect on node operation. They can be removed via a custom log4j.xml where trace output from the `org.apache.activemq.artemis.core.paging.cursor.impl.PageCursorProviderImpl` logger is removed.

#### Startup warnings from Log4j

At node startup with the default Log4j, the following message appears: `main WARN The use of package scanning to locate plugins is deprecated and will be removed in a future release.` This is a warning only and can be safely ignored. We are currently investigating alternatives.

#### `notaryhealthcheck-client` fails to start

The Corda 4.12 `notaryhealthcheck-client` fails to start. This will be fixed in a future patch release. As an alternative, you can use the `notaryhealthcheck-client` provided with the Corda 4.11 release.

#### Intermittent warning from Bouncy Castle when running `deployNodes`

When running the Gradle task `deployNodes`, you may occasionally see the following warning message:

```
exception in disposal thread: org/bouncycastle/util/dispose/DisposalDaemon$3
```

This is a warning message from the LTS version of Bouncy Castle we are currently using. There is no user impact and it is related to disposing of references with native code. This will be fixed in a future patch release.

### Third party component upgrades

The following table lists the dependency version changes between 4.11 and 4.12 Enterprise Editions:

| Dependency                                     | Name                   | Version 4.11 Enterprise   | Version 4.12 Enterprise  |
|------------------------------------------------|------------------------|---------------------------|------------------------- |
| com.google.guava:guava                         | Guava                  | 28.0-jre                  | 33.1.0-jre               |
| co.paralleluniverse:quasar-core	               | Quasar	                | 0.7.16_r3	                | 0.9.0_r3                 |
| org.bouncycastle	                             | Bouncy Castle	        | jdk18on:1.75	            | lts8on:2.73.6            |
| pro com.guardsquare:proguard-gradle	           | ProGuard	              | 6.1.1	                    | 7.3.1                    |
| org.yaml:snakeyaml	                           | SnakeYAML	            | 1.33	                    | 2.2                      |
| com.github.ben-manes.caffeine:caffeine         | Caffeine	              | 2.9.3	                    | 3.1.8                    |
| io.netty:netty-tcnative-boringssl-static	     | TC Native	            | 2.0.48.Final	            | 2.0.65.Final             |
| org.apache.commons:commons-configuration2      | Commons Configuration2	| 2.10.0	                  | 2.10.1                   |
| co.paralleluniverse:capsule	                   | Capsule	              | 1.0.3	                    | 1.0.4_r3                 |
| org.ow2.asm:asm	                               | ASM	                  | 7.1	                      | 9.5                      |
| org.apache.activemq:*	                         | Artemis	              | 2.19.1	                  | 2.32.0                   |
| com.fasterxml.jackson.*	                       | Jackson XML	          | 2.13.5	                  | 2.17.0                   |
| org.eclipse.jetty.ee10:jetty-ee10-*	           | Jetty	                | 9.4.53.v20231009	        | 12.0.7                   |
| org.glassfish.jersey.*	                       | Jersey	                | 2.25	                    | 3.1.6                    |
| javax.validation:validation-api	               | Validation	            | -	                        | 2.0.1.Final              |
| org.slf4j:*	Simpe                              | Log4J	                | 1.7.30	                  | 2.0.12                   |
| org.apache.logging.log4j:*	                   | Log4j	                | 2.17.1	                  | 2.23.1                   |
| com.squareup.okhttp3:okhttp	                   | OK HTTP	              | 3.14.9	                  | 4.12.0                   |
| io.netty:*	                                   | Netty                	| 4.1.77.Final	            | 4.1.109.Final            |
| org.apache.commons:commons-fileupload2-jakarta | File Upload	          | 1.4	                      | 2.0.0-M1                 |
| com.esotericsoftware:kryo	                     | Kryo	                  | 4.0.2	                    | 5.5.0                    |
| org.mockito:mockito-core	                     | Mockito	              | 2.28.2	                  | 5.5.0                    |
| org.mockito.kotlin:mockito-kotlin	             | Mockito for Kotlin	    | 1.6.0	                    | 5.2.1                    |
| org.jetbrains.dokka:dokka-gradle-plugin	       | Dokka for Gradle       | 0.10.1	                  | 1.8.20                   |
| net.i2p.crypto:eddsa	                         | EddSA	                | 0.3.0	                    | -                        |
| com.zaxxer:HikariCP	                           | Hikari	                | 3.3.1	                    | 5.1.0                    |
| org.iq80.snappy:snappy	                       | Snappy	                | 0.4	                      | 0.5                      |
| commons-io:commons-io	                         | Commons I/O	          | 2.6	                      | 2.7                      |
| org.javassist:javassist	                       | Java Assist	          | 3.27.0-GA	                | 3.29.2-GA                |
| org.jooq:joor	                                 | Joor	                  | -	                        | 0.9.15                   |
| org.apache.curator:*	                         | Apache Curator	        | 5.1.0	                    | 5.6.0                    |
| org.apache.zookeeper:zookeeper	               | Apache Zookeeper	      | -	                        | 3.8.3                    |
| org.apache.commons:commons-dbcp2	             | Apache Commons	        | -	                        | 2.12.0                   |
