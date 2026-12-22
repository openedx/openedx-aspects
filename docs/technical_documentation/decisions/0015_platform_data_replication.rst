15. Replicate platform data to ClickHouse with change data capture
##################################################################

Status
******

Proposed

Context
*******

Aspects keeps a copy of platform data in ClickHouse so that reports can show it: enrollments, learner profiles,
external identifiers, tags, taxonomies, pathways, competencies, and courses with their blocks. Today each kind of data
has an event sink in platform-plugin-aspects: a signal receiver queues one Celery task per change, the task serializes
the record and inserts it into ClickHouse (see :doc:`0011_course_block_data`).

`Issue #444`_ asks to replace the event sinks, because they "can be slow, cause performance problems with Celery, or
increase costs by needing to run more workers", with a solution that is reliable, performant, well supported and
lightweight (no Kafka). It names three change data capture (CDC) tools: PeerDB, Altinity Sink Connector Lightweight and
mysql_ch_replicator.

A proof of concept compared, for course enrollments, CDC with two of those tools and a transactional outbox
(`platform-plugin-aspects#288`_), in the same ``tutor dev`` environment and with the same tests (MySQL 8.4.11,
ClickHouse 25.8.11). With both CDC tools, the tool copies ``student_courseenrollment`` and ``auth_user`` from the MySQL
binary log into ReplacingMergeTree tables in ClickHouse, and two materialized views build ``course_enrollment`` rows
from the copies. The proof of concept came before this ADR, which came out of its findings, so it does not implement
all of it; the gaps found in review are fixed in the implementation.

The timings below come from single changes in ``tutor dev`` on a developer laptop. They show relative behaviour, depend
on the machine and the environment, and can vary widely in production.

