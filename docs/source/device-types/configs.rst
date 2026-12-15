``lava-cli device-types configs``
=================================

Available from ``lava-cli`` 0.5.1.

List the config revisions of a device type in LMS, newest first. Each
revision holds a device dictionary and, usually, a health-check job.
Revisions are never edited: setting a new template or health-check creates a
new revision.

Usage
-----

.. code-block:: text

   lava-cli device-types configs <name> [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<name>``
     - The device type name. Required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``--json``
     - Output as JSON.
   * - ``--yaml``
     - Output as YAML.

Examples
--------

.. code-block:: bash

   lava-cli device-types configs k3-am62p5-sk

   # Compare two revisions
   diff <(lava-cli device-types template get k3-am62p5-sk --revision 1) \
        <(lava-cli device-types template get k3-am62p5-sk --revision 2)

Output
------

A table of ``REVISION``, ``AUTHOR``, ``MESSAGE``, ``DICTIONARY LINES`` and
``HEALTH-CHECK``. A summary line on standard error gives the device type's
visibility and your permissions on it as LMS computes them: ``C`` lets you
add revisions, ``U`` change the device type's details, ``D`` delete
revisions.
