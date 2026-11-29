# Leaving Val Town: test the SQLite schema before moving to a VPS

Val Town's [wind-down announcement](https://blog.val.town/winding-down) gives you two deadlines: code becomes read-only on December 10, 2026, and the remaining services end on January 10, 2027. SQLite and blob storage are excluded from the December read-only transition. You can lose the ability to change the old app while its data is still changing.

Before choosing a server, work out how you will verify the final export. A database with every row in place can still fail the first time the application asks for a report.

## What a successful import can miss

An [open issue in Val Town's migration documentation](https://github.com/val-town/docs.val.town/issues/8), filed on November 24, reports a specific risk: the documented SQLite export can omit views even when row counts, row hashes and foreign-key checks agree. The report is not evidence that every export fails, but it is a good reason to check the schema as well as the data.

We reproduced that distinction independently in a small, synthetic SQLite test, not on Val Town itself. Two tables describe categories and orders. The application's summary comes from the `category_totals` view. We created fresh in-memory copies, first with only the tables and their rows, then with the same schema and rows including the view.

| Check | Original | Tables and rows only | Copy with view |
| --- | --- | --- | --- |
| Categories/orders | 2 / 3 | 2 / 3 | 2 / 3 |
| Deterministic hash of table rows | Matches | Matches | Matches |
| Integrity check / foreign-key violations | ok / 0 | ok / 0 | ok / 0 |
| Summary from the view | A: 5, B: 2 | `no such table: category_totals` | A: 5, B: 2 |

The table data was identical in all three databases. The incomplete copy was structurally valid SQLite, but the report no longer worked. Our test used SQLite 3.43.2 and Python 3.9.6; it did not run the Val Town exporter, port a Val, or test a production VPS.

For your app, record the names and definitions of the required tables, indexes, views and triggers on the source and target, not just row counts. Compare representative query results and application behavior. If a view exists but refers to an omitted table, its mere presence is not enough. Work with only the app's authorized database scope; legacy shared databases may also contain other apps' data.

## Separate code from state

Use the [official migration guide](https://docs.val.town/migration) and its [code-export guidance](https://docs.val.town/migration/github) to inventory the app and the files it imports. A Val Town function is not necessarily a runnable Node service. Identify which imports, runtime helpers, timers, webhooks and environment variables must be adapted. Preserve attribution and keep private source private. Store secret values through your organization's approved secret-management process, not in Git or in a migration report.

The [SQLite migration instructions](https://docs.val.town/migration/render/migrate-sqlite) describe exporting scoped data as SQL, importing into an empty database and verifying it. Export the required blobs separately and compare the object inventory and bytes. [Another open documentation issue](https://github.com/val-town/docs.val.town/issues/6) describes missing legacy blob listings; an empty listing is not proof that there is no data to preserve.

If you choose a self-managed Linux VPS, make the database and uploaded files persistent independently of application redeploys. Decide which process owns the writable SQLite database. A second replica with its own local database is not automatically the same service. Budget for independent backups, a recovery rehearsal, updates and monitoring; the VPS alone does not provide the Val Town runtime.

Our [Linux VPS guide for websites and APIs](https://motsell.com/en/guides/vps-for-websites?utm_source=github&utm_medium=referral&utm_campaign=val_town_migration_20261129&utm_content=guide) explains how to plan server resources, persistent data, HTTPS and rollback. It covers general Linux application hosting, not a Val Town conversion.

## Switch only after the replacement passes

Check your application against a restored test database: an existing report, a disposable new write, a restart, and rejection of unauthorized requests where your app requires authentication. For jobs that send messages or process payments, use a sandbox or test destination and verify retries do not duplicate effects. Keep real secrets and customer data outside public examples.

Plan the final data copy with old writers paused, then verify the target before enabling production writes. Reconcile changes if you roll back. Val Town's [redirect instructions](https://docs.val.town/migration/redirects) say redirects can be edited until December 10 and then become permanent; setting one immediately stops the old val from receiving requests. Many webhook providers will not follow redirects, so update their endpoints directly. Test each move before making it permanent, and retain a recovery copy before January 10.

*Disclosure: MOTSELL Engineering operates a self-managed VPS hosting service. AI assistance was used to prepare this article. The SQLite result is from our local synthetic test; we have not performed or verified a Val Town migration.*
