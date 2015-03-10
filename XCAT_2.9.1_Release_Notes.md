** Note: The 2.9.1 release notes is still under construction, 2.9.1 is not released yet ***

[TOC]

## New Function and Changes in Behavior
  * RHEL 7.1 support on x86_64, ppc64 and ppc64le platforms
    * Diskful and diskless
    * Running xCAT management node on RHEL 7.1
  * Ubuntu 14.04.02 support on x86_64 and ppc64le platforms
    * Diskful and diskless
    * Running xCAT management node on Ubuntu 14.04.02
    * Nvidia GPU configuration on IBM Power 8 servers is not support
  * Energy management for IBM Power 8 servers
    * Power consumption information
    * Hardware vitals: temperature, fanspeed, CPU speed, etc.
    * Power saving
    * The energy management for IBM Power 8 servers uses a new mechanism, it does not depends on xCAT Energy Management Plug-in xCAT-pEnergy any more.
    * The setting operation for IBM Power 8 server is only supported for the server which is running in PowerVM mode, Do NOT run the setting for the server which is running in OPAL mode.
  * Ubuntu hierarchy
    * MariaDB is the only supported database for Ubuntu hierarchy
  * SLES 12 diskless support
  * RHEL 7.1 LE -> RHEL 7.1 BE mixed cluster support
    * Manage and deploy RHEL 7.1 BE compute nodes from RHEL 7.1 LE management node
    * RHEL 7.1 BE -> RHEL 7.1 LE mixed configuration should also work, but was not formally tested
  * Node attribute primarynic is deprecated, installnic could be used to specify the installation nic, if it is blank, the installnic will be default to the nic associates with the mac address specified by the mac attribute.
  * New column nicextraparams is added to the nics table, which could be used to specify arbitrary nic configuration parameters work with confignics postscript. 
  * Docker support in xCAT(experimental)
    * See the doc [xCAT Docker Image](https://sourceforge.net/p/xcat/wiki/xCAT%20Docker%20Image/)
  * Using confluent to replace conserver(experimental)
  * To avoid the Poodle Attack, set TLSv1 as default SSL version for all the SSL connection in xCAT.
  * Supported local mirror for Ubuntu diskless and diskfull deployment.
  * The GPG key for xCAT pkgs has been changed to 'xCAT Security Key'.
  * Enhance the command restartxcatd to support the 'fast restart xcatd' for systemd enabled system.

## Test Environment



## Key Bug fixes


## Restrictions and Known Problems
