``lava-cli identities add``
===========================

Add a new configuration profile, or update an existing one, that ties a
profile name to a LAVA subscription.

The command has two modes:

**Interactive mode** (no ``--subscription`` flag)
   The CLI authenticates and discovers every subscription your account has
   LAVA permissions for.

   * If only one subscription is found that is not already saved, the CLI
     shows it and asks you to confirm before saving it.
   * Otherwise it presents them in a picker. Use Space to select or deselect
     subscriptions and Enter to confirm; Enter with nothing selected picks the
     highlighted subscription. You are then asked for a profile name for each
     subscription you chose. Subscriptions already saved in another profile
     are shown but cannot be selected again. With ``--name``, only one
     subscription can be chosen.

   If your PAT is restricted to one subscription, the CLI skips discovery,
   shows that subscription, and asks you to confirm it.

   If you are a Lab Admin, the CLI also lists the active customer lab
   subscriptions in every organisation, labelled with the organisation's
   name. The CLI checks each one, so this takes longer than for other users.

**Non-interactive mode** (``--subscription`` provided)
   The CLI validates that the given subscription ID has LAVA permissions and
   then saves it without prompting. This is suitable for scripting.

Both modes require credentials via ``--email``/``--pat`` or the
``LAVA_CLI_USER``/``LAVA_CLI_PAT`` environment variables.

Profile names
-------------

When you save one subscription, the prompt suggests ``default`` if you have
no ``default`` profile yet. Otherwise it suggests a name made from the
subscription's name, such as ``trusted-firmware``. When you save several
subscriptions, you are asked for a name for each one, and each prompt
suggests a name made from that subscription's name. Press Return to accept a
suggestion. Suggested names never clash with an existing profile or with a
name you have already chosen.

If you type the name of a profile that already exists, the CLI asks whether
to replace it. Replacing is not the default: if you answer no, or just press
Return, you are asked for another name, with a generated name suggested.

A name given with ``--name`` is used as is and replaces any existing profile
with that name.

Usage
-----

.. code-block:: text

   lava-cli identities add [flags]

Flags
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Flag
     - Description
   * - ``-n``, ``--name``
     - Profile name to create or update. If it is not given, you are
       prompted for one (see *Profile names* below). The name
       must start with a letter or digit and may contain only letters, digits,
       hyphens, underscores and dots (no spaces); an invalid name is rejected.
   * - ``--subscription``
     - Subscription ID in the form ``sub:<uuid>``. Providing this switches the
       command into non-interactive mode.

Examples
--------

.. code-block:: bash

   # Interactive: pick one or more subscriptions and name a profile for each
   lava-cli identities add

   # Interactive: save the chosen subscription under a specific profile name
   lava-cli identities add --name staging-team

   # Non-interactive: validate and save a known subscription ID
   lava-cli identities add --name ci --subscription sub:464ef0f9-e987-4f48-a065-cb6719915747

Notes
-----

* A subscription ID must start with ``sub:``. In non-interactive mode, the
  command errors if the prefix is missing.
* The profile name must be a valid slug (see the ``--name`` flag above). A
  name supplied via ``--name`` is checked before any authentication happens,
  so an invalid name fails fast.
* If the target subscription is already stored in another profile, the
  command refuses to save a duplicate and reports which profile holds it.
* If a subscription has no LAVA permissions, it cannot be saved.
* A PAT restricted to one subscription cannot get a token for any other
  subscription. Lab Admins need a PAT that is not restricted to a
  subscription to add customer lab subscriptions.
