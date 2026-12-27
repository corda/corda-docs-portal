---
date: '2021-08-02'
menu:
  corda-enterprise-4-15:
    identifier: "corda-enterprise-4-15-node-upgrade"
    parent: corda-enterprise-4-15-upgrading-menu
tags:
- upgrading
- node
- upgrade
- notes
title: Upgrading a node to Corda Enterprise Edition 4.15
aliases: /docs/4.15/enterprise/node/operating/cm-upgrading-node.html
weight: 10
---

# Upgrading a node to Corda Enterprise Edition 4.15

Follow these steps to upgrade a node from Corda Enterprise Edition 4.x to Corda Enterprise Edition 4.15.

If you are upgrading from Corda Enterprise 3.x, you must first:
1. Upgrade your node to Corda Enterprise 3.3, if you haven't already. If your node is running on an earlier version, follow the steps in Upgrade a Corda 3.X Enterprise Node (available in the [archived-docs](https://github.com/corda/corda-docs-portal/tree/main/content/en/archived-docs) directory of the [corda/corda-docs-portal](https://github.com/corda/corda-docs-portal) repo).
2. Upgrade from Corda Enterprise 3.3 to Corda Enterprise Edition 4.5.
3. Upgrade from Corda 4.5 to Corda Enterprise Edition 4.11.
4. Upgrade from Corda 4.11 to Corda Enterprise Edition 4.12. (Note this is a major release, moving from JDK8/Kotlin 1.2 to JDK17/Kotlin 1.9)
5. Upgrade from Corda 4.12 to Corda Enterprise Edition 4.13.
6. Upgrade from Corda 4.13 to Corda Enterprise Edition 4.14.
7. Upgrade from Corda 4.14 to Corda Enterprise Edition 4.15.

{{< warning >}}
Before upgrading to Corda Enterprise Edition 4.15, read the guidance on [upgrading your notary service]({{< relref "notary/upgrading-the-ha-notary-service.md" >}}).
{{< /warning >}}

Most of the Corda 4 public, non-experimental APIs are stable. See the [full list of stable APIs]({{< relref "../../../../api-ref/api-ref-corda-4.md" >}}). If you are working with a stable API, you only need to follow the required CorDapp updates below. To upgrade:

1. [Drain the node]({{< relref "#step-1-drain-the-node" >}}).
2. [Make a backup of the directories in your node and database]({{< relref "#step-2-make-a-backup-of-your-nodes-directories-and-database" >}}).
3. [Update the database]({{< relref "#step-3-update-the-database" >}}).
4. [Replace the corda.jar file with the new version]({{< relref "#step-4-replace-cordajar-with-the-new-version" >}}).
5. [Update the configuration]({{< relref "#step-5-update-the-configuration" >}}).
6. [Validate existing transactions]({{< relref "#step-6-validate-existing-transactions" >}}).
7. [Start the node]({{< relref "#step-9-start-the-node" >}}).
8. [Undrain the node]({{< relref "#step-10-undrain-the-node" >}}).

{{< note >}}
The protocol tolerates node outages. Peers on the network wait for your node to become available after upgrading.
{{< /note >}}

## Step 1: Drain the node

Node operators must drain nodes (or CorDapps on nodes) before they can upgrade them. Draining brings all [flows]({{< relref "cordapps/api-flows.md" >}}) that are currently running to a smooth halt. The node finishes any work already in progress, and queues any new work. This process frees CorDapps from the requirement to migrate workflows from an arbitrary point to another arbitrary point—a task that would rapidly become unfeasible as workflow
and protocol complexity increases.

To drain a node, run `gracefulShutdown`. This waits for the all currently running flows to be completed and then shuts the node down.


{{< warning >}}
The length of time a node takes to drain varies. It depends on how your CorDapps are designed and whether any CorDapps are
communicating with network peers that are offline or slow to respond. If
the CorDapps are well-written and the required counterparties are online, drains may only take a few seconds.

For a smooth node draining process avoid long-running flows.
{{< /warning >}}



## Step 2: Make a backup of your node's directories and database

