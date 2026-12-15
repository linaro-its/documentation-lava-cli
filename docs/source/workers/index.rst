workers commands
=================

The ``workers`` commands inspect and manage the LAVA *shared workers* that
are accessible to your subscription. A worker is the machine that dispatches
jobs to the devices attached to it.

You can list workers, show a worker's details, place a worker into
maintenance and put it back to Active, and read an LAA worker's
configuration and environment files. Setting those files is not
implemented.

.. toctree::
   :maxdepth: 1

   list
   show
   maintenance
   update
   config
   env
