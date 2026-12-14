What you can do with it
=======================

Once ``lava-cli mcp`` is connected to your AI tool (see :doc:`clients`),
you ask in plain language and the assistant picks the tools. This page
gives requests that work well, what the assistant does with each, and
what to check in its answer. Tool names link the requests to
:doc:`tools`.

Every request below only reads data unless it says otherwise. Tools that
change LAVA or LMS are flagged to your AI tool, which asks you before
running them if it supports confirmations.

Name the device
---------------

Job IDs are only unique within one LAVA instance, and a subscription can
have devices on several instances. When you ask about a job, name the
device it ran on, using its full hostname:

    "Why did job 1234 fail on laa-00009-k3-am62p5-sk?"

If you only know part of the name, the assistant can find the full one
with ``devices_list``.

Why did a job fail?
-------------------

    "Job 412122 failed on laa-00009-k3-am62p5-sk. Why?"

The assistant usually:

#. reads ``job_show``, whose ``failure_comment`` names the step LAVA
   was running when the job failed;
#. asks ``job_results`` for the failed cases of the ``lava`` suite, which
   gives the log lines of that step, then reads those lines with
   ``job_logs``;
#. checks ``job_definition`` for what was under test, and ``job_config``
   for the exact device configuration the job ran with.

Check that the answer quotes the log lines it relies on. If it only
repeats the failure comment, ask it to read the logs around the failing
step.

Which devices fail the most?
----------------------------

    "Which of my devices failed most this week, and why?"

The assistant calls ``jobs_stats(since=10080)``, which counts the
finished jobs of each device and ranks the devices by failure rate. A
device that runs many jobs fails more often without being worse, so the
rate matters more than the count. It then lists the failing jobs of the
worst devices with ``jobs_list(device=..., health='Incomplete')``.

For a fuller report, use the ``devices_status`` prompt (see
:doc:`prompts`).

Is it the board or the test?
----------------------------

    "laa-00046-kv260 keeps failing. Is the board broken, or is it our
    tests?"

Ask for the comparisons that tell the two apart:

* Health-checks run a known-good image. ``jobs_stats`` counts the failed
  health-checks of each device, and ``jobs_list(device=...,
  health_check=true)`` lists them. Failing health-checks point at the
  board, its power or its serial connection.
* ``jobs_stats(device_type=...)`` compares the device with the other
  devices of the same type. The same failure on every board points at the
  job or the software under test; a failure on one board points at that
  board.

What changed on this board?
---------------------------

    "laa-00009-k3-am62p5-sk passed its jobs last week and fails now. Did
    its configuration change?"

For an LAA device, the assistant calls ``device_dictionary``, which says
which config revision of the device type the board runs and whether it is
pinned to it. ``device_type_configs`` lists the revisions with their
authors and messages, and ``device_type_config`` returns two revisions so
the assistant can compare them. ``job_config`` of a passing job and of a
failing one shows the configuration each job really ran with.

:doc:`dictionaries` explains revisions and pins.

Is my job definition valid?
---------------------------

    "Check this job definition before I submit it: ..."

``job_validate`` checks the definition against LAVA's schema without
submitting anything. If it is refused, the answer gives LAVA's message,
which names the field at fault. Ask the assistant to read the relevant
page of the LAVA documentation with ``documentation_fetch`` before it
proposes a fix.

Submitting the job afterwards (``job_submit``) changes LAVA, so your AI
tool asks you first.

Take a broken device out of service
-----------------------------------

    "Put laa-00046-kv260 in maintenance."

``device_maintenance(health='Maintenance')`` stops the device from
starting new jobs. It doesn't cancel the job it is running: the answer
gives that job as ``current_job``, and the assistant only cancels it if
you ask. When the board is repaired, ``device_maintenance(health='Unknown')``
makes LAVA run a health-check before any other job.

Try a dictionary change on one board
------------------------------------

    "Pin laa-00009-k3-am62p5-sk to revision 3 of its device type."

``device_pin_config`` changes the revision one LAA device runs without
touching the other devices of its type. Leaving out the revision unpins
the device, so it follows the latest revision again. LAVA picks the
change up when LMS next syncs the appliance, which can take up to an
hour. See :doc:`dictionaries`.

When a tool is refused
----------------------

    "Why can't you cancel this job?"

``system_info`` lists the subscription the server serves and the rights
it acts with. A request for a job or device of another subscription fails
with a message that names the subscription this server serves; switch to
the entry for the other subscription in your AI tool (see
:doc:`clients`). A refusal that starts with "Missing required permission"
means your role in the subscription doesn't allow the action.
