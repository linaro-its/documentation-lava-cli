.. _authentication:

Authentication
==============

Every command that talks to the LAVA Gateway must be authenticated. The CLI
does not maintain a login session or cache tokens: it authenticates fresh on
each invocation.

How authentication works
------------------------

When you run a command that calls the API, the CLI performs a three-step
flow:

#. It exchanges your **email address** and **personal access token (PAT)**
   with SPIRE (the backend for Linaro's Solutions Hub) for your full authorization token.
#. It reads your LAVA subscription rights from that token.
#. It sends your email address and PAT again, naming the subscription, for an
   authorization token scoped to that subscription. This token authorises
   every call the command makes to the Gateway.

If your PAT is restricted to one subscription, the CLI can only use that
subscription. Lab Admins need a PAT that is not restricted to a subscription
(it may be restricted to a service) to work in customer lab subscriptions.

Because tokens are always fetched fresh and never written to disk, there is no
``login`` or ``logout`` command.

Providing credentials
---------------------

Your email and PAT can be supplied either as flags or as environment
variables. Environment variables are usually more convenient because they
apply to every command in the shell session and keep secrets out of your
command history.

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Flag
     - Environment variable
     - Purpose
   * - ``-e``, ``--email``
     - ``LAVA_CLI_USER``
     - The email address of your Linaro account.
   * - ``-p``, ``--pat``
     - ``LAVA_CLI_PAT``
     - A personal access token issued for your account.

.. code-block:: bash

   # Using environment variables (recommended)
   export LAVA_CLI_USER="you@example.com"
   export LAVA_CLI_PAT="<your-personal-access-token>"
   lava-cli devices list

   # Using flags
   lava-cli --email you@example.com --pat <token> devices list

If neither the flags nor the environment variables are set for a command that
needs to reach the API, the CLI stops with an error explaining that an email
and PAT are required.

You can obtain a personal access token by going to https://hub.linaro.com/account or https://staginghub.linaro.com/account and clicking
on the "Access tokens" tab. You can only request a token if you have been given permission
to do so by your organization administrator.

Choosing a subscription
-----------------------

A LAVA subscription scopes what you can access. The subscription used for a
command is resolved in the following order of precedence:

* The ``-s`` / ``--subscription`` flag.
* The ``LAVA_CLI_SUBSCRIPTION`` environment variable.
* The ``subscription_id`` stored in the selected configuration profile (see
   :ref:`configuration`).

If no subscription can be resolved, the CLI stops with an error. Subscription
IDs have the form ``sub:<uuid>``, for example
``sub:464ef0f9-e987-4f48-a065-cb6719915747``.

To discover which subscriptions your account can use with LAVA, run:

.. code-block:: bash

   lava-cli identities list --discover

Commands that do not require authentication
-------------------------------------------

A few commands run entirely locally and do not authenticate:

* ``lava-cli identities list`` (listing saved profiles), ``lava-cli identities
  show`` and ``lava-cli identities delete``
* ``lava-cli system version`` and ``lava-cli system api``
* ``lava-cli utils`` (local log formatting)
* ``lava-cli ci examples`` (printing CI pipeline snippets)

Some ``identities`` subcommands *do* authenticate, even though they are skipped
by the automatic authentication step above: they contact SPIRE themselves to
discover or validate subscriptions. These require credentials:

* ``lava-cli identities add`` (authenticates to discover or validate the
  subscription before saving it)
* ``lava-cli identities list --discover`` (authenticates to list the
  subscriptions your account holds LAVA rights for)

Debugging authentication
------------------------

Add the global ``--debug`` flag to any command to print the resolved Gateway,
SPIRE and subscription details, plus token expiry times, to stderr. This is
useful when diagnosing authentication or permission problems.

.. code-block:: bash

   lava-cli --debug devices list
