``lava-cli jobs share``
=======================

Make an existing job public and print its link. The link opens a read-only
page in Solutions Hub that anyone can open without signing in, so you can post
it in a mailing list or a bug report in place of a link to the LAVA server.
See :ref:`public-job-links` for what the page shows.

If the job is already public, its existing link is printed and nothing else
changes. To make a job public when you submit it, use ``jobs submit --public``.

You need the right to submit jobs in the subscription.

Usage
-----

.. code-block:: text

   lava-cli jobs share <job_id> [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Argument
     - Description
   * - ``<job_id>``
     - The numeric ID of the job to make public.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-d``, ``--device``
     - The device the job ran on. Job IDs are only unique within one LAVA
       instance, so pass it when you know it.
   * - ``-y``, ``--yes``
     - Don't ask for confirmation.

Before making the job public the CLI warns you that redaction is best effort
and asks for confirmation. Without a terminal and without ``--yes``, it
refuses.

Examples
--------

.. code-block:: bash

   # Make a job public and print its link
   lava-cli jobs share 11084 --device laa-00016-kv260

   # In a script
   url=$(lava-cli jobs share 11084 --yes)

Output
------

The public link is written to stdout. Messages, such as "already public", go
to stderr. Revoke the link with :doc:`unshare`.
