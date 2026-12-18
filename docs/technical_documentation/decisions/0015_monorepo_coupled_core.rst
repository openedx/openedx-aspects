15. Monorepo for the Coupled Core
#################################

Status
******

Draft

Context
*******

`tutor-contrib-aspects`_, `platform-plugin-aspects`_ and `aspects-dbt`_ change together and are
released on the same day: a new event sink in the LMS plugin needs a ClickHouse migration in the
Tutor plugin and new models in the dbt project. `xapi-db-load`_ generates the test data for the
same tables. Together they are the coupled core of Aspects.

The four live in separate repositories, so a single change needs several pull requests, several CI
runs and several releases in a fixed order. The pieces are only tested together after they are
released: the Tutor integration test of tutor-contrib-aspects installs the pinned, released versions
of the other three, and the CI of a package that depends on an unreleased change of another has to
point at a fork branch of that other repository.

This ADR builds upon `ADR 8 Project Structure`_ and `ADR 14 Project Structure Updates`_: it
proposes to move the coupled core into one repository, keeping each piece a separate package.

Decisions
*********

**One repository, separate packages**

The four packages move into this repository (`openedx-aspects`_), which already holds the
documentation and the general Aspects issues. Each one lives in a folder at the root named exactly
after its repository (Tutor recognizes the ``platform-plugin-aspects`` mount by that name)::

    openedx-aspects/
    ├── docs/                     # global documentation and decisions
    ├── tutor-contrib-aspects/
    ├── platform-plugin-aspects/
    ├── aspects-dbt/
    └── xapi-db-load/

Only the repository is merged, not the packages. Each package keeps its own dependencies,
packaging, documentation and CI, and is still published and installed on its own, so the runtime
and dependency conflicts of merging packages do not apply. The decisions of a package stay in its
own docs folder; the decisions that apply to all of Aspects stay in the root docs.

The git history of each repository is brought into its folder as completely as the tools allow, with
``git filter-repo``: every commit is rewritten into the folder of the package, and the old tags of
the repository are renamed to the tag format of the monorepo (see Versioning and release):
``v3.0.0`` of platform-plugin-aspects becomes ``platform-plugin-aspects-v3.0.0``. The repositories
that move in are archived and point to this one.

**Continuous integration**

GitHub only runs the workflows of the root ``.github`` folder, so the CI of each package moves
there, one workflow per package and purpose, scoped to its folder by working directory and path
filters: a change to one package does not run the pipelines of the others, except the integration
test described next.

The Tutor integration test of tutor-contrib-aspects (image build, init jobs, migrations, dbt, test
data, plugin commands, Superset asset import and dashboard performance checks) runs on every pull
request, except those that only change documentation (the root ``docs`` folder or the ``docs``
folder of a package). Maintenance branches cut from a tag from before the migration have their own
rules (see Backports). The documentation-only skip is decided inside the workflow from the changed
files, not with workflow-level path filters, so that the check still reports a result and branch
protection can require it.

It runs against the three Tutor deployments it already covers (``tutor local``, ``tutor dev`` and
``tutor k8s``) with the code of that same commit instead of the released versions pinned by
tutor-contrib-aspects, except on the pin pull requests (see The pin pull request).

* platform-plugin-aspects is added as a Tutor mount of its folder, which overrides the pinned
  version in the images. In the development image, where tutor-contrib-aspects installs the pinned
  version after the mounts, a Tutor plugin used only in CI installs the folder again.
* aspects-dbt is cloned from the repository of the pull request (this one or its fork) at its head
  branch, because ``DBT_BRANCH`` takes a branch or a tag and not a commit, and dbt runs from its
  subfolder. It therefore runs the head of the pull request, without what has merged into the base
  branch since.
* xapi-db-load is installed from its subfolder at the commit under test.

The integration test logs where each package was installed from and fails when one of them does
not come from the source under test.

The image build workflow of tutor-contrib-aspects keeps building the release images with the pinned
versions and keeps publishing them; the integration test covers the images built from the folders.