* **CDC with Altinity Sink Connector Lightweight** (``2.11.0-lt``, Debezium 3.1.3). The row reached ClickHouse 0.17 s
  after the change (today's sink: 0.26 s). The connector recovered by itself from every outage tried: connector stopped
  (delivered 7.8 s after start), ClickHouse down for 4 minutes (7.5 s after it came back) and unread binary log purged
  (it took a new snapshot by itself in 5.4 s). Nothing was lost. It also delivered what today's sink never sees: mode
  changes, username changes, changes made directly in MySQL and every intermediate state. A column filter kept
  ``auth_user`` down to ``id`` and ``username``, so logins added no rows. It needed about 250 lines in Tutor and 230 in
  dbt, and none in the LMS.
* **CDC with mysql_ch_replicator** (``0.1.16``). It is a lighter Python service with a short configuration, and it
  handled the initial copy, the LMS and direct MySQL changes, the tool being stopped (10.3 s after start) and the
  ClickHouse outage (10.6 s after it came back) without manual steps. Its latency was 1.77 s, because it batches, and it
  collapses the versions of a row inside a batch. When the unread binary log was purged, the change never arrived: the
  tool kept showing as running while it looped on a MySQL error, later changes were not replicated either, and recovery
  needed a manual reset that truncates the copies. It has no column filter, so ``auth_user`` reached ClickHouse with
  password hashes, emails and names, and every login added one ``course_enrollment`` row per enrollment of the user.
  It keeps its position in a persistent volume.
* **Outbox.** It reuses the serializers and lost nothing, but it writes inside every LMS transaction, needs a scheduler,
  delivers on the next run plus about 10 s, and collapses the changes made between runs (42 changes became 1 row).
* **Today's sink** lost the change made while ClickHouse was down, and never sent mode changes or direct MySQL changes.

**Validation at scale**

The Altinity connector was then run with a large data set, to measure what the proof of concept could not: how long
a full copy takes, how much it slows MySQL, and how bursts of enrollments behave. It ran with its proof-of-concept
configuration (no tuning, no memory limit), plus two fixes to the materialized views: ``time_last_dumped`` derived from
the copy's ``_version``, and an inner join with the user copy so that no row is written before its user arrives.

Scenario: a developer laptop (8 cores, 15 GB RAM) with ``tutor dev``, 1,000,077 users and 5,103,146 enrollments in
about 1,100 courses (the xapi-db-load "large" distribution, plus one course with 100,000 enrollments). This size is a
chosen reference, not a real installation. Every run starts from the same restored database.

*Snapshots.* The connector copies the whole data set: first into empty copies (initial snapshot), then again after the
binary log was purged while it was stopped (re-snapshot, which ``when_needed`` triggers by itself). To see the effect
on the LMS database, a probe made one small read and one small write on MySQL every second; p95 is the latency that
95 % of them stayed under. "At rest" is the same measurement just before the snapshot started.

.. list-table::
   :header-rows: 1
   :widths: 34 33 33

   * - Measurement
     - Initial snapshot
     - Re-snapshot
   * - Duration
     - 553.5 s (9.2 min)
     - 1,390.6 s (23.2 min)
   * - Rows in the target table
     - 5.1M, one per enrollment
     - 5.1M → 15.3M (about 2 extra per enrollment)
   * - Connector memory: JVM heap / container
     - 351 MiB / 741 MiB
     - 328 MiB / 679 MiB
   * - MySQL read p95 / max (at rest)
     - 9.0 / 226 ms (8.5 / 17 ms)
     - 9.3 / 140 ms (8.7 / 46 ms)
   * - MySQL write p95 / max (at rest)
     - 22 / 96 ms (17 / 22 ms)
     - 23 / 118 ms (13.5 / 95 ms)
   * - InnoDB history length, max (at rest)
     - 532 (27)
     - 1,352 (26)
   * - Locks
     - shared metadata locks only, no table locks
     - same

The re-snapshot takes longer and adds about 2 rows per enrollment because every re-sent user makes the user view
rewrite all of that user's enrollments, and every re-sent enrollment makes the enrollment view write it again.

*Bursts.* ``CourseEnrollment.enroll`` called in a loop from the LMS shell (about 10 enrollments per second) for
existing users, once with CDC and once with today's Celery sink, never at the same time. Lag is the time from the
enrollment's ``created`` in MySQL to its row in ClickHouse. The last two runs stop ClickHouse for 60 s, or kill the
consumer (the connector, or the Celery worker) for 30 s, 5 s after the burst starts. The rate of about 10 enrollments
per second is the limit of the loop in the LMS shell, not of the connector: these runs measure lag and loss, not the
connector's maximum throughput.

.. list-table::
   :header-rows: 1
   :widths: 34 33 33

   * - Burst
     - CDC: lost; lag p95 / max
     - Today's sink: lost; lag p95 / max
   * - 1k
     - 0; 1.07 / 1.62 s
     - 0; 0.79 / 1.11 s
   * - 10k
     - 0; 0.94 / 1.75 s
     - 0; 0.81 / 4.01 s
   * - 10k into the 100k course
     - 0; 0.95 / 2.33 s
     - 0; 0.80 / 2.88 s
   * - 10k, ClickHouse down 60 s
     - 0; 30.04 / 73.14 s (recovered by itself)
     - **665**; 0.80 / 69.23 s (failed tasks, no retry)
   * - 10k, consumer killed 30 s
     - 0; 1.20 / 36.21 s (resumed from its position)
     - **1**; 14.49 / 45.52 s (the task in flight)

During the 10k burst the connector used 3.7 % CPU on average and 293 MiB of memory at most.

*Baseline.* The measurements at scale above are a baseline taken on a developer laptop. Later runs of the same
scenario, such as the implementation or a new connector version, are compared against them. Timings depend on the
machine, so other hardware needs its own baseline.

*Not tested.* These cases were not measured:

* the connector's maximum throughput (see *Bursts*);
* a busy primary: the effect on MySQL was measured with one small read and one small write per second, so the history
  length figures say little about production write load;
* larger installations: a linear projection from the measured re-snapshot, on this hardware, gives about 7.5 hours for
  100M enrollments;
* bulk enrollment in a single transaction;
* a ClickHouse cluster;
* a memory limit on the connector;
* recovery after turning GTIDs on under a running connector;
* production hardware.

The operational cases (snapshot modes, read replica, failover, schema changes, deletes) were run on a small data set
(27 users, 26 enrollments); their results are in Consequences.

Only data stored in MySQL can be copied. Course blocks live in the modulestore (MongoDB), so the course data keeps
the decision of :doc:`0011_course_block_data` until course content leaves the modulestore.

Decision
********

**CDC delivers platform data stored in MySQL**

Every event sink whose data lives in MySQL will be delivered to ClickHouse by log-based CDC with the Altinity Sink
Connector Lightweight, instead of one Celery task per change:

* course enrollments (the first one, tested by the proof of concept);
* learner profiles and external identifiers (personal information);
* tags, taxonomies and object tags;
* pathways and pathway enrollments;
* learner competency status and course competency status.

Courses, course blocks and custom courses (CCX) follow the same decision once their content no longer lives in the
modulestore. Until then they keep the course publish sink.

**How the data flows**

* The connector copies the selected MySQL tables into ReplacingMergeTree tables in a ``platform`` database in
  ClickHouse. It stores its binary log position in ClickHouse.
* On a ClickHouse cluster, the connector connects to ``CLICKHOUSE_CLUSTER_DDL_NODE_HOST``, as Alembic and dbt already
  do, so its position tables always live on the same node.
* The copy tables are created by :ref:`clickhouse-migrations` (Alembic), as :doc:`0012_clickhouse_dbt` requires for raw
  data. The connector neither creates tables nor replays DDL.
* Each table lists the columns it copies explicitly, so a column the platform adds is not copied and does not stop the
  replication. The proof of concept listed only the ``auth_user`` columns: there, a column added to
  ``student_courseenrollment`` stopped the replication; with its columns listed, the same change replicated normally.
* Materialized views, defined in aspects-dbt, read the copies and write into the same ``event_sink`` table the Celery
  sink writes today. The dbt models and Superset datasets that read ``event_sink`` do not change.

**Snapshot mode**

What the connector does when its saved position no longer exists (binary log expired, or a new MySQL server) is a Tutor
setting (for example ``ASPECTS_PLATFORM_REPLICATION_SNAPSHOT_MODE``). The default, ``when_needed``, takes a new
snapshot by itself. Large installations can set ``no_data`` or ``never`` so that the connector does not re-read the
tables on its own. With those modes nothing replicates until a snapshot is run, and rows inserted or updated while the
binary log was missing reach the copies only through that snapshot (deletes do not, see Consequences). Aspects
documents how to run the snapshot at a time the operator chooses.

The snapshot is configurable through Tutor settings:

* its type (for example ``ASPECTS_PLATFORM_REPLICATION_SNAPSHOT_TYPE``):

  * *incremental*, the default: the connector's incremental snapshot (Debezium's), triggered through a signal table in
    the platform database. It reads the copied tables in chunks while the replication of new changes keeps going, and
    holds no long transaction in MySQL. It does not recover a stopped replication (see Consequences). With GTIDs on,
    it runs in Debezium's read-only mode and writes nothing to the signal table; without GTIDs, the connector writes to
    it, which is why its MySQL user has write access to that table (see Consequences);
  * *full*: the connector reads every copied table again in one long transaction, and holds the replication of new
    changes until it ends;

