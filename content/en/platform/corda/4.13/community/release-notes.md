---
title: Corda Open Source Edition 4.13 release notes
aliases:
- /head/release-notes.html
- /HEAD/release-notes.html
- /release-notes.html
date: '2024-06-04'
menu:
  corda-community-4-13:
    identifier: corda-community-4-13-release-notes
    parent: about-corda-landing-4-13-community
    weight: 10
    name: "Release notes"
tags:
- release
- community
- notes

---

# Corda Open Source Edition 4.13 release notes

## Corda Open Source Edition 4.13.6 release notes

Corda Open Source Edition 4.13.6 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
The Corda platform version is 151, the same as in 4.13.5. If you are upgrading from 4.13.4 or earlier, the platform version changes from 150 to 151, so you must drain the node of all flows before you upgrade. For details, see the upgrade recommendation in the Corda Open Source Edition 4.13.5 release notes below.
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

### Fixed issues

* Fixed the JDK vulnerability CVE-2026-114938 in the Corda Docker images. The vulnerability is in the JDK's HotSpot compiler and affects JDK 17.0.6 and later on x86-64 processors that support AVX-512 VBMI. The images previously used JDK 17.0.19 (Ubuntu image). They now use JDK 17.0.21.1, which fixes it. If you run Corda on your own JDK 17 installation, upgrade it to 17.0.21.1 or later.
* The Network Builder tool built its node and notary images on a Corda image that used JDK 17.0.18. It now uses an image with JDK 17.0.21.1, which fixes CVE-2026-114938.
* Fixed an issue where flows restored from a checkpoint, for example after a node restart or a retry by the flow hospital, failed with an `IndexOutOfBoundsException` when OpenTelemetry was enabled with `spanStartEndEventsEnabled` set to `true`.
* Fixed an issue where a flow restored from a checkpoint failed with a `NullPointerException`, and was kept in the flow hospital instead of resuming, if a telemetry component was enabled on the node after the checkpoint was written.
* The following vulnerabilities have been addressed: the High severity JDK vulnerability in the Docker images, and the Critical vulnerabilities in dependencies. Other high, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability   | Severity | Component           | Fixed in     |
|-----------------|----------|---------------------|--------------|
| CVE-2026-114938 | High     | JDK (Docker images) | 17.0.21.1    |
| CVE-2026-110879 | Critical | Jackson             | 2.21.8       |
| CVE-2026-116539 | Critical | TCNative            | 2.0.84.Final |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Open Source 4.13.6. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.13.5 Open Source | 4.13.6 Open Source |
| ---------- | ---- | ------------------ | ------------------ |
| org.ow2.asm:asm | ASM | 9.5 | 9.11 |
| com.google.guava:guava | Guava | 33.1.0-jre | 33.7.2-jre |
| com.fasterxml.jackson.\* | Jackson | 2.21.7 | 2.21.8 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.38 | 12.0.39 |
| org.objenesis:objenesis | Objenesis | 3.3 (transitive) | 3.6 |
| io.opentelemetry:\* | OpenTelemetry | 1.63.0 | 1.67.0 |
| io.netty:netty-tcnative-\* | TCNative | 2.0.74.Final | 2.0.84.Final |

## Corda Open Source Edition 4.13.5 release notes

Corda Open Source Edition 4.13.5 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

{{< important >}}
**The Corda platform version has changed from 150 to 151 in this patch release. You must drain the node of all flows before you upgrade to Corda Open Source Edition 4.13.5.**

The platform version has changed because the Quasar fix in this release changes the flow stack format. Checkpoints created by an earlier version of Corda are not compatible with 4.13.5, and the node rejects them on startup.

Before you apply this patch release, make sure there are no running, paused, or hospitalized flows on the node. Allow any remaining flows to complete, or safely kill them, before you upgrade. For more information, see [Draining mode]({{< relref "key-concepts-node.md#draining-mode" >}}).
{{< /important >}}

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

### Fixed issues

