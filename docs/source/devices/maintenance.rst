``lava-cli devices maintenance``
================================

Set a device's health to ``Maintenance``, ``Good`` or ``Unknown``. Putting a
device into maintenance stops LAVA from scheduling new jobs onto it, but
doesn't cancel the job it is running. ``Unknown`` makes LAVA run a
health-check before any other job, the usual way to bring a repaired device
back.

Usage
-----

.. code-block:: text

   lava-cli devices maintenance <hostname> [--health Maintenance|Good|Unknown]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<hostname>``
     - The hostname of the device. Required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--health``
     - Target health value: ``Maintenance`` (default), ``Good`` or
       ``Unknown``. Any other value is rejected.

Examples
--------

.. code-block:: bash

   # Take a device out of service
   lava-cli devices maintenance qemu-05

   # Explicitly return it to service
   lava-cli devices maintenance qemu-05 --health Good

   # Return it to service after a health-check
   lava-cli devices maintenance qemu-05 --health Unknown

Output
------

On success the command confirms the device's new health value. When the
device goes into maintenance while a job is running on it, the command also
names that job; cancel it with ``lava-cli jobs cancel`` if needed.
