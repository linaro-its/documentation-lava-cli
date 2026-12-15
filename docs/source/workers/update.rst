``lava-cli workers update``
===========================

Available from ``lava-cli`` 0.5.1.

Set a LAVA worker's health to Maintenance or Active. Active puts a worker
back in service after :doc:`maintenance`.

Usage
-----

.. code-block:: text

   lava-cli workers update <hostname> --health <Maintenance|Active>

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<hostname>``
     - The hostname of the worker. Required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--health``
     - The new health: ``Maintenance`` or ``Active``. Required.

Changing a worker's health needs the LAVA worker update permission on the
subscription. ``--health Maintenance`` does the same as
:doc:`maintenance`, including listing the jobs still running.

Examples
--------

.. code-block:: bash

   lava-cli workers update laa-00046 --health Active

Output
------

A line confirming the worker's new health.
