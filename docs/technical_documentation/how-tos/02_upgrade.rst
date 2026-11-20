.. _upgrade-aspects:

Upgrade Aspects
**********************

Aspects is intended to have a faster upgrade cycle than Open edX named releases since operators might want to upgrade between releases to get features as they become available. The upgrade process is the same whether it's happening as part of a named release upgrade or in between.

As with any upgrade, you should take a backup snapshot of your environment before beginning, especially make sure you have a recent backup of your ClickHouse database. Then follow these steps, which are basically the same as installation.

Upgrade Steps
-------------

    1. Install the version you would like from tutor-contrib-aspects, or for the latest:

    ``pip install --upgrade tutor-contrib-aspects``

    2. To prevent orphan Superset assets from being left behind, you should remove the existing Superset assets from your Tutor environment before saving the configuration:

    ``rm -rf env/plugins/aspects/build/aspects-superset/openedx-assets/assets``

    3. Save your tutor configuration:

    ``tutor config save``

    4. Build your Docker images:

    ``tutor images build openedx aspects aspects-superset --no-cache``

    5. If using in-context metrics (only available starting in the Teak Open edX release), build also the `mfe` image:

    ``tutor images build mfe --no-cache``

    6. Initialize Aspects to get the latest schema and reports, for a tutor local install:

    ``tutor local do init -l aspects``

    7. Remove any deprecated models:

    ``tutor local do dbt -c 'run-operation remove_deprecated_models' --only_changed False``

    .. warning::

       Skip this step if you are upgrading to v9.0 or v9.1: it drops the ``course_enrollment`` table. See :ref:`upgrade-v8-to-v9`.

Larger installations with 10s or 100s of millions of xAPI events should try this process on an identical staging environment before running in production as there are a large number of factors that can affect the upgrade process such as ClickHouse configuration, the version you are upgrading from, and the size of your data set.

In a case where the release has special instructions, such as when new xAPI transforms have been added and you may need to replay tracking logs, they will be included in the release announcement.

If you run into trouble, please reach out to the Open edX community for help. The `Data Working Group forum <https://discuss.openedx.org/c/working-groups/data/34>`_ is the best place to start.


Major Version Upgrades
----------------------

When upgrading between major versions of Aspects, take special note that there *will* be breaking changes and there may be new limitations on compatibility with older versions of Open edX. If you plan on upgrading, you must have compatible versions of Tutor and Open edX installed.

===============  ======================================
Aspects version  Compatible with Open edX named version
===============  ======================================
v1.x             Nutmeg through Quince
v2.x             Redwood through Teak
v3.x             Ulmo
v4.x or v5.x     Verawood
v6.x to v9.x     Willow and later
===============  ======================================


Upgrading to v9.2
-----------------

New Dashboard
=============

Aspects v9.2 adds the Competency Dashboard, which reports on the competency data stored by openedx-core. It has two tabs: Overview, with the mastery status per competency, mastery over time and time to mastery, and Learner Assessment, with grade distribution, assessment engagement, learner progress and a gradebook. This version uses aspects-dbt v10.0.0, which adds the models the dashboard reads.

The Learner Assessment tab shows learner-level data, so it is listed in the new ``ASPECTS_PII_DASHBOARD_TABS`` setting and is removed when the dashboard is imported unless ``ASPECTS_ENABLE_PII`` is enabled. On a default installation, the dashboard only has the Overview tab.

The dashboard reads the competency criterion tables added in v9.1. If you are upgrading from a version before v9.1, follow the v9.1 instructions below as well, to load the existing criteria and statuses.


Upgrading to v9.1
-----------------

New Sinks
=========

Aspects v9.1 adds two event sink tables for competency criteria: ``competency_criterion``, which stores each criterion with its effective mastery rule, and ``student_competency_criterion_status``, which stores each learner's status on a criterion. Their sinks are enabled by default, and ``tutor [local/dev/k8s] do init -l aspects`` creates the tables. This version installs platform-plugin-aspects v4.1.

The ``competency_criterion`` sink also requires openedx-core 1.33.0 or later in the LMS. With an older version of openedx-core, this sink stays disabled.

These sinks only send data when a criterion, a rule profile or a learner status is saved. Load the existing criteria and statuses once after running ``init``:

.. code-block:: bash

    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object competency_criterion"
    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object student_competency_criterion_status"

