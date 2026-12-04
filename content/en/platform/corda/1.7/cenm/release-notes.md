---
date: '2023-09-12'
menu:
  cenm-1-7:
    identifier: cenm-1-7-release-notes
    parent: cenm-1-7-cenm-releases
    weight: 80
    name: Release notes
tags:
- cenm
- release
- notes
title: Corda Enterprise Network Manager 1.7 release notes
---

# Corda Enterprise Network Manager 1.7 release notes

{{< important >}}
The CENM 1.7.x releases upgrade the version of Java used to Java 17. This means to use CENM you must install Java 17. See below for details.
{{</ important >}}

## Corda Enterprise Network Manager 1.7.3 release notes

Corda Enterprise Network Manager 1.7.3 is a patch release focused on resolving issues and upgrading dependencies to address security updates.

{{< important >}}
**CENM 1.7.3 fixes the Java4Shell vulnerability, CVE-2026-114938.** The CENM Docker images now use Azul Zulu JDK 17.0.21.1, which contains the fix. If you run CENM from the distribution files on your own JDK 17 installation, CENM uses that JDK. To fix the vulnerability, upgrade it to JDK 17.0.21.1 or later.
{{</ important >}}

### Fixed issues

* Fixed the JDK vulnerability CVE-2026-114938, known as Java4Shell, in the CENM Docker images.
  * The vulnerability is in the JDK's HotSpot compiler. It affects JDK 17.0.6 and later, on x86-64 processors that support AVX-512 VBMI, such as Intel Ice Lake or AMD Zen 4 and later. Arm64 processors are not affected.
  * The CENM 1.7.2 images used JDK 17.0.17. The CENM 1.7.3 images use Azul Zulu JDK 17.0.21.1, which fixes it.
  * The fix applies to all CENM Docker images.
  * If you run CENM on your own JDK 17 installation, upgrade it to 17.0.21.1 or later.
* The CENM Docker images also include the fixes for the JDK vulnerabilities CVE-2026-91403 and CVE-2026-114820. These concern compromised eMudhra certificate authorities, and Oracle fixed them in October 2026, outside its regular schedule. JDK 17.0.21.1:
  * Blocks the affected eMudhra intermediate CA certificates.
  * Removes the `comodoaaaca`, `emsigneccrootcag3`, `emsignrootcag1` and `emsignrootcag2` root certificates from the JDK trust store.
* Fixed an issue where signing with a Utimaco HSM failed with the error `B90C0103` when the key did not exist and newer Utimaco CryptoServer JCE drivers were used, such as 6.3.0. CENM now reports the missing key. Utimaco errors with an unrecognized error code are now reported with the hexadecimal code. <!-- ENT-12186 -->
* The Utimaco HSM key store configuration of the [Signing Service]({{< relref "signing-service.md#utimaco-hsm-signing-key-example" >}}) and the [PKI Tool]({{< relref "config-pki-tool-parameters.md#utimaco-hsm-key-store-configuration" >}}) has a new optional `additionalHosts` setting. <!-- ENT-12186 -->
  * It lists further addresses of the same HSM, or of other HSMs in the same cluster, all using the configured `port`. Each address must be different from `host` and from the others.
  * When it is set, the driver reconnects automatically after an HSM restart or a network interruption. Use this setting with 6.x drivers. Older drivers reconnect without it.
* The Jira workflow plugin now looks up the `Task` issue type in the configured Jira project, instead of across the whole Jira site. Previously, creating a CSR or CRR ticket failed for Jira projects that define their own `Task` issue type. <!-- ENT-13675 -->
* The Zone Service database can now store workflow plugin configurations of up to 4000 characters, or 2000 characters on Oracle. This allows longer credentials, such as API tokens. The column is widened by a database migration when the Zone Service starts with `runMigration = true`. <!-- ENT-13675 -->
* The following vulnerabilities have been addressed: the JDK vulnerabilities in the Docker images, and the Critical vulnerabilities in dependencies. Other high, medium and low severity CVEs have also been addressed but are not listed here. <!-- ENT-17325 -->

The JDK vulnerabilities in the Docker images:

| Vulnerability   | Severity | Component | Fixed in |
|-----------------|----------|-----------|----------|
| CVE-2026-114938 | High | JDK (Docker images), Java4Shell | 17.0.21.1 |
| CVE-2026-91403 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-114820 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-21932 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-21945 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-22016 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-34282 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-41254 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-47063 | High | JDK (Docker images) | 17.0.21.1 |
| CVE-2026-91415 | High | JDK (Docker images) | 17.0.21.1 |

