.. _mcp-clients:

Setting up AI tools
===================

This page shows how to use ``lava-cli`` as an MCP server in Kiro, Codex,
Claude Code, Claude Desktop and VS Code, so you can ask an AI assistant
questions such as "Why did job 1234 fail on laa-00009-k3-am62p5-sk?".

The setup is the same in every tool:

* You add **one MCP server entry for each identity** (subscription) you
  work with.
* Every entry is **turned off** until you need it.
* When you want to work with a subscription, you turn on its entry. To
  switch to another subscription, you turn that entry off and the other
  one on.

You don't write these entries by hand: ``lava-cli mcp config`` prints each
one, ready to paste (see `Generating an entry`_).

The AI tool starts ``lava-cli mcp`` itself when an entry is on and stops
it when the entry is off. An entry that is off uses no memory and adds
nothing to the assistant's context.

Each server can only see the subscription it was started with. The
assistant can't switch subscriptions or reach another one: only you can,
by choosing which entry is on.

.. contents:: On this page
   :local:
   :depth: 1

Before you start
----------------

You need:

* ``lava-cli`` **0.3.3 or later**. Check with ``lava-cli --version``.
* An identity for each subscription you want to use. See
  :doc:`../identities/add`; ``lava-cli identities list`` shows the ones you
  have. The examples on this page use two identities called ``team-a`` and
  ``team-b``.
* Your email address and personal access token (PAT) in the
  ``LAVA_CLI_USER`` and ``LAVA_CLI_PAT`` environment variables (see
  :ref:`authentication`). Set them in your shell profile, for example
  ``~/.bashrc`` or ``~/.zshrc``, so that they are there whenever you start
  your AI tool:

  .. code-block:: bash

     export LAVA_CLI_USER="you@example.com"
     export LAVA_CLI_PAT="<your-personal-access-token>"

Check that the identity works on its own before you add it to an AI tool:

.. code-block:: bash

   lava-cli --identity team-a devices list

If you use the staging service, replace ``lava-cli`` with
``staging-lava-cli`` everywhere on this page and use a staging PAT. The
two builds keep separate identities (see :ref:`config-location`), and
their entries have different names, so both can be configured at once.

Generating an entry
-------------------

``lava-cli mcp config <tool>`` prints the entry for the identity you choose
with ``--identity``:

.. code-block:: bash

   lava-cli --identity team-a mcp config kiro

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - AI tool
     - ``<tool>``
     - What you get
   * - Kiro
     - ``kiro``
     - JSON, turned off (``"disabled": true``)
   * - Codex (CLI, IDE extension, ChatGPT desktop app)
     - ``codex``
     - TOML, turned off (``enabled = false``)
   * - Claude Code
     - ``claude-code``
     - JSON, plus the commands to save it and start Claude Code with it
   * - Claude Desktop
     - ``claude-desktop``
     - JSON
   * - VS Code (Copilot)
     - ``vscode``
     - JSON

What it prints:

* **The entry goes to standard output; instructions go to standard
  error.** Redirecting the output to a file (``> file``) therefore saves
  only the entry, while the instructions still appear on your screen.
* **The entry is named after the program and the identity**, for example
  ``lava-cli-team-a``. Run the command once per identity.
* **The program is given by its full path**, for example
  ``/usr/bin/lava-cli``, because some AI tools don't search your ``PATH``.
  If you move or reinstall ``lava-cli`` somewhere else, generate the
  entries again.
* **There is no PAT in it.** See `Keeping your PAT safe`_.

The rest of this page shows, for each tool, what to do with the output.

Adding an entry to a JSON file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Kiro, Claude Desktop and VS Code keep all their servers in **one**
``mcpServers`` object in one file. So:

* If the file doesn't exist yet, save the output as that file.
* If it already exists, **don't** add the whole output to the end of it:
  that would leave two top-level objects in the file, which isn't valid
  JSON. Copy only the entry, from ``"lava-cli-team-a": {`` to its matching
  ``}``, into the existing ``mcpServers`` object, with a comma between it
  and the entry before it.

For example, after adding ``team-a`` to a Kiro file that already has
another server, the file looks like this:

.. code-block:: json

   {
     "mcpServers": {
       "other-server": {
         "command": "other"
       },
       "lava-cli-team-a": {
         "command": "/usr/bin/lava-cli",
         "args": ["--identity", "team-a", "mcp"],
         "env": {
           "LAVA_CLI_PAT": "${LAVA_CLI_PAT}",
           "LAVA_CLI_USER": "${LAVA_CLI_USER}"
         },
         "disabled": true
       }
     }
   }

Keeping your PAT safe
---------------------

Your PAT gives the same access as your account. ``lava-cli mcp config``
doesn't write it into the entry:

* For Kiro, Claude Code and VS Code, the entry refers to
  ``${LAVA_CLI_USER}`` and ``${LAVA_CLI_PAT}``, and the tool fills them in
  from its own environment when it starts ``lava-cli``.
