``lava-cli system whoami``
==========================

Show the identity in use, the subscriptions your account can access and the
rights it acts with. This
is a quick way to confirm that your credentials and active subscription are
what you expect before running other commands.

Usage
-----

.. code-block:: text

   lava-cli system whoami [flags]

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   lava-cli system whoami
   lava-cli --identity staging-team system whoami --json

Output
------

A key/value listing of the active ``identity`` (profile name) and
``active-subscription``, followed by a table of all subscriptions your
account can access showing ``SUBSCRIPTION ID``, ``NAME`` and ``PLAN``.

A last table lists the rights the CLI acts with in the active
subscription, one per line: ``SERVICE`` (for example ``lava`` for jobs,
devices and workers, ``lms`` for appliances, ``lab`` for lab access),
``SCOPE``, ``OBJECT/PERMISSION`` and ``CRUD``, the granted operations with
``-`` for each missing one (``C`` create, ``R`` read, ``U`` update, ``D``
delete). Use it to work out why a command is refused. LMS also grants access
to device types itself, which this table doesn't show; see
:doc:`../device-types/configs`.