The Critical vulnerabilities in dependencies:

| Vulnerability   | Severity | Component | Fixed in |
|-----------------|----------|-----------|----------|
| CVE-2026-27446 | Critical | Apache Artemis | 2.57.0 |
| CVE-2026-57822 | Critical | Apache Artemis | 2.57.0 |
| CVE-2026-57967 | Critical | Apache Artemis | 2.57.0 |
| CVE-2026-71290 | Critical | Apache HttpClient 5 | 5.6.4 |
| CVE-2026-41409 | Critical | Apache MINA | 2.0.31 |
| CVE-2026-41635 | Critical | Apache MINA | 2.0.31 |
| CVE-2026-47065 | Critical | Apache MINA | 2.0.31 |
| CVE-2026-47321 | Critical | Apache MINA | 2.0.31 |
| CVE-2026-94301 | Critical | Apache MINA | 2.0.31 |
| CVE-2026-77185 | Critical | Apache SSHD | 2.20.0 |
| CVE-2026-93994 | Critical | Apache SSHD | 2.20.0 |
| CVE-2026-49268 | Critical | Apache Shiro | 3.0.0 |
| CVE-2025-66614 | Critical | Apache Tomcat | 10.1.61 |
| CVE-2026-101296 | Critical | Apache Tomcat | 10.1.61 |
| CVE-2026-43512 | Critical | Apache Tomcat | 10.1.61 |
| CVE-2026-68525 | Critical | Apache Tomcat | 10.1.61 |
| CVE-2026-76183 | Critical | Apache Tomcat | 10.1.61 |
| CVE-2026-59969 | Critical | Apache ZooKeeper | 3.9.7 |
| CVE-2026-33117 | Critical | Azure Key Vault Keys | 4.10.7 |
| CVE-2026-58062 | Critical | Bouncy Castle | 2.73.13 |
| CVE-2026-59650 | Critical | Bouncy Castle | 2.73.13 |
| CVE-2026-8763 | Critical | Bouncy Castle | 2.73.13 |
| CVE-2025-12383 | Critical | Eclipse Jersey | 3.1.10 |
| CVE-2026-2332 | Critical | Eclipse Jetty | 12.0.40 |
| CVE-2026-110879 | Critical | Jackson | 2.18.12 |
| CVE-2026-54512 | Critical | Jackson | 2.18.12 |
| CVE-2026-54513 | Critical | Jackson | 2.18.12 |
| CVE-2026-44249 | Critical | Netty | 4.1.139.Final |
| CVE-2026-75595 | Critical | Netty | 4.1.139.Final |
| CVE-2026-116539 | Critical | Netty tcnative | 2.0.85.Final |
| CVE-2026-22752 | Critical | Spring Authorization Server | 1.5.8 |
| CVE-2026-22731 | Critical | Spring Boot | 3.5.16 |
| CVE-2026-22733 | Critical | Spring Boot | 3.5.16 |
| CVE-2026-40971 | Critical | Spring Boot | 3.5.16 |
| CVE-2026-40974 | Critical | Spring Boot | 3.5.16 |
| CVE-2025-41232 | Critical | Spring Security | 6.5.11 |
| CVE-2026-22732 | Critical | Spring Security | 6.5.11 |

### Updated dependencies

The following table lists the main dependency version changes between CENM 1.7.2 and CENM 1.7.3:

