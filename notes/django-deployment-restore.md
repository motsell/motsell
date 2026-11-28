# A Django deployment check that survives a restart

**28 November 2026 · MOTSELL Engineering**

A `200 OK` tells you the web server answered. It does not tell you whether a write survives a service restart, or whether the database archive you just made contains usable data. We ran those checks separately on a small Django deployment before drawing any conclusion about its server requirements.

## The test machine

An isolated local Ubuntu 24.04.5 VM (64-bit Arm, 2 vCPU, 4 GiB RAM), Python 3.12.3, Django 5.2.19, Gunicorn 23.0.0 with two workers, PostgreSQL 16.15, and psycopg 3.3.9. The app ran under its own non-root account, connected to PostgreSQL over a local Unix socket and listened only on `127.0.0.1:8088`. PostgreSQL listened on localhost. No customer data, internet-facing app or public TLS configuration was involved. The database held one deliberately synthetic row.

## 1. Verify a write through the real application

After applying Django migrations and running `python -m django check`, we started the systemd unit running Gunicorn. The initial `GET /record` returned an empty list. A test endpoint accepted a write only through POST with a valid CSRF token; GET returned 405 and POST without the token returned 403. A permitted POST created exactly one record.

For your own staging application, choose a harmless test action and verify its result through your normal read path. Keep production keys outside source control, run Django's [`check --deploy`](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/) with the actual production settings, and configure your reverse proxy and HTTPS separately. We did not test public HTTPS or claim a hardened deployment here.

## 2. Restart the process and the database separately

Don't restart a live database from a tutorial. Choose a maintenance window, use a staging system, check dependencies, and prepare rollback for the real deployment. In the disposable VM, we used two separate operations on the synthetic fixture:

```sh
sudo systemctl restart motsell-django-qa.service
```

We waited for the application health endpoint, then read the record. Only after that check passed did we restart PostgreSQL:

```sh
sudo systemctl restart postgresql@16-main.service
```

Both services returned new systemd invocation IDs, so this was a real restart, not simply a second HTTP request. The application still returned `{"labels":["synthetic-retention-probe"],"count":1}` after each restart. An independent SQL count agreed. Ten subsequent sequential loopback requests returned the same data.

## 3. Restore the archive into an empty database

The following illustrates our dedicated lab databases, `djangoqa` and `djangoqa_restore`, with the matching local role. Only use these operations in a disposable environment you control. A real application has its own role, database names, migrations and storage requirements. Keep backups private; the archive may contain sensitive data.

We used a new archive path (not an existing backup), inspected the archive's table-of-contents list, checked that the destination did not already exist, created it with the application role as owner, and restored in one transaction:

```sh
(
  set -eu
  umask 077
  archive=$(mktemp /tmp/django-restore-test.XXXXXX)
  sudo -u djangoqa pg_dump -Fc --no-owner --no-privileges \
    -h /var/run/postgresql djangoqa > "$archive"
  pg_restore --list "$archive"

  # In our disposable lab only; createdb refuses an existing database.
  sudo -u postgres createdb --owner djangoqa djangoqa_restore
  test "$(sudo -u djangoqa psql -X -At -v ON_ERROR_STOP=1 \
    -h /var/run/postgresql -d djangoqa_restore \
    -c "SELECT to_regclass('public.probe_probe') IS NULL;")" = t
  sudo -u djangoqa pg_restore --single-transaction --exit-on-error \
    --no-owner --no-privileges -h /var/run/postgresql \
    -d djangoqa_restore < "$archive"
  printf 'Private archive: %s\n' "$archive"
)
```

Stop if any command fails. Do not use `--clean`, overwrite the original database, or restore into a nonempty destination. Our verification independently queried the source before and after and the restored database, with the same ordered `id,label` SQL query and byte representation for hashing.

| Observed result | Value |
| --- | --- |
| Custom archive size | 8,903 bytes |
| Original row count before / after | 1 / 1 |
| Restored row count | 1 |
| SHA-256 of ordered `psql -At` result, all three reads | `19b8e59f92de55df54239dcb4a2867f77644ef321a302fbfb6e5ee71db82e180` |

The source application still returned the original record after the restore. A backup file is not the same thing as successful recovery; the separate read against the restored database is the proof in this exercise. For a real Django app, also check media files, object storage, users, jobs, external services and application behavior against the restored copy. This test covered PostgreSQL, not those other systems.

## What 4 GiB meant in this test

After ten seconds idle, three successive cgroup `MemoryCurrent` observations agreed: the Django/Gunicorn service used about 74.3 MiB, PostgreSQL about 20.6 MiB. The guest reported 3,904 MiB usable RAM, 3,538 MiB available and no swap. These are point measurements of one tiny application and a single-row database, not an estimate of how many requests or users a commercial server can support. Worker count, real queries, cache, background processing and traffic change the required resources.

The useful release check is simple: a real write, a real restart, a separate restore, and an independent data read. Do these on your own application before moving its traffic.

References: [Django deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/), [PostgreSQL 16 pg_dump](https://www.postgresql.org/docs/16/app-pgdump.html), [pg_restore](https://www.postgresql.org/docs/16/app-pgrestore.html). For Compose users, our [separate PostgreSQL restore drill](https://github.com/motsell/compose-migration-lab) tests the same principle with two independent volumes.

MOTSELL Engineering operates a self-managed VPS service. There is an optional [Python VPS configuration and deployment guide](https://motsell.com/en/vps-python?utm_source=github&utm_medium=repository&utm_campaign=python_vps_20261128&utm_content=django_restore_note) for people who need their own Linux server. This exercise does not require a MOTSELL account or purchase. Article prepared with AI assistance; measurements were obtained from an actual isolated run.
