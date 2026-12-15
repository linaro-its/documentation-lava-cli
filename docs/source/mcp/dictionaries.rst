Device dictionaries on LAA devices
==================================

A LAVA *device dictionary* is the configuration LAVA uses to run jobs on
one board: how to power it, reach its serial console and drive its
bootloader. For devices attached to an LAA (Linaro Automation Appliance),
the dictionary is managed in LMS, Linaro's appliance management service,
which is also where Solutions Hub's device type pages read it from.
``lava-cli mcp`` reads and pins those dictionaries for you.

Devices on shared workers keep their dictionaries in LAVA only. No tool
can read or change them, because they describe the lab and can hold
credentials; ``job_config`` still shows the configuration a past job ran
with.

Revisions and pins
------------------

* A device type in LMS has numbered **config revisions**: 0, 1, 2 and so
  on. Each holds a device dictionary and, usually, a health-check job. A
  revision is never edited. A change is a new revision, with its author
  and a message.
* Each LAA device runs the dictionary of **one** revision of its device
  type:

  * the **latest** revision, unless the device is pinned;
  * the revision it is **pinned** to, if it is. A pinned device keeps that
    revision when new ones are added.

``device_dictionary`` tells you which revision a device runs and whether
it is pinned. ``device_type_configs`` lists the revisions and
``device_type_config`` returns one of them.

Changing a dictionary
---------------------

There are two ways, with very different reach:

``device_pin_config`` (one device)
   Pins one LAA device to an existing revision, or unpins it so it follows
   the latest revision again. Nothing else changes. Use it to try a
   revision on one board, or to keep a board on a revision that works.

``device_type_template_set`` (every unpinned device of the type)
   Adds a new revision with a new dictionary. Every appliance of the
   device type that isn't pinned starts using it. A public device type can
   be used by other customers' appliances, so a new revision can change
   their boards too. For a change that should apply to your boards only,
   pin them, or ask for a private copy of the device type.

``device_type_health_check_set`` adds a new revision with a new
health-check in the same way. A broken health-check sends every device
that uses it to Bad health, so ask the assistant to check the definition
with ``job_validate`` first.

LAVA doesn't use a change immediately. LMS pushes dictionaries to LAVA
when an appliance record changes and once an hour otherwise, so a new
revision or a pin can take up to an hour to apply.

What LAVA receives
------------------

``device_dictionary`` returns the dictionary as LMS stores it. When LMS
sends it to LAVA, it adds a header comment naming the device type and
revision, and on hardware revision 3 appliances it rewrites the
``laacli button`` commands. ``device_dictionary`` with ``rendered: true``
returns what LAVA renders from it for the next jobs; to see exactly what a
past job ran with, use ``job_config``.

LMS sets one health-check per device type on each LAVA instance, taken
from whichever appliance it synced last. If appliances of one device type
are pinned to revisions with different health-checks, they can overwrite
each other's.

Who can change what
-------------------

LMS decides who can read and change a device type, partly from your
token and partly from access grants it stores itself, such as the full
access the creator of a device type gets. The tools pass LMS's answer on
unchanged:

* Public device types, which include the device types Linaro maintains,
  are readable by everyone. You can't add revisions to the ones Linaro
  maintains.
* ``device_type_configs`` and ``device_type_show`` report your
  permissions on a device type as ``perms``: ``C`` lets you add
  revisions, ``U`` change the device type's details, ``D`` delete
  revisions.
* Pinning a device needs the LAVA device update permission and the LMS
  appliance update permission.

LMS files an appliance under its owner's subscription, so a Lab
administrator working in the Lab subscription can't read the customer's
appliance in LMS directly. The LAVA Gateway reads and pins it for you, with
its own LMS account, once it has checked you can use the device, so
``device_dictionary`` and ``device_pin_config`` work the same in either
subscription.
