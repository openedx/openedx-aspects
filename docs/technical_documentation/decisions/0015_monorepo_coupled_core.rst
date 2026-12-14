15. Monorepo for the Coupled Core
#################################

Status
******

Proposed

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
as its repository (Tutor recognises the ``platform-plugin-aspects`` mount by that name)::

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

The git history of each repository is brought into its folder as completely as the tools allow
(``git filter-repo`` or ``git subtree``), and its old tags are renamed to the tag format of the
monorepo (see Versioning and release): ``v3.0.0`` of platform-plugin-aspects becomes
``platform-plugin-aspects-v3.0.0``. The repositories that move in are archived and point to this
one.

**Continuous integration**

GitHub only runs the workflows of the root ``.github`` folder, so the CI of each package moves
there, one workflow per package and purpose, scoped to its folder by working directory and path
filters: a change to one package does not run the pipelines of the others.

The Tutor integration test of tutor-contrib-aspects (image build, init jobs, migrations, dbt, test
data, plugin commands, Superset asset import and dashboard performance checks) runs on every pull
request that changes a package, in its local, dev and Kubernetes variants, with the code of that
same commit instead of the released versions pinned by tutor-contrib-aspects (except on the pin
pull requests described below, where it installs the pinned tags). Path filters skip it for pull
requests that only change documentation, in the root ``docs`` folder or in the ``docs`` folder of a
package.

* platform-plugin-aspects is added as a Tutor mount of its folder, which overrides the pinned
  version in the images. In the development image, where tutor-contrib-aspects installs the pinned
  version after the mounts, a Tutor plugin used only in CI installs the folder again.
* aspects-dbt is cloned from this repository at the branch under test, and dbt runs from its
  subfolder.
* xapi-db-load is installed from its subfolder at the commit under test.

The integration test logs where each package was installed from and fails when one of them does
not come from its folder.

**Installation and extension points**

Each package keeps its name and the way it is distributed; only the place it is installed from
changes. The packages published to PyPI keep their names, so anyone who installs them by name is
not affected.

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
and adds two settings:

* ``DBT_SUBDIRECTORY``: the path of the dbt project inside the cloned repository. Both the image
  build and the bootstrap script that runs dbt when the aspects container starts clone
  ``DBT_REPOSITORY`` at ``DBT_BRANCH`` and run dbt from that path. Its default is the aspects-dbt
  subfolder of this repository, so an operator who points ``DBT_REPOSITORY`` at their own project
  also sets it to that project's path (empty for the repository root).
* ``ASPECTS_XAPI_DB_LOAD_REQUIREMENT``: the requirement used to install xapi-db-load in the aspects
  image, which accepts a git URL with a ref and ``#subdirectory=``.

Operator dbt projects that install aspects-dbt as a git package must add its ``subdirectory`` in
their ``packages.yml``.

**Versioning and release**

The image build workflow of tutor-contrib-aspects keeps building the release images with the pinned
versions and keeps publishing them; the integration test covers the images built from the folders.

Each package has its own version number and follows semantic versioning: its major only follows
its own API and is not tied to Open edX releases. There is no shared version for all of them, so a
package is only released when it changes. Versions are computed after the merge, not in the pull
request, by the semantic-release setup that tutor-contrib-aspects and platform-plugin-aspects
already use, in its monorepo mode: each package has its own configuration, tags its versions with
its own prefix, ``<package>-v<version>`` (for example ``platform-plugin-aspects-v3.0.1``), and only
counts the conventional commits that touch its folder. tutor-contrib-aspects and
platform-plugin-aspects are published to PyPI; aspects-dbt and xapi-db-load only get the tag, and
tutor-contrib-aspects references them by it.

.. list-table::
   :header-rows: 1

   * - What the pull request changes
     - What is released
   * - Only tutor-contrib-aspects
     - tutor-contrib-aspects
   * - Only platform-plugin-aspects
     - platform-plugin-aspects, then tutor-contrib-aspects with the updated pin
   * - Only aspects-dbt
     - aspects-dbt, then tutor-contrib-aspects with the updated pin
   * - Only xapi-db-load
     - xapi-db-load, then tutor-contrib-aspects with the updated pin
   * - Several packages
     - Each package that changed, then one new version of tutor-contrib-aspects with all the
       updated pins

"Then" means when the pin pull request below is merged.

**Compatibility**

Compatibility with Open edX releases is declared per whole major of each package in the
compatibility table of the documentation, not in the package metadata: every version of a
compatible major is compatible.

**The pin pull request**

After the packages changed by a merge are released, the release workflow opens one pull request
that updates their pins in tutor-contrib-aspects in a single commit. Nothing is committed to the
pull request branch of the original change, so pull requests from forks work the same way.

