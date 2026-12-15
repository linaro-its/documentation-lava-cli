``lava-cli jobs suites``
========================

Available from ``lava-cli`` 0.5.1.

List the test suites of a job with the number of passed, failed, skipped and
unknown test cases in each. LAVA adds a ``lava`` suite holding the result of
every action it ran, next to one suite per test definition.

Usage
-----

.. code-block:: text

   lava-cli jobs suites <job_id> [flags]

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
     - Look the job up via a specific device instead of at the subscription
       level.
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   lava-cli jobs suites 412122

Output
------

A table of ``SUITE``, ``TOTAL``, ``PASS``, ``FAIL``, ``SKIP`` and
``UNKNOWN``. To see the failing cases of one suite, use ``lava-cli jobs
results <job_id> <suite> --result fail``.
