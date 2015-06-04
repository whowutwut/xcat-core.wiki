<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [New Function and Changes in Behavior](#new-function-and-changes-in-behavior)
- [Test Environment](#test-environment)
- [Key Bug fixes](#key-bug-fixes)
- [Restrictions and Known Problems](#restrictions-and-known-problems)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

** Note: xCAT 2.10 is not released yet, this release notes page is still under construction**


## New Function and Changes in Behavior

* cuda installation support for ubuntu 14.04.2 on PowerNV
    * diskfull and diskless
    * support 2 kinds of cuda package set, the cudaruntime package set(for compute node only) and cudafull package set.

  
* Support the user specified persistent kernel options for diskful nodes in "addkcmdline" attribute of node and osimage object definition.
    * supported on Ubuntu, Redhat and SLES. 
    * See "set the kernel options which will be persistent the installed system" section of [Installing_Stateful_Linux_Nodes](https://sourceforge.net/p/xcat/wiki/Installing_Stateful_Linux_Nodes/) for Details.

* CentOS 7.1 support on x86_64, the CentOS 7.1 is also named as CentOS-7 (1503).
* non-osimage features have been deprecated in xCAT 2.10, you could not run nodeset <nodename> install|netboot|statelite for RHEL, SLES and Ubuntu nodes any more.  See documentation [Convert Non-osimage Based System To Osimage Based System](Convert_Non-osimage_Based_System_To_Osimage_Based_System) for more details on how to convert to osimage based configuration.
* Support deploy Little-Endian operating systems on Power 8 PowerVM LPARs with the 830 firmware:
    * RHEL 7.1 LE (Diskful and diskless)
    * SLES 12 LE (Diskful and diskless)
    * Ubuntu 15.04 LE (Diskful)
* discover bmc using nmap, will get bmc list after discovery.

* Customized partitionfile is supported on Ubuntu, see [customize-the-disk-partitioning-optional](https://sourceforge.net/p/xcat/wiki/Installing_Stateful_Linux_Nodes/#customize-the-disk-partitioning-optional) for details.

* User will be notified on the invalid noderes.netboot attribute and recommended the valid ones. 



## Test Environment
     

## Key Bug fixes

* Changed the parameter name which used to pass REST API authentication account. The old parameter names: 'userName:password', the new parameter names: 'userName:userPW'. Refer to the bug [4671](https://sourceforge.net/p/xcat/bugs/4671/)

* running "mknb ppc64" or installing pcm causes ppc64le boots to fail. Right now, the dhcp statement have been moved to makedhcp rather than nodeset for mgt equal petitboot, grub2, yaboot and nimol.[4622](https://sourceforge.net/p/xcat/bugs/4622/)

## Restrictions and Known Problems