| Dependency | Name | CENM 1.7.2 | CENM 1.7.3 |
|------------|------|------------|------------|
| Azul Zulu JDK (Docker images) | Java runtime | 17.0.17 | 17.0.21.1 |
| com.r3.corda, net.corda | Corda Enterprise | 4.12.8 | 4.12.14 |
| ch.qos.logback | Logback | 1.5.18 | 1.6.6 |
| co.paralleluniverse:quasar-core | Quasar | 0.9.2_r3 | 0.9.3_r3 |
| com.atlassian.event:atlassian-event | Atlassian Event | 6.0.1 | 6.0.3-14de3cd4bb |
| com.atlassian.httpclient | Atlassian HTTP Client | 5.0.0-jakarta-001 | 5.0.2-91c47d52984 |
| com.azure:azure-core | Azure Core | 1.56.1 | 1.58.0 |
| com.azure:azure-identity | Azure Identity | 1.1.2 | 1.15.0 |
| com.azure:azure-security-keyvault-keys | Azure Key Vault Keys | 4.10.3 | 4.10.7 |
| com.azure:azure-security-keyvault-secrets | Azure Key Vault Secrets | 4.10.3 | 4.10.7 |
| com.fasterxml.jackson | Jackson | 2.18.4 | 2.18.12 |
| com.github.mwiede:jsch | JSch | 0.2.25 | 2.28.8 |
| com.google.code.gson:gson | Gson | 2.8.0 | 2.13.2 |
| com.google.guava:guava | Guava | 33.4.7-jre | 33.8.0-jre |
| io.micrometer | Micrometer | 1.15.1 | 1.16.8 |
| io.netty | Netty | 4.1.128.Final | 4.1.139.Final |
| io.netty:netty-tcnative | Netty tcnative | 2.0.73.Final | 2.0.85.Final |
| io.opentelemetry | OpenTelemetry | 1.20.1 | 1.67.0 |
| io.projectreactor:reactor-core | Reactor Core | 3.7.9 | 3.7.19 |
| io.projectreactor.netty | Reactor Netty | 1.2.9 | 1.2.18 |
| net.minidev:json-smart | json-smart | 2.5.2 | 2.6.1 |
| org.apache.artemis (previously org.apache.activemq) | Apache Artemis | 2.42.0 | 2.57.0 |
| org.apache.commons:commons-compress | Apache Commons Compress | 1.27.1 | 1.28.0 |
| org.apache.commons:commons-configuration2 | Apache Commons Configuration | 2.11.0 | 2.15.1 |
| org.apache.httpcomponents.client5 | Apache HttpClient 5 | 5.5 | 5.6.4 |
| org.apache.httpcomponents.core5 | Apache HttpCore 5 | 5.3.4 | 5.4.4 |
| org.apache.logging.log4j | Log4j | 2.25.1 | 2.25.5 |
| org.apache.mina:mina-core | Apache MINA | 2.0.27 | 2.0.31 |
| org.apache.shiro | Apache Shiro | 1.13.0 | 3.0.0 |
| org.apache.sshd | Apache SSHD | 2.13.0_r3 | 2.20.0 |
| org.apache.tomcat.embed | Apache Tomcat | 10.1.46 | 10.1.61 |
| org.apache.zookeeper | Apache ZooKeeper | 3.9.3 | 3.9.7 |
| org.bouncycastle (LTS) | Bouncy Castle | 2.73.8 | 2.73.13 |
| org.eclipse.jetty | Eclipse Jetty | 12.0.19 | 12.0.40 |
| org.glassfish.jersey.core:jersey-client | Eclipse Jersey client | 3.1.6 | 3.1.10 |
| org.hibernate.orm | Hibernate ORM | 6.6.26.Final | 6.6.53.Final |
| org.hibernate.validator | Hibernate Validator | 8.0.3.Final | 8.0.6.Final |
| org.objenesis | Objenesis | 3.3 | 3.6 |
| org.ow2.asm | ASM | 9.7.1 | 9.11.1 |
| org.pf4j | PF4J | 3.13.0 | 3.14.1 |
| org.springframework | Spring Framework | 6.2.11 | 6.2.19 |
| org.springframework.boot | Spring Boot | 3.4.9 | 3.5.16 |
| org.springframework.cloud:spring-cloud-gateway-mvc | Spring Cloud Gateway | 4.2.2 | 4.3.5 |
| org.springframework.data | Spring Data | 3.4.9 | 3.5.13 |
| org.springframework.security | Spring Security | 6.4.12 | 6.5.11 |
| org.springframework.security:spring-security-oauth2-authorization-server | Spring Authorization Server | 1.4.2 | 1.5.8 |

### Known issues

* The [Flow Management Console]({{< relref "node-flow-management-console.md" >}}) cannot display the flows of nodes that run Corda Enterprise 4.13 or later. Loading the flow list fails with the error `Failed to query flow infos - AxiosError: Request failed with status code 500`. Corda Enterprise 4.13 added a new flow invocation source, `SYSTEM`, which the flow management plugin cannot read, because it is built with the Corda Enterprise 4.12 client libraries. The Flow Management Console works as before with nodes that run Corda Enterprise 4.12. The Node Management Console is not affected. <!-- ENT-12808 -->

## Corda Enterprise Network Manager 1.7.2 release notes 

Corda Enterprise Network Manager 1.7.2 is a patch release focused on upgrading dependencies to address security updates.

### Updated dependencies

The following dependencies have been updated:

