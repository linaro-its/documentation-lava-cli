``lava-cli jobs unshare``
=========================

Revoke a job's public link. The link stops working at once. Copies cached by
browsers and the Solutions Hub CDN expire within about 5 minutes. If you make
the job public again with :doc:`share`, it gets a new link, so the revoked one
stays dead.

You need the right to submit jobs in the subscription.

Usage
-----

.. code-block:: text

   lava-cli jobs unshare <job_id> [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<job_id>``
     - The numeric ID of the job whose public link to revoke.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-d``, ``--device``
     - The device the job ran on.

Examples
--------

.. code-block:: bash

   lava-cli jobs unshare 11084 --device laa-00016-kv260

Output
------

A confirmation is written to stderr. If the job has no public link, the
command fails with "job <id> has no public link".
