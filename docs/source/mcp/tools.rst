MCP tools
=========

This page enumerates every tool exposed by ``lava-cli mcp``, grouped by
area (jobs, devices, device types, device dictionaries, workers, system,
documentation), along with whether each tool is read-only or changes LAVA
or LMS state. :doc:`examples` shows what you can ask with them, and
:doc:`prompts` describes the two ready-made prompts. It is kept in sync
with the shipped tool registrations in ``lava-cli``'s
``cmd/mcp_tools_*.go`` files.

Every tool is scoped to the single subscription the server was started
with (see :doc:`index`). Tools marked **Write** change LAVA state and are
annotated so that MCP clients which support confirmation prompts can gate
them before running.

When a job or device can't be found, or belongs to another subscription,
the error tells the assistant which subscription this server serves, so
it can tell you to switch entries (see :doc:`clients`). If a job ID
without a device matches on more than one LAVA instance, the request is
refused and the error lists the matching devices.

Example: investigating a failed job
------------------------------------

A typical investigation starts with a prompt like:

    "Job 412122 failed on laa-00009-k3-am62p5-sk, can you tell me why?"

Naming the device matters: job IDs are only unique within one LAVA
instance, and the device tells the server which instance to ask. Every
job tool takes an optional ``device`` parameter for this.

An LLM connected to ``lava-cli mcp`` can work through this without any
further help:

#. Call ``job_show`` with ``job_id: "412122"`` and
   ``device: "laa-00009-k3-am62p5-sk"`` to see the job's state,
   health, device type and device.
#. Call ``job_find_errors`` with the same ``job_id`` to pull just the
   error-level log entries with their line numbers, then ``job_logs``
   (with ``start`` a little before an error's ``line``, or ``start: -100``
   for the end of the log) for the context around them.
#. Call ``job_config`` if it needs the exact device, dispatcher or
   environment configuration that ran, to rule out a device-specific
   misconfiguration.
#. Call ``job_definition`` if it needs to check the originally submitted
   job YAML against what actually ran.

None of these tools change anything in LAVA. If the investigation turns
up a transient failure, the model might then offer to call
``job_resubmit``, which does change state and would be flagged to you as
such by your MCP client before it runs.

