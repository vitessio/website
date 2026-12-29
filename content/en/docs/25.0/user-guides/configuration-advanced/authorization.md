---
title: Configuring Authorization
weight: 10
aliases: ['/docs/user-guides/authorization/'] 
---

A common question is how to enforce fine-grained access control in Vitess.
This question comes up because Vitess uses connection pooling with fixed
MySQL users at the VTTablet level, and implements its own authentication
at the VTGate level. As a result, you cannot use the normal MySQL GRANTs
system to give certain application-level MySQL users more or less permissions
than others.

The MySQL GRANT system is very extensive, and we have not reimplemented
all of this functionality in Vitess.  What we have done is to enable you
to provide authorization via table-level ACLs, with a few basic
characteristics:

 * Individual users can be assigned 3 levels of permissions:
   * Read (corresponding to read DML, e.g. `SELECT`)
   * Write (corresponding to write DML, e.g. `INSERT`, `UPDATE`, `DELETE`)
   * Admin (corresponding to DDL, e.g. `ALTER TABLE`)
 * Permissions are applied on a specified set of tables, which can be
   enumerated or specified by regex.

## VTTablet parameters for table ACLs

Note that the Vitess authorization via ACLs are applied at the VTTablet
level, as opposed to on VTGate, where authentication is enforced.
There are a number of VTTablet command line parameters that control the
behavior of ACLs.  Let's review these:

 * `--enforce-tableacl-config`:  Set this to `true` to ensure VTTablet will not
   start unless there is a valid ACL configuration. This is used to
   catch misconfigurations resulting in blanket access to authenticated
   users.
 * `--queryserver-config-enable-table-acl-dry-run`:  Set to `true` to check the
   table ACL at runtime, and only emit the
   [TableACLPseudoDenied](../../configuration-basic/monitoring)
   metric if a request would have been blocked. The request is then
   allowed to pass, even if the ACL determined it should
   be blocked.  This can be used for testing new or updated ACL policies.
   Default is `false`.
 * `--queryserver-config-strict-table-acl`: Set to `true` to enforce table ACL
   checking.  **This needs to be enabled for your ACLs to have any effect.**
   Any users that are not specified in an ACL policy will be denied.
   Some statement types are also denied under strict table ACL. See
   [Statements denied under strict table ACL](#statements-denied-under-strict-table-acl).
   Default is `false`.
 * `--queryserver-config-acl-exempt-acl`:  Allows you to specify the name
   of an ACL (see below for format) that is exempt from enforcement.
   Allows you to separate the rollout and the subsequent enforcement of
   a specific ACL.
 * `--table-acl-config`: Path to a file defining the table ACL config.
 * `--table-acl-config-reload-interval`:  How often the `table-acl-config`
   should be reloaded.  Set this to allow you to update the ACL file on
   disk, and then have VTTablet automatically reload the file within this
   period.  Default is not to reload the ACL file after VTTablet startup.
   Note that even if you do not set this parameter, you can always force
   VTTablet to reload the ACL config file from disk by sending a SIGHUP
   signal to your VTTablet process.

## Statements denied under strict table ACL

When `--queryserver-config-strict-table-acl` is enabled, VTTablet fails closed
for statement types whose table set it cannot determine. Rather than skip the
ACL check for these statements, it denies them. The affected statements are
`DO`, `CALL`, `REPAIR`, `OPTIMIZE`, `LOAD DATA`, and any statement that calls
a stored function, described in
[Statements that call a stored function](#statements-that-call-a-stored-function).
This closes a security gap:
non-exempt callers could otherwise use these statements to reach tables their
ACL denied.

Because VTTablet cannot determine which tables the statement touches, a grant
on specific tables cannot cover it. Two kinds of callers can still run these
statements:

 * A caller listed in `readers`, `writers`, and `admins` of an ACL rule whose
   `table_names_or_prefixes` is `%` can run `DO`, `REPAIR`, `OPTIMIZE`, and
   statements that call a stored function.
   That caller can already read, write, and alter every table, so these
   statements cannot reach anything beyond its grants. All three roles are
   required, because no role implies another: a caller that is only an admin
   on `%` is still denied. A `%` rule covers every table, so it must be the
   only rule in the config. Even this caller cannot run `CALL` or `LOAD DATA`.
   A `SQL SECURITY DEFINER` procedure runs with its definer's privileges, and
   `LOAD DATA INFILE` reads files on the server. Table ACL grants neither.
 * A caller in the exempt ACL can run all of these statements. Name the ACL with
   `--queryserver-config-acl-exempt-acl`; exempt callers skip table ACL
   checks entirely. The name you list there is the `name` field of an ACL
   rule, described in
   [Format of the table ACL config file](#format-of-the-table-acl-config-file).

Every other caller is denied, including callers whose grants on specific
tables would otherwise be sufficient.

To gauge impact before enforcing, enable
`--queryserver-config-enable-table-acl-dry-run`. The denial is then only
recorded, emitting the
[TableACLPseudoDenied](../../configuration-basic/monitoring) metric, and the
statement still runs. These checks have no table to name, so they carry
`undetermined-table-set` in the `TableName` label and an empty `TableGroup`
label. Look for `undetermined-table-set` in `TableACLPseudoDenied` and `TableACLDenied` for
denied statements, and in `TableACLAllowed` for `DO`, `REPAIR`, `OPTIMIZE`, and
statements that call a stored function, run by a caller with every role on `%`.

When strict table ACL is off, which is the default, nothing changes and these
statements run as before.

### Statements that call a stored function

A stored function runs its body with its definer's privileges, and that body
can read and write tables that the calling statement does not name. A
statement such as `SELECT f()`, or an `UPDATE` whose `WHERE` clause calls
`f()`, could otherwise reach tables that the caller's ACL denies. Under strict
table ACL, VTTablet denies any statement that calls a stored function, in the
same way as `DO`, and the denial names the function. The callers described
above can still run it.

Functions built into MySQL, and loadable functions installed in it, still
run. Because the set of these functions differs between MySQL versions and
servers, VTTablet asks MySQL which function names are built in. It checks
common names when the tablet starts and after each schema reload (see
`--queryserver-config-schema-reload-time`), and checks any other name the
first time a statement calls it. VTTablet asks MySQL only when strict table
ACL or its dry run is on.

Before you enforce this check, note the following behavior:

 * The table ACL denies a function that MySQL does not know, such as a
   misspelled name. The caller gets the table ACL denial, not MySQL's error
   that the function does not exist.
 * When VTTablet cannot get an answer from MySQL about a function, a caller
   who would be denied a stored function gets an error. The next attempt
   asks MySQL again.
 * After you install a loadable function, a statement that was denied for
   calling it stays denied until the next schema reload.
 * When a stored function replaces a loadable function of the same name,
   statements that call it stay allowed. VTTablet denies them once it asks
   MySQL again after the next schema reload.
 * VTTablet does not check calls to functions in the `sys` database, so it
   does not cover a function that an operator creates there.
 * VTTablet does not check functions that a view, a trigger, or a generated
   column calls.

## Warning regarding ACL reloading

If you choose to reload the ACL config manually or on an interval,
and you are using the `-enforce-tableacl-config` option, your VTTablet
processes **will exit** if your table ACL config file contains an invalid
configuration at reload time. While this might be unexpected, this ensures
the highest level of security. Accordingly, it is very important to test
your ACL config thoroughly before applying, pay attention to access
permissions on the ACL config file, etc.

## Format of the table ACL config file

The file specified in the `--table-acl-config` parameter above is a JSON
file with the following example to explain the format:

```json
{
    "table_groups": [
        {
            "name": "aclname",
            "table_names_or_prefixes": [
                "%"
            ],
            "readers": [
                "vtgate-user1"
            ],
            "writers": [
                "vtgate-user2"
            ],
            "admins": [
                "vtgate-user3"
            ]
        },
        { "... more ACLs here if necessary ..." }
    ]
}
```

Notes:

 * `name`: This is the name of the ACL (`aclname` in the example above) and is
   what needs to be specified in `--queryserver-config-acl-exempt-acl`,
   if you need to exempt a specific ACL from enforcement.
 * `table_names_or_prefixes`:  A list of strings and/or regexes that allow
   a rule to target a specific table or set of tables.  Use `%` as in the
   example to specify all tables.  Note that only the SQL `%` "regex"
   wildcard is supported here at the moment.
 * `readers`:  A list of VTGate users, specified by their [UserData](../../configuration-advanced/user-management/#userdata)
   field in the authentication specification, that are allowed to read the
   tables targeted by this ACL rule. Typically allows `SELECT`.
 * `writers`:  A list of VTGate users that are allowed to write to the tables
   targeted by this ACL rule. Typically allows `INSERT`, `UPDATE` and `DELETE`.
 * `admins`:  A list of VTGate users that are allowed admin privileges on
   the tables targeted by this ACL rule.  Typically allows DDL privileges,
   e.g. `ALTER TABLE`. Note that this also includes some commands that might
   be thought of as DML, which are really DDL, like `TRUNCATE`)
 * Note that `writers` privilege does not imply `readers` privilege, and `admins`
   privilege does not imply `readers` or `writers`.  You need to therefore
   add your users to each list explicitly if you want them to have that
   level of access.
 * You cannot use multiple ACL rules to target the same (sub)set of tables.
   Therefore the tablenames specified by `table_names_or_prefixes`
   (or expanded by regexes) need to be non-overlapping between ACL rules.
   Additionally, you cannot have duplicate tablenames or overlapping regexes
   in the `table_names_or_prefixes` list in a single ACL rule.

## Example

Let's assume your Vitess cluster already has two keyspaces setup:

 * `keyspace1` with a single table `t` that should only be accessed by `myuser1`
 * `keyspace2` with a single table `t` that should only be accessed by `myuser2`

For the VTTablet configuration for `keyspace1`:
```sh
$ cat > acls_for_keyspace1.json << EOF
{
  "table_groups": [
    {
      "name": "keyspace1acls",
      "table_names_or_prefixes": ["%"],
      "readers": ["myuser1", "vitess"],
      "writers": ["myuser1", "vitess"],
      "admins": ["myuser1", "vitess"]
    }
  ]
}
EOF

$ vttablet --init-keyspace "keyspace1" --table-acl-config=acls_for_keyspace1.json --enforce-tableacl-config --queryserver-config-strict-table-acl ........
```

Note that the `%` specifier for `table_names_or_prefixes` translates to
"all tables".

Do the same thing for `keyspace2`:
```sh
$ cat > acls_for_keyspace2.json << EOF
{
  "table_groups": [
    {
      "name": "keyspace2acls",
      "table_names_or_prefixes": ["%"],
      "readers": ["myuser2", "vitess"],
      "writers": ["myuser2", "vitess"],
      "admins": ["myuser2", "vitess"]
    }
  ]
}
EOF

$ vttablet --init-keyspace "keyspace2" --table-acl-config=acls_for_keyspace2.json --enforce-tableacl-config --queryserver-config-strict-table-acl ........
```

With this setup, the `myuser1` and `myuser2` users can only access their respective keyspaces, but the `vitess`
user can access both.

```sh
# Attempt to access keyspace1 with myuser2 credentials through vtgate
$ mysql -h 127.0.0.1 -u myuser2 -ppassword2 -D keyspace1 -e "select * from t"
ERROR 1045 (HY000) at line 1: vtgate: http://vtgate-zone1-7fbfd8cc47-tchbz:15001/: target: keyspace1.-80.primary, used tablet: zone1-476565201 (zone1-keyspace1-x-80-replica-1.vttablet): vttablet: rpc error: code = PermissionDenied desc = table acl error: "myuser2" [] cannot run PASS_SELECT on table "t" (CallerID: myuser2)
target: keyspace1.80-.primary, used tablet: zone1-1289569200 (zone1-keyspace1-80-x-replica-0.vttablet): vttablet: rpc error: code = PermissionDenied desc = table acl error: "myuser2" [] cannot run PASS_SELECT on table "t" (CallerID: myuser2)
$
```

Whereas myuser1 is able to access its keyspace without error:
```sh
$ mysql -h 127.0.0.1 -u myuser1 -ppassword1 -D keyspace1 -e "select * from t"
$
```

## Reads checked inside other statements under strict table ACL

Under [`--queryserver-config-strict-table-acl`](#vttablet-parameters-for-table-acls), VTTablet stops a caller from
reading or writing a table it lacks a grant for by embedding that access in
a statement other than a plain `SELECT`. It checks the tables read *inside*
such statements, treating each embedded read like a `SELECT` of the same
tables, so the caller needs read (`readers`) access to them. This does not
change the Read/Write/Admin model described above.

The statements checked this way, and the access each embedded read
requires, are:

 * `CREATE TABLE ... AS SELECT`: read access on every source table the
   `SELECT` reads, including through CTEs, joins and unions, plus admin
   access on the table being created.
 * `CREATE VIEW ... AS SELECT` and `ALTER VIEW ... AS SELECT`: read access
   on every source table the `SELECT` reads. A view reads nothing when it is
   defined, but whenever it is queried it reads its source tables as
   VTTablet's own MySQL user, and the ACL then sees only the view's name. So
   VTTablet checks the source tables when the view is defined, as MySQL
   requires read access on them to create the view.
 * `EXPLAIN <statement>`, in any format, and `DESCRIBE <statement>`: the
   explained statement's own access, which is write access for a DML
   statement and read access for a `SELECT`, because MySQL requires the
   explained statement's privileges. `EXPLAIN ANALYZE` runs the statement,
   and a plain `EXPLAIN` reads too: MySQL reads single-row tables and
   evaluates uncorrelated subqueries while it plans, and the plan reveals the
   outcome (an `Impossible WHERE`). This covers the `EXPLAIN` that `VEXPLAIN
   MYSQLPLAN` sends to each shard.
 * `SHOW ... WHERE <expr>`: read access on any table a subquery in the
   `WHERE` filter reads, because MySQL evaluates the filter. This covers
   `SHOW VITESS_MIGRATIONS ... WHERE`.
 * `SET` run as a statement: read access on any table a subquery in its
   expressions reads.

VTTablet does not check the subject of a `SHOW`, such as the table in
`SHOW COLUMNS FROM <table>`: a `SHOW` names that table rather than reading
it, so it needs no extra grant. Only a subquery in the `SHOW`'s `WHERE`
filter is checked.

When VTTablet cannot fully parse a `CREATE TABLE`, it cannot determine
which tables the statement reads. Cases VTTablet cannot parse include the
row-copying forms `CREATE TABLE <table> (SELECT ...)` and `AS TABLE <source>`,
an `EXCEPT` or `INTERSECT` source, and any other syntax it does not support.
Under strict table ACL it denies such a statement, returning a
`PERMISSION_DENIED` (`PermissionDenied`) error that reports the command was
denied `for a table set that cannot be determined`.

Two kinds of callers can still run such a statement:

 * A caller listed in `readers`, `writers`, and `admins` of an ACL rule whose
   `table_names_or_prefixes` is `%`. It already holds every role on every
   table, so the statement cannot reach anything beyond its grants. A caller
   missing any one of the three roles on `%` is denied.
 * A caller in an ACL that an operator adds to
   [`--queryserver-config-acl-exempt-acl`](#vttablet-parameters-for-table-acls)
   in the VTTablet configuration.

An exempt ACL bypasses all strict-table-ACL
enforcement, not only the unparseable-`CREATE TABLE` denial: its callers also
skip the base read, write and admin checks and every embedded-read check in this
section. Exempting an ACL therefore reopens that access. Schema operations invoked through
TabletManager RPCs, such as `ApplySchema` (which vtctld calls), are
unaffected: the tablet executes the DDL directly against MySQL over its
own `dba` connection, which bypasses the query-service path that table
ACL checks.

This checking applies only under strict table ACL, which is off by default
(`--queryserver-config-strict-table-acl` defaults to `false`). Turning it
on denies a caller that is under-granted for one of the statements above.
It also denies an unparseable `CREATE TABLE` unless the caller is exempt or
holds every role on `%`. This
trade-off applies to operators who already run strict table ACL. Preview
the impact with a dry run before you enforce it.

Under a dry run (`--queryserver-config-enable-table-acl-dry-run`), these
prospective denials are recorded rather than enforced. A check for a
statement whose table set could not be determined carries the table-label
value `undetermined-table-set` on the `TableACLPseudoDenied`, `TableACLDenied`,
and `TableACLAllowed` [metrics](../../configuration-basic/monitoring), which
lets you tell it apart from a per-table check while you gauge impact.

## Connection settings cannot contain subqueries or stored function calls under strict table ACL

A connection setting is a session system-variable setting (a `SET` of a
system variable) that VTTablet applies to the connection it uses for the
session. A setting is applied to the connection without a table ACL check,
so any table a subquery in it reads would go unchecked. Under strict table
ACL, VTTablet therefore rejects a connection setting whose expression
contains a subquery, before it acquires a connection for the session.
Connection settings must be constant expressions. Without strict table ACL
the setting is accepted, because there is then nothing for the check to
protect.

For the same reason, VTTablet rejects a connection setting that calls a
stored function, whose body would run with no table ACL check. It rejects
such a setting for every caller, including callers in the exempt ACL.
Built-in and loadable functions are accepted, as described in
[Statements that call a stored function](#statements-that-call-a-stored-function).

A dry run (`--queryserver-config-enable-table-acl-dry-run`) accepts such a
setting, as it does any request the table ACL would deny. A connection
setting has no caller or table to record a denial against, so VTTablet does
not count it in the `TableACLPseudoDenied` metric. Instead, it logs a
throttled warning that names the setting strict table ACL would reject. With
`--sanitize-log-messages`, the warning shows only the variables the setting
sets, not their values. As with the other dry-run checks, VTTablet logs this
warning whether or not strict table ACL is on. Review these warnings before
you turn off dry run. They show, for example, an older vtgate that still
sends a targeted session's `SET` expression as written instead of its value.

When the setting is rejected (strict table ACL on, dry run off), VTTablet
returns an `INVALID_ARGUMENT` error,
`connection setting must not contain a subquery: <setting>`, or
`connection setting must not call function '<name>', which is not built into MySQL`.
Use a constant value instead.

This differs from a `SET` run as a statement, which is not rejected. Its
expressions are ACL-checked as described above, so a subquery in a `SET`
statement needs read access on the tables the subquery reads.

## Negative ACLs

If you want to set up an authorization structure like the following:

 * Assume a database with the tables `t1`, `t2` and `t3`, and the database
 (`vtgate`) users `regular` and `privileged`.
 * Give read and write access to only tables `t1` and `t2` to user `regular`.
 * **Only** give user `privileged` access to read or write table `t3`.

You will need to construct an ACL config with two ACLs, and enumerate all the necessary table names in each ACL
(`t1` and `t2` in the first ACL;  `t3` in the second ACL). This type of configuration could be called "completely specified".

However, every time a non-privileged table is added to the schema, the
ACL config needs to be updated to add the table name to the config, or
user `regular` will not have access to it. For schemas with large numbers
of tables, and that change frequently, this can be a burden.

In general, it is not possible to express a "negative" target ACL in Vitess'
ACL config syntax, e.g.:  `Give this user access to all tables except these
specific ones`. It is possible to express an ACL config that is
equivalent to the above "completely specified" ACL config, but somewhat
easier to manage, even for large numbers of tables.

Consider the following example:

  * Your schema has a 100+ tables.
  * You regularly add new tables.
  * You have a special set of tables called `secret` and `supersecret`
    that you only want a specific `vtgate` user called `super` to have
    access to.
  * You have 3 other users:
    * `readonly` for read access to all tables, except `secret` and
      `supersecret`
    * `readwrite` for read and write access to all tables, except `secret`
       and `supersecret`
    * `dba` for read, write and admin access to all tables, except
      `secret` and `supersecret`.
  * You only a few other tables that start with the letter `s`, called
    `s1`, `s2`, `s3`.
  * We assume you do not use table names with upper case or other
    characters.

The idea of this configuration is that you construct access to the
non-sensitive data using wildcards of table names for each letter
of the alphabet. You then only need to specify table names fully for
the letter of the alphabet that our "special" tables start
with. In other words this still requires us to specify a list of table names, but
only for the letters of the alphabet that the "special" tables start
with. 

Here is the ACL config that satisfies the requirements:

```json
{
  "table_groups": [
    {
      "name": "acl1",
      "table_names_or_prefixes": ["a%", "b%", "c%", "d%", "e%", "f%", "g%", "h%", "i%", "j%", "k%", "l%", "m%", "n%", "o%", "p%", "q%", "r%", "t%", "u%", "v%", "w%", "x%", "y%", "z%", "s1", "s2", "s3"],
      "readers": ["readonly", "readwrite", "dba"],
      "writers": ["readwrite", "dba"],
      "admins": ["dba"]
    },
    {
      "name": "acl2",
      "table_names_or_prefixes": ["secret", "supersecret"],
      "readers": ["super"],
      "writers": ["super"],
      "admins": ["super"]
    }
  ]
}
```

Now, with the above ACL config, you only need to update the ACL config
if you add a new table that starts with the letter `s`.
