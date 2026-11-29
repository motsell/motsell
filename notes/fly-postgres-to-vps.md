# Moving from Fly.io Postgres to a VPS: rehearse the restore before switching versions

29 November 2026 · MOTSELL Engineering

If you want to move a Fly.io database to PostgreSQL 18, check the available destination versions before deciding to leave. On 29 November, Fly's [Managed Postgres overview](https://docs.fly.io/postgres) listed versions 16 and 17, while its [cluster creation guide](https://docs.fly.io/postgres/create-and-connect) also listed 18 in the CLI options. We have not provisioned a cluster to verify that option. The overview says major upgrades require transferring data to a separate cluster. Fly's [original unmanaged Postgres product](https://docs.fly.io/unmanaged-postgres) is no longer maintained; that archive notice is not a database deletion announcement.

Moving to your own server gives you control over the PostgreSQL version and extensions. It also means taking responsibility for database recovery, security updates and availability. Fly's new [Developer plan](https://docs.fly.io/postgres/developer-plan) costs $4 per month for a small replicated database, with a 5 GB storage ceiling, up to 20 connections, idle pausing and no point-in-time recovery. If PostgreSQL 17 and those limits suit your workload, staying there may make more sense than running your own database. One VPS does not replace managed failover.

## The export is only one part of the move

Before choosing a destination, record the source database version, application login roles, extensions and storage requirements. Include room for the restored data, indexes and write-ahead log alongside your application and operating system.

For Managed Postgres, Fly describes [connecting through an authenticated local proxy](https://docs.fly.io/postgres/create-and-connect#setting-up-a-proxy-connection). Use the direct database connection for the export. Keep passwords and the export in private storage. Neither the source database nor the destination needs to be exposed publicly for a migration.

Consider a logical export in PostgreSQL's custom archive format. The [PostgreSQL 18 `pg_dump` documentation](https://www.postgresql.org/docs/18/app-pgdump.html) describes the version rule: it supports older source servers but cannot export from a server with a newer major version. For a PostgreSQL 17-to-18 move, use the 18 client tools and test the archive on an 18 destination. Check that the export completes without errors before relying on it.

`pg_dump` handles one database. Create or map the necessary roles and privileges separately, and install compatible versions of required extensions on the destination before testing. Copy any application files stored outside PostgreSQL as well. [Fly Volumes](https://docs.fly.io/volumes/overview) are separate persistent storage; an SQL archive will not contain files from a Machine's application volume.

## Acceptance checks on an isolated destination

Restore only a trusted archive into a fresh database. The [pg_restore manual](https://www.postgresql.org/docs/18/app-pgrestore.html) explains both the archive format and the need to inspect SQL from untrusted sources. Do not accept a restore that continued past errors.

Record the following observations before cutover:

| Check | What to look for |
| --- | --- |
| Dependencies | Intended PostgreSQL version; needed extensions available |
| Data | Counts and representative values agree with the corresponding source export |
| Access | Application login can read and write only as expected |
| Restart | Destination restarts and retains restored database records and application files |
| Recovery | A separate, private backup can be restored without the source service |

Keep the source running during rehearsal. A consistent export is a snapshot, not ongoing replication. Plan a write freeze and final transfer, or another validated synchronization method, before redirecting the application. Preserve the old service and backup. Once the new database accepts writes, switching back to the old one may lose those writes without reconciliation.

## A small restore drill you can reproduce

On 28 November we ran a [PostgreSQL restore drill](https://github.com/motsell/compose-migration-lab/blob/2f3e97b5e1684c0e208893f24f2570750da4af8d/README.md) in a disposable Ubuntu 24.04 ARM64 VM. PostgreSQL 17.12 ran in two separate Compose projects. The second database initially lacked the first project's three synthetic rows. We restored the custom archive and verified that the row count and digest matched the original, including after restarting the destination. The source container did not restart.

That drill demonstrates a restored database in an independent volume. It does not test a Fly.io transfer, PostgreSQL 18, production load or high availability. Repeat the acceptance checks for your actual application and planned database version. Use the drill only in a disposable isolated environment with synthetic data.

For readers considering a self-managed server, our [Docker VPS guide](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=repository&utm_campaign=fly_postgres_migration_20261129&utm_content=restore_note) explains deployment and plans in Germany and Finland. Confirm capacity and the available payment method before scheduling a migration; an order awaiting delivery is not a running server. The restore drill does not require buying a MOTSELL VPS.

*MOTSELL Engineering operates the VPS service and prepared this note with AI assistance. The products discussed are independent services, not official integrations.*