Jobs
----

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``jobs_list``
     - List jobs in this subscription, most recent first. Equivalent to
       ``lava-cli jobs list``, with more filters. See the notes below the
       table.
     - ``device``, ``count`` (default 25), ``start``, ``ordering``,
       ``health``, ``state``, ``since``, ``health_check``,
       ``description``, ``submit_time_after``, ``submit_time_before``,
       ``submitter_email``,
       ``device_type``, ``submitter``, ``worker`` (all optional)
     - Read-only
   * - ``jobs_stats``
     - Count the finished jobs of each device and rank the devices by
       failure rate (incomplete out of complete + incomplete). Also
       counts the health-checks and the failed ones. Equivalent to
       ``lava-cli jobs stats``.
     - ``since`` (optional, minutes, default 1440), ``device_type``
       (optional), ``worker`` (optional)
     - Read-only
   * - ``job_show``
     - Show details for one job: id, description, state, health, device
       type, device, timings, who submitted it, whether it is a
       health-check, LAVA's ``failure_comment`` for a failed job, and for
       an Incomplete job ``error_type`` (for example ``Infrastructure``)
       and ``error_msg``.
     - ``job_id`` (required), ``device`` (optional)
     - Read-only
   * - ``job_definition``
     - Return the job definition YAML as originally submitted.
     - ``job_id`` (required), ``device`` (optional)
     - Read-only
   * - ``job_config``
     - Return the device/dispatcher configuration documents
       (``definition``, ``device``, ``dispatcher``, ``env``, ``env_dut``)
       used while running one job, directly (nothing written to disk).
     - ``job_id`` (required), ``device`` (optional)
     - Read-only
   * - ``job_metadata``
     - Return a job's metadata: what its definition declared and what LAVA
       recorded while running it, such as the git revisions of the test
       definitions. Equivalent to ``lava-cli jobs metadata <job_id>``.
     - ``job_id`` (required), ``device`` (optional)
     - Read-only
   * - ``job_logs``
     - Fetch a bounded page of a job's structured log entries (``dt``,
       ``lvl``, ``msg``). Does not fetch the entire log by default. A
       negative ``start`` counts back from the end: ``-100`` for the last
       100 lines. The answer has ``start``, ``count`` and ``total``, the
       number of lines the log has now.
     - ``job_id`` (required), ``device`` (optional), ``start`` (optional,
       default 0), ``limit`` (optional, default 2000)
     - Read-only
   * - ``job_find_errors``
     - Return the error-level log entries for one job, the last ``limit``
       of them, with ``count``. Each has ``line``, its index in the log,
       to read the lines before it with ``job_logs``. Equivalent to
       ``lava-cli jobs find-errors``.
     - ``job_id`` (required), ``device`` (optional), ``limit`` (optional,
       default 100)
     - Read-only
   * - ``job_suites``
     - List the test suites of one job with their number of passed,
       failed, skipped and unknown test cases. Equivalent to ``lava-cli
       jobs suites <job_id>``.
     - ``job_id`` (required), ``device`` (optional)
     - Read-only
   * - ``job_results``
     - Fetch one page of a job's test results, grouped by suite,
       optionally filtered to a suite, a case or a result. Each case
       gives the log lines it came from; ``metadata: true`` adds its LAVA
       metadata, which holds a failure's details.
     - ``job_id`` (required), ``device``, ``suite``, ``case``, ``result``
       (for example ``fail``), ``start``, ``limit`` (default 100),
       ``metadata`` (default false) (all optional)
     - Read-only
   * - ``job_validate``
     - Check a job definition against LAVA's schema without submitting
       it. Equivalent to ``lava-cli jobs validate``. Returns ``valid`` and
       LAVA's message.
     - ``definition`` (required), ``device`` (optional)
     - Read-only
   * - ``jobs_queue``
     - List queued and scheduled jobs for a device type. Equivalent to
       ``lava-cli jobs queue``.
     - ``device_type`` (optional), ``count`` (optional, default 25),
       ``offset`` (optional)
     - Read-only
   * - ``job_submit``
     - Submit a job definition. Equivalent to ``lava-cli jobs submit
       --no-follow`` with a single definition and no CI-callback flags.
       Returns the submitted job id(s) without streaming logs.
     - ``definition`` (required), ``device`` (optional)
     - Write
   * - ``job_cancel``
     - Cancel a running or queued job. Equivalent to ``lava-cli jobs
       cancel <job_id>``.
     - ``job_id`` (required), ``device`` (optional)
     - Write
   * - ``job_resubmit``
     - Resubmit a completed or failed job. Equivalent to ``lava-cli jobs
       resubmit --no-follow <job_id>``. Returns the new job id(s) without
       streaming logs.
     - ``job_id`` (required), ``device`` (optional)
     - Write
   * - ``job_share``
     - Make a job public. Equivalent to ``lava-cli jobs share --yes
       <job_id>``. Returns ``public_url``, and ``created`` (false if the job
       was already public). Logs are redacted on a best-effort basis only.
     - ``job_id`` (required), ``device`` (optional)
     - Write
   * - ``job_unshare``
     - Revoke a job's public link. Equivalent to ``lava-cli jobs unshare
       <job_id>``.
     - ``job_id`` (required), ``device`` (optional)
     - Write

Notes on ``jobs_list``:

* ``since`` keeps the jobs that *started* in the last N minutes, so jobs
  still in the queue are left out. Use ``jobs_queue`` for those.
* ``device_type``, ``submitter`` and ``worker`` are filtered by
  ``lava-cli`` rather than by LAVA. It reads the jobs that match the
  other filters, 100 at a time, until ``count`` of them match, and reads
  at most 5000 jobs per call. When that limit stops the search, the
  answer has ``scan_limit_reached: true``. Narrowing the request with
  ``since``, ``state`` or ``health`` avoids it.
* ``worker`` means the devices attached to that worker now.
* ``submitter`` is the person who submitted the job through the LAVA
  Gateway, including from ``lava-cli``, as the Gateway recorded it, or the
  LAVA username for jobs submitted directly to LAVA, for example
  ``lava-health`` for health-checks.
* ``submitter_email`` keeps the jobs a person submitted through the
  Gateway. LAVA applies it, so it needs no scan.