* for the incremental type, the number of rows read per chunk (for example
  ``ASPECTS_PLATFORM_REPLICATION_SNAPSHOT_CHUNK_SIZE``, which sets Debezium's ``incremental.snapshot.chunk.size``,
  1,024 by default).

There is no setting for a pause between chunks: the pace of an incremental snapshot is set only by its chunk size.

**Detecting a stopped replication**

The connector does not exit when it stops replicating, so its container state does not show an outage (see
Consequences). Aspects ships a way for operators to detect, and alert on, a replication that has stopped or fallen
behind.

**Same data, not the same rows**

A sink delivered by CDC is correct when:

* its ``event_sink`` table keeps the same columns, types and text formats;
* for every record, the latest row in ClickHouse matches what the current serializer produces for the current state
  in MySQL, checked by a comparison test for each sink;
* ``dump_id`` keeps being generated as today.

Today's sinks write one row per signal, with the state they find when the Celery task runs. CDC writes one row per
change in the binary log, so it adds rows that today's sinks miss:

* states that change again before the task reads them (the LMS writes an enrollment inactive, then active, within
  milliseconds);
* changes without a platform signal: in the proof of concept, mode changes, username changes and direct MySQL changes.

The extra rows are history, and the models that read the latest version of each record are not affected.

A new snapshot must not write rows for records that did not change. At scale, a re-snapshot wrote about 2 rows per
enrollment (see Context), and so did an incremental snapshot.