* Fixed an issue where the node scheduler could stop scheduling flows after a temporary failure to read scheduled states from the database. The scheduler now logs the error and retries after a short delay.
* Fixed an issue where `CashPaymentFlow` ignored the `anonymous` parameter when sending change back to the payer. Change is now sent to the well-known identity when `anonymous` is `false`.
* Restored the `sum` extension function for `Iterable<BigDecimal>` in `net.corda.core.internal`, so that contracts built against Corda 4.11 that use it continue to work.
* Upgraded Quasar to 0.9.3_r3 to fix a stack frame corruption issue that could occur when checkpointing flows. This changes the flow stack format, so the Corda platform version is now 151 (previously 150). See the important note in the upgrade recommendation.
* The following Critical vulnerabilities in dependencies have been addressed. High, medium and low severity CVEs have also been addressed but are not listed here.

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-57822 | Artemis   |
| CVE-2026-57967 | Artemis   |
| CVE-2026-49364 | Artemis   |
| CVE-2026-75595 | Netty     |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Open Source 4.13.5. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.13.4 Open Source | 4.13.5 Open Source |
| ---------- | ---- | ------------------ | ------------------ |
| org.apache.activemq:artemis-\* | Artemis | 2.55.0 | 2.57.0 |
| org.bouncycastle:\*-lts8on | Bouncy Castle | 2.73.12 | 2.73.13 |
| com.fasterxml.jackson.\* | Jackson | 2.21.5 | 2.21.7 |
| org.eclipse.jetty.ee10:jetty-ee10-\* | Jetty | 12.0.36 | 12.0.38 |
| io.netty:netty-\* | Netty | 4.1.136.Final | 4.1.138.Final |
| org.apache.qpid:proton-j | Proton-J | 0.34.1 | 0.35.0 |
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.18 | 1.3.7 |
| io.micrometer:micrometer-core | Micrometer | 1.16.6 | 1.17.1 |

## Corda Open Source Edition 4.13.4 release notes