* The pin commit carries the highest release type (patch, minor or major) of the packages it
  updates: a fix gives a fix, a feature a feature, and a major release of aspects-dbt,
  platform-plugin-aspects or xapi-db-load a breaking change. Merging it releases
  tutor-contrib-aspects with that release type, so a breaking change in one package always reaches
  tutor-contrib-aspects as a major release, never as a patch. The release type is decided by the
  author of the original change through its conventional commit; the workflow only passes it on.
* The pull request is opened with a token that triggers the CI (a GitHub App), because a pull
  request opened with the workflow's own token runs no workflows.
* The integration test runs on it installing the tags just released instead of the package folders,
  so the versions that tutor-contrib-aspects pins are the versions that were tested together.
* It goes through branch protection like any other pull request and is merged by someone with merge
  rights.

**Backports**

A backport only goes to a major version that ``main`` no longer releases, and applies on top of the
latest version of that major: a fix as a patch, a feature as a minor. Since ``main`` is already on
a later major, a backport can never compute a version that ``main`` has released.

* Each package and major has its own maintenance branch, ``release/<package>/v<major>`` (for example
  ``release/aspects-dbt/v10``). It is cut from the latest tag of that major only when a backport is
  needed, and reused for later backports. The release workflow releases from it in the same way as
  from ``main``, and only that package.
* A backport of aspects-dbt, platform-plugin-aspects or xapi-db-load reaches every major of
  tutor-contrib-aspects that pins the backported major, on ``main`` or on a maintenance branch, each
  one as a new version of that major of tutor-contrib-aspects; published versions are never
  changed. The release workflow opens one pin pull request for each of those majors, tested and
  merged like any other pin pull request.
* tutor-contrib-aspects releases only from ``main`` and from its own maintenance branches,
  ``release/tutor-contrib-aspects/v<major>``, one per major, so its versions never repeat. When a
  major that needs a pin pull request has no maintenance branch yet, the release workflow creates it
  from the latest tag of that major.

**Translations**

Translations keep the same flow (openedx-translations and Atlas); only the registration of this
repository in openedx-translations and the paths from which Atlas pulls the translations of
tutor-contrib-aspects and platform-plugin-aspects change. aspects-dbt has no translations.

**Documentation**

The documentation of this repository and the README of each package are updated to the monorepo
paths, installation and release process.

Consequences
************

* An incompatible change between packages fails in its own pull request instead of after a
  release, and CI no longer needs fork branches of other repositories to test it.
* Every pull request that changes a package runs the full integration test, which takes longer than
  the per-package CI.
* The release workflow becomes more complex: per-package semantic-release configuration, tag
  prefixes, the pin pull requests and the maintenance branches.
* A change to aspects-dbt, platform-plugin-aspects or xapi-db-load is released in two merges: the
  change itself, and then its pin pull request, which releases tutor-contrib-aspects.
* The release workflow needs a GitHub App to open the pin pull requests.
* The issues and open pull requests of the repositories that move in must be migrated or closed
  before they are archived.
* Operators with their own dbt project must set ``DBT_SUBDIRECTORY`` along with ``DBT_REPOSITORY``,
  and those that install aspects-dbt as a git package must add its subdirectory.

Rejected Alternatives
*********************

* **Keep separate repositories.** The problem described in the context remains.
* **Monorepo inside tutor-contrib-aspects.** It keeps that repository's history and issues, but a
  Tutor plugin repository would hold a dbt project and a Django plugin, and the other packages would
  look like parts of the Tutor plugin. `ADR 14 Project Structure Updates`_ already rejected
  including the Aspects plugins in tutor-contrib-aspects.
* **Maintenance branches per Open edX release** (for example ``release/teak``). Package majors are
  not tied to Open edX releases, so a branch per Open edX release would mix several majors of a
  package, and only the latest major compatible with that release could get backports.
* **A new Aspects repository.** All pieces would be at the same level, but every issue would have to
  be migrated, and the new repository would have a name very close to openedx-aspects.

.. _ADR 8 Project Structure: 0008_project_structure.html
.. _ADR 14 Project Structure Updates: 0014_project_structure_update.html
.. _openedx-aspects: https://github.com/openedx/openedx-aspects
.. _tutor-contrib-aspects: https://github.com/openedx/tutor-contrib-aspects
.. _platform-plugin-aspects: https://github.com/openedx/platform-plugin-aspects
.. _aspects-dbt: https://github.com/openedx/aspects-dbt
.. _xapi-db-load: https://github.com/openedx/xapi-db-load