No row may be dropped because a record it needs from another copy, such as its user, is missing there.

For each record, ``time_last_dumped`` must strictly increase in binary log order, so that the latest version can always
be told apart. Rows of one insert block must not share it. The materialized views derive it from the copy's
``_version``, which follows the binary log order; at scale this gave no ties.

**Deletes**

CDC never deletes rows from ``event_sink`` tables. The copies keep the deletes they receive, and the materialized views
skip them. A sink that already represents a deletion as a row keeps doing so: a deleted pathway becomes a new row with
``is_deleted = 1``, built by its materialized view instead of the tombstone sink.

**Personal information**

* Copies of personal information tables (learner profiles and external identifiers) are only replicated when
  ``ASPECTS_ENABLE_PII`` is on.
* Copies hold only the columns their sink needs. ``auth_user`` is copied with ``id`` and ``username`` only, which the
  enrollment rows already contain today.
* User retirement stays a Celery task triggered by the retirement signal, also after the Celery sinks are removed. While
  no sink is delivered by CDC, it works as today. Once one is, the connector also copies ``auth_user``, and the task
  changes as follows:

  * The retirement signal comes before the platform anonymizes the user, so the task waits until the copies in
    ``platform`` of the tables that the platform anonymizes hold the anonymized version; otherwise a connector that is
    behind would write the older versions back after the delete.
  * Then it deletes the older versions of the user from the copies in ``platform``, keeping the latest one, without
    waiting for a merge, and keeps deleting the user's rows from the ``event_sink`` personal information tables. From
    the copy of a table that the platform does not anonymize, such as ``ExternalId``, it deletes every version of the
    user; a later snapshot copies it again, as ``dump_data_to_clickhouse`` does today.
  * The proposal is that the task checks the copies of the tables that the platform anonymizes for the anonymized
    version (in the ``auth_user`` copy, the retired username, which the platform stores before it anonymizes the user)
    and retries with an increasing delay until it is there. A task that runs out of retries is logged. That happens
    while the replication is stopped or far behind, which the detection above already reports, or when the platform's
    retirement did not complete.

**xAPI identifiers**

Some serializers create the learner's xAPI ``ExternalId`` when it is missing. CDC can only copy what is stored. A
receiver in platform-plugin-aspects will create the xAPI ``ExternalId`` when a user registers, so it only runs where
Aspects is installed, and a batched, throttled command in platform-plugin-aspects will create it for existing users.
A failure creating the ``ExternalId`` must not affect the registration. This is a prerequisite for the sinks that use
``actor_id`` (pathway enrollments and competencies), not for course enrollments.

**Switching each sink**

* One Tutor setting turns the connector on (for example ``ASPECTS_ENABLE_PLATFORM_REPLICATION``), and a list selects the
  sinks delivered by CDC (for example ``ASPECTS_PLATFORM_REPLICATION_MODELS``).
* For each sink in the list, Tutor adds its tables to the connector, enables its materialized views and turns off its
  Celery sink (``EVENT_SINK_CLICKHOUSE_<MODEL>_ENABLED = False``), so that no change lands twice. An operator who
  removes a sink from the list gets its Celery sink back, as it was configured before, until the Aspects major that
  removes that Celery sink (see below).

Each sink moves to CDC in three stages. Each stage ships in an Aspects release when it is ready, with a minimum gap
so that operators have time to try it. Aspects majors follow breaking changes in Aspects, not Open edX named
releases, so one named release can be supported by several Aspects majors.

#. *Opt-in.* The connector setting and the list are off by default, so Celery stays the default, as today. Operators
   can turn on the connector and choose the sinks.
