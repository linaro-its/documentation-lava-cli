``lava-cli jobs submit``
========================

Submit one or more job definitions to LAVA and, by default, stream the logs
of each job until it reaches a terminal state.

The exit code reflects whether the *submission* succeeded (``0``) or failed
(``1``); it does **not** reflect whether the job itself passed. If you need an
exit code that reflects the job result, use :doc:`run` instead.

Usage
-----

.. code-block:: text

   lava-cli jobs submit <definition-file> [definition-file...] [flags]

Arguments
---------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Argument
     - Description
   * - ``<definition-file>``
     - Path to a LAVA job definition (YAML). One or more may be given. At
       least one is required.

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-d``, ``--device``
     - Submit to a specific device hostname. Omit to let LAVA schedule onto
       any device of the type named in the definition.
   * - ``--no-follow``
     - Print the job ID and return immediately without streaming logs.
   * - ``--url``
     - Print a link to the job's page in Solutions Hub instead of the bare
       job ID, for example
       ``https://hub.linaro.com/subscription/sub:<uuid>/lava/jobs/id/<job_id>``.
       The page shows the job as soon as LAVA schedules it on a device.
   * - ``--public``
     - Give the job a link to a read-only Solutions Hub page that anyone can
       open, and print the link. See `Public job links`_.
   * - ``-y``, ``--yes``
     - Don't ask for confirmation before submitting a public job.
   * - ``--polling``
     - Polling interval while following logs. Default ``5s``.
   * - ``--start``
     - Log line offset to start streaming from. Default ``0``.
   * - ``--raw``
     - Output raw YAML log entries instead of the formatted view.
   * - ``--filters``
     - Comma-separated list of log levels to show (for example
       ``target,debug``).
   * - ``--gitlab-wait-job``
     - Name of the manual GitLab job to trigger when the LAVA job completes
       (CI callback). See :doc:`../ci/index`.
   * - ``--gitlab-token``
     - GitLab API token (or ``LAVA_CLI_GITLAB_TOKEN``).
   * - ``--github-repo``
     - GitHub repository (``owner/repo``) to notify when the LAVA job
       completes (CI callback).
   * - ``--github-strategy``
     - GitHub callback strategy: ``dispatch`` (default) or ``environment``.
   * - ``--github-token``
     - GitHub token (or ``LAVA_CLI_GITHUB_TOKEN``).

Examples
--------

.. code-block:: bash

   # Submit and stream logs
   lava-cli jobs submit my-test.yaml

   # Submit to a specific device without following
   lava-cli jobs submit my-test.yaml --device qemu-01 --no-follow

   # Submit several definitions at once
   lava-cli jobs submit test-a.yaml test-b.yaml

   # Submit and print a link to the job in Solutions Hub
   lava-cli jobs submit my-test.yaml --no-follow --url

   # Submit a public job and print its public link, for a mailing list post
   lava-cli jobs submit my-test.yaml --no-follow --public

CI callbacks
------------

When a CI callback flag (``--gitlab-wait-job`` or ``--github-repo``) is
provided and the CLI detects it is running inside the matching CI system, the
Gateway is asked to notify that CI system when the LAVA job completes. In this
mode ``--no-follow`` is implied automatically, and only a single definition
file may be given. See :doc:`../ci/index` for the full CI integration guide
and ready-to-use pipeline snippets.

.. _public-job-links:

Public job links
----------------

With ``--public`` the job gets a link such as
``https://hub.linaro.com/share/lava-job/<token>`` to a read-only page in
Solutions Hub. Anyone with the link can open it without signing in, so you can
post it in a mailing list or a bug report in place of a link to the LAVA
server. The page shows the job's details, test results and log, but not the
job definition or who submitted it. Log line numbers on the page can be
clicked to copy a link to one line or a range.

Before a public submit the CLI warns you and asks for confirmation:

- Text in the log that looks like a secret or an email address is replaced
  with ``[REDACTED]``, but this is best effort. Make sure your job doesn't
  print credentials.
- You can revoke the link later with :doc:`unshare`, and make jobs you
  submitted without ``--public`` public with :doc:`share`.

Pass ``--yes`` to skip the question, for example in CI. Without a terminal
and without ``--yes``, the CLI refuses to submit. If the Gateway submitted the
job but couldn't create its public link, the job ID is printed as usual with a
warning.

Output
------

While following, the submitted job ID (or URL with ``--url``) is written to
stderr and the formatted logs stream to stdout. With ``--no-follow`` the job
ID (or URL) is written to stdout. With ``--public`` the public link takes the
job ID's place on stdout (or is written to stderr while following), and the
job ID (or URL) moves to stderr.
