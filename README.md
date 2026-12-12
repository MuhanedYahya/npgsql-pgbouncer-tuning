# Npgsql + PgBouncer: how the settings fit together

A practical guide to sizing and tuning an Npgsql (.NET) connection pool behind PgBouncer.
Defaults and behaviour come from the official docs (sources at the bottom). "Test" numbers come from
a local Docker Compose setup: a .NET 8 order API using Npgsql 8.0.5, PgBouncer 1.26.1 and
PostgreSQL 16, loaded with k6 at up to 250 virtual users.

## 1. There are three pools, not one

```
 app instance (Npgsql pool)          PgBouncer                                PostgreSQL
 ┌──────────────────────┐   client   ┌──────────────────────────────┐ server  ┌──────────────┐
 │ Min..Max Pool Size   │──conns────▶│ max_client_conn (all clients)│──conns─▶│max_connections│
 │ e.g. 2..15           │            │ default_pool_size per        │         │ (100 default, │
 └──────────────────────┘            │ user+database pair (20)      │         │  3 reserved)  │
 × N instances                       └──────────────────────────────┘         └──────────────┘
```

- **Npgsql pool**: physical connections from one app instance to PgBouncer. `Open()` takes one from
  this pool, `Close()`/`Dispose()` returns it. It never checks a connection is still alive before
  handing it out.
- **PgBouncer client side**: every Npgsql connection is one client. `max_client_conn` caps the total
  from every instance and every app.
- **PgBouncer server side**: real PostgreSQL connections, `default_pool_size` per user+database pair.
  This is the number that actually loads the database.
- **PostgreSQL**: `max_connections` minus `superuser_reserved_connections` (3) is the hard ceiling.

The pool mode decides how clients map to servers:
- **session**: a client keeps one server connection from login to logout, busy or idle. Clients ≈
  servers, so 100 Npgsql connections need 100 server connections, and anything past
  `default_pool_size` waits (`cl_waiting`).
- **transaction**: a client gets a server connection only for the length of a transaction. Many
  clients share few servers. This is why transaction mode exists.
- **statement**: per statement; multi-statement transactions are not allowed. Rarely used.

## 2. Sizing rules

| Rule | Formula | Example values |
|---|---|---|
| All clients fit in PgBouncer | `Σ (Maximum Pool Size × instances)` over every app ≤ `max_client_conn` | 15 × 6 = 90 ≤ 100 |
| One instance never queues for a server (transaction mode) | `Maximum Pool Size` ≤ `default_pool_size` (nice to have, not required) | 15 ≤ 20 |
| Server connections fit in Postgres | `Σ default_pool_size` over every user+db pair (+ `reserve_pool_size`) ≤ `max_connections` − 3 − room for admin tools / migrations / replication | 20 ≤ 97 |
| Server pool isn't oversized | active connections around `(CPU cores × 2) + effective spindles` (PostgreSQL wiki); beyond that more connections compete and slow each other | pick from load tests, not from client count |
| File descriptors | `max_client_conn + default_pool_size × databases × users` must fit PgBouncer's `ulimit -n` | small here |

What goes wrong when they don't fit (all seen in the test setup):
- Npgsql default `Maximum Pool Size=100` with `max_client_conn=100`: **one instance takes every
  client slot**. Under load: `08P01: no more connections allowed (max_client_conn)`. A second
  instance or DBeaver can't connect at all.
- Session mode with 100 clients and 20 servers: 80 clients wait (`cl_waiting=80`), p95 goes to
  seconds, then command timeouts.
- Raising `default_pool_size` instead doesn't help if the queries wait on row locks: the wait just
  moves from PgBouncer into Postgres (`pg_lock_waits` rises).

## 3. Npgsql connection string parameters

Defaults from the Npgsql docs. "TX mode" = PgBouncer `pool_mode = transaction`.