| Dependency name                           | CENM 1.7.2    |
|:------------------------------------------|---------------|
| com.azure:azure-security-keyvault-secrets | 4.10.3        |
| com.microsoft.azure.msal4j                | 1.23.1        |
| io.netty                                  | 4.1.128.Final |
| org.springframework                       | 6.2.11        |
| org.springframework.security              | 6.4.12        |

<!-- ENT-12994 -->
<!-- ENT-13867 -->
<!-- ENT-14199 --> 
<!-- ENT-14200 -->

## Corda Enterprise Network Manager 1.7.1 release notes 

### Fixed issues

- When developing signer plugins, CENM previously missed some required dependencies for compilation. This issue has now been resolved.

## Corda Enterprise Network Manager 1.7 release notes 

### New features and enhancements

- This release introduces upgrades to the Java and Kotlin versions, along with associated upgrade support. In this release:
  - Java has been upgraded from Java 8 to **Java 17.0.16**
  - Kotlin has been upgraded from Kotlin 1.3.72 to **Kotlin 1.9.23**
- The PKI tool can now generate certificates and keys using all supported algorithms, including  RSA, ECDSA (secp256k1 and secp256r1) and EdDSA (Ed25519). <!--ENT-13741-->
- The node management console and flow management console are now bundled in the CENM release pack. Previously they were distributed as part of Corda Enterprise.

### Fixed issues
 
- Fixed various issues related to CENM deployment using Docker, Kubernetes, and Helm charts. <!-- ENT-13988 and ENT-14010 -->
- Fixed an issue where an incorrect error message "No NETWORK_MAP type signing process set up" appeared when displaying unsigned network parameters data via the CENM tool. <!-- ENT-13920 -->
- The [shell Signing Service]({{< relref "shell.md#signing-service" >}}) `clientHealthCheck` health checks now work correctly across all service types. <!-- ENT-13897 -->
- Fixed an issue where setting `certificates.key.type` to `AZURE_MSAL_KEY_VAULT_HSM` in the PKI tool configuration file was generating an error. <!--ENT-13898 -->


### Upgraded dependencies

The following table lists the dependency version changes between CENM 1.6.3 and CENM 1.7:

