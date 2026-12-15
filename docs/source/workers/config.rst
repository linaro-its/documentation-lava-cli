``lava-cli workers config``
===========================

``get`` is available from ``lava-cli`` 0.5.0.

Read an LAA worker's dispatcher configuration.

Subcommands
-----------

``lava-cli workers config get <hostname>``
   Print the worker's ``dispatcher.yaml`` as LAVA stores it now: the
   configuration the next jobs on its device will run with. Compare it with
   :doc:`../jobs/config`, the files a past job ran with, to tell whether the
   worker's configuration changed since.

``lava-cli workers config set <hostname> <file>``
   Not implemented. It is present so that the command surface matches the
   legacy ``lavacli`` tool, and returns a "not implemented" error without
   making a network call.

Only LAA workers' files can be read (worker hostnames of the form
``laa-NNNNN``). A shared worker's files describe the lab and can hold
credentials, so the LAVA Gateway refuses them. Reading needs the LAVA worker
read permission on the subscription.

Examples
--------

.. code-block:: bash

   lava-cli workers config get laa-00046 > dispatcher.yaml

Output
------

The YAML file, printed to stdout. If the worker has no dispatcher
configuration, the command says so and exits non-zero.
