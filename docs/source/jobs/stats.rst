``lava-cli jobs stats``
=======================

Available from ``lava-cli`` 0.5.1.

Count the finished jobs of each device in the subscription and rank the
devices by failure rate, so you can see which boards fail the most.

The failure rate is the number of incomplete jobs out of complete plus
incomplete ones. Canceled jobs are counted but left out of the rate, because
they say nothing about the device. A device that runs many jobs fails more
often without being worse than the others, so compare rates, not counts.

Usage
-----

.. code-block:: text

   lava-cli jobs stats [flags]

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--since``
     - Count the jobs that started in the last N minutes. Default ``1440``
       (24 hours).
   * - ``--device-type``
     - Only count the jobs of this device type.
   * - ``--worker``
     - Only count the jobs of the devices attached to this worker.
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   # The last 24 hours
   lava-cli jobs stats

   # The last week, Raspberry Pi 4 boards only
   lava-cli jobs stats --since 10080 --device-type bcm2711-rpi-4-b

Output
------

A table with one line per device, the highest failure rate first:
``DEVICE``, ``DEVICE TYPE``, ``JOBS``, ``COMPLETE``, ``INCOMPLETE``,
``CANCELED``, ``FAILURE RATE`` and ``HEALTH-CHECKS FAILED`` (failed out of
total health-checks). A failing health-check runs a known-good image, so it
points at the board, its power or its serial connection rather than at the
test.

At most 5000 jobs are read. If that limit is reached, a warning on stderr
says the counts may be incomplete; use a shorter ``--since``. To look at
one device's failures, use ``lava-cli jobs list --device <hostname> --health
Incomplete``.