* For Codex, ``env_vars`` tells Codex to pass the two variables on.
* Claude Desktop can't do either, so its entry has ``<your PAT>`` for you
  to replace (see `Claude Desktop`_).

So the files hold no secrets and are safe to copy or share.

``--include-pat`` writes the email and PAT from ``LAVA_CLI_USER`` and
``LAVA_CLI_PAT`` (or ``--email`` and ``--pat``) into the entry instead,
and prints a warning. Only use it when the tool gives you no other way,
and then keep the file to yourself.

Don't pass the PAT with ``--pat`` in an entry's ``args``: other users on
the same machine can see command-line arguments.

If your PAT works for all your subscriptions, every entry can use the
same two variables. If you use PATs that are each restricted to one
subscription, a restricted PAT is refused for any other subscription.
Give each one its own variable, for example ``LAVA_CLI_PAT_TEAM_A``, and
change ``${LAVA_CLI_PAT}`` to ``${LAVA_CLI_PAT_TEAM_A}`` in that entry.

Kiro
----

Kiro reads MCP servers from ``~/.kiro/settings/mcp.json`` (all
workspaces) or ``.kiro/settings/mcp.json`` (one workspace). Open the file
from the Command Palette with **Kiro: Open user MCP config (JSON)**.

Generate an entry for each identity and add it to the file (see
`Adding an entry to a JSON file`_):

.. code-block:: bash

   lava-cli --identity team-a mcp config kiro
   lava-cli --identity team-b mcp config kiro

If the file doesn't exist yet, you can save the first entry directly:

.. code-block:: bash

   mkdir -p ~/.kiro/settings
   lava-cli --identity team-a mcp config kiro > ~/.kiro/settings/mcp.json

When you save the file, Kiro asks you to approve ``LAVA_CLI_USER`` and
``LAVA_CLI_PAT``, because it only fills in ``${...}`` values for
variables you have approved. You can also add them later under the
**Mcp Approved Env Vars** setting.

**Turning an entry on or off:** the entries are written with
``"disabled": true``. Turn one on in the MCP Servers view in the Kiro
panel, or change ``"disabled"`` to ``false`` and save. Kiro reconnects as
soon as the file is saved.

**Confirming actions:** Kiro asks before each tool call unless the tool
is listed in ``autoApprove``. You can add read-only tools to an entry,
such as ``"autoApprove": ["job_show", "job_logs", "devices_list"]``.
Never list the tools that change LAVA state (see :doc:`tools`).

Codex
-----

The Codex CLI, its IDE extension and the ChatGPT desktop app share
``~/.codex/config.toml``. TOML tables can simply be added to the end of
the file, so append one per identity:

.. code-block:: bash

   mkdir -p ~/.codex
   lava-cli --identity team-a mcp config codex >> ~/.codex/config.toml
   lava-cli --identity team-b mcp config codex >> ~/.codex/config.toml

Each adds a table like this:

.. code-block:: toml

   [mcp_servers.lava-cli-team-a]
   command = "/usr/bin/lava-cli"
   args = ["--identity", "team-a", "mcp"]
   env_vars = ["LAVA_CLI_USER", "LAVA_CLI_PAT"]
   default_tools_approval_mode = "writes"
   enabled = false

* ``env_vars`` passes the two variables from Codex's own environment to
  ``lava-cli``. Start Codex from a shell where they are set.
* ``default_tools_approval_mode = "writes"`` makes Codex ask before any
  tool that changes LAVA state, and run read-only tools without asking.

Use ``>>``, not ``>``: a single ``>`` replaces the whole file.

**Turning an entry on or off:** set ``enabled = true`` and start a new
session. To turn one on for a single session without editing the file:

.. code-block:: bash

   codex -c mcp_servers.lava-cli-team-a.enabled=true

Type ``/mcp`` in a session to see which servers are connected.

Claude Code
-----------

Claude Code has no setting that keeps a server turned off, so keep each
identity in its own small file and choose one when you start a session.
Save one file per identity:

.. code-block:: bash

   mkdir -p ~/.config/lava-cli/mcp
   lava-cli --identity team-a mcp config claude-code > ~/.config/lava-cli/mcp/lava-cli-team-a.json
   lava-cli --identity team-b mcp config claude-code > ~/.config/lava-cli/mcp/lava-cli-team-b.json

``lava-cli`` prints these commands for you as well, with the right file
name for the identity.

Then start Claude Code with the identity you want:

.. code-block:: bash

   claude --mcp-config ~/.config/lava-cli/mcp/lava-cli-team-a.json

To switch subscription, exit and start again with the other file. A
shell alias per identity saves typing:

.. code-block:: bash

   alias claude-team-a='claude --mcp-config ~/.config/lava-cli/mcp/lava-cli-team-a.json'

