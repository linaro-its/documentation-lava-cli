``lava-cli workers env``
========================

``get`` is available from ``lava-cli`` 0.5.1.

Read an LAA worker's environment.

Subcommands
-----------

``lava-cli workers env get <hostname>``
   Print the worker's ``env.yaml`` as LAVA stores it now: the environment
   variables the dispatcher sets for the next jobs on its device.

``lava-cli workers env set <hostname> <file>``
   Not implemented. It is present so that the command surface matches the
   legacy ``lavacli`` tool, and returns a "not implemented" error without
   making a network call.

As with :doc:`config`, only LAA workers' files can be read; shared workers
are refused.

Examples
--------

.. code-block:: bash

   lava-cli workers env get laa-00046

Output
------

The YAML file, printed to stdout. If the worker has no environment file, the
command says so and exits non-zero.
