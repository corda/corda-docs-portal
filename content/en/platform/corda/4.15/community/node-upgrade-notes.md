---
aliases:
- /head/node-upgrade-notes.html
- /HEAD/node-upgrade-notes.html
- /node-upgrade-notes.html
date: '2020-04-07T12:00:00Z'
menu:
  corda-community-4-15:
    identifier: corda-community-4-15-node-upgrade-notes
    parent: corda-community-4-15-upgrading
    weight: 30
tags:
- node
- upgrade
- notes
title: Upgrading your node to Corda Open Source Edition 4.15
---


Corda releases strive to be backwards compatible, so upgrading a node is fairly straightforward and should not require changes to
applications. It consists of the following steps:

1. [Drain the node](#step-1-drain-the-node)
2. [Make a backup of your node directories and/or database](#step-2-make-a-backup-of-your-node-directories-andor-database)
3. [Download Corda Open Source Edition](#step-3-download-corda-open-source-edition)
4. [Upgrade the node to Corda 4.15](#step-4-upgrade-the-node-to-corda-413)
5. [Replace the corda.jar file with the new version](#step-5-replace-cordajar-with-the-new-version)
6. [Update the configuration](#step-6-update-the-configuration)
7. [Start the node with the run-migration-scripts subcommand](#step-8-start-the-node-with-run-migration-scripts-subcommand)
8. [Start the node in the normal way](#step-9-start-the-node-in-the-normal-way)
9. [Undrain the node](#step-10-undrain-the-node)

The protocol is designed to tolerate node outages, so during the upgrade process peers on the network will wait for your node to come back.

## Step 1: Drain the node

Before a node or application on it can be upgraded, the node must be put in [Draining mode]({{< relref "key-concepts-node.md#draining-mode" >}}). This brings the currently running
[Flows]({{< relref "key-concepts-flows.md" >}}) to a smooth halt such that existing work is finished and new work is queuing up rather than being processed.

Draining flows is a key task for node administrators to perform. It exists to simplify applications by ensuring apps don’t have to be
able to migrate workflows from any arbitrary point to other arbitrary points, a task that would rapidly become infeasible as workflow
and protocol complexity increases.

To drain the node, run the `gracefulShutdown` command. This will wait for the node to drain and then shut down the node when the drain
is complete.

{{< warning >}}
The length of time a node takes to drain depends on both how your applications are designed, and whether any apps are currently
talking to network peers that are offline or slow to respond. It is thus hard to give guidance on how long a drain should take, but in
an environment with well written apps and in which your counterparties are online, drains may need only a few seconds.

{{< /warning >}}

## Step 2: Make a backup of your node directories and/or database

It’s always a good idea to make a backup of your data before upgrading any server. This will make it easy to roll back if there’s a problem.
You can simply make a copy of the node’s data directory to enable this. If you use an external non-H2 database please consult your database
user guide to learn how to make backups.

We provide some [backup recommendations]({{< relref "node-administration.md#backup-recommendations" >}}) if you’d like more detail.

## Step 3: Download Corda Open Source Edition

Download the required version of Corda Open Source Edition; for more information, see [Release packs and checksums]({{< relref "release-checksum-os.md" >}}).

## Step 4: Upgrade the node to Corda 4.15.

## Step 5: Replace `corda.jar` with the new version

Download the [latest version of Corda]({{< relref "release-checksum-os.md" >}}).
Make sure it’s available on your path, and that you’ve read the [Release notes]({{< relref "release-notes.md" >}}), in particular to discover what version of Java this node requires.

## Step 6: Update the configuration

This step is only required when updating from versions less than or equal to 4.5.

Remove any `transactionIsolationLevel`, `initialiseSchema`, or `initialiseAppSchema` entries from the database section of your configuration.

### CorDapps built for Corda 4.14 or earlier

Corda Open Source Edition 4.15 uses Hibernate 7, which reads the `jakarta.persistence` annotations rather than the `javax.persistence` annotations that CorDapps built for Corda 4.14 or earlier contain. You do not need to replace such CorDapps: the node converts their classes as it loads them, and the jar, its hash and its signature are unchanged. The node refuses to start if a CorDapp uses a Hibernate 5 annotation, class or member that Hibernate 7 no longer has, and its error message lists every affected class. Before you upgrade production, start a 4.15 test node with your CorDapps in its `cordapps` directory and run their flows: the start-up check reports every CorDapp that must be rebuilt for 4.15, and Hibernate 7's behaviour changes apply to converted CorDapps as to rebuilt ones. See [Running CorDapps built for Corda 4.14 or earlier]({{< relref "hibernate-7-upgrade.md#running-cordapps-built-for-corda-414-or-earlier" >}}).

### TLS 1.3

A Corda 4.15 node allows TLS 1.3 alongside TLS 1.2. You do not need to change the configuration. The node uses TLS 1.3 with peers that have been upgraded to 4.15 and TLS 1.2 with peers that have not, so you can upgrade the nodes of a network in any order.

To restore the behaviour of earlier releases, add the following to the node configuration and restart the node:

```
tlsVersions = ["TLSv1.2"]
```

See [TLS protocol versions]({{< relref "messaging.md#tls-protocol-versions" >}}).

## Step 7: Start the node with `run-migration-scripts` subcommand

Start the node with the `run-migration-scripts` sub-command with `--core-schemas` and `--app-schemas`.

{{< note >}}
Corda 4.15 upgrades Hibernate from version 5.6 to version 7.4.12. The Hibernate upgrade does not change any table, column, index or sequence and has no changesets of its own, because Hibernate 7 is configured to read and write the formats that existing databases already use, and Corda Open Source Edition 4.15 adds no other changesets. This step remains the standard upgrade step; on a database that is already at 4.14 it runs no changesets, but it logs `Upgrading checksum for Changeset ...` once per existing changeset, because the Liquibase upgrade to 4.33.0 stores checksums in a new format. See [Hibernate 7 and Jakarta Persistence in Corda Open Source Edition 4.15]({{< relref "hibernate-7-upgrade.md" >}}).
{{< /note >}}

```bash
java -jar corda.jar run-migration-scripts --core-schemas --app-schemas
```

The node will perform any automatic data migrations required, which may take some
time. If the migration process is interrupted it can be continued simply by starting the node again, without harm. The node will stop automatically when migration is complete.

{{< important >}}
This step may incur a delay whilst any needed database migrations are applied
{{</ important >}}

## Step 8: Start the node in the normal way

Start the node in the normal way.

## Step 9: Undrain the node

Finally, undrain the node to re-enable processing of new inbound flows.

You may now do any checks that you wish to perform, read the logs, and so on. When you are ready, use this command at the shell:

`run setFlowsDrainingModeEnabled enabled: false`

Your upgrade is complete.