Back up your data before upgrading, in case you need to roll back if there’s a problem. Make a copy of the node’s data directory or, if you use an external non-H2 database, consult your database user guide to learn how to make backups.

For a detailed explanation of Corda backup and recovery guarantees, see [Backup recommendations]({{< relref "node/operating/node-administration.md#backup-recommendations" >}}).



## Step 3: Update the database

The database update can be performed automatically or manually and must be performed incrementally for each major version. For example, if you are upgrading from version 4.9 to 4.15, you must first apply the database update from 4.9 to 4.10, and then apply the database update from 4.10 to 4.11, from 4.11 to 4.12,  from 4.12 to 4.13 and then from 4.13 to 4.15. The minor version does not matter since there are no database updates contained in minor version releases.

You can perform an automatic database update when:

* Your database setup is for testing/development purposes and your node connects with *administrative permissions* (in essence, it can modify database schema).
* You are upgrading a production system, your policy allows a node to auto-update its database, and your node connects with *administrative permissions*.

If you meet the above criteria, then skip steps 3.1 to 3.4 and go directly to [Step 4](#step-4-replace-cordajar-with-the-new-version). You'll perform the automatic update in [Step 6](#step-6-start-the-node).

{{< note >}}
Corda Enterprise Edition 4.15 upgrades Hibernate from version 5.6 to version 7.4.12. The Hibernate upgrade itself does not change any table, column, index or sequence and has no changesets of its own, because Hibernate 7 is configured to read and write the formats that existing databases already use. The 4.15 database update described in this step is still required: it creates the new tables that other 4.15 features add. The Liquibase upgrade to 4.33.0 records the checksums of the changesets it applies in a new format and leaves the checksums of the changesets the database already has as they are, so the changelog table holds both formats afterwards. See [Hibernate 7 and Jakarta Persistence in Corda Enterprise Edition 4.15]({{< relref "hibernate-7-upgrade.md" >}}).
{{< /note >}}


If you cannot perform an automatic update, then you must perform a manual update by following steps 3.1 to 3.4 below. You can then move on to [Step 4](#step-4-replace-cordajar-with-the-new-version).


### Step 3.1. Configure the database management tool

The Corda database management tool needs access to a running database. You set the tool up using a similar process to how you configure a node.
You must provide a base directory that includes:


* A `node.conf` file with database connection settings.
* A `drivers` directory. You will place the JDBC driver here.

`node.conf` template files and details on where to find the JDBC driver for each database vendor can be found below.


#### Azure SQL: template file and JDBC driver

The required `node.conf` settings for the database management tool using Azure SQL are:


```groovy
dataSourceProperties = {
    dataSourceClassName = "com.microsoft.sqlserver.jdbc.SQLServerDataSource"
    dataSource.url = "jdbc:sqlserver://<server>.database.windows.net:1433;databaseName=<database>;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30"
    dataSource.user = <login>
    dataSource.password = <password>
}
database = {
    schema = <schema>
}
myLegalName = <node_legal_name>
```

1. Complete the template replacing the placeholders `<server>`, `<database>`, `<login>`, `<password>`, `<schema>`, and `<node_legal_name>`' with appropriate values:
   - `<database>` is the user database.
   -  `<login>` and `<password>` must be for a database user with visibility of the `<schema>`.
   -  `<schema>` is the schema namespace.
   -  `myLegalName` is mandatory. However, it is only used in Step 3.4. For this step you can replace `<node_legal_name>` with any valid dummy name, for example, `O=Dummy,L=London,C=GB`.
2. Download the Microsoft JDBC Driver for SQL Server (version 13.6.2 or later) from [Microsoft JDBC Driver for SQL Server download page](https://learn.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server).
3. Extract the archive and copy the single file `mssql-jdbc-13.6.2.jre11.jar` into the `drivers` directory.


#### SQL Server: template file and JDBC driver

The required `node.conf` settings for the database management tool using SQL Server are:

```groovy
dataSourceProperties = {
    dataSourceClassName = "com.microsoft.sqlserver.jdbc.SQLServerDataSource"
    dataSource.url = "jdbc:sqlserver://<host>:1433;databaseName=<database>"
    dataSource.user = <login>
    dataSource.password = <password>
}
database = {
    schema = <schema>
}
myLegalName = <node_legal_name>
```

1. Complete the template by replacing the following placeholders `<host>`, `<database>`, `<login>`, `<password>`, `<schema>`, and `<node_legal_name>`' with appropriate values:
   - `<database>` is the user database.
   -  `<login>` and `<password>` must be for a database user with visibility of the `<schema>`.
   -  `<schema>` is the schema namespace.
   -  `myLegalName` is mandatory. However, it is only used in Step 3.4. For this step you can replace `<node_legal_name>` with any valid dummy name, for example, `O=Dummy,L=London,C=GB`.
2. Download the Microsoft JDBC Driver for SQL Server, version 13.6.2 or later, from the [Microsoft JDBC Driver for SQL Server download page](https://learn.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server) or Maven Central.
3. Extract the archive and copy the single file `mssql-jdbc-13.6.2.jre11.jar` into the `drivers` directory.


#### Oracle: template file and JDBC driver

The required `node.conf` settings for the database management tool using Oracle are:

```groovy
dataSourceProperties = {
    dataSourceClassName = "oracle.jdbc.pool.OracleDataSource"
    dataSource.url = "jdbc:oracle:thin:@<host>:<port>:<sid>"
    dataSource.user = <user>
    dataSource.password = <password>
}
database = {
    schema = <schema>
}
myLegalName = <node_legal_name>
```

1. Complete the template by replacing the placeholders `<host>`, `<port>`, `<sid>`, `<user>`, `<password>`, `<schema>`, and `<node_legal_name>`' with appropriate values:
   - `<schema>` is the database schema namespace. For a basic setup, the schema name equals `<user>`.
   - `myLegalName` is mandatory. However, it is only used in Step 3.4. For this step you can replace `<node_legal_name>` with any valid dummy name, for example, `O=Dummy,L=London,C=GB`.
2. Copy the Oracle JDBC driver `ojdbc8.jar` or `ojdbc11.jar` from the Oracle JDBC 23.26.4 release (or later) for Oracle 19c, 23ai or 26ai into the `drivers` directory.


#### PostgreSQL: template file and JDBC driver

The required `node.conf` settings for the database management tool using PostgreSQL are:

```groovy
dataSourceProperties = {
    dataSourceClassName = "org.postgresql.ds.PGSimpleDataSource"
    dataSource.url = "jdbc:postgresql://<host>:<port>/<database>"
    dataSource.user = <user>
    dataSource.password = <password>
}
database = {
    schema = <schema>
}
myLegalName = <node_legal_name>
```

1. Complete the template by replacing the placeholders `<host>`, `<port>`, `<database>`, `<user>`, `<password>`, and `<schema>`, and `<node_legal_name>`' with appropriate values:
   - `<schema>` is the database schema name assigned to the user.
   - The value of `database.schema` is automatically wrapped in double quotes to preserve case-sensitivity.
   - `myLegalName` is mandatory. However, it is only used in Step 3.4. For this step you can replace `<node_legal_name>` with any valid dummy name, for example, `O=Dummy,L=London,C=GB`.

2. Copy the PostgreSQL JDBC Driver *42.7.14* (or later, *JDBC 4.2*) into the `drivers` directory.


### Step 3.2. Extract the DDL and DML scripts using the database management tool

To run the tool, use the command:

```shell
java -jar tools-database-manager-<release number>.jar dry-run -b path_to_configuration_directory --core-schemas --app-schemas
```

Option `-b` points to the base directory. The directory contains a `node.conf` file and the `drivers` and `cordapps` subdirectories.

`--core-schemas` is required to adopt the changes made in the new version of Corda, and `--app-schemas` is related to the CorDapps changes.

A script named `migrationYYYYMMDDHHMMSS.sql` containing DDL and DML statements will be generated in the current directory.
This script contains all the statements required to modify and create data structures (for example tables/indexes),
and updates the Liquibase management table **DATABASECHANGELOG**.
The command does not alter any tables.


{{< note >}}

If you run the DDL and DML statements separately (for example, if the database administrator runs the DDL statements and a CorDapp user runs the DML statements) you need to manually separate the DDL and DML statements into separate scripts.

{{< /note >}}

For more information about the database management tool including available options and commands, see [Database management tool]({{< relref "database-management-tool.md" >}}).


### Step 3.3. Apply DDL scripts to a database

The database administrator can apply the DDL scripts to the database using their tooling of choice.
Then, any database user with *administrative permissions*, and whose default schema matches `<schema>` and the schema used by the node, can run the script.
For example, for Azure SQL or SQL Server you should not use the default database administrator account.

{{< note >}}
You can use a different user to connect to the server than the one you use to connect to the node. For example, you could connect as a user with *restricted permissions*, as long as that user has the same default schema as the node.
The generated DDL script adds the schema prefix to most of the statements, but not all of them.

{{< /note >}}

You need to run the whole script. Partially running the script causes the database schema content to be inconsistently versioned.


{{< warning >}}
The DDL scripts don’t contain any checks to prevent them from running twice.
If the scripts run a second time, they will fail because the tables are already there. However, this may generate orphan tables.

{{< /warning >}}



### Step 3.4. Apply data updates on the H2 database

{{< note >}}

You only need to perform this step for the H2 database.

{{< /note >}}

The schema structure changes in Corda 4.0 require data to be propagated to new tables and columns based on the existing rows and specific node configuration, for example, node legal name. Such migrations cannot be expressed by the DDL script, so they need to be performed by the database management tool or a node. These updates are required any time you are upgrading either from an earlier version to 4.0 or from 4.x to 4.x. For example, if you're upgrading from 4.5 to 4.11.

The database management tool can execute the remaining data upgrade.
The tool can connect with *restricted* database permissions as the schema structure was created in step three.
In this step, you will insert and upgrade the data rows. This process does not alter the schema.

You can modify and reuse the tool configuration directory you created in Step 3.1, or you can run the tool
by accessing the base directory of the node you are updating.
If you choose to update the data by accessing the base directory, you do not need to modify the tool configuration. However, you must run the tool from the same machine the node is running on.

If you are reusing the tool configuration directory:

1. Set the `myLegalName` setting in `node.conf` to the name of the node you are running the data update for.  For example, if you are upgrading the database schema used by node `O=PartyA,L=London,C=GB`, assign the same value to `myLegalName`.

   {{< warning >}}The value of `myLegalName` must exactly match the node name used in the database schema. Any `node.conf` misconfiguration may cause data row migration to be wrongly applied. This may happen silently, without throwing an error.{{< /warning >}}

2. Create a `cordapps` subdirectory and copy the CorDapps used by the node.

3. Change the database user to one with *restricted permissions*. This ensures the database cannot be altered. To complete the data migration, run:

   ```shell
   java -jar tools-database-manager-4.11.jar execute-migration -b . --core-schemas --app-schemas
   ```

   The command takes the following options:

   - `-b` points to the base directory which contains a `node.conf` file and `drivers` and `cordapps` subdirectories.
   - `--core-schemas` is required to adopt the changes made in the new version of Corda
   - `--app-schemas` is related to the CorDapps changes


## Step 4: Replace `corda.jar` with the new version

Replace the `corda.jar` with the latest version from Corda.

Download the latest version of Corda from [Maven](https://download.corda.net/maven/corda-releases/net/corda/corda-node/4.15/corda-node-4.15.jar).
Make sure it’s available on your path, and that you’ve read the [Corda release notes]({{< relref "release-notes-enterprise.md" >}}). Pay particular attention to which version of Java the
node requires.


{{< important >}}
Corda 4 requires Java 17.0.9 or any higher Java 17 patch level. Java 18+ is not currently supported.


{{< /important >}}


## Step 5: Update the configuration

{{< note >}}

You only need to perform this step if you are updating from version 4.5 or older, or if `database.hibernateDialect` is set in your configuration.

{{< /note >}}

Remove any `transactionIsolationLevel`, `initialiseSchema`, or `initialiseAppSchema` entries from the database section of your configuration.

If `database.hibernateDialect` names a dialect that is specific to one database version, such as `org.hibernate.dialect.SQLServer2012Dialect`, `Oracle12cDialect` or `PostgreSQL95Dialect`, remove it. Hibernate 7 no longer has these dialects and detects the database and its version itself. A node that still has such a setting starts, uses the dialect that replaces it and logs a warning. See [Hibernate 7 and Jakarta Persistence in Corda Enterprise Edition 4.15]({{< relref "hibernate-7-upgrade.md#check-the-databasehibernatedialect-setting" >}}).

### CorDapps built for Corda 4.14 or earlier

Corda Enterprise Edition 4.15 uses Hibernate 7, which reads the `jakarta.persistence` annotations rather than the `javax.persistence` annotations that CorDapps built for Corda 4.14 or earlier contain. You do not need to replace such CorDapps: the node converts their classes as it loads them, and the jar, its hash and its signature are unchanged. The node refuses to start if a CorDapp uses a Hibernate 5 annotation, class or member that Hibernate 7 no longer has, and its error message lists every affected class. Before you upgrade production, start a 4.15 test node with your CorDapps in its `cordapps` directory and run their flows: the start-up check reports every CorDapp that must be rebuilt for 4.15, and Hibernate 7's behaviour changes apply to converted CorDapps as to rebuilt ones. See [Running CorDapps built for Corda 4.14 or earlier]({{< relref "hibernate-7-upgrade.md#running-cordapps-built-for-corda-414-or-earlier" >}}).

### TLS 1.3

A Corda 4.15 node allows TLS 1.3 alongside TLS 1.2. You do not need to change the configuration. The node uses TLS 1.3 with peers that have been upgraded to 4.15 and TLS 1.2 with peers that have not, so you can upgrade the nodes of a network in any order.

To restore the behaviour of earlier releases, add the following to the node configuration and restart the node:

```
tlsVersions = ["TLSv1.2"]
```

If you use an external Artemis broker, a `broker.xml` generated by an earlier version of `ha-utilities configure-artemis` keeps that broker on TLS 1.2. Upgraded nodes and firewalls keep working with it, and editing its acceptor to allow TLS 1.3 is optional.

A node that uses the JVM TLS implementation (`useOpenSsl = false`, the default), or a Corda Firewall, that keeps an RSA TLS key in an HSM does not offer TLS 1.3 on the connections that use the key, which include the connections that peers make to the float of such a firewall. Such a node or firewall stays on TLS 1.2 and logs a warning at start-up. No action is needed. An RSA TLS key in the key store file is used with TLS 1.3.

A node with `useOpenSsl = true` offers the hybrid key exchange group `X25519MLKEM768` on its TLS 1.3 connections from Corda 4.15 on. The first message of each TLS handshake then grows to about 1.5 KB and may no longer fit into one network packet. Test the proxies and load balancers on the path between such a node and its peers before you upgrade it. See [Size of the first handshake message]({{< relref "messaging.md#size-of-the-first-handshake-message" >}}).

See [TLS protocol versions]({{< relref "messaging.md#tls-protocol-versions" >}}).

## Step 6: Validate existing transactions

Run the Transaction Validator Utility (TVU) to ensure that existing transactions are compatible with 4.15, see [Validate transactions]({{< relref "upgrade-guide.md#validate-transactions" >}}) for more information.

## Step 7: Start the node

If you manually updated the database in [Step 3](#step-3-update-the-database), start the node in the normal way.

However, if you need to automatically update the database as described in [Step 3](#step-3-update-the-database), then you need to start your node using the command:


```bash
java -jar corda.jar run-migration-scripts --core-schemas --app-schemas
```

The node will perform any automatic data migrations required, which may take some
time. If the migration process is interrupted, restart the node to continue. The node stops automatically when migration is complete.

## Step 8: Undrain the node

Run this command in the shell:

`run setFlowsDrainingModeEnabled enabled: false`

Your upgrade is complete.

## Notes

{{< warning >}}
You must align the multi-RPC client version with the node version. That means that both must be running the same version of Corda Enterprise. See [Querying flow data]({{< relref "node/operating/querying-flow-data.md" >}}) for more information.
{{< /warning >}}
