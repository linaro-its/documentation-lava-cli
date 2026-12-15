``lava-cli jobs list``
======================

List jobs in the current subscription, or jobs for a specific device.

Usage
-----

.. code-block:: text

   lava-cli jobs list [flags]

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-d``, ``--device``
     - Filter to jobs for a single device hostname. When omitted, jobs across
       the whole subscription are listed.
   * - ``-c``, ``--count``
     - Number of jobs to return. Default ``25``.
   * - ``--start``
     - Skip the first N jobs (offset for paging). Default ``0``.
   * - ``--ordering``
     - Field to order the results by.
   * - ``--health``
     - Filter by job health.
   * - ``--state``
     - Filter by job state.
   * - ``--since``
     - Only jobs that started in the last N minutes. Jobs still in the
       queue haven't started; use :doc:`queue` for those.
   * - ``--health-check``
     - Only health-check jobs. ``--health-check=false`` leaves them out.
   * - ``--description``
     - Only jobs whose description contains this text (case-insensitive).
   * - ``--submitted-after``, ``--submitted-before``
     - Only jobs submitted after or before this time, in ISO 8601 with a
       time zone, for example ``2026-12-01T00:00:00Z``.
   * - ``--device-type``
     - Only jobs requesting this device type. See the note below.
   * - ``--submitter``
     - Only jobs with this submitter, as the ``SUBMITTER`` column shows it:
       the person's name for jobs submitted through the LAVA Gateway, the
       LAVA username otherwise, for example ``lava-health`` for
       health-checks. See the note below.
   * - ``--submitter-email``
     - Only jobs submitted through the LAVA Gateway by the person with this
       email address. Filtered by LAVA.
   * - ``--worker``
     - Only jobs that ran on the devices attached to this worker now. See
       the note below.
   * - ``--verbose``
     - Show extra columns (submitter, device, start and finish times).
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   # Most recent 25 jobs in the subscription
   lava-cli jobs list

   # Jobs for one device, most recent 50
   lava-cli jobs list --device qemu-01 --count 50

   # Only running jobs
   lava-cli jobs list --state Running

   # Jobs started in the last hour, with extra detail
   lava-cli jobs list --since 60 --verbose

   # Failed jobs of one device type in the last week
   lava-cli jobs list --device-type bcm2711-rpi-4-b --health Incomplete --since 10080

Output
------

By default a table of ``ID``, ``STATE``, ``HEALTH``, ``SUBMITTER``,
``DESCRIPTION`` and ``DEVICE TYPE``. With ``--verbose``, additional
``DEVICE``, ``STARTED`` and ``FINISHED`` columns are shown. If no jobs match,
a message says so.

``--device-type``, ``--submitter`` and ``--worker`` are filtered by
``lava-cli`` rather than by LAVA: it reads the jobs that match the other
flags, 100 at a time, until ``--count`` of them match, and reads at most 5000
jobs. If that limit stops the search, a warning on stderr says the list may
be incomplete; narrow it with ``--since``, ``--state`` or ``--health``.

``SUBMITTER`` is the person who submitted the job through the LAVA Gateway,
including from ``lava-cli``, as the Gateway recorded it: their name, or their
email or user ID if the name isn't known. Jobs submitted directly to LAVA,
such as health-checks, show LAVA's submitter. ``--submitter-email`` is
filtered by LAVA, so it doesn't need the scan described above.