Devices
-------

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``devices_list``
     - List devices in this subscription: hostname, device type, worker,
       appliance name, health, and state. Equivalent to ``lava-cli devices
       list``.
     - ``all`` (optional, include retired devices)
     - Read-only
   * - ``device_show``
     - Show details for one device: device type, worker, appliance name,
       health, state, description, and tags. Equivalent to ``lava-cli
       devices show <hostname>``.
     - ``hostname`` (required)
     - Read-only
   * - ``device_type_devices``
     - List the devices of one device type, optionally only those with
       one health. Equivalent to ``lava-cli devices list --device-type
       <name>``.
     - ``name`` (required), ``health`` (optional), ``all`` (optional)
     - Read-only
   * - ``device_tags``
     - List the tags configured on a device. Equivalent to ``lava-cli
       tags list --device <hostname>``.
     - ``device`` (required)
     - Read-only
   * - ``device_maintenance``
     - Set a device's health. Equivalent to ``lava-cli devices
       maintenance <hostname> --health <value>``, plus ``Unknown``, which
       makes LAVA run a health-check before any other job. Returns the job
       still running on the device as ``current_job``: putting a device in
       maintenance doesn't cancel it.
     - ``hostname`` (required), ``health`` (required, ``Maintenance``,
       ``Good`` or ``Unknown``)
     - Write
   * - ``device_update``
     - Change a device's description, device type or worker. Equivalent
       to ``lava-cli devices update``. For an LAA device only the device
       type can change.
     - ``hostname`` (required), ``description``, ``device_type``,
       ``worker`` (optional, at least one)
     - Write

``worker`` is the hostname of the LAVA worker that controls the device,
for example ``laa-00046``. It is the device's real identifier. An LAA
(Linaro Automation Appliance) is a worker with a hostname of the form
``laa-NNNNN``, and the device hostname usually starts with the same
prefix.

``appliance_name`` is the name the LAA's owner gave it, for example
``laa-46-remi-starterkv260``. It is a free-text label and can differ from
the worker hostname. A ``null`` value only means the name isn't
available: it doesn't show that the device is on a shared worker.

When ``devices_list`` can't fetch a device's details (for example a
device that is known to the lab but not to LAVA, or a lookup that
failed), that entry has a ``note`` explaining why and its other fields
are empty.

Device types
------------

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``device_types_list``
     - List device types available to this subscription, with the devices
       of each type. Equivalent to ``lava-cli device-types list``.
     - *(none)*
     - Read-only
   * - ``device_type_show``
     - Show metadata for a device type: verbose name, uuid, visibility,
       description, tags, and the caller's effective permissions.
       Equivalent to ``lava-cli device-types show <name>``.
     - ``name`` (required)
     - Read-only
   * - ``device_type_template``
     - Return the latest config revision of a device type in LMS. Its
       ``dictionary`` is the LAVA device dictionary of the device type's
       LAA devices that aren't pinned to an older revision. Equivalent to
       ``lava-cli device-types template get <name>``.
     - ``name`` (required)
     - Read-only
   * - ``device_type_health_check``
     - Return the latest health-check revision for a device type.
       Equivalent to ``lava-cli device-types health-check get <name>``.
     - ``name`` (required)
     - Read-only
   * - ``device_type_template_set``
     - Create a new config revision of a device type with a new device
       dictionary, keeping the existing health-check. It applies to every
       unpinned appliance of the type; see :doc:`dictionaries`.
       Equivalent to ``lava-cli device-types template set <name>
       <file>``.
     - ``name`` (required), ``content`` (required), ``message``
       (optional)
     - Write
   * - ``device_type_health_check_set``
     - Create a new config revision of a device type with a new
       health-check, keeping the existing device dictionary. It applies to
       every unpinned appliance of the type. Equivalent to ``lava-cli
       device-types health-check set <name> <file>``.
     - ``name`` (required), ``content`` (required), ``message``
       (optional)
     - Write
   * - ``device_type_update``
     - Change a device type's display data in LMS. Only the given fields
       change. Making a device type private hides it, and its configs,
       from everyone without a grant.
     - ``name`` (required), ``verbose_name``, ``description``,
       ``vendor``, ``soc``, ``doc``, ``visibility`` (``public`` or
       ``private``) (optional, at least one)
     - Write

``device_type_template`` returns the device dictionary that LMS keeps for
the device type. It isn't LAVA's base Jinja2 device-type template, which
the dictionary extends and which no tool can read. The Python ``lavacli``
tool's MCP tool of the same name returns that base template instead.