| Parameter | Default | What it does | With PgBouncer TX mode |
|---|---|---|---|
| `Pooling` | true | Npgsql's own pool on/off | Keep it on (opening a new client connection to PgBouncer costs TCP + SCRAM auth each time). The Npgsql docs mention `Pooling=false` as an option; then PgBouncer does all pooling |
| `Maximum Pool Size` | 100 | Max physical connections per instance (per connection string) | Size from section 2. This is the setting that has to "fit" PgBouncer |
| `Minimum Pool Size` | 0 | Connections kept open even when idle | Small (1 to 2). Each one holds a `max_client_conn` slot forever |
| `Connection Idle Lifetime` | 300 s | Idle connections above the minimum are closed after this | Lower (e.g. 60) to give client slots back quickly after a burst. Test: back to 2 connections after 60 s; with the default, all 15 stayed |
| `Connection Pruning Interval` | 10 s | How often the idle check runs | Leave it |
| `Connection Lifetime` | 3600 s since Npgsql 9.0, **0 (off) in 8.x** | Connections older than this are destroyed when returned | Set it (e.g. 300) so connections rebalance after a PgBouncer restart or when PgBouncer instances are behind a load balancer |
| `No Reset On Close` | false | Skips `DISCARD ALL` when a connection is reused from the pool | **Set true in TX mode** (Npgsql compatibility docs). The reset runs on whatever server connection PgBouncer picks, so it resets nothing useful. Test: 102,777 extra `DISCARD ALL` (+56% statements) in 1 min without it. The parameter doc warns it can "leak state", which only matters in session mode where state survives |
| `Max Auto Prepare` | 0 | Auto-prepares the N most used statements (server-side named prepared statements) | 0 is the safe value. If > 0, PgBouncer must track them (`max_prepared_statements` > 0, PgBouncer ≥ 1.21). Test with `Max Auto Prepare=20` and `max_prepared_statements=0`: 62.5% failed, `prepared statement "_autoN" does not exist` |
| `Auto Prepare Min Usages` | 5 | Uses before a statement is auto-prepared | Only matters if Max Auto Prepare > 0 |
| `Timeout` | 15 s | Max wait to open a connection (including waiting for a free slot in Npgsql's pool) | Keep ~15. If the Npgsql pool is exhausted longer than this you get a pool-exhausted error instead of hanging |
| `Command Timeout` | 30 s | Max time per command; Npgsql then sends a cancel request | Time spent waiting in PgBouncer's queue counts here too |
| `Cancellation Timeout` | 2000 ms | How long to wait for the cancel response | Leave it |
| `Keepalive` | 0 (off) | After N seconds idle, Npgsql sends a keepalive query; on I/O error the connection is marked broken and removed. Works on connections idle in the pool | Set it shorter than anything that kills idle connections (PgBouncer `client_idle_timeout`, NAT / load balancer idle timeouts). Doesn't run during a query |
| `Tcp Keepalive`, `Tcp Keepalive Time/Interval` | off | OS-level TCP keepalive | Docs prefer `Keepalive`; TCP keepalive is for long-running queries where app pings can't run |
| `Include Error Detail` | false | Puts server error details in exceptions | Useful in dev; may contain sensitive data |

Things Npgsql won't do for me:
- It **doesn't validate a pooled connection on `Open()`**. The FAQ says a check would be a race
  anyway. Keepalive shrinks the window; retries (e.g. Polly) cover the rest. Test: after PgBouncer
  restarted during a 45 s idle gap, 4 to 10 of 40 requests failed without Keepalive, 0 with
  `Keepalive=30`; with only a 10 s gap, `Keepalive=30` hadn't fired yet and 10 of 40 failed.

## 4. PgBouncer settings that pair with them

Defaults from pgbouncer.org/config.

| Setting | Default | What it does | Pairs with |
|---|---|---|---|
| `pool_mode` | session | When a server connection goes back to the pool | Everything above |
| `max_client_conn` | 100 | Total client connections | `Σ Maximum Pool Size × instances` |
| `default_pool_size` | 20 | Server connections per user+database pair | Postgres `max_connections`; CPU cores |
| `min_pool_size` | 0 | Keep at least this many server connections open | Cold starts after quiet periods |
| `reserve_pool_size` / `reserve_pool_timeout` | 0 / 5 s | Extra server connections if a client waited longer than the timeout | Short spikes; count them in the Postgres limit |
| `max_db_connections` / `max_user_connections` | 0 (no limit) | Hard cap per database / per user across pools | Several users or apps sharing one database |
| `query_wait_timeout` | 120 s | A client waiting this long for a server connection is disconnected | Set **below** Npgsql `Command Timeout` (e.g. 20 to 25 s) if you want a clear PgBouncer error instead of a generic command timeout |
| `query_timeout` | 0 | Cancels queries running longer than this | Safety net above `statement_timeout` |
| `idle_transaction_timeout` | 0 | Disconnects clients sitting "idle in transaction" | In TX mode an idle-in-transaction client pins a server connection; this protects the pool from leaked transactions |
| `client_idle_timeout` | 0 | Closes idle client connections | If set, must be **longer** than Npgsql `Keepalive` and `Connection Idle Lifetime`, or PgBouncer kills connections Npgsql still thinks are good |
| `server_idle_timeout` | 600 s | Closes idle server connections | Server side only; Npgsql doesn't see it |
| `server_lifetime` | 3600 s | Closes unused server connections older than this | Server-side twin of Npgsql `Connection Lifetime` |
| `server_reset_query` | `DISCARD ALL` | Run when a server connection is released | **Only in session mode** unless `server_reset_query_always=1` |
| `server_check_delay` / `server_check_query` | 30 s / empty | Health check on server connections idle longer than the delay | Server side |
| `max_prepared_statements` | 200 in current docs (older versions defaulted to 0; check `SHOW CONFIG`) | Tracks protocol-level prepared statements in TX/statement mode, renaming them and re-creating them on whichever server connection is used | Npgsql `Max Auto Prepare`. SQL-level `PREPARE`/`EXECUTE` still don't work in TX mode; `DISCARD ALL` / `DEALLOCATE ALL` are handled since 1.22 |
| `ignore_startup_parameters` | empty | Startup parameters PgBouncer accepts and ignores | Npgsql sends `extra_float_digits`, hence `ignore_startup_parameters = extra_float_digits` |
| `tcp_keepalive` | 1 | OS keepalive on PgBouncer's sockets | Network level |
| `server_round_robin` | 0 (LIFO) | Spread load across server connections | Multiple Postgres hosts behind DNS |

## 5. What breaks in transaction mode (PgBouncer feature table)

Never works: `SET`/`RESET` (session settings), `LISTEN`, `WITH HOLD` cursors, SQL `PREPARE` /
`DEALLOCATE`, temp tables with `PRESERVE`/`DELETE ROWS`, `LOAD`, session-level advisory locks.
Works: protocol-level prepared statements, if `max_prepared_statements` > 0.

Before switching a service to TX mode, grep its code for those. Most plain CRUD services use none of them.
`SET LOCAL` inside a transaction is fine.

## 6. Timeouts from the request's point of view

```
request → Npgsql pool wait (Timeout 15 s) → PgBouncer queue (query_wait_timeout 120 s)
        → query on Postgres (statement_timeout, PgBouncer query_timeout)
        └──────────── all of it inside Npgsql Command Timeout (30 s) ────────────┘
```

- With defaults, PgBouncer's 120 s queue limit never triggers, because Npgsql gives up at 30 s. The
  heavy test runs showed `Timeout during reading attempt` for exactly this.
- Order of checks: Npgsql pool wait < PgBouncer queue wait < Command Timeout. Then each layer fails
  with its own error, which makes the cause obvious in logs.

## 7. Idle and lifetime settings, lined up

| Side | Npgsql | PgBouncer | Keep this order |
|---|---|---|---|
| Detect dead idle connections | `Keepalive` (30) | `client_idle_timeout` (off), network idle timeouts | Keepalive < every idle killer on the path |
| Shrink after a burst | `Connection Idle Lifetime` (60) | `server_idle_timeout` (600) | independent; client side frees `max_client_conn` slots, server side frees Postgres backends |
| Recycle old connections | `Connection Lifetime` (300) | `server_lifetime` (3600) | independent |
| Floor | `Minimum Pool Size` (2) | `min_pool_size` (0) | instances × Npgsql minimum is always held in `max_client_conn` |

## 8. Example values and why

```
Npgsql:   Maximum Pool Size=15; Minimum Pool Size=2; Connection Idle Lifetime=60;
          Connection Lifetime=300; No Reset On Close=true; Max Auto Prepare=0;
          Keepalive=30; Timeout=15; CommandTimeout=30
PgBouncer: pool_mode=transaction; max_client_conn=100; default_pool_size=20
Postgres:  max_connections=100
```

- 15 per instance → 6 instances fit 100 client slots; one instance never waits for one of the 20
  servers.
- 20 servers ≤ 97 usable Postgres connections, room left for admin tools.
- No Reset On Close / Max Auto Prepare=0 → no wasted `DISCARD ALL`, nothing that needs a sticky
  server connection.
- Idle Lifetime 60 → client slots back within ~1 min of a burst.
- Keepalive 30 → dead pooled connections found after a 30+ s gap.
- Measured: after moving a slow external call out of the checkout transaction, this setup ran 935 req/s, 0% failed, p95 273 ms at 250
  users, `cl_waiting` 0. The same code with Npgsql defaults also passed, but one instance held all
  100 PgBouncer client slots.

What the connection string can't fix: transactions that hold locks for a long time (for example an external
payment call made inside the transaction). Pool settings only decide where the wait happens.