If you skip this step, criteria and statuses saved before the upgrade are missing from ClickHouse, and the Competency Dashboard added in v9.2 leaves them out of both of its tabs.

Deleted criteria are not removed from ClickHouse. This does not affect the reports, since openedx-core only allows deleting a criterion when no learner has a status on it.


.. _upgrade-v8-to-v9:

Upgrading v8.x to v9.x
----------------------

Breaking Changes
================

The ``event_sink.course_enrollment`` table no longer has the ``username`` and ``user_id`` columns. These columns were populated regardless of the ``ASPECTS_ENABLE_PII`` setting, and they were not cleared when PII was disabled or when a user was retired. Learners in this table are now identified only by their xAPI ``actor_id``, so the table contains no PII and can be joined with the xAPI tables and the other learner sinks whether PII is enabled or not. See `tutor-contrib-aspects#1403 <https://github.com/openedx/tutor-contrib-aspects/issues/1403>`_ for details.

Key changes:

- ``tutor [local/dev/k8s] do init -l aspects`` drops and recreates the ``course_enrollment`` table. Existing rows are not copied over, which is how the usernames are removed, so the table is empty after the upgrade.
- This version installs platform-plugin-aspects v4, which must be upgraded together with tutor-contrib-aspects; ``tutor images build openedx`` takes care of this. Versions of platform-plugin-aspects before v4 cannot write to the new table, and v4 cannot write to the old one, so enrollment changes are lost until both are upgraded.
- If you are upgrading to v9.0 or v9.1, skip step 7 (``remove_deprecated_models``) of the upgrade steps above. With the default ``DBT_BRANCH`` of those versions, it drops the new ``course_enrollment`` table. This is fixed in v9.2, which uses aspects-dbt v10.0.0, so you can also avoid the problem by upgrading directly to v9.2 or later.
- If you have custom datasets, charts or dbt models that use ``course_enrollment.username`` or ``course_enrollment.user_id``, update them to use ``actor_id`` instead.

Load the existing enrollments once after running ``init``:

.. code-block:: bash

    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object course_enrollment"

Until this command finishes, enrollment reports only include enrollments that changed after the upgrade. On large installations it can take a long time and put extra load on MySQL, since it creates an xAPI ``actor_id`` for every enrolled learner that does not have one yet. Run it outside peak hours, and use the ``--batch_size`` and ``--sleep_time`` options to spread out the load.

If you already ran step 7 on v9.0 or v9.1, the ``course_enrollment`` table is gone, and running ``init`` again does not recreate it because the ClickHouse migrations are already applied. Mark the migrations as applied only up to the one before the table was recreated, run ``init`` to apply them again, and then load the enrollments with the command above:

.. code-block:: bash

    tutor [local/dev/k8s] do alembic -c "stamp 0045"
    tutor [local/dev/k8s] do init -l aspects

Running the later migrations again is safe: they only create tables that do not exist yet.

ClickHouse backups and snapshots taken before the upgrade still contain usernames. Handle them according to your data retention policy.


Upgrading v7.x to v8.x
----------------------

Breaking Changes
================

Aspects v8.0 adds two event sink tables for competency statuses: ``student_competency_status`` and ``student_competency_course_status``. Their sinks are enabled by default, and ``tutor [local/dev/k8s] do init -l aspects`` creates the tables. This version installs platform-plugin-aspects v3.

The competency sinks also require a version of openedx-core with competency-based education support in the LMS. With an older version of openedx-core, these sinks stay disabled.

The ``dim_most_recent_taxonomies`` model has a new ``taxonomy_type`` column, which is ``competency`` for competency taxonomies and ``tags`` for all others. dbt does not add columns to existing materialized views, so you will need to rebuild this model and the models that depend on it. Do this after running ``init``, since ``init`` applies the ClickHouse migrations this command depends on:

.. code-block:: bash

    tutor [local/dev/k8s] do dbt --only_changed False -c 'run --full-refresh --select dim_most_recent_taxonomies+'

Taxonomies loaded before the upgrade have ``tags`` as their type until they are loaded again. Load them once after running ``init``:

.. code-block:: bash

    tutor [local/dev/k8s] do dump_data_to_clickhouse --service cms --options "--object taxonomy"

The competency status sinks only send data when a learner status is saved. Load the existing statuses once after running ``init``:

.. code-block:: bash

    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object student_competency_status"
    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object student_competency_course_status"


Upgrading v6.x to v7.x
----------------------

