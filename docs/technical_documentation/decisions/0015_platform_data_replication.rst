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
from the copies:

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

Only data stored in MySQL can be copied. Course blocks live in the modulestore (MongoDB), so the course data keeps
the decision of :doc:`0011_course_block_data` until course content leaves the modulestore.

Decision
********

**CDC delivers platform data stored in MySQL**

Every event sink whose data lives in MySQL will be delivered to ClickHouse by log-based CDC with the Altinity Sink
Connector Lightweight, instead of one Celery task per change:

* course enrollments (the first one, validated by the proof of concept);
* learner profiles and external identifiers (personal information);
* tags, taxonomies and object tags;
* pathways and pathway enrollments;
* learner competency status and course competency status.

Courses, course blocks and custom courses (CCX) follow the same decision once their content no longer lives in the
modulestore. Until then they keep the course publish sink.

**How the data flows**

* The connector copies the selected MySQL tables into ReplacingMergeTree tables in a ``platform`` database in
  ClickHouse. It stores its binary log position in ClickHouse.
* The copy tables are created by :ref:`clickhouse-migrations` (Alembic), as :doc:`0012_clickhouse_dbt` requires for raw
  data. The connector neither creates tables nor replays DDL.
* Each table lists the columns it copies explicitly. A column the platform adds is not copied.
* Materialized views, defined in aspects-dbt, read the copies and write into the same ``event_sink`` table the Celery
  sink writes today. The dbt models and Superset datasets that read ``event_sink`` do not change.

**Same data, not the same rows**

A sink delivered by CDC is correct when:

* its ``event_sink`` table keeps the same columns, types and text formats;
* for every record, the latest row in ClickHouse matches what the current serializer produces for the current state
  in MySQL, checked by a comparison test for each sink;
* ``dump_id`` keeps being generated as today.

CDC adds rows that today's sinks never write: intermediate states (an enrollment is written inactive, then active),
mode and username changes, direct MySQL changes, and extra rows after a new snapshot. They are history, and the models
that read the latest version of each record are not affected.

For each record, ``time_last_dumped`` must strictly increase in binary log order, so that the latest version can always
be told apart. Rows of one insert block must not share it.

**Deletes**

CDC never deletes rows from ``event_sink`` tables. The copies keep the deletes they receive, and the materialized views
skip them. A sink that already represents a deletion as a row keeps doing so: a deleted pathway becomes a new row with
``is_deleted = 1``, built by its materialized view instead of the tombstone sink.

**Personal information**

* Copies of personal information tables (learner profiles and external identifiers) are only replicated when
  ``ASPECTS_ENABLE_PII`` is on.
* Copies hold only the columns their sink needs. ``auth_user`` is copied with ``id`` and ``username`` only, which the
  enrollment rows already contain today.
* User retirement keeps deleting the user's rows from the personal information tables, and also from their copies.
  The retirement reaches the copies as an anonymized version, but older versions stay until a merge.

**xAPI identifiers**

Some serializers create the learner's xAPI ``ExternalId`` when it is missing. CDC can only copy what is stored. The
platform will create the xAPI ``ExternalId`` when a user registers, and a one-time command will create it for existing
users. This is a prerequisite for the sinks that use ``actor_id`` (pathway enrollments and competencies), not for
course enrollments.

**Switching each sink**

* One Tutor setting turns the connector on (for example ``ASPECTS_ENABLE_PLATFORM_REPLICATION``), and a list selects the
  sinks delivered by CDC (for example ``ASPECTS_PLATFORM_REPLICATION_MODELS``). Both are off by default.
* For each sink in the list, Tutor adds its tables to the connector, enables its materialized views and turns off its
  Celery sink (``EVENT_SINK_CLICKHOUSE_<MODEL>_ENABLED = False``), so that no change lands twice.
* A sink joins the default list once it is validated. After one release with CDC as the default, its Celery sink is
  deprecated through the Open edX deprecation process and removed.

Consequences
************

* The LMS no longer runs a task per change for the replicated sinks, and nothing is added to its transactions.
* Changes arrive within about a second, survive ClickHouse and connector outages, and include changes made without a
  platform signal.
* Each sink's serializer is rewritten as SQL in aspects-dbt, with a comparison test. While both paths exist, the Python
  and SQL versions must be kept in sync.
* A new service runs: one JVM container with about 0.5–1 GiB of memory. In Kubernetes it is a single-replica Deployment
  with the ``Recreate`` strategy, since there must be only one writer, with a ConfigMap and a Secret and no volume. This
  layout has not been built yet. The connector needed several non-default settings to recover by itself (connection
  pool, retry limit and snapshot mode).
* MySQL needs the binary log in ``ROW`` format with ``binlog_row_image = FULL`` (the MySQL 8 defaults), a retention of
  several days, and a user with ``REPLICATION SLAVE``, ``REPLICATION CLIENT`` and ``SELECT``, created by the init job.
  Operators of managed MySQL (for example RDS) must check the format and the retention.
* If the binary log expires while the connector is stopped, the connector takes a new snapshot by itself: the copied
  tables are read again and the ``event_sink`` tables get extra rows.
* Operators should monitor that the connector runs, its replication lag and the size of the copies.
* When a platform release renames or drops a copied column, the Aspects maintainers must ship an Alembic migration for
  the copy and a change to its materialized view. This is recurring manual work. An integration test for each sink,
  run against the platform release, should catch it.
* A pull request to the platform creates the xAPI ``ExternalId`` at registration, with a backfill command.
* Courses, course blocks and CCX keep the Celery sink of :doc:`0011_course_block_data`.
* Before this decision is accepted, the connector must be validated at scale: the initial snapshot of a large
  enrollment table, bulk enrollment bursts, and the JVM memory use.

Rejected Alternatives
*********************

**Keep the Celery event sinks.** They lose the change when ClickHouse is down at the time of the task, do not see mode
changes or direct MySQL changes, and load the platform's Celery workers, which is what `issue #444`_ asks to fix.

**Transactional outbox** (`platform-plugin-aspects#288`_). A receiver writes a row to an outbox table in the same
transaction as the change, and a scheduled command sends the rows in batches with the current serializers. It keeps
the serializers, but it adds a write to every LMS transaction (deadlock and timeout risk), a high-churn queue table in
InnoDB and load on the primary database. It also delivers only every few minutes and collapses the changes made between
runs, so intermediate states are lost.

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
* :doc:`0009_pii`, :doc:`0011_course_block_data`, :doc:`0012_clickhouse_dbt`, :doc:`0013_clickhouse_experimental`.

.. _Issue #444: https://github.com/openedx/openedx-aspects/issues/444
.. _platform-plugin-aspects#288: https://github.com/openedx/platform-plugin-aspects/pull/288
.. _tutor-contrib-aspects branch: https://github.com/eduNEXT/tutor-contrib-aspects/tree/and/platform-enrollment-view
.. _aspects-dbt branch: https://github.com/andrey-canon/aspects-dbt/tree/and/platform-enrollment-view
.. _tutor-contrib-aspects mysql_ch_replicator branch: https://github.com/eduNEXT/tutor-contrib-aspects/tree/and/platform-replication-mysql-ch-replicator
.. _aspects-dbt mysql_ch_replicator branch: https://github.com/andrey-canon/aspects-dbt/tree/and/platform-enrollment-view-mysql-ch-replicator
.. _Altinity Sink Connector: https://github.com/Altinity/clickhouse-sink-connector
