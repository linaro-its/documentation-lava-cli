``lava-cli workers maintenance``
================================

Put a LAVA worker into maintenance mode. While a worker is in
maintenance, LAVA does not schedule new jobs to the devices it manages.

Usage
-----

.. code-block:: text

   lava-cli workers maintenance <hostname>

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<hostname>``
     - The hostname of the worker. Required.

Examples
--------

.. code-block:: bash

   lava-cli workers maintenance worker-01

Output
------

On success the command confirms that the worker was set to maintenance. Its
devices stop starting new jobs, but the jobs they are running carry on: the
command lists them, one line per device. :doc:`update` with ``--health
Active`` puts the worker back in service.
