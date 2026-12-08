.. _mcp-clients:

Setting up AI tools
===================

This page shows how to use ``lava-cli`` as an MCP server in Kiro, Codex,
Claude Code and Claude Desktop, so you can ask an AI assistant questions
such as "Why did job 1234 fail on laa-00009-k3-am62p5-sk?".

The setup is the same in every tool:

* You add **one MCP server entry for each identity** (subscription) you
  work with.
* Every entry is **turned off** until you need it.
* When you want to work with a subscription, you turn on its entry. To
  switch to another subscription, you turn that entry off and the other
  one on.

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

* ``lava-cli`` **0.2.8 or later**. Check with ``lava-cli --version``.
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
two builds keep separate identities (see :ref:`config-location`).

Keeping your PAT safe
---------------------

Your PAT gives the same access as your account. In every example below,
the MCP configuration names the ``LAVA_CLI_USER`` and ``LAVA_CLI_PAT``
variables instead of containing their values. That way the configuration
file holds no secrets and is safe to copy or share.

Don't:

* write the PAT itself into an MCP configuration file, unless the tool
  gives you no other way (see `Claude Desktop`_);
* pass it with ``--pat`` in the server's arguments: other users on the
  same machine can see command-line arguments.

If your PAT works for all your subscriptions, every entry can use the
same two variables. If you use PATs that are each restricted to one
subscription, a restricted PAT is refused for any other subscription.
Give each one its own variable, for example ``LAVA_CLI_PAT_TEAM_A``, and
map it to ``LAVA_CLI_PAT`` in that entry's settings.

Kiro
----

Kiro reads MCP servers from ``~/.kiro/settings/mcp.json`` (all
workspaces) or ``.kiro/settings/mcp.json`` (one workspace). Open the file
from the Command Palette with **Kiro: Open user MCP config (JSON)** and
add one entry per identity:

.. code-block:: json

   {
     "mcpServers": {
       "lava-team-a": {
         "command": "lava-cli",
         "args": ["--identity", "team-a", "mcp"],
         "env": {
           "LAVA_CLI_USER": "${LAVA_CLI_USER}",
           "LAVA_CLI_PAT": "${LAVA_CLI_PAT}"
         },
         "disabled": true
       },
       "lava-team-b": {
         "command": "lava-cli",
         "args": ["--identity", "team-b", "mcp"],
         "env": {
           "LAVA_CLI_USER": "${LAVA_CLI_USER}",
           "LAVA_CLI_PAT": "${LAVA_CLI_PAT}"
         },
         "disabled": true
       }
     }
   }

When you save the file, Kiro asks you to approve ``LAVA_CLI_USER`` and
``LAVA_CLI_PAT``, because it only fills in ``${...}`` values for
variables you have approved. You can also add them later under the
**Mcp Approved Env Vars** setting.

**Turning an entry on or off:** use the MCP Servers view in the Kiro
panel, or change ``"disabled"`` to ``false`` and save. Kiro reconnects
as soon as the file is saved.

**Confirming actions:** Kiro asks before each tool call unless the tool
is listed in ``autoApprove``. You can list read-only tools there, such as
``"autoApprove": ["job_show", "job_logs", "devices_list"]``. Never list
the tools that change LAVA state (see :doc:`tools`).

Codex
-----

The Codex CLI, its IDE extension and the ChatGPT desktop app share
``~/.codex/config.toml``. Add one table per identity:

.. code-block:: toml

   [mcp_servers.lava-team-a]
   command = "lava-cli"
   args = ["--identity", "team-a", "mcp"]
   env_vars = ["LAVA_CLI_USER", "LAVA_CLI_PAT"]
   default_tools_approval_mode = "writes"
   enabled = false

   [mcp_servers.lava-team-b]
   command = "lava-cli"
   args = ["--identity", "team-b", "mcp"]
   env_vars = ["LAVA_CLI_USER", "LAVA_CLI_PAT"]
   default_tools_approval_mode = "writes"
   enabled = false

* ``env_vars`` passes the two variables from Codex's own environment to
  ``lava-cli``. Start Codex from a shell where they are set.
* ``default_tools_approval_mode = "writes"`` makes Codex ask before any
  tool that changes LAVA state, and run read-only tools without asking.

**Turning an entry on or off:** set ``enabled = true`` and start a new
session. To turn one on for a single session without editing the file:

.. code-block:: bash

   codex -c mcp_servers.lava-team-a.enabled=true

Type ``/mcp`` in a session to see which servers are connected.

Claude Code
-----------

Claude Code has no setting that keeps a server turned off by default, so
the simplest approach is to keep each identity in its own small file and
choose one when you start a session.

Create a file per identity, for example
``~/.config/lava-cli/mcp/team-a.json``:

.. code-block:: json

   {
     "mcpServers": {
       "lava-team-a": {
         "command": "lava-cli",
         "args": ["--identity", "team-a", "mcp"],
         "env": {
           "LAVA_CLI_USER": "${LAVA_CLI_USER}",
           "LAVA_CLI_PAT": "${LAVA_CLI_PAT}"
         }
       }
     }
   }

Then start Claude Code with the identity you want:

.. code-block:: bash

   claude --mcp-config ~/.config/lava-cli/mcp/team-a.json

To switch subscription, exit and start again with the other file. A
shell alias per identity saves typing:

.. code-block:: bash

   alias claude-team-a='claude --mcp-config ~/.config/lava-cli/mcp/team-a.json'

Type ``/mcp`` in a session to check that the server is connected. Claude
Code asks before each tool call until you allow it.

If you prefer a permanent entry, ``claude mcp add --scope user`` adds one
for all projects, and the ``/mcp`` panel can turn it off. That choice is
remembered per project directory, though, and a directory Claude Code
hasn't seen before starts with every server on.

Claude Desktop
--------------

Claude Desktop (macOS and Windows) reads ``claude_desktop_config.json``.
Open it from **Settings > Developer > Edit Config**.

Claude Desktop has three limits that matter here:

* It doesn't fill in ``${...}`` references, and it doesn't see variables
  set in your shell profile, so the email and PAT have to be written into
  the file.
* It has no setting to keep an entry turned off. To switch subscription,
  edit the file and restart the app.
* It may not find ``lava-cli`` on your ``PATH``, so use the full path to
  the program.

.. code-block:: json

   {
     "mcpServers": {
       "lava-team-a": {
         "command": "/usr/local/bin/lava-cli",
         "args": ["--identity", "team-a", "mcp"],
         "env": {
           "LAVA_CLI_USER": "you@example.com",
           "LAVA_CLI_PAT": "<your-personal-access-token>"
         }
       }
     }
   }

Because this file contains your PAT:

* make sure only you can read it;
* don't copy it into chats, tickets or backups that others can see;
* revoke the PAT if the file is ever shared by mistake.

If you can use Claude Code instead, it avoids storing the PAT in a file.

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

``email and PAT are required``
   The AI tool didn't pass ``LAVA_CLI_USER`` and ``LAVA_CLI_PAT`` to
   ``lava-cli``. Check that they are set in the shell you started the
   tool from (``echo $LAVA_CLI_USER``), that the entry names them as
   shown above, and, in Kiro, that you approved them.

The server fails to start, or the command isn't found
   Use the full path to ``lava-cli`` in ``command``. Run
   ``command -v lava-cli`` to find it.

The server starts but every request fails
   Run the same command in a terminal, for example
   ``lava-cli --identity team-a devices list``. If that fails too, fix
   the identity or PAT first (see :ref:`authentication`).

The assistant has no LAVA tools
   Check that the entry is turned on, and start a new session if your
   tool needs one to pick up changes.