#. *CDC default*, no earlier than three months after opt-in and once the sink is validated (see below). The connector
   setting is on by default and the sink is in the default list. Its Celery sink is marked deprecated through the Open
   edX deprecation process, and operators can still remove the sink from the list and stay on Celery.
#. *Removal*, no earlier than three months after CDC became the default. Removing the Celery sink is a breaking
   change, so it ships in a new Aspects major. That major can support the same Open edX named release; an operator
   who wants to stay on Celery stays on the previous major, which still supports it.

Operators can therefore run either path on at least one Open edX named release.

A sink is validated when:

* it meets the requirements of *Same data, not the same rows*;
* its integration test passes against the supported platform versions (see Supported platform versions);
* the connector's maximum throughput, its memory under a real container limit, and a single transaction that changes
  many rows of the sink's tables have been measured and compared against the baseline (see Context);
* at least one production installation with a ClickHouse cluster has run the sink in the opt-in stage for the minimum
  gap, without losing data and without affecting its MySQL. This covers a ClickHouse cluster and a busy primary,
  which a laptop does not reproduce. If no installation does, the sink does not become the default.

**Supported platform versions**

Each Aspects release declares the platform versions it supports, based on the integration test of each sink moved to
CDC (see Consequences). Aspects does not enable replication on a platform version that the installed Aspects release
does not support.

Consequences
************

* The LMS no longer runs a task per change for the replicated sinks, and nothing is added to its transactions.
* Changes arrive within about a second, survive ClickHouse and connector outages, and include changes made without a
  platform signal. At scale, nothing was lost with ClickHouse down for 60 s or the connector killed for 30 s during a
  10k burst; today's sink lost 665 and 1 enrollments in the same runs.
* Each sink's serializer is rewritten as SQL in aspects-dbt, with a comparison test. While both paths exist, the Python
  and SQL versions must be kept in sync.
* A new service runs: one JVM container. At scale, with no memory limit, it used at most 351 MiB of heap and 741 MiB
  of container memory during the initial snapshot, and 293 MiB of container memory during a 10k burst. The JVM sized
  its heap by itself, to a quarter of the memory it sees; under a container limit that heap can be smaller than what
  the snapshot used. The heap must therefore be set explicitly, and the connector's memory requirement is stated only
  after a snapshot has run under the real container limit. In Kubernetes it is a single-replica Deployment with the
  ``Recreate`` strategy, since there must be only one writer, with a ConfigMap and a Secret and no volume. This layout
  has not been built yet. The connector needed several non-default settings to recover by itself (connection pool,
  retry limit and snapshot mode).
* The connector retries inside the JVM: in every failure seen (expired binary log with ``no_data`` or ``never``, a
  renamed column, an added column, GTIDs turned on under it) its container stayed running with no restarts while
  nothing replicated. Operators must alert on the detection that Aspects ships (see Decision) and watch the size of the
  copies.
* Once the Celery sinks are removed, the MySQL requirements below apply to every Aspects installation, including on
  managed MySQL; until then, they apply where CDC is on.
* MySQL needs the binary log in ``ROW`` format with ``binlog_row_image = FULL`` (the MySQL 8 defaults, as in the MySQL
  that Tutor runs), a retention of several days, and a user with ``REPLICATION SLAVE``, ``REPLICATION CLIENT`` and
  ``SELECT``, plus write access to the incremental snapshot's signal table only. The init job creates the user and the
  signal table in the platform database.
* ``REPLICATION SLAVE`` is a global privilege: the connector's MySQL user can read every row change on the server,
  including password hashes and any other database on a shared MySQL, regardless of the column filter. Its credential
  is a high-value secret.
* Managed MySQL needs explicit settings. On RDS for MySQL, ``binlog retention hours`` defaults to ``NULL`` (binary logs
  are not retained) and its maximum is 168 hours; it is set with ``mysql.rds_set_configuration``. On Aurora MySQL,
  binary logging is turned on by setting ``binlog_format`` in the cluster parameter group and rebooting the writer, it
  increases write I/O, and ``binlog retention hours`` can be set up to 2,160 hours (90 days). Aurora keeps binary logs
  on the writer only, not on its replicas.