Dependency                                           | Name                              | CENM 1.6.3       | CENM 1.7
-----------------------------------------------------|-----------------------------------|------------------|---------------
com.azure:azure-identity                             | Azure Identity                    | 1.1.2            | 1.2.0
com.azure:azure-security-keyvault-secrets            | Azure Key Vault Secrets           | 4.2.1            | 4.9.1
com.bmuschko.docker-remote-api                       | Gradle Docker                     | 6.4.0            | 9.3.1
com.fasterxml.jackson                                | Jackson Faster XML                | 2.17.2           | 2.18.3
com.github.briandilley.jsonrpc4j                     | jsonrpc4j                         | 1.5.3            | 1.7
com.github.dozermapper                               | Dozer Mapper                      | 6.5.0            | 7.0.0
com.github.node-gradle.node                          | Gradle Node Plugin                | 1.3.1            | 2.2.4
com.google.guava                                     | Guava                             | 32.1.1-jre       |  33.4.7-jre
com.gradle.common-custom-user-data                   | Custom Gradle User Data           | 1.6.3            |  2.2.1
com.gradle.enterprise                                | Gradle Enterprise Plugin          | 3.8.1            |  3.19.2
com.h2database                                       | H2 Database                       | 2.2.224          |  2.3.232
com.jcabi:jcabi-manifests                            | Jcabi Manifests                   | 1.1              |  2.1.0
com.jcraft.jsch                                      | JSch                              | 0.1.55           |  0.2.25
com.microsoft.azure.msal4j                           | MSAL4J                            | 1.7.1            |  1.20.1
com.microsoft.sqlserver                              | SQL Server JDBC                   | 8.2.2.jre8       |  12.10.0.jre11
com.nimbusds:nimbus-jose-jwt                         | Nimbus JOSE + JWT                 | 9.48             |  10.0.2
com.postgresql                                       | PostgreSQL JDBC                   | 42.5.2           |  42.7.7
com.squareup.okhttp3                                 | OkHttp                            | 4.8.0            |  4.12.0
com.typesafe                                         | Typesafe Config                   | 1.4.0            |  1.4.3
com.willowtreeapps.assertk                           | AssertK (JVM)                     | 0.21             |  0.28.1
com.zaxxer.hikari                                    | HikariCP                          | 3.3.1            |  6.3.0
commons-codec                                        | Apache Commons Codec              | 1.14             |  1.18.0
info.picocli                                         | Picocli                           | 4.3.2            |  4.7.7
io.gitlab.arturbosch.detekt                          | Detekt                            | 1.5.0            |  1.23.6
io.netty                                             | Netty                             | 4.1.126.Final    |  4.1.127.Final
io.netty:netty-tcnative                              | Netty TC Native                   | 2.0.48.Final     |  2.0.65.Final
io.spring.dependency-management                      | Spring Dependency Management      | 1.0.10.RELEASE   |  1.1.0
jakarta.el:jakarta.el-api                            | Jakarta EL API                    | 3.0.0            |  6.0.1
net.bytebuddy                                        | Byte Buddy                        | 1.9.10           |  1.17.5
org.apache.commons:commons-dbcp2                     | Apache Commons DBCP2              | 2.9.0            |  2.13.0
org.apache.logging.log4j                             | Log4j                             | 2.17.1           |  2.25.1
org.apache.sshd                                      | Apache SSHD Common                | 2.9.2            |  2.15.0
org.apache.tomcat.ebmed                              | Apache Tomcat                     | 9.0.108          |  10.1.40
org.assertj                                          | AssertJ                           | 3.12.2           |  3.27.3
org.bouncycastle                                     | Bouncy Castle                     | 1.78.1           |  2.73.8
org.eclipse.jetty                                    | Jetty                             | 9.4.58.v20250814 |  12.0.19
org.glassfish:jakarta.el                             | Jakarta EL                        | 3.0.4            |  4.0.2
org.glassfish.jersey                                 | Jersey                            | 2.25             |  3.1.10
org.gradle.test-retry                                | Gradle Test Retry Plugin          | 1.4.0            |  1.6.2
org.hibernate                                        | Hibernate ORM                     | 5.6.14.Final     |  6.0.2.Final
org.hibernate.validator                              | Hibernate Validator               | 6.2.5.Final      |  8.0.2.Final
org.jenkins-ci.plugins:artifactory                   | Artifactory Plugin                | 4.33.20          |  4.33.24
org.jetbrains.dokka                                  | Dokka                             | 0.9.17           |  2.0.0
org.jfrog.buildinfo:artifactory                      | Artifactory Plugin                | 4.33.20          |  4.33.24
org.json                                             | JSON In Java                      | 20231013         |  20250107
org.junit                                            | Junit                             | 5.6.2            |  5.11.4
org.mockito                                          | Mockito                           | 3.1.0            |  5.17.0
org.mockito.kotlin                                   | Mockito Kotlin                    | 2.2.0            |  5.4.0
org.objenesis                                        | Objenesis                         | 2.6              |  3.4
org.postgresql                                       | PostgreSQL JDBC                   | 42.5.2           |  42.7.3
org.slf4j:slf4j-nop                                  | SLF4J NOP                         | 1.7.30           |  2.0.17
org.springframework                                  | Spring Framework                  | 5.3.39.tuxcare.1 |  6.2.10
org.springframework.boot                             | Spring Framework Boot             | 2.3.4.RELEASE    |  3.4.9
org.springframework.cloud                            | Spring Framework Cloud Gateway    | 2.2.5.RELEASE    |  4.2.2
org.springframework.security                         | Spring Framework Security         | 5.8.16.tuxcare   |  6.4.9
org.springframework.security:spring-security-oauth2  | Spring Framework OAuth2 Security  | 2.5.2.RELEASE    |  6.4.3
org.testcontainers                                   | Test Containers                   | 1.15.2           |  1.20.6
org.yaml:snakeyaml                                   | Snake YAML                        | 2.3              |  2.4

* CENM now supports JDK Zulu 17.0.16 and Oracle 17.0.16.
* CENM now supports version 9.x of the Red Hat Enterprise Linux production operating system.
* CENM now supports Ubuntu Linux production operating system versions: 20.04, 22.04, 24.04.
* CENM now supports the following databases:
  * Microsoft version: SQL Server 2022
  * Oracle version: 23.4
  * PostgreSQL versions: 12.x, 13.x, 14.x, 15.x, 16.x
* CENM now supports the following node databases:
  * Microsoft version: SQL Server 2022
  * PostgreSQL versions: 12.x, 13.x, 14.x, 15.x, 16.x

For more information about CENM dependencies, see [CENM support matrix]({{< relref "cenm-support-matrix.md" >}}).