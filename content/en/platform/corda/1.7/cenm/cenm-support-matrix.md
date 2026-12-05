---
date: '2020-01-08T09:59:25Z'
menu:
  cenm-1-7:
    identifier: cenm-1-7-cenm-support-matrix
    parent: cenm-1-7-cenm-releases
    weight: 90
tags:
- cenm
- support
- matrix
title: CENM support matrix
---


# CENM support matrix

The operating systems supported in Corda Enterprise Network Manager are a subset of those supported by [Java](http://www.oracle.com/technetwork/java/javase/certconfig-2095354.html).

Production use of Corda Enterprise Network Manager 1.3+ is only supported on Linux OS; see details below.

For information about supported operating systems for Corda Enterprise, see {{< cordalatestrelref "enterprise/platform-support-matrix.md" "Corda Enterprise platform support" >}} or check the relevant support documentation for [previous versions of Corda Enterprise]({{< relref "../../_index.md" >}}).

## Hardware security modules (HSMs)

Both the Signing Service and the PKI Tool support a variety of HSMs.

{{< table >}}

| Device                         | Firmware Version | Driver Version | High Availability (HA)                |
|--------------------------------|------------------|----------------|---------------------------------------|
| Utimaco SecurityServer Se Gen2 | 4.21.1           | 4.21.1         | No                                    |
| Gemalto Luna                   | 7.3.3            | 10.4.0         | Yes (Tested and officially supported) |
| Securosys PrimusX              | 2.7.4            | 1.8.2          | No                                    |
| Azure Key Vault                | N/A              | 1.1.1          | No                                    |
| AWS CloudHSM                   | N/A              | 3.2.1          | No                                    |

{{< /table >}}

## CENM databases

CENM currently supports the following databases:

| Vendor     | CPU architecture | Versions                     | JDBC driver                    |
|------------|------------------|------------------------------|--------------------------------|
| Microsoft  | x86-64           | Azure SQL, SQL Server 2022   | Microsoft JDBC Driver 13.4.0   |
| Oracle     | x86-64           | 19c                          | Oracle JDBC 8                  |
| Oracle     | x86-64           | 23ai (23.4)                  | Oracle JDBC 8                  |
| Oracle     | x86-64           | 23ai (23.4)                  | Oracle JDBC 11                 |
| Oracle     | x86-64           | 26ai                         | Oracle JDBC 8                  |
| Oracle     | x86-64           | 26ai                         | Oracle JDBC 11                 |
| PostgreSQL | x86-64           | 14.x, 15.x, 16.x, 17.x, 18.x | PostgreSQL JDBC Driver 42.7.11 |

## JDK support

Corda Enterprise Network Manager 1.7 has been tested and verified to work with **Oracle JDK 17.0.19** and **Azul Zulu Enterprise 17.0.19**. For the Azure deployment downloadable, go to [Azul Systems](https://www.azul.com/downloads/azure-only/zulu/).

The CENM 1.7.3 Docker images use **Azul Zulu 17.0.21.1**. If you run CENM on your own JDK 17 installation, use JDK 17.0.21.1 or later, which fixes the Java4Shell vulnerability, CVE-2026-114938. For details, see the [CENM 1.7.3 release notes]({{< relref "release-notes.md#corda-enterprise-network-manager-173-release-notes" >}}).

Other distributions of the [OpenJDK](https://openjdk.java.net/) are not officially supported, but should be compatible with Corda Enterprise Network Manager 1.7.

{{< warning >}}
In accordance with the [Oracle Java SE Support Roadmap](https://www.oracle.com/technetwork/java/java-se-support-roadmap.html)
which outlines the end of public updates of Java SE 17 for commercial use, please ensure you have the correct Java support contract in place
for your deployment needs.

{{< /warning >}}

## Operating systems supported in production

{{< table >}}

| Platform                     | CPU Architecture | Versions            |
|------------------------------|------------------|---------------------|
| Red Hat Enterprise Linux     | x86-64           | 8.x, 9.x, 10.x      |
| Suse Linux Enterprise Server | x86-64           | 12.x, 11.x          |
| Ubuntu Linux                 | x86-64           | 22.04, 24.04, 26.04 |
| Oracle Linux                 | x86-64           | 7.x, 6.x            |

{{< /table >}}


## Operating systems supported in development


{{< table >}}

| Platform                 | CPU Architecture | Versions            |
|--------------------------|------------------|---------------------|
| Microsoft Windows        | x86-64           | 10, 8.x             |
| Microsoft Windows Server | x86-64           | 2016, 2012 R2, 2012 |
| Apple macOS              | x86-64           | 10.9 and above      |

{{< /table >}}


## Node databases


{{< table >}}

| Vendor     | CPU Architecture | Versions                     | JDBC Driver                    |
|------------|------------------|------------------------------|--------------------------------|
| Microsoft  | x86-64           | Azure SQL, SQL Server 2022   | Microsoft JDBC Driver 13.4.0   |
| Oracle     | x86-64           | 19c                          | Oracle JDBC 8                  |
| Oracle     | x86-64           | 23ai (23.4)                  | Oracle JDBC 8                  |
| Oracle     | x86-64           | 23ai (23.4)                  | Oracle JDBC 11                 |
| Oracle     | x86-64           | 26ai                         | Oracle JDBC 8                  |
| Oracle     | x86-64           | 26ai                         | Oracle JDBC 11                 |
| PostgreSQL | x86-64           | 14.x, 15.x, 16.x, 17.x, 18.x | PostgreSQL JDBC Driver 42.7.11 |

{{< /table >}}
