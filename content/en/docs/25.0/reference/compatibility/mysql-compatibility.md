---
title: MySQL Compatibility
weight: 1
aliases: ['/docs/reference/mysql-server-protocol/', '/docs/reference/mysql-compatibility/']
---

## Introduction

Vitess supports MySQL and gRPC server protocols, allowing it to serve as a drop-in replacement for MySQL Server without changes to application code. However, because Vitess is a distributed system, there are compatibility differences to be aware of.

## Table of Contents
1. [Transaction and Isolation Levels](#transaction-and-isolation-levels)
   1. [Transaction Timeouts](#transaction-timeouts)
2. [SQL Support](#sql-support)
   1. [DDL](#ddl)
   2. [Join, Subqueries, Union, Aggregation, Grouping, Having, Ordering, Limit Queries](#join-subqueries-union-aggregation-grouping-having-ordering-limit-queries)
   3. [Prepared Statements](#prepared-statements)
   4. [Stored Procedures](#stored-procedures)
   5. [Views](#views)
   6. [Temporary Tables](#temporary-tables)
   7. [USE Statements](#use-statements)
   8. [Common Table Expressions (CTEs)](#common-table-expressions)
   9. [Window Functions](#window-functions)
   10. [Killing Running Queries](#killing-running-queries)
   11. [SELECT ... INTO Statement](#select--into-statement)
   12. [LOAD DATA Statement](#load-data-statement)
   13. [Create/Drop Database](#createdrop-database)
   14. [User Defined Functions (UDFs)](#user-defined-functions)
   15. [LAST_INSERT_ID](#last_insert_id)
   16. [Replication Statements](#replication-statements)
   17. [Reserved Keywords](#reserved-keywords)
3. [Cross-shard Transactions](#cross-shard-transactions)
4. [Auto Increment](#auto-increment)
5. [Character Set and Collation](#character-set-and-collation)
6. [Data Types](#data-types)
7. [SQL Mode](#sql-mode)
8. [Table Name Case Sensitivity](#table-name-case-sensitivity)
9. [Network Protocol](#network-protocol)
   1. [Authentication Plugins](#authentication-plugins)
   2. [Transport Security](#transport-security)
   3. [X Dev API](#x-dev-api)
10. [Workload](#workload)

---

## Transaction and Isolation Levels

Vitess provides MySQL’s default `REPEATABLE READ` semantics for **single-shard transactions**, ensuring strong consistency within a shard. 
For **multi-shard transactions**, Vitess optimizes for performance and scalability by using `READ COMMITTED` semantics, enabling efficient distributed transactions.

- With **Two-Phase Commit** (2PC) support, Vitess ensures **atomic writes** across shards, making it easier to manage distributed transactions reliably. 
- You can adjust the isolation level at the shard level using the `SET` statement on a connection. 
- `START TRANSACTION` supports MySQL modifiers like `WITH CONSISTENT SNAPSHOT`, `READ WRITE`, and `READ ONLY`, applying them to the next transaction on the same shard. 
- `SET TRANSACTION` allows setting the isolation level at the session scope, influencing how transactions behave at the shard level.

### Optimizing Read Consistency in Multi-Shard Transactions

- If an application requires **strong consistency**, it can issue queries with update locks (SELECT ... FOR UPDATE) to ensure the latest data is read while preventing modifications until the transaction completes. 
- Using Vitess’s two-phase commit (2PC) ensures atomicity for distributed writes, providing reliable transaction execution across shards. 
- For workloads requiring **higher isolation**, transactions can be designed to operate within **single shards**, where `REPEATABLE READ` consistency is fully maintained. 

### Transaction Timeouts

The `transaction_timeout` session variable sets the maximum transaction duration in milliseconds:

```sql
SET transaction_timeout = 5000;
```

The effective timeout is the smaller nonzero value of `transaction_timeout` and the vttablet
`--queryserver-config-transaction-timeout` setting. Setting `transaction_timeout` to `0` removes the session limit,
but the vttablet setting still applies.

---

## SQL Support

While Vitess is mostly compatible with MySQL, there are some limitations. A current list of unsupported queries is maintained in the [Vitess GitHub repo](https://github.com/vitessio/vitess/blob/main/go/vt/vtgate/planbuilder/testdata/unsupported_cases.json).

### DDL

Vitess supports all DDL queries:
- **Managed, online schema changes** (non-blocking, revertible, etc.).
- **Non-managed DDL** is also supported.

Refer to [making schema changes](../../../user-guides/schema-changes) for more details.

### Join, Subqueries, Union, Aggregation, Grouping, Having, Ordering, Limit Queries

Vitess supports most of these query types. For the best experience:
- Leave [schema tracking](../../features/schema-tracking) enabled to leverage full support.

### Prepared Statements

Vitess supports:
- Prepared statements via MySQL binary protocol.
- SQL statements: [`PREPARE`, `EXECUTE`, `DEALLOCATE`](https://dev.mysql.com/doc/refman/8.0/en/sql-prepared-statements.html).

### Stored Procedures

You can call stored procedures (`CALL`) with the following limitations:
- Must be on an **unsharded keyspace** or target a **specific shard**.
- No results can be returned.
- Only `IN` parameters are supported.
- Transaction state cannot be changed by the procedure.

`CREATE PROCEDURE` is not supported through Vitess; create procedures on the underlying MySQL servers directly.

### Views

Views are supported for **sharded keyspaces** as an experimental feature:
- Enable with `--enable-views` on VTGate and `--queryserver-enable-views` on VTTablet.
- Views are only readable (no updatable views).
- All tables referenced by the view must belong to the same keyspace.

See the [Views RFC](https://github.com/vitessio/vitess/issues/11559) for more details.

### Temporary Tables

Vitess has limited support for temporary tables, only for **unsharded keyspaces**:
- Creating a temporary table forces the session to start using [reserved connections](../../query-serving/reserved-conn).
- Query plans in this session won’t be cached.
- The reserved connection (and its temporary tables) is now kept alive for a live session, so Vitess's own idle timeout no longer reclaims it. MySQL's `wait_timeout` still applies exactly as on a direct MySQL connection, so an idle session can still lose its temporary tables, and no application change is needed. See [temporary tables and reserved connections](../../query-serving/reserved-conn/#temporary-tables-and-reserved-connections).

### USE Statements

Vitess allows selecting a keyspace (and shard/tablet-type) using the MySQL `USE` statement:
```sql
USE `mykeyspace:-80@rdonly`
```

Or refer to another keyspace’s table via standard dot notation:

```sql
SELECT * 
FROM other_keyspace.table;
```

#### Tablet-Specific Targeting

Route queries to a specific tablet by alias:

```sql
USE `keyspace:shard@tablet_type|tablet_alias`;
```

For example, to target a specific replica tablet:

```sql
USE `commerce:-80@replica|zone1-0000000100`;
```

All subsequent queries route to the specified tablet until you issue a standard `USE keyspace` or `USE keyspace@tablet_type` statement.

Constraints:
- A shard must be specified
- Bypasses vindex-based routing (like shard targeting)
- Cannot change tablet target mid-transaction

Use cases:
- Debugging specific tablet behavior
- Per-tablet monitoring or cache warming
- Operational tasks requiring stable routing to a specific tablet

### Common Table Expressions
 - Non-recursive CTEs are supported.
 - Recursive CTEs have experimental support; feedback is encouraged.

### Window Functions

Vitess supports window functions in both unsharded and sharded keyspaces, with some restrictions for sharded deployments.

#### Unsharded Keyspaces

Window functions are fully supported in unsharded keyspaces with no restrictions.

#### Sharded Keyspaces

For sharded keyspaces, window functions work without restrictions when the query targets a single shard (e.g., queries with `WHERE id = 5` using a unique vindex on `id`).

For multi-shard queries, window functions require the `PARTITION BY` clause to include all columns of a unique vindex:
- Tables with a single-column unique vindex must include that column in `PARTITION BY`
- Tables with multi-column unique vindexes must include all columns from the vindex in `PARTITION BY`

**Examples:**

```sql
-- Supported: Single-shard query
SELECT id, name, ROW_NUMBER() OVER (PARTITION BY status ORDER BY created_at) as rn
FROM users
WHERE id = 100;

-- Supported: Multi-shard query with unique vindex in PARTITION BY
-- Assumes 'user_id' is a unique vindex
SELECT user_id, order_id, amount,
       ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_date) as rn
FROM orders
WHERE user_id IN (1, 2, 3);

-- Supported: Multi-column unique vindex with all columns in PARTITION BY
-- Assumes 'tenant_id' and 'user_id' together form a unique vindex
SELECT tenant_id, user_id, score,
       RANK() OVER (PARTITION BY tenant_id, user_id ORDER BY score DESC) as rnk
FROM user_scores
WHERE tenant_id = 'A' AND user_id = 'B';

-- NOT Supported: Multi-shard query without unique vindex in PARTITION BY
SELECT id, name, ROW_NUMBER() OVER (PARTITION BY status ORDER BY created_at) as rn
FROM users;
-- Error: VT12001: unsupported: window functions are only supported for single-shard queries

-- NOT Supported: Window function without PARTITION BY on sharded table
SELECT id, name, ROW_NUMBER() OVER (ORDER BY name) as row_num
FROM users;
-- Error: VT12001: unsupported: window functions are only supported for single-shard queries
```

**Limitations:**

- Window functions without a `PARTITION BY` clause are not supported in sharded keyspaces
- Multi-shard queries must partition by all columns of a unique vindex
- Multi-column unique vindexes require all columns in the `PARTITION BY` clause

These restrictions ensure window function calculations remain correct and consistent across shards, as each shard can independently compute window functions over its partition of the data when partitioned by a unique vindex.

### Killing Running Queries

Starting with Vitess v18, you can terminate running queries with the KILL command through VTGate:
 - Issue `KILL connection` or `KILL query` from a new client connection (similar to `ctrl+c` in MySQL shell).
 - You can also ask Vitess to kill queries that run beyond a specified timeout. The timeout can be set per query or globally.
 - `query_timeout_ms` (per-query timeouts).
 - `mysql_server_query_timeout command-line` flag (global default timeout).

### SELECT … INTO Statement

Vitess supports `SELECT ... INTO DUMPFILE` and `SELECT ... INTO OUTFILE` for unsharded keyspaces:
 - Position of `INTO` must be at the end of the query.
 - For sharded keyspaces, you must specify the exact shard with a `USE` statement.

### LOAD DATA Statement

`LOAD DATA` (the counterpart to `SELECT ... INTO OUTFILE`) is supported only in unsharded keyspaces:
 - Must be used similarly to the `SELECT ... INTO` statement.
 - For sharded keyspaces, use the USE Statement to target an exact shard.

### Create/Drop Database

Vitess does not support `CREATE DATABASE` or `DROP DATABASE` by default:
 - A plugin mechanism ([`DBDDLPlugin`](https://github.com/vitessio/vitess/blob/release-21.0/go/vt/vtgate/engine/dbddl.go#L53) interface) exists for provisioning databases.
 - The plugin must handle database creation, topology updates, and VSchema updates.
 - Register the plugin with `DBDDLRegister` and specify `--dbddl-plugin=myPluginName` when running vtgate.

### User Defined Functions

Vitess can track UDFs if you enable the `--enable-udfs` flag on VTGate. More details on creating UDFs can be found in the MySQL Docs.

### LAST_INSERT_ID

Vitess supports `LAST_INSERT_ID` both for returning the last auto-generated ID and for the form `LAST_INSERT_ID(expr)`, which sets the session’s last-insert-id value.

**Example**:

```sql
insert into test (id) values (null); -- Inserts a row with an auto-generated ID
select LAST_INSERT_ID(); -- Returns the last auto-generated ID
SELECT LAST_INSERT_ID(123); -- Sets the session’s last-insert-id value to 123
SELECT LAST_INSERT_ID(); -- Returns 123
```

**Limitation**: When using `LAST_INSERT_ID(expr)` as a SELECT expression in *ordered queries*, MySQL sets the session’s `LAST_INSERT_ID` value based on the *last row returned*. 
Vitess, however, does **not** guarantee which row’s value will be used.

**Example**:

```sql
SELECT LAST_INSERT_ID(col) 
FROM table 
ORDER BY foo;
```

### Replication Statements

Vitess manages MySQL replication between the tablets of each shard, so vtgate does not support statements that manage replication or binary logs:
 - `START REPLICA`, `STOP REPLICA`, `CHANGE REPLICATION SOURCE TO`, `RESET REPLICA` and `RESET BINARY LOGS AND GTIDS`, and their older forms such as `START SLAVE`, `CHANGE MASTER TO` and `RESET MASTER`, return a syntax error, even when you target a specific shard.
 - `PURGE BINARY LOGS` returns an error.
 - Use [`vtctldclient`](../../programs/vtctldclient/) instead: [`StartReplication`](../../programs/vtctldclient/vtctldclient_startreplication/) and [`StopReplication`](../../programs/vtctldclient/vtctldclient_stopreplication/) for a single tablet, and [`PlannedReparentShard`](../../programs/vtctldclient/vtctldclient_plannedreparentshard/) or [`EmergencyReparentShard`](../../programs/vtctldclient/vtctldclient_emergencyreparentshard/) to change the primary of a shard. To point a replica at the current primary of its shard, use [`ReparentTablet`](../../programs/vtctldclient/vtctldclient_reparenttablet/), the closest replacement for `CHANGE REPLICATION SOURCE TO`.

Statements that show replication state, such as `SHOW REPLICA STATUS`, `SHOW BINARY LOGS` and `SHOW BINLOG EVENTS`, are sent to a single tablet and only return the state of that tablet's MySQL server:
 - If you [target a shard](#use-statements), the statement goes to that shard. Otherwise, it goes to a random shard of the keyspace in use, or of any keyspace if none is selected.
 - The statement goes to a tablet of the type you target, which is vtgate's [`--default-tablet-type`](../../programs/vtgate/) (`PRIMARY` unless an operator changes it) if your session doesn't target one. With that default, `SHOW REPLICA STATUS` returns an empty result, because a primary normally has no replication source. For example, after `` USE `commerce:-80@replica` `` it returns the status of a replica in the `-80` shard.
 - To see the replication status of every replica and rdonly tablet, use [`SHOW VITESS_REPLICATION_STATUS`](../../features/show/). To see the replication positions of the tablets in one shard, use [`vtctldclient ShardReplicationPositions`](../../programs/vtctldclient/vtctldclient_shardreplicationpositions/).
 - To stream a shard's binary logs through vtgate, see [Binlog Streaming](../../features/binlog-streaming/).

### Reserved Keywords

Vitess treats certain SQL keywords as reserved, matching MySQL's reserved keyword list. Starting in v25, `DUAL` is a reserved keyword.

#### The DUAL Keyword

`DUAL` is now a reserved keyword in Vitess, matching MySQL behavior:

- Unquoted `DUAL` refers to the virtual pseudo-table for queries that don't need a real table (e.g., `SELECT 1 FROM DUAL`)
- Backtick-quoted `` `dual` `` refers to an actual table named `dual`

**Examples:**

```sql
-- Virtual dual (no real table)
SELECT 1 FROM DUAL;
SELECT NOW() FROM DUAL;

-- Real table named dual (must be backtick-quoted)
SELECT * FROM `dual`;
INSERT INTO `dual` (col) VALUES (1);
```

**Limitations:**

Joining `DUAL` with other tables is not supported, matching MySQL behavior:

```sql
-- NOT Supported: Joining DUAL with other tables
SELECT 42, id FROM DUAL, user;
-- Error: syntax error
```

**Migration Notes:**

In v24 and earlier, real tables named `dual` were inaccessible—even backtick-quoting `` `dual` `` still referred to the virtual DUAL table. In v25, this is fixed: backtick-quoting now correctly references a real table if one exists.

```sql
-- v24 and earlier
SELECT * FROM `dual`;  -- Always referred to virtual DUAL, not a real table

-- v25 and later
SELECT * FROM `dual`;  -- Real table (if it exists)
SELECT * FROM DUAL;    -- Virtual pseudo-table (equivalent to SELECT without FROM)
```

## Cross-shard Transactions

Vitess supports multiple [transaction modes](../../../user-guides/configuration-advanced/shard-isolation-atomicity): `SINGLE`, `MULTI` and `TWOPC` .
 - Default: `MULTI` — multi-shard transactions on a best-effort basis.
 - A single-shard transaction is fully ACID-compliant.
 - Multi-shard commits are done in a specific order; partial commits can be manually undone if needed.

## Auto Increment

Avoid the `auto_increment` column attribute in sharded keyspaces; values won’t be unique across shards.
Use [Vitess Sequences](../../../user-guides) instead — they behave similarly to `auto_increment`.

## Character Set and Collation

Vitess supports ~99% of MySQL collations. For details, see the [collations documentation](../../../user-guides/configuration-basic/collations).

## Data Types

Vitess supports all MySQL data types. Using `FLOAT` as part of a `PRIMARY KEY` is discouraged because it can break features like filtered replication and VReplication.

## SQL Mode

Vitess behaves similarly to `STRICT_TRANS_TABLES` and does not recommend changing the SQL Mode.

## Table Name Case Sensitivity

Toward its clients, Vitess behaves like a MySQL server that runs with `lower_case_table_names=0`. It matches database names, table names, and table aliases exactly, so they are case-sensitive. Vitess also assumes that every MySQL server behind it runs with `0`, which is MySQL's default on Linux. In production, `0` is the only value that Vitess supports, whatever the operating system. Every MySQL server in a production Vitess cluster must use it.

If a MySQL server behind Vitess runs with `1` or `2`, the behavior of Vitess is undefined, on any cluster. For example, DDL that spells a table name in a different case can alter the table when it should fail. Table ACLs and query rules written for a table might not apply to a query that spells its name in a different case. A cluster in this state may appear to work. Write applications and schemas for `0`, and don't rely on how a cluster with `1` or `2` behaves.

VTTablet logs a warning when its MySQL server runs with a value other than `0`, but still serves queries. To find those tablets, read the `MysqlLowerCaseTableNames` gauge. It reports the value that VTTablet read, or `-1` when VTTablet hasn't read the value yet or couldn't read it.

A server most often runs with `1` or `2` by accident, on a development cluster such as a local cluster on macOS. There, `2` is MySQL's default, and MySQL refuses to initialize a data directory with `0` on a case-insensitive volume. To run a macOS development cluster with `0`, put `VTDATAROOT` on a case-sensitive APFS volume, and set `lower_case_table_names=0` in a file that `EXTRA_MY_CNF` names.

MySQL sets `lower_case_table_names` only when it initializes its data directory. To move a production server that runs with `1` or `2` to `0`, dump its data and reload it into a new server initialized with `0`. During the move:

- If the old server ran with `2`, check the dumped view definitions before you reload them. MySQL stores view names, and the table names inside view definitions, in lowercase. A view on a table named `Customer` refers to `customer`, and fails to load on a server that runs with `0` until you correct the name.
- Before you start VTTablet on the new server, make sure that the database has the exact name that VTTablet expects. That name is `vt_` followed by the keyspace name, or the value of `--init-db-name-override`. For a keyspace named `Commerce`, that's `vt_Commerce`, not `vt_commerce`. A server that ran with `1` stores database names in lowercase, and they stay lowercase after the reload. If VTTablet doesn't find its database, it can create an empty one and serve from it. With `--restore-from-backup`, it can instead delete the reloaded data and restore the latest backup.
- Use the exact names that `SHOW TABLES` lists on the new server in applications, the VSchema, routing rules, table ACLs, and query rules. If the old server ran with `1`, those names are all lowercase. If it ran with `2`, tables keep the case from their `CREATE TABLE` statements.

## Network Protocol

### Authentication Plugins

Vitess supports MySQL authentication plugins, such as `mysql_native_password` and `caching_sha2_password`.

### Transport Security

To enable TLS on VTGate:
 - Set `--mysql-server-ssl-cert` and `--mysql-server-ssl-key`.
 - Optionally require client certificates with `--mysql-server-ssl-ca`.
 - If no CA is specified, TLS is optional.

### X Dev API

Vitess does not support the X Dev API.

## Workload

By default, Vitess applies strict limitations on execution time and row counts, often referred to as OLTP mode:
 - These parameters can be tweaked with `queryserver-config-query-timeout`, `queryserver-config-transaction-timeout`, and [others](../../programs/vttablet) on vttablet.
 - You can switch to OLAP mode by issuing:

```sql
SET workload = olap;
```

### Streaming query errors

In OLAP mode, query results are streamed to the client. Starting in v25, if an error occurs after VTGate has already streamed one or more rows of a result, VTGate sends the actual error to the client in place of the result terminator. In v24 and earlier, an error that surfaced mid-stream caused VTGate to drop the connection, so the client saw `ERROR 2013 (HY000): Lost connection to MySQL server during query` instead of the underlying cause.

With this change, the client receives the real error code and message, and the connection remains usable for subsequent queries. For example, a `KILL QUERY` against a streaming session now surfaces `errno 1317` (`context canceled`), and a planner error that only appears once results have begun streaming is reported as itself rather than as a lost connection.

This applies to all streaming query paths, including OLAP-mode queries, multi-statement queries, and prepared-statement execution. Applications whose error handling or retry logic branched on `2013` or lost-connection errors for streaming queries should be updated to handle the real error codes.