## 9. What to watch

PgBouncer admin (`psql ... dbname=pgbouncer`):
- `SHOW POOLS`: `cl_waiting` > 0 and `maxwait` growing = not enough server connections, or
  transactions too long. `sv_active` = `default_pool_size` all the time = pool saturated.
- `SHOW STATS`: `avg_wait_time` (time clients wait for a server), `avg_xact_time`.
- `SHOW CLIENTS`: count per user, to check instances × pool size.

PostgreSQL: `pg_stat_activity` (states, `idle in transaction`, `wait_event_type = 'Lock'`),
`pg_blocking_pids()`, `pg_stat_statements` (e.g. `DISCARD ALL` counts).

## Sources

- Npgsql connection string parameters: https://www.npgsql.org/doc/connection-string-parameters.html
- Npgsql compatibility notes (PgBouncer): https://www.npgsql.org/doc/compatibility.html
- Npgsql keepalive: https://www.npgsql.org/doc/keepalive.html
- Npgsql FAQ (broken pooled connections): https://www.npgsql.org/doc/faq.html
- PgBouncer configuration: https://www.pgbouncer.org/config.html
- PgBouncer features by pool mode: https://www.pgbouncer.org/features.html
- PgBouncer SHOW commands: https://www.pgbouncer.org/usage.html
- PgBouncer changelog (1.21 prepared statements, 1.22 DISCARD ALL support): https://www.pgbouncer.org/changelog.html
- Crunchy Data, prepared statements in transaction mode: https://www.crunchydata.com/blog/prepared-statements-in-transaction-mode-for-pgbouncer
- PostgreSQL wiki, number of database connections: https://wiki.postgresql.org/wiki/Number_Of_Database_Connections