Type ``/mcp`` in a session to check that the server is connected. Claude
Code asks before each tool call until you allow it.

If you prefer a permanent entry, ``lava-cli`` also prints a complete
``claude mcp add-json … --scope user`` command that adds the server for
all your projects. Copy it and run it. The ``/mcp`` panel can then turn
the server off, but that choice is remembered per project directory, and
a directory Claude Code hasn't seen before starts with every server on.

Claude Desktop
--------------

Claude Desktop (macOS and Windows) reads ``claude_desktop_config.json``.
Open it from **Settings > Developer > Edit Config**.

Claude Desktop has two limits that matter here:

* It doesn't fill in ``${...}`` references, and it doesn't see variables
  set in your shell profile, so the email and PAT have to be written into
  the file.
* It has no setting to keep an entry turned off. To switch subscription,
  edit the file and restart the app.

Generate the entry with your PAT in it:

.. code-block:: bash

   lava-cli --identity team-a mcp config claude-desktop --include-pat

Without ``--include-pat``, the entry has ``<your PAT>`` (and
``<your email>``, unless ``LAVA_CLI_USER`` is set) for you to replace.
Add it to the file (see `Adding an entry to a JSON file`_) and restart
Claude Desktop.

Because this file contains your PAT:

* make sure only you can read it;
* don't copy it into chats, tickets or backups that others can see;
* revoke the PAT if the file is ever shared by mistake.

If you can use Claude Code instead, it avoids storing the PAT in a file.

VS Code
-------

GitHub Copilot in VS Code reads ``~/.copilot/mcp-config.json`` (all
workspaces) or ``.mcp.json`` at the root of a workspace. Generate an entry
for each identity and add it to the file (see
`Adding an entry to a JSON file`_):

.. code-block:: bash

   lava-cli --identity team-a mcp config vscode

Set ``LAVA_CLI_USER`` and ``LAVA_CLI_PAT`` in the environment VS Code
starts from. The entry has no setting to keep it turned off; keep only
the entry for the subscription you are working with, or manage the
servers from the MCP Servers list in VS Code.

Checking that it works
----------------------

Turn on one entry and ask the assistant:

    "Which LAVA subscription are you connected to?"

The server tells the assistant which subscription it serves, so the
answer should name the one you chose. Then try a read-only request, such
as "List my devices".

If the server doesn't start, see `Troubleshooting`_.

Getting good answers
--------------------

**Name the device.** Job IDs are only unique within one LAVA instance,
and a subscription can have devices on more than one. Device hostnames
are unique, so include the device's full hostname in your question:

    "Why did job 1234 fail on laa-00009-k3-am62p5-sk?"

If you give only part of a name, the assistant looks up the full
hostname first. If you name only a job and that job ID exists on more
than one LAVA instance in your subscription, the request is refused and
the assistant is given the matching devices, so it can ask you which one
you mean.

**If the assistant says the job or device isn't in this subscription,**
the wrong entry is probably on. Turn it off, turn on the entry for the
right subscription, and ask again.

**Actions that change LAVA** (submitting, cancelling or resubmitting
jobs, putting a device into maintenance, changing device-type templates
or health checks) are marked as such, so your AI tool asks you to
confirm them. Read the request before you approve it. See :doc:`tools`
for the full list.

**Keep one entry on at a time.** Every entry offers tools with the same
names, so with two on, the assistant has to guess which server you mean.

The HTTP transport
------------------

``lava-cli mcp --transport streamable-http`` serves the same tools over
HTTP. Don't use it for AI tools for now: it has no authentication, so any
program on your machine that can reach the port can use the tools with
your access. Use the setups above instead, which start ``lava-cli`` over
stdio.

Troubleshooting
---------------

``identity "…" not found in config``
   ``lava-cli mcp config`` only works for identities you have added. Check
   the name with ``lava-cli identities list``.

``email and PAT are required``
   The AI tool didn't pass ``LAVA_CLI_USER`` and ``LAVA_CLI_PAT`` to
   ``lava-cli``. Check that they are set in the shell you started the
   tool from (``echo $LAVA_CLI_USER``), that the entry names them as
   ``lava-cli mcp config`` wrote them, and, in Kiro, that you approved
   them.

The file is no longer valid after adding an entry
   The whole output was probably added to the end of an existing JSON
   file. Remove it and copy only the entry into ``mcpServers`` (see
   `Adding an entry to a JSON file`_).

The server fails to start, or the command isn't found
   ``lava-cli`` has probably moved since you generated the entry. Run
   ``command -v lava-cli`` to find it, and generate the entry again.

The server starts but every request fails
   Run the same command in a terminal, for example
   ``lava-cli --identity team-a devices list``. If that fails too, fix
   the identity or PAT first (see :ref:`authentication`).

The assistant has no LAVA tools
   Check that the entry is turned on, and start a new session if your
   tool needs one to pick up changes.
