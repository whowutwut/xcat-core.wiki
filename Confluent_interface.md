<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Structure](#structure)
  - [/nodes/](#nodes)
  - [/nodegroups/](#nodegroups)
  - [/users/](#users)
  - [/usergroups/](#usergroups)
  - [/noderange/](#noderange)
  - [/detected/](#detected)
- [](#)
- [References to other resources](#references-to-other-resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[Design_Warning](Design_Warning)

Structure
===================


/nodes/
-------------------
    * power/state (on/off/reset, etc)
    * boot/nextdevice (next one time boot)
    * health/hardware (summary of the health of the hardware aspect of the node)
    * console/session (access to a live console session to node, not a restful resource in http)
    * attributes/current (currently defined attributes for node)
    * attributes/all (all possible attributes that a node can have)
    * (more to come...)

/nodegroups/
--------------------
    * attributes/current
    * attributes/all

/users/
-------------------

/usergroups/
-----------------------
Groups that should be recognized by confluent.  One day this may be used for some mass user management function or inheritence, but when first implemented it will mostly be a mechanism to link group-based external authentication (e.g. /etc/group) to confluent role.

/noderange/
-----------------------

/detected/
-----------------------
A collection of items that are seen as a result of active or passive scanning.  The discovery process operates on members here.  Autodiscovery can fire in response of new things appearing in this area (e.g. scanning enclosures or switches for matches like in xCAT 2).  Clients can walk through this and auto-assign (analagous to nodediscoverstart behavior).  


==================
All data returned from a plugin must conform to confluent.messages.  A developer is asked not to subclass ConfluentMessage within their own plugin, but instead modify confluent.messages.  We may break up confluent.messages into categories if it gets too big.  The intent is that multiple parties working on different backends to the same problem are likely to look at the same chunk of code and more conciously coordinate how they describe the state to be as common as possible.

References to other resources
======================
Any references to other resources should be done in a relative way.  In much the same way
a symbolic link with absolute path will break if mounted on a different mount point, an absolute reference could break based on protocol or path api is mounted on.  This means explicitly that the hostname should be considered unavailable for any information (e.g. 'virtualhost' sensibilities would be implemented either through distinct confluent instances or as tenants).