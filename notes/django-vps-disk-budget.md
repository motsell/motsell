# Will a 29 GB Django deployment fit on a 40 GB VPS?

The operating system, logs, Django app, uploads and database occupy 29 GB in total. Moving to a 40 GB disk looks easy until you need room for the backup archive and the files PostgreSQL creates during the restore.

## Budget for the busiest part of the restore

Here’s an example in decimal GB. The original database stays on the old server. The new server has one disk.

| What shares the new disk | GB |
| --- | ---: |
| Operating system, application and logs | 6 |
| Uploaded files | 7 |
| Restored PostgreSQL database, including indexes | 16 |
| Local copy of the database archive | 5 |
| Allowance for temporary files and PostgreSQL write-ahead logs | 8 |

The first three rows total **29 GB**. If the restore needs the full allowance while the archive is still on disk, the budget rises to **42 GB**. That’s 2 GB over the advertised capacity before filesystem overhead or future growth.

One way to reduce the peak is to copy the uploads after restoring the database. Keep the application offline during the move. With the uploads still on the old server, the restore budget falls to **35 GB**. Once you’ve verified the database and confirmed you have a separate, usable backup, you can remove the local archive. Check the actual free space again before copying the uploads. PostgreSQL may still be holding write-ahead logs.

If the application accepts writes, plan how to pause them or sync the final changes. A row in the restored database can point to an attachment that never reached the new server.

## What to measure before you buy

In our [Django recovery test](django-deployment-restore.md), one synthetic record survived separate restarts of Gunicorn and PostgreSQL. We restored the archive into a second database and read the record back. The archive was 8,903 bytes. Multiplying that by your row count would give you a poor estimate. The archive includes schema definitions, [custom-format dumps use compression by default](https://www.postgresql.org/docs/16/app-pgdump.html), and [restoring the database builds indexes](https://www.postgresql.org/docs/16/app-pgrestore.html).

Rehearse with representative, anonymized data in an isolated environment. Track free disk space throughout the restore. A reading after index creation can miss the peak. Then open a restored record in Django and retrieve its attachment.

Check memory separately. Our two-worker Gunicorn service used about 74 MiB at idle. Ten sequential requests told us little about peak demand. Replay a busy period with your usual worker count and run a typical background job at the same time. Check available memory, response times and how long the job takes.

## Comparing two plans

We run MOTSELL. Our [self-managed Python VPS plans](https://motsell.com/en/vps-python?utm_source=github&utm_medium=repository&utm_campaign=django_sizing_20261227#order) include a 40 GB disk and 4 GB of RAM for USD 10.90 for one month, or 80 GB and 8 GB for USD 16.90. If you can stage the move within 40 GB and leave room for growth, you can save USD 6 a month. If your measured peak exceeds 40 GB, choose a larger disk or change the restore plan and test again.