* For large installations the recommended layout is the connector reading from a MySQL read replica with
  ``log_replica_updates`` and GTIDs, which takes the snapshot and binary log reads off the primary. In the test, reading
  through a replica added about 0.03 s of lag (p50 0.358 s against 0.324 s from the primary). This needs a replica
  that writes its own binary log, which Aurora replicas do not. In the test, the incremental snapshot ran from the
  replica in read-only mode, with the signal inserted in the primary, and left every record equal to MySQL.
* On a MySQL failover without GTIDs, the saved position does not exist on the new server, so the connector takes a new
  snapshot (nothing lost; in the test it also wrote extra rows). With GTIDs on before the connector first starts, it
  resumes from its GTID set with no snapshot and no extra rows. Turning GTIDs on under a running connector makes it
  loop on a ``NullPointerException`` on the GTID set after its next restart, and nothing replicates; how to recover was
  not tested. Installations with replicas or failover should run with GTIDs.
* If the binary log expires while the connector is stopped, with ``when_needed`` it takes a new snapshot: the copied
  tables are read again on the server it reads from. At scale this took 23 minutes for 5.1M enrollments and 1M users.
* Rows deleted in MySQL while the binary log was missing are not seen by the new snapshot: they stay in the copies, and
  the latest ``event_sink`` row stays as it was (tested with an enrollment and a user). This matters for pathways,
  where the deletion is the data; the plan for it (for example a reconciliation after a snapshot) comes with the
  pathway sink.
* Schema changes on a copied table, with DDL replay off, behave as follows:

  * renaming a copied column stops the replication for every table, and applying the matching copy migration, view
    and column list afterwards does not resume it. The connector saves the rename in its schema history at once, but
    its offset stays before the rename because the next rows fail to write, so every restart replays the rename on a
    schema that already has it. With the copy migration, view and column list applied first, replication kept going,
    but the renamed column arrived wrong for the rows written between the two changes. With
    ``schema.history.internal.skip.unparseable.ddl`` the connector resumed by itself, but only when the platform
    migrations ran before it picked up the new column list, and a Tutor upgrade starts the connector before the
    migrations run, so that order cannot be guaranteed;
  * dropping a copied column raises no error: new rows arrive with the column empty, silently;
  * adding a column, with a plain ``ALTER TABLE`` as a Django migration does or with pt-online-schema-change, stops the
    replication when the table's columns are not listed (the connector fails every batch because the column is not in
    the copy); with an explicit column list the plain ``ALTER TABLE`` replicated normally;
  * gh-ost refuses ``student_courseenrollment``, because other tables have foreign keys to it.

  When a platform release changes a copied table, the Aspects release that supports it must ship, together, an Alembic
  migration for the copy, a change to its materialized view and the updated column list. This is recurring manual
  work. An integration test for each sink moved to CDC, run against the platform release and changing a copied column,
  is required to catch it before that platform release is supported (see Supported platform versions). When the
  platform release renames a copied column, the upgrade procedure is the usual upgrade of the platform and Aspects,
  then emptying the connector's offset and schema history, followed by a new snapshot, and Aspects documents it for
  that release. An incremental snapshot alone does not recover it: the stopped connector never reads the signal, which
  sits in the binary log after the rename. In the test, run in the order of a Tutor upgrade (the connector with the new
  column list first, then the platform migration, then the copy migration and view), with SQL instead of the real
  migrations, both a full and an incremental snapshot after that reset left every enrollment equal to MySQL, including
  the ones that arrived wrong between the changes. A row deleted while the replication was stopped stayed in the copy,
  because a snapshot does not see deletes (see above).
* A pull request to platform-plugin-aspects creates the xAPI ``ExternalId`` at registration, with a backfill command.
* Courses, course blocks and CCX keep the Celery sink of :doc:`0011_course_block_data`.

Rejected Alternatives
*********************

**Keep the Celery event sinks.** They lose the change when ClickHouse is down at the time of the task (665 of 10,000
enrollments in the test at scale), do not see mode changes or direct MySQL changes, and load the platform's Celery
workers, which is what `issue #444`_ asks to fix.