Device dictionaries (LAA devices)
---------------------------------

These tools work on the device dictionaries that LMS manages for LAA
devices. :doc:`dictionaries` explains how revisions, pins and
permissions work.

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``device_dictionary``
     - Return the device dictionary an LAA device runs, with the config
       revision, whether the device is pinned to it, and the latest
       revision; or, with ``rendered: true``, the dictionary as LAVA
       renders it for jobs. Devices on shared workers are refused.
       Equivalent to ``lava-cli devices dictionary <hostname>
       [--rendered]``.
     - ``hostname`` (required), ``rendered`` (optional, default false)
     - Read-only
   * - ``device_type_configs``
     - List a device type's config revisions, newest first, without their
       text: author, message, dictionary size, whether there is a
       health-check, and what LMS lets you do with the device type
       (``perms``). Equivalent to ``lava-cli device-types configs
       <name>``.
     - ``name`` (required)
     - Read-only
   * - ``device_type_config``
     - Return one config revision: its device dictionary, health-check,
       author and message. ``lava-cli device-types template get <name>
       --revision N`` prints the dictionary.
     - ``name`` (required), ``revision`` (required)
     - Read-only
   * - ``device_pin_config``
     - Pin an LAA device to one config revision of its device type, or
       unpin it so it follows the latest revision. Only that device
       changes. Equivalent to ``lava-cli devices pin`` and ``unpin``.
     - ``hostname`` (required), ``revision`` (optional; leave it out to
       unpin)
     - Write

Workers
-------

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``workers_list``
     - List workers accessible to this subscription: hostname, appliance
       name, state, health, description. Covers both shared LAVA workers
       and LAA-backed workers (Linaro Automation Appliances) in one list
       — there is no separate tool for appliances. Equivalent to
       ``lava-cli workers list``.
     - *(none)*
     - Read-only
   * - ``worker_show``
     - Show details for one worker, identified by its worker hostname
       (shared worker or LAA-backed worker): appliance name, state,
       health, description, last ping, version. Equivalent to
       ``lava-cli workers show <hostname>``.
     - ``hostname`` (required)
     - Read-only
   * - ``worker_config``
     - Return an LAA worker's ``dispatcher`` (``dispatcher.yaml``) and
       ``env`` (``env.yaml``) files as LAVA stores them now, to compare
       with ``job_config``. Shared workers are refused. Equivalent to
       ``lava-cli workers config get`` and ``workers env get``.
     - ``hostname`` (required)
     - Read-only
   * - ``worker_maintenance``
     - Put a worker in Maintenance, or back to Active. Equivalent to
       ``lava-cli workers maintenance <hostname>`` and ``workers update
       <hostname> --health``. In Maintenance its devices stop starting new
       jobs; the jobs they are running carry on and are listed as
       ``running_jobs``.
     - ``hostname`` (required), ``health`` (optional: ``Maintenance``,
       the default, or ``Active``)
     - Write

``hostname`` is the LAVA worker hostname (e.g. ``laa-00046``).
``appliance_name`` is the name the LAA's owner gave it (e.g.
``laa-46-remi-starterkv260``), a free-text label that can differ from the
hostname. It is ``null`` when no name is available, which is normally a
shared worker. A ``laa-NNNNN`` hostname shows an LAA even when the name
is ``null``.

System
------

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``system_info``
     - Tell which subscription the server serves, in which environment
       (production or staging), the ``lava-cli`` version, and the rights
       the server acts with. Useful when a tool is refused. Never returns
       your email, PAT or token. ``lava-cli system whoami`` shows the same
       rights.
     - *(none)*
     - Read-only

Documentation
-------------

These two tools read directly from the ``lava/lava`` GitLab repository and
do not touch the resolved subscription, Gateway, SPIRE, or LMS at all.

.. list-table::
   :header-rows: 1
   :widths: 18 32 32 18

   * - Tool
     - Description
     - Parameters
     - Read-only/Write
   * - ``documentation_list``
     - List the official LAVA documentation pages as a map of page name to
       title.
     - *(none)*
     - Read-only
   * - ``documentation_fetch``
     - Fetch one documentation page's markdown content, with snippet
       includes resolved and links rewritten to page names. Use
       ``documentation_list`` first to find a page name.
     - ``page`` (required)
     - Read-only
