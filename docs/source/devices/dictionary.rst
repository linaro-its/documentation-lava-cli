``lava-cli devices dictionary``
===============================

Available from ``lava-cli`` 0.4.0.

Print the device dictionary an LAA device runs. For a device attached to an
LAA (Linaro Automation Appliance), the dictionary is managed in LMS as
numbered config revisions of the device's device type. The device runs the
revision it is pinned to (see :doc:`pin`), or else the latest one.

Devices on shared workers are refused: their dictionaries are in LAVA only.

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
   * - ``--json``
     - Output the dictionary with its revision, pin state, author and
       message as JSON.
   * - ``--yaml``
     - The same, as YAML.

Examples
--------

.. code-block:: bash

   lava-cli devices dictionary laa-00009-k3-am62p5-sk > device.jinja2

Output
------

The dictionary on standard output and a summary line on standard error,
for example::

   laa-00009-k3-am62p5-sk: k3-am62p5-sk revision 1 (latest 2). The device is pinned to revision 1 of k3-am62p5-sk; it does not follow newer revisions.

This is the copy LMS stores. When LMS sends it to LAVA, it adds a header
comment, and on hardware revision 3 appliances it rewrites the ``laacli
button`` commands. ``lava-cli jobs config <job_id>`` shows exactly what a
job ran with.

A Lab Admin working in a customer subscription may not be able to read the
customer's appliance in LMS. The command then prints the latest revision of
the device type and says it couldn't tell whether the device is pinned.
