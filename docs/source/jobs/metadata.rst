``lava-cli jobs metadata``
==========================

Available from ``lava-cli`` 0.5.0.

Show a job's metadata: what its definition's ``metadata`` block declared,
mixed with what LAVA recorded while running it, such as the repositories and
git revisions of the test definitions it used. Use it to find which revision
of a test ran.

Usage
-----

.. code-block:: text

   lava-cli jobs metadata <job_id> [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<job_id>``
     - The numeric ID of the job. Required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-d``, ``--device``
     - Fetch via a specific device instead of at the subscription level.
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   lava-cli jobs metadata 412122
   lava-cli jobs metadata 412122 --json

Output
------

One ``name : value`` line per entry, sorted by name. LAVA stores every value
as a string. If the job has no metadata, a message says so.