**Transactional outbox** (`platform-plugin-aspects#288`_). A receiver writes a row to an outbox table in the same
transaction as the change, and a scheduled command sends the rows in batches with the current serializers. It keeps
the serializers, but it adds a write to every LMS transaction (deadlock and timeout risk), a high-churn queue table in
InnoDB and load on the primary database. It also delivers only every few minutes and collapses the changes made between
runs, so intermediate states are lost.

**Point the dbt models at the copies (deferred).** The copies are already one-row-per-record ReplacingMergeTree tables
with a version in binary log order, so the dbt models could read them directly instead of rebuilding ``event_sink``
rows. That would remove the generated ``dump_id``, the ordering rule and the history growth. It is deferred, not
rejected: while the Celery sinks and CDC coexist the change stays incremental and the target stays ``event_sink``. Once
the Celery path is deprecated and removed, reading the copies directly is the next step.

**ClickHouse MaterializedMySQL.** It is an experimental feature, which :doc:`0013_clickhouse_experimental` rules out.

**Refreshable materialized views over the** ``mysql()`` **table function.** They need no connector or binary log, but
they read the whole table on every refresh, lose the changes between refreshes, and keep MySQL credentials in
ClickHouse. They may suit small dimension tables, not enrollments.

**PeerDB.** It needs Temporal, a PostgreSQL catalog and S3 staging, too heavy to run alongside Tutor.

**mysql_ch_replicator.** It is lighter than the Altinity connector, needs almost no tuning, and does not produce the
``time_last_dumped`` tie. It was rejected after the proof of concept because it does not recover from an expired binary
log: it stays running but stuck, without failing, so the outage is silent, and recovery is manual. It also has no column
filter, so personal information and password hashes of every user would be copied, and changes to columns that no sink
uses, such as logins, add rows. It needs a persistent volume, inserts by column position (so the copies must mirror
every MySQL schema change), and is a young project with one main maintainer.

References
**********

* `Issue #444`_: options for replacing the platform-plugin-aspects data sinks.
* `platform-plugin-aspects#288`_: transactional outbox proposal, closed in favor of this decision.
* Proof of concept with the Altinity connector: `tutor-contrib-aspects branch`_ (connector, copies, settings) and
  `aspects-dbt branch`_ (materialized views and backfill).
* Proof of concept with mysql_ch_replicator: `tutor-contrib-aspects mysql_ch_replicator branch`_ and
  `aspects-dbt mysql_ch_replicator branch`_.
* `Altinity Sink Connector`_.
* Binary log settings on managed MySQL: `RDS for MySQL binlog retention`_, `Aurora MySQL binary logging`_ and
  `Aurora MySQL binlog retention`_.
* :doc:`0009_pii`, :doc:`0011_course_block_data`, :doc:`0012_clickhouse_dbt`, :doc:`0013_clickhouse_experimental`.

.. _Issue #444: https://github.com/openedx/openedx-aspects/issues/444
.. _platform-plugin-aspects#288: https://github.com/openedx/platform-plugin-aspects/pull/288
.. _tutor-contrib-aspects branch: https://github.com/eduNEXT/tutor-contrib-aspects/tree/and/platform-enrollment-view
.. _aspects-dbt branch: https://github.com/andrey-canon/aspects-dbt/tree/and/platform-enrollment-view
.. _tutor-contrib-aspects mysql_ch_replicator branch: https://github.com/eduNEXT/tutor-contrib-aspects/tree/and/platform-replication-mysql-ch-replicator
.. _aspects-dbt mysql_ch_replicator branch: https://github.com/andrey-canon/aspects-dbt/tree/and/platform-enrollment-view-mysql-ch-replicator
.. _Altinity Sink Connector: https://github.com/Altinity/clickhouse-sink-connector
.. _RDS for MySQL binlog retention: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-stored-proc-configuring.html
.. _Aurora MySQL binary logging: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.MySQL.BinaryFormat.html
.. _Aurora MySQL binlog retention: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/mysql-stored-proc-configuring.html
