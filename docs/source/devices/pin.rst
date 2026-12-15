``lava-cli devices pin`` and ``unpin``
======================================

Available from ``lava-cli`` 0.4.0.

Choose which config revision of its device type an LAA device runs. A pinned
device keeps its revision's dictionary and health-check when new revisions
are added; an unpinned device follows the latest revision. Only the named
device changes.

Use it to try a revision on one board, or to keep a board on a revision that
works. ``lava-cli device-types configs <name>`` lists the revisions.

Usage
-----

.. code-block:: text

   lava-cli devices pin <hostname> <revision>
   lava-cli devices unpin <hostname>

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<hostname>``
     - The hostname of the LAA device. Required.
   * - ``<revision>``
     - The config revision number of the device's device type. Required for
       ``pin``.

Examples
--------

.. code-block:: bash

   # Keep the board on revision 3
   lava-cli devices pin laa-00009-k3-am62p5-sk 3

   # Follow the latest revision again
   lava-cli devices unpin laa-00009-k3-am62p5-sk

Output
------

A confirmation that names the device type and revision. LAVA picks the
change up when LMS next syncs the appliance: at once when the appliance
record changes, otherwise within an hour.

You need the LAVA device update permission and the LMS appliance update
permission. The LAVA Gateway then makes the change in LMS, using its own LMS
account when LMS files the appliance under another subscription than the one
you see the device through, as for a Lab Admin working in the Lab
subscription. Devices on shared workers are refused.
