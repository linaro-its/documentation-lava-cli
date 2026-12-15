``lava-cli jobs show``
======================

Show the details of a single job.

Usage
-----

.. code-block:: text

   lava-cli jobs show <job_id> [flags]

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

   lava-cli jobs show 412122
   lava-cli jobs show 412122 --json

Output
------

A key/value listing of ``id``, ``description``, ``state``, ``health``,
``health-check``, ``submitter``, ``device-type``, ``device``, ``submitted``,
``started``, ``finished``, ``failure``, ``error-type`` and ``error-msg``.

``submitter`` is the person who submitted the job through the LAVA Gateway,
as the Gateway recorded it; for other jobs it is LAVA's submitter.
``failure`` is LAVA's failure comment for a failed job, which usually names
the step LAVA was running when the job failed. For an Incomplete job,
``error-type`` is LAVA's classification of the failure (for example
``Infrastructure``, ``Job`` or ``Test``) and ``error-msg`` its message, read
from the job's results. ``--json`` and ``--yaml`` also
include the job's priority, tags and failure tags.
