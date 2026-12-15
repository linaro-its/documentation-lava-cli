``lava-cli devices dictionary``
===============================

Available from ``lava-cli`` 0.4.0; ``--rendered`` from 0.5.0.

Print the device dictionary an LAA device runs. For a device attached to an
LAA (Linaro Automation Appliance), the dictionary is managed in LMS as
numbered config revisions of the device's device type. The device runs the
revision it is pinned to (see :doc:`pin`), or else the latest one.

With ``--rendered`` it prints instead the dictionary exactly as LAVA renders
it for jobs. Devices on shared workers are refused: their dictionaries are in
LAVA only and describe the lab.

Usage
-----

.. code-block:: text

   lava-cli devices dictionary <hostname> [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<hostname>``
     - The hostname of the LAA device. Required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--rendered``
     - Print the dictionary as LAVA renders it for jobs (YAML), instead of
       LMS's copy. There is no revision information.
   * - ``--json``
     - Output the dictionary with its revision, pin state, author and
       message as JSON.
   * - ``--yaml``
     - The same, as YAML.

Examples
--------

.. code-block:: bash

   lava-cli devices dictionary laa-00009-k3-am62p5-sk > device.jinja2
   lava-cli devices dictionary laa-00009-k3-am62p5-sk --rendered > device.yaml

Output
------

The dictionary on standard output and a summary line on standard error,
for example::

   laa-00009-k3-am62p5-sk: k3-am62p5-sk revision 1 (latest 2). The device is pinned to revision 1 of k3-am62p5-sk; it does not follow newer revisions.

Without ``--rendered``, this is the copy LMS stores. When LMS sends it to
LAVA, it adds a header comment, and on hardware revision 3 appliances it
rewrites the ``laacli button`` commands; ``--rendered`` shows the result.
``lava-cli jobs config <job_id>`` shows exactly what a past job ran with.

The LAVA Gateway reads the device's appliance from LMS for you, so the
revision and pin are shown whichever subscription you see the device
through, including a Lab Admin working in the Lab subscription.
