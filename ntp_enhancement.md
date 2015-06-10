<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [ntp setup enhancements](#ntp-setup-enhancements)
  - [Overview](#overview)
  - [makentp command](#makentp-command)
  - [Enhance setupntp command](#enhance-setupntp-command)
  - [Enhance AAsn.pm](#enhance-aasnpm)
  - [Refernce](#refernce)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[Design_Warning](Design_Warning) 

# ntp setup enhancements

## Overview
This design is to add the ntp server setup on xCAT management node and enhance service node ntp setup.
There are several place in xCAT DB mention about ntp. 

* site.ntpservers    ---- honored by setupntp postscript and dhcp.pm
* networks.netservers   ---- honoted by dhcp.pm to override site.ntpservers
* servicenode.ntpsetup  ---- honored by AAsn.pm to setup ntp on xCAT service node.

This design will enhance setupntp postscript and AAsn to handle management nodes.

## makentp command
*makentp* is a new command that sets up the ntp server on the xCAT management node. It will get the new site table attribute *extntpservers* and have the local ntp server sync with the external ntp servers if they are defined.


## Enhance setupntp command
*setupntp* is a postscript. It is used to setup the ntp client on the compute nodes. This design will enhance it so that it can setup the ntp server on the service nodes.

For xCAT mn, do nothing. 

For xCAT sn, *setupntp* command will setup localhost as the ntp server and use mn as the external server to sync with. 

For xCAT cn, *setupntp* command will check site.ntpserver attribute and point its ntp client to the ntp servers mentioned there. If site.ntpserver is <xcatmaster>, the ntp server will be the master of the node (sn or mn). This part of the code is already done before, but have not tested for a long time, we will do testing on supported os distributions such as rh, sles and ubuntu.

## Enhance AAsn.pm
AAsn.pm is called by xcatd. It will check servicenode.ntpsetup attribute. If it is 1, the AAsn.pm will call makentp command to setup ntp server on xCAT mn or call setupntp postscript for sn.  

## Refernce 
http://sourceforge.net/p/xcat/wiki/Enhance_NTP_setup_support/