New Sinks
=========

Aspects v7.0 adds two event sink tables for catalog pathways: ``catalog_pathway`` and ``pathway_enrollment``. Their sinks are enabled by default, and ``tutor [local/dev/k8s] do init -l aspects`` creates the tables. This version installs platform-plugin-aspects v2.2, which writes to these tables, so run ``init`` as part of the same upgrade.

These sinks only send data when a pathway or a pathway enrollment is saved. Load the existing pathways and enrollments once after running ``init``:

.. code-block:: bash

    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object catalog_pathway"
    tutor [local/dev/k8s] do dump_data_to_clickhouse --service lms --options "--object pathway_enrollment"


Upgrading v5.x to v6.x
----------------------

Breaking Changes
================

Aspects now uses frontend-base v2.0 for In Context Metrics (Studio) and the Reports tab in Instructor Dashboard. This version of Aspects will only work starting with Willow.


Upgrading to v5.1
-----------------

Breaking Changes
================

When ``ASPECTS_ENABLE_PII`` is disabled (the default), ``tutor [local/dev/k8s] do init -l aspects`` truncates the ClickHouse tables listed in ``EVENT_SINK_PII_MODELS`` (by default ``user_profile`` and ``external_id``; ``auth_user`` is also listed, but it has no ClickHouse table). This means any PII collected while the setting was enabled, or left over from earlier versions, is removed the first time you run ``init`` after upgrading. If you want to keep this data, enable ``ASPECTS_ENABLE_PII`` before running ``init``.


Upgrading v4.x to v5.x
----------------------

Breaking Changes
================

The default data pipeline has changed from Ralph to Vector. This change improves performance and simplifies the architecture by eliminating the need to scale multiple Ralph containers and Celery workers for high-throughput scenarios.

Key changes:

- Vector is now the default for xAPI event ingestion (``RUN_VECTOR: True``, ``RUN_RALPH: False``, ``ASPECTS_XAPI_SOURCE: vector``)
- The ``ASPECTS_VECTOR_RAW_XAPI_TABLE`` setting has been replaced with ``ASPECTS_RAW_XAPI_TABLE``
- The default database has changed from ``xapi`` (Ralph) to ``openedx`` (Vector). ``ASPECTS_XAPI_DATABASE`` is now derived from ``ASPECTS_XAPI_SOURCE`` and should not normally be set directly.
- Alembic migration state is now stored in the database named by the new ``ASPECTS_ALEMBIC_MIGRATIONS_DATABASE`` setting, which defaults to ``RALPH_DATABASE`` (``xapi``). This keeps the migration history stable when switching pipelines. Existing installs should leave this at the default so Alembic does not try to re-run all migrations.
- On Kubernetes, Vector is now deployed as a ``vector-agent`` DaemonSet plus a ``vector-aggregator`` StatefulSet with a persistent volume. The previous single ``vector`` DaemonSet configuration (``k8s.toml``) has been removed. See :ref:`vector`.
- A new, optional S3 sink can back up xAPI events and a new ``xapi_block_storage_backfill`` command restores them. See :ref:`backfill_s3`.

To keep using Ralph as your data pipeline:

.. code-block:: bash

   tutor config save --set ASPECTS_XAPI_SOURCE=ralph
   tutor config save --set RUN_RALPH=True
   tutor config save --set RUN_VECTOR=False

This will configure Aspects to use Ralph with the ``xapi`` database, preserving your existing data.

If you have customized ``ASPECTS_VECTOR_RAW_XAPI_TABLE`` in your configuration, update it to use ``ASPECTS_RAW_XAPI_TABLE`` instead.

For new installations or users switching to Vector, your data will be stored in the ``openedx`` database. You can migrate existing data from the ``xapi`` database to ``openedx`` if needed.


Upgrading v3.x to v4.x
----------------------

Breaking Changes
================

Aspects v4 now uses Python 3.12 to match the Verawood release of Tutor. If you are running a named release before Verawood, you will need to upgrade to Verawood or later before upgrading Aspects to v4.


Upgrading v2.5 to v3.x
-----------------------

Breaking Changes
================

In-Context Analytics in Aspects v3.0 uses Paragon v23 which was introduced in Open edX Ulmo. Therefore, Aspects v3.x requires Open edX Ulmo or later. If you are running a named release before Ulmo, you will need to upgrade to Ulmo or later before upgrading Aspects to v3.x.