{{< note >}}
Corda Open Source Edition 4.13.4 is no longer available for download. Use [Corda Open Source Edition 4.13.5](#corda-open-source-edition-4135-release-notes) or later, which includes all the fixes and dependency upgrades in 4.13.4.
{{< /note >}}

Corda Open Source Edition 4.13.4 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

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

This table shows the updates in dependency versions for Corda Open Source 4.13.4. Dependencies with unchanged versions are omitted.

| Dependency | Name | 4.13.3 Open Source | 4.13.4 Open Source |
| ---------- | ---- | ------------------ | ------------------ |
| org.apache.activemq:artemis-\* | Artemis | 2.52.0 | 2.55.0 |
| org.bouncycastle:\*-lts8on | Bouncy Castle | 2.73.9 | 2.73.12 |
| com.fasterxml.jackson.\* | Jackson | 2.18.6 | 2.21.5 |
| com.fasterxml.jackson.module:jackson-module-kotlin | Jackson for Kotlin | 2.17.0 | 2.19.4 |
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
| org.apache.commons:commons-configuration2 | Commons Configuration2 | 2.13.0 (transitive) | 2.15.0 |
| io.projectreactor.netty:reactor-netty-http | Reactor Netty | 1.2.10 (transitive) | 1.2.18 |
| io.micrometer:micrometer-core | Micrometer | 1.16.5 (transitive) | 1.16.6 |

## Corda Open Source Edition 4.13.3 release notes

Corda Open Source Edition 4.13.3 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

### Fixed issues

* The following vulnerabilities in dependencies have been addressed:

| Vulnerability  | Component |
|----------------|-----------|
| CVE-2026-33870 | Netty     |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Open Source 4.13.3. Dependencies with unchanged versions are omitted.

| Dependency                          | Name    | Version |
|-------------------------------------|---------|--------|
| io.netty:netty-*                    | Netty   | 4.1.132.Final       |

## Corda Open Source Edition 4.13.2 release notes

Corda Open Source Edition 4.13.2 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

### Fixed issues

* Improved error reporting in RPCClientProxyHandler, for example when the user does not have sufficient permissions to perform an operation.
* The following vulnerabilities in dependencies have been addressed:

| Vulnerability   | Component |
|-----------------|----------|
| CVE-2026-27446  | Artemis  |
| CVE-2026-1605   | Jetty    |
| CVE-2025-11143  | Jetty    |
| CWE-770| Jackson |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Open Source 4.13.2. Dependencies with unchanged versions are omitted.

| Dependency                          | Name           | Version       |
|-------------------------------------|----------------|---------------|
| com.fasterxml.jackson..*            | Jackson        | 2.18.6        |
| org.apache.activemq:artemis-*       | Artemis        | 2.52.0        |
| org.eclipse.jetty.ee10:jetty-ee10-* | Jetty          | 2.25.3        |

## Corda Open Source Edition 4.13.1 release notes

Corda Open Source Edition 4.13.1 is a patch release of Corda Open Source Edition focused on resolving issues and upgrading dependencies to address security updates.

### Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

### Fixed issues

* Improved error reporting in RPCClientProxyHandler, for example when the user does not have sufficient permissions to perform an operation.
* The following vulnerabilities in dependencies have been addressed:

| Vulnerability   | Component |
|-----------------|----------|
| CVE-2026-27446  | Artemis  |
| CVE-2026-1605   | Jetty    |
| CVE-2025-11143  | Jetty    |
| CWE-770| Jackson |

### Third-party components upgrade

This table shows the updates in dependency versions for Corda Open Source 4.13.1. Dependencies with unchanged versions are omitted.

| Dependency                          | Name           | Version       |
|-------------------------------------|----------------|---------------|
| com.fasterxml.jackson..*            | Jackson        | 2.18.6        |
| org.apache.activemq:artemis-*       | Artemis        | 2.52.0        |
| org.eclipse.jetty.ee10:jetty-ee10-* | Jetty          | 2.25.3        |

## Corda Open Source Edition 4.13 release notes

The Corda Open Source Edition 4.13 release introduces new functionality and third-party component upgrades.

## Upgrade recommendation

As a developer or node operator, you should upgrade to the [latest released version of Corda]({{< relref "_index.md" >}}) as soon as possible. The latest Corda Open Source release notes are on this page, and for the latest upgrade guide, refer to [Upgrading CorDapps to newer platform versions]({{< relref "app-upgrade-notes.md" >}}) and [Upgrading your node]({{< relref "node-upgrade-notes.md" >}}).

## Platform version change

Corda 4.13 uses platform version 150.

For more information about platform versions, see [Versioning]({{< relref "versioning.md" >}}).

## New features, enhancements and restrictions

### Notary change flow

The transaction hierarchy, [FinalityFlow]({{< relref "api-flows.md#finalityflow" >}}), and NotaryChangeFlow have been generalized so that they can be used with NotaryChange transactions as well as with WireTransaction.

### RPC thread pool

The RPC clients ([CordaRPCClient](../../../../../../../en/api-ref/corda/4.13/community/javadoc/net/corda/client/rpc/CordaRPCClient.html), [RPCClient](../../../../../../../en/api-ref/corda/4.13/community/javadoc/net/corda/client/rpc/internal/RPCClient.html), and [MultiRPCClient](../../../../../../../en/api-ref/corda/4.13/community/javadoc/net/corda/client/rpc/ext/MultiRPCClient.html)) can now be configured to use Artemis global thread pools by setting their `useGlobalThreadPools` Boolean parameter to true. This allows multiple connections to share a bounded set of scheduler and worker threads, rather than creating dedicated pools per client.

(For Kotlin Docs, see [CordaRPCClient](../../../../../../../en/api-ref/corda/4.13/community/kotlin/docs/net.corda.client.rpc/-corda-r-p-c-client/index.html), [RPCClient](../../../../../../../en/api-ref/corda/4.13/community/kotlin/docs/net.corda.client.rpc.internal/-r-p-c-client/index.html), and [MultiRPCClient](../../../../../../../en/api-ref/corda/4.13/community/kotlin/docs/net.corda.client.rpc.ext/-multi-r-p-c-client/index.html).

## Third-party component upgrades

The following table lists the dependency version changes for 4.13 Open Source Editions:

| Dependency                                      | Name                    | New Version   |
|-------------------------------------------------|-------------------------|---------------|
| org.apache.activemq:*                           | Apache ActiveMQ Artemis | 2.44.0        |
| com.azure:azure-identity:*                      | Azure Identity          | 1.18.1        |
| org.apache.commons:commons-lang3                | Commons Lang            | 3.19.0        |
| org.glassfish.jersey.*                          | Jersey                  | 3.1.11        |
| org.apache.logging.log4j:*                      | Log4j                   | 2.25.1        |
| io.netty:*                                      | Netty                   | 4.1.128.Final |
| io.netty:netty-tcnative-boringssl-static        | Netty TCNative          | 2.0.74.Final  |
| org.apache.qpid:proton-j                        | ProtonJ                 | 0.34.1        |