**Installation and extension points**

Each package keeps its name and the way it is distributed; only the place it is installed from
changes, so anyone who installs a package from PyPI by name is not affected.

.. list-table::
   :header-rows: 1

   * - Package
     - Installed today from
     - With the monorepo
   * - tutor-contrib-aspects
     - PyPI
     - PyPI, built from its folder
   * - platform-plugin-aspects
     - PyPI, pinned by tutor-contrib-aspects
     - PyPI, built from its folder
   * - xapi-db-load
     - Its git repository, by tag
     - Its subfolder of this repository, by tag (``pip install`` from git with
       ``#subdirectory=``)
   * - aspects-dbt
     - Its git repository, cloned at ``DBT_BRANCH``
     - This repository, cloned at ``DBT_BRANCH`` set to the aspects-dbt tag, with dbt run from the
       aspects-dbt subfolder

No extension point is lost. tutor-contrib-aspects keeps ``DBT_REPOSITORY`` and ``DBT_BRANCH``,
whose defaults become this repository and the aspects-dbt tag, and adds one setting:

* ``ASPECTS_XAPI_DB_LOAD_REQUIREMENT``: the requirement used to install xapi-db-load in the aspects
  image, which accepts a git URL with a ref and ``#subdirectory=``.

Both the image build and the bootstrap script that runs dbt when the aspects container starts clone
``DBT_REPOSITORY`` at ``DBT_BRANCH`` and find the dbt project in it: the repository root when it
has a ``dbt_project.yml``, and the aspects-dbt subfolder otherwise. An operator who points
``DBT_REPOSITORY`` at their own project, with the dbt project at its root, changes nothing.

Operator dbt projects that install aspects-dbt as a git package must change its entry in their
``packages.yml``: ``git`` to this repository, ``revision`` to an ``aspects-dbt-v<version>`` tag, and
a new ``subdirectory``. They need this change too to pick up a fix backported to an older major of
aspects-dbt, which is only released in this repository.

**Versioning and release**

Each package has its own version number and follows semantic versioning: its major changes only on
breaking changes to its own API, not with Open edX releases. There is no shared version for all of
them, so a package is only released when it changes. Versions are computed after the merge, not in
the pull request, by the semantic-release setup that tutor-contrib-aspects and
platform-plugin-aspects already use, in its monorepo mode: each package has its own configuration,
tags its versions with its own prefix, ``<package>-v<version>`` (for example
``platform-plugin-aspects-v3.0.1``), and only counts the conventional commits that touch its folder.
tutor-contrib-aspects and platform-plugin-aspects are published to PyPI; aspects-dbt and
xapi-db-load only get the tag, and tutor-contrib-aspects references them by it.
tutor-contrib-aspects is not released when a change to it is merged, but only when its pin pull
request is merged (see The pin pull request), so it is never published with pins behind its own
code.

.. list-table::
   :header-rows: 1

   * - What the pull request changes
     - What is released
   * - Only tutor-contrib-aspects
     - Nothing, then tutor-contrib-aspects
   * - Only platform-plugin-aspects
     - platform-plugin-aspects, then tutor-contrib-aspects with the updated pin
   * - Only aspects-dbt
     - aspects-dbt, then tutor-contrib-aspects with the updated pin
   * - Only xapi-db-load
     - xapi-db-load, then tutor-contrib-aspects with the updated pin
   * - Several packages
     - Each package that changed except tutor-contrib-aspects, then one new version of
       tutor-contrib-aspects per pin pull request, with its own changes and all the updated pins

"Then" means when the pin pull request is merged.

**Compatibility**

Compatibility with Open edX releases is declared per whole major of each package in a compatibility
table in the documentation of this repository: every version of a compatible major is compatible.
The table is the reference. The package metadata declares no Open edX releases, since
openedx-platform is not a package it can depend on, but it still constrains what it can:
tutor-contrib-aspects keeps a floor on the Tutor version.

**The pin pull request**

After every merge that releases a package, or that changes tutor-contrib-aspects with commits that
would release it, the release workflow updates the pins of tutor-contrib-aspects through a pin pull
request, with a single pin commit, on each branch of tutor-contrib-aspects that the merge concerns:
the branch of the merge, when it is ``main`` or a maintenance branch of tutor-contrib-aspects, and
each branch that pins a major just released (``main`` or the maintenance branch of an older major;
see Backports). A new major released from ``main`` is pinned only on ``main``. Nothing is committed
to the pull request branch of the original change, so pull requests from forks work the same way.

* Each branch of tutor-contrib-aspects has at most one open pin pull request. When it already
  exists, the release workflow rebases it on its branch and rewrites its pin commit with the latest
  tags instead of opening another one, so that its integration test always covers what its merge
  will release. The version of tutor-contrib-aspects is computed and tagged when it is merged, from
  all the commits on the branch since its last release.
* After a merge that changes only tutor-contrib-aspects with commits that would release it
  (``fix:``, ``feat:`` or a breaking change, not only ``docs:`` or ``chore:``), a pin pull request
  is opened too, so that it can be released. Since no pin changes, its commit is empty and does not
  bump the version (for example ``chore:``), and merging it tags and publishes tutor-contrib-aspects
  at the level of its own commits.
* Its description lists the pins it updates, if any, and always what its merge will do: the version
  of tutor-contrib-aspects it will release and the commits since its last release that it includes.
  That version is computed again each time the pull request is updated. Since tutor-contrib-aspects
  is only released by this pull request, and every merge into its branch updates it, it is the
  version its merge releases, unless the maintainer lowers the type of the pin commit.
* The type of the pin commit comes from the largest jump between the version pinned for each package
  and its new version: ``fix:`` for a patch, ``feat:`` for a minor, and a breaking change for a new
  major of aspects-dbt, platform-plugin-aspects or xapi-db-load. Merging it releases
  tutor-contrib-aspects with at least that release type, so a breaking change in one package does
  not reach tutor-contrib-aspects as a patch unless the maintainer decides it (see the next point).
* That type is the default. When a new major of a package is not visible to operators, the
  maintainer who merges the pin pull request can lower it by rewriting the message of the pin commit
  just before merging, since the release workflow rewrites that commit whenever it updates the pull
  request.
* The pull request is opened with a GitHub App token, which triggers the CI, because a pull request
  opened with the workflow's own token runs no workflows.
* The integration test runs on it with the tags just released installed instead of the package
  folders, so the versions that tutor-contrib-aspects pins are the versions that were tested
  together.
* It goes through branch protection like any other pull request and is merged by someone with merge
  rights.

**Backports**

A backport only goes to a major version that ``main`` no longer releases, and applies on top of the
latest version of that major: a fix as a patch, a feature as a minor. Since ``main`` is already on
a later major, a backport can never compute a version that ``main`` has released.

* Each package and major has its own maintenance branch, ``release/<package>/v<major>`` (for example
  ``release/aspects-dbt/v10``), cut from the latest tag of that major when it is first needed and
  reused afterwards. When it is cut, it also gets the CI and release workflows and the
  semantic-release configuration of ``main``, which a tag from before the migration does not have.
  The release workflow releases only that package from it, in the same way as from ``main``. A
  branch cut from a tag from before the migration holds only the folder of that package. On
  aspects-dbt, platform-plugin-aspects and xapi-db-load, its pull requests therefore run the CI of
  that package but not the integration test. On tutor-contrib-aspects, the integration test still
  runs, with the pinned versions of the other packages, whose folders are not there.
* A branch cut from a tag from after the migration holds the four folders as they were at the commit
  of that tag. Its pull requests run the integration test with those folders, which are not
  necessarily the versions that tutor-contrib-aspects pins with that major. The combination that is
  released is tested by the pin pull request, with the tags it pins.
* A backport of aspects-dbt, platform-plugin-aspects or xapi-db-load is pinned as described in The
  pin pull request, each pin as a new version of that major of tutor-contrib-aspects; published
  versions are never changed.
* tutor-contrib-aspects releases only from ``main`` and from its own maintenance branches,
  ``release/tutor-contrib-aspects/v<major>``, one per major, so its versions never repeat. When a
  major that needs a pin pull request has no maintenance branch yet, the release workflow creates it
  in the same way, from the latest tag of that major. A branch created from a tag from before the
  migration also gets the detection of the dbt project and the ``ASPECTS_XAPI_DB_LOAD_REQUIREMENT``
  setting, so that it can install the packages from their monorepo tags without breaking the
  configuration of its operators.

**Translations**

Translations keep the same flow: they are managed in `openedx-translations`_ and pulled into the
packages with `Atlas`_. Only the registration of this repository in openedx-translations and the
paths from which Atlas pulls the translations of tutor-contrib-aspects and platform-plugin-aspects
change. aspects-dbt and xapi-db-load have no translations.

**Documentation**

The documentation of this repository stays the documentation of Aspects, and covers the
installation and release process of the monorepo. Each package keeps its README in its folder,
updated to the monorepo paths.

Consequences
************

* An incompatible change between packages fails in its own pull request instead of after a
  release, and CI no longer needs fork branches of other repositories to test it.
* Every pull request that is not documentation-only runs the full integration test, which takes
  longer than the per-package CI, except on the maintenance branches of aspects-dbt,
  platform-plugin-aspects and xapi-db-load cut from a tag from before the migration.
* The release workflow becomes more complex: per-package semantic-release configuration, tag
  prefixes, the pin pull requests opened by a GitHub App, and the maintenance branches.
* Every change reaches a release of tutor-contrib-aspects only after a second merge, that of the pin
  pull request, which can gather several changes while it waits for review.
* A backport that changes several packages is one pull request per package, to the maintenance
  branch of each, then one release per package. Since each release updates the same open pin pull
  request, its integration test covers them all together before tutor-contrib-aspects is released,
  but each package is already published on its own before that test.
* The issues and open pull requests of the repositories that move in must be migrated or closed
  before they are archived.
* Operators that install aspects-dbt as a git package must update their ``packages.yml``, also to
  pick up a fix backported to an older major.

Rejected Alternatives
*********************

* **Keep separate repositories.** No migration and no change for operators, but the problem
  described in the context remains.
* **Monorepo inside tutor-contrib-aspects.** It keeps that repository's history and issues, but a
  Tutor plugin repository would hold a dbt project and a Django plugin, and the other packages would
  look like parts of the Tutor plugin. `ADR 14 Project Structure Updates`_ already rejected
  including the Aspects plugins in tutor-contrib-aspects.
* **Maintenance branches per Open edX release** (for example ``release/teak``). Package majors are
  not tied to Open edX releases, so a branch per Open edX release would mix several majors of a
  package, and only the latest major compatible with that release could get backports.
* **Maintenance branches per major of tutor-contrib-aspects** with the four folders. A backport that
  changes several packages would be a single pull request, but two majors of tutor-contrib-aspects
  can pin the same major of a package, and a backport on each branch would compute the same version
  of that package.
* **A new Aspects repository.** All pieces would be at the same level, but every issue would have to
  be migrated, and the new repository would have a name very close to openedx-aspects.

.. _openedx-translations: https://github.com/openedx/openedx-translations
.. _Atlas: https://github.com/openedx/openedx-atlas
.. _ADR 8 Project Structure: 0008_project_structure.html
.. _ADR 14 Project Structure Updates: 0014_project_structure_update.html
.. _openedx-aspects: https://github.com/openedx/openedx-aspects
.. _tutor-contrib-aspects: https://github.com/openedx/tutor-contrib-aspects
.. _platform-plugin-aspects: https://github.com/openedx/platform-plugin-aspects
.. _aspects-dbt: https://github.com/openedx/aspects-dbt
.. _xapi-db-load: https://github.com/openedx/xapi-db-load