Upgrading to `v2.5 <https://github.com/openedx/tutor-contrib-aspects/releases/tag/v2.5.0>`_
-------------------------------------------------------------------------------------------

There were multiple changes to dbt views which will need to be manually refreshed. Do this by running:

.. code-block:: bash

    tutor [local/dev/k8s] do dbt --only_changed False -c 'run --full-refresh --select dim_problem_responses+ fact_video_segments+ dim_course_blocks+ fact_navigation_completion+ fact_pageview_engagement+ problem_events+ dim_learner_last_response+ dim_problem_results+ dim_subsection_problem_results+ fact_problem_engagement+ dim_problem_coursewide_avg+ dim_subsection_performance+'


Upgrading v1.x to v2.x
----------------------

Breaking Changes
================

- v2 of Aspects drops support for named releases before Redwood. If you are running a named release before Redwood, you will need to upgrade to Redwood or later before upgrading Aspects to v2.x.

- Several potentially large data migrations are done in the upgrade from to 2.x. See below for details.

Migrations
==========

One of the main efforts of the v2 release was to normalize the use of data model names and schemas to make the database more consistent and easier to work with. Our ongoing performance work has also yielded about an average 9% ClickHouse memory improvement and 3.5% chart loading time.

These changes require several data migrations to be run to update the database schema. Most of these migrations are run automatically when you upgrade to v2.x. They may take a long time to run, depending on the size of your data set. It is recommended to run these migrations on a test copy of your database before upgrading production to understand how long your upgrade may take and flush out any potential problems in advance.

If you have custom data models that rely on the Aspects schema, be aware that some of the changes may require you to update your custom models to work with the new schema. The specific changes are:

==========  ==============================  ==========  ====================================
old schema  old table name                  new schema  new table name
==========  ==============================  ==========  ====================================
event_sink  course_block_names              reporting   dim_course_block_names
event_sink  course_names                    event_sink  dim_course_names
event_sink  course_tags                     reporting   dim_most_recent_course_tags
reporting   dim_course_blocks_extended      DEPRECATED
reporting   fact_enrollment_status          reporting   dim_most_recent_enrollment
xapi        fact_instance_enrollments       reporting   fact_instance_enrollments
reporting   fact_learner_course_grade       reporting   dim_learner_most_recent_course_grade
reporting   fact_learner_course_status      reporting   dim_learner_most_recent_course_state
xapi        fact_learner_last_course_visit  reporting   dim_learner_last_course_visit
reporting   fact_navigation                 DEPRECATED
reporting   fact_problem_responses          DEPRECATED
reporting   fact_student_status             reporting   dim_student_status
reporting   int_pages_per_subsection        DEPRECATED
reporting   int_problem_hints               DEPRECATED
reporting   int_problem_results             reporting   fact_learner_response_attempts
reporting   int_problems_per_subsection     DEPRECATED
reporting   int_videos_per_subsection       reporting   fact_videos_per_subsection
event_sink  most_recent_course_blocks       event_sink  dim_most_recent_course_blocks
reporting   most_recent_course_tags         DEPRECATED
event_sink  most_recent_object_tags         event_sink  dim_most_recent_object_tags
event_sink  most_recent_tags                event_sink  dim_most_recent_tags
event_sink  most_recent_taxonomies          event_sink  dim_most_recent_taxonomies
xapi        responses                       reporting   dim_learner_response_attempt
xapi        section_page_engagement         reporting   fact_section_page_engagement
xapi        section_problem_engagement      reporting   fact_section_problem_engagement
xapi        section_video_engagement        reporting   fact_section_video_engagement
xapi        subsection_page_engagement      reporting   fact_subsection_page_engagement
xapi        subsection_problem_engagement   reporting   fact_subsection_problem_engagement
xapi        subsection_video_engagement     reporting   fact_subsection_video_engagement
reporting   watched_video_duration          reporting   fact_watched_video_duration
==========  ==============================  ==========  ====================================


These model updates are done as part of the dbt step of init, or can be executed manually or even individually by running different forms of the dbt command. Moved or deprecated models will not have their old versions deleted as part of this upgrade, which should allow for a more seamless transition.

Once the Superset assets are updated (the last step in the Aspects init process) the old models can and should be safely dropped. This can be done by running the following command:

``tutor [dev|local|k8s] do dbt -c 'run-operation remove_deprecated_models' --only_changed False``
