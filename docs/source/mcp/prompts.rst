Prompts
=======

A prompt is a ready-made request that ``lava-cli mcp`` gives your AI
tool. You pick it, fill in its arguments, and the AI tool sends the
request to the assistant, which then calls the tools it names. The
prompts spell out a full investigation, so the answers are more
consistent than with a one-line question.

Both prompts only read data. They tell the assistant not to change
anything without asking you first.

``devices_status``
------------------

Reports the status of the subscription's devices from the jobs of the
last hours: the failures grouped by root cause, an infrastructure or test
verdict for each group, and the devices ranked by failure rate.

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Argument
     - Meaning
   * - ``hours``
     - Look at the jobs of the last N hours. Optional, default 24.
   * - ``device_type``
     - Only look at the devices of this device type. Optional.
   * - ``worker``
     - Only look at the devices attached to this worker. Optional.

The assistant ranks the devices with ``jobs_stats``, reads each failing
job (failure comment, the logs around the failing step, the job
definition), groups the failures by what the logs show, and compares
devices of the same type and the same worker to tell board problems from
test problems. For LAA devices with hardware failures it also checks
which dictionary revision the device runs.

The answer has one section per root cause, a table of the devices ranked
by failure rate, and next steps, such as putting a device in maintenance.

``device_configs_review``
-------------------------

Reviews the device dictionaries of the subscription's LAA devices: which
config revision each device runs, devices pinned to an old revision,
devices of one type on different revisions, and revisions that coincide
with failures.

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Argument
     - Meaning
   * - ``device_type``
     - Only review the devices of this device type. Optional.
   * - ``worker``
     - Only review the devices attached to this worker. Optional.

The assistant reads ``device_dictionary`` for each LAA device and
``device_type_configs`` for each device type, compares revisions with
``device_type_config``, and compares failure rates over the last week
with ``jobs_stats``. Devices on shared workers keep their dictionaries in
LAVA only and are listed as not reviewed. :doc:`dictionaries` explains
the terms.

The answer has a table of the devices and their revisions, then the
findings ranked by severity. It may propose pinning a device with
``device_pin_config``.

Starting a prompt
-----------------

How you start a prompt depends on your AI tool. The server's name is the
one ``lava-cli mcp config`` gave its entry, for example ``lava-team-a``.

Kiro (IDE)
   Type ``#`` in the chat input, choose the prompt (it has an MCP icon),
   and fill in the arguments in the form that appears.

Kiro (CLI)
   Type ``/`` and pick the prompt, or type its name with the arguments in
   order, quoting values with spaces, for example ``/devices_status 48``.
   ``/prompts list`` shows the available prompts.

Claude Code
   Type ``/`` to list the commands. Prompts appear as
   ``/lava-team-a:devices_status (MCP)``. You can also type
   ``/mcp__lava-team-a__devices_status 48`` with the arguments separated
   by spaces, in the order of the tables above.

Claude Desktop
   Open the **+** menu of the message box, choose the server, then the
   prompt.

VS Code (Copilot) and Codex
   Their Copilot and Codex sessions don't offer MCP prompts. Ask in plain
   language instead, for example "Rank my devices by failure rate over the
   last 48 hours and group the failures by root cause": the same tools are
   available.
