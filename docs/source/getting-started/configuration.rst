.. _configuration:

Configuration profiles
=======================

The LAVA CLI stores named *configuration profiles* (also called *identities*)
so that you do not have to type a subscription ID on every command. Each
profile maps a name to a subscription.

.. _config-location:

Where the config lives
----------------------

Each build of the CLI keeps its profiles in its own YAML file. The production
build (``lava-cli``) uses a ``production`` folder and the staging build
(``staging-lava-cli``) uses a ``staging`` folder:

.. list-table::
   :header-rows: 1
   :widths: 12 44 44

   * - System
     - ``lava-cli``
     - ``staging-lava-cli``
   * - Linux
     - ``$XDG_CONFIG_HOME/lava-cli/production/config.yaml``
     - ``$XDG_CONFIG_HOME/lava-cli/staging/config.yaml``
   * - macOS
     - ``~/Library/Application Support/lava-cli/production/config.yaml``
     - ``~/Library/Application Support/lava-cli/staging/config.yaml``
   * - Windows
     - ``%AppData%\lava-cli\production\config.yaml``
     - ``%AppData%\lava-cli\staging\config.yaml``

On Linux, ``$XDG_CONFIG_HOME`` defaults to ``~/.config`` when it is not set,
so the production file is usually
``~/.config/lava-cli/production/config.yaml``.

The file is created automatically the first time you save a profile. Writes
are atomic (a temporary file is written and then renamed) so the config is not
corrupted if a write is interrupted.

Profiles saved with one build are not visible to the other.
``staging-lava-cli`` starts with no profiles, so add the ones you need with
``staging-lava-cli identities add``.

A profile file looks like this:

.. code-block:: yaml

   default:
     subscription_id: sub:464ef0f9-e987-4f48-a065-cb6719915747
     subscription_name: Example Team
   staging-team:
     subscription_id: sub:0f9e987e-4f48-a065-cb6719915747aabb
     subscription_name: Staging Team

Each top-level key (``default``, ``staging-team``) is the **profile name** you
choose and pass to ``--identity``. The ``subscription_name`` underneath is the
human-readable name of the subscription as returned by SPIRE, which typically
contains spaces; it is stored for display only and is never used to select a
profile.

.. note:: The profile name is used both as the ``--identity`` value and as the
   key in the config file. It must start with a letter or digit and may then
   contain only letters, digits, hyphens (``-``), underscores (``_``) and dots
   (``.``); spaces and other characters are rejected. This keeps names usable
   unquoted on the command line. Examples of valid names are ``default``,
   ``staging-team`` and ``ci``.

Upgrading from an earlier version
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Earlier versions of the CLI kept the profiles of both builds in a single file,
``config.yaml`` directly in the ``lava-cli`` folder, one level above the
``production`` and ``staging`` folders (for example
``~/.config/lava-cli/config.yaml`` on Linux).

The first time you run the new ``lava-cli``, it copies that old file into the
production folder if there is no production profile file yet. This happens
once and prints nothing, so your existing profiles keep working.
``staging-lava-cli`` does not copy the old file.

The old file is left in place, and older versions of ``lava-cli`` still use
it. Profiles you add with the new version are not visible to an older version,
and profiles you add with an older version are not visible to the new one. Once
you no longer run an older version, you can delete the old file.

Cached data
~~~~~~~~~~~

The CLI caches the version compatibility information it downloads, again in a
separate folder per build: ``lava-cli/production/`` or ``lava-cli/staging/``
inside your user cache folder. The cache folder is ``$XDG_CACHE_HOME``
(default ``~/.cache``) on Linux, ``~/Library/Caches`` on macOS and
``%LocalAppData%`` on Windows.

Earlier versions stored the files ``compatibility.json`` and ``compat_etag``
directly in the ``lava-cli`` cache folder. The new version does not use them,
so you can delete those two files.

Selecting a profile
-------------------

Use the global ``-i`` / ``--identity`` flag to choose which profile a command
uses. When omitted, the profile named ``default`` is used.

.. code-block:: bash

   # Uses the "default" profile
   lava-cli devices list

   # Uses the "staging-team" profile
   lava-cli --identity staging-team devices list

The subscription stored in a profile can always be overridden for a single
command with ``--subscription`` or the ``LAVA_CLI_SUBSCRIPTION`` environment
variable. See :ref:`authentication` for the full precedence order.

Managing profiles
-----------------

Profiles are created, listed, inspected and removed with the
:doc:`../identities/index` commands:

* :doc:`../identities/add` — add or update a profile.
* :doc:`../identities/list` — list saved profiles, or discover available
  subscriptions with ``--discover``.
* :doc:`../identities/show` — show a single profile.
* :doc:`../identities/delete` — remove a profile.
