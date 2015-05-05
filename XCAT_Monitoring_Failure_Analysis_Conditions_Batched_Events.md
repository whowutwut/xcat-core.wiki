<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

  - [Integrate xCAT with event logging software](#integrate-xcat-with-event-logging-software)
  - [HW service events collected from HMCs to EMS](#hw-service-events-collected-from-hmcs-to-ems)
- [when the mn is down for a period of time](#when-the-mn-is-down-for-a-period-of-time)
- [when we failover to the backup mn](#when-we-failover-to-the-backup-mn)
- [when an HMC goes down](#when-an-hmc-goes-down)
- [when an HMC fails over to the backup hmc (if we even support this)](#when-an-hmc-fails-over-to-the-backup-hmc-if-we-even-support-this)
  - [Predefined conditions to support Failure analysis](#predefined-conditions-to-support-failure-analysis)
  - [Exploitation of batched event hierarchical support](#exploitation-of-batched-event-hierarchical-support)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[Design_Warning](Design_Warning)

[TOC]

##Integrate xCAT with event logging software
 
* xCAT's external table support allows 3rd party to add its own tables into xCAT's database. 
* xCAT helps to set up the management domain for RMC monitoring to be used by the event logging software 
* xCAT helps it to create conditions, responses and sensors on the mn, sn and the nodes

In order for consolidate all the events into one table, xCAT will also provides responses to write the events from the conditions that are monitored by xCAT into the same event log table for the event logging software.

##HW service events collected from HMCs to EMS 
 
we need to reliably get all of the hw service events from the hmcs to the ems.  Specifically, we don't want to miss events in the following situations:
#when the mn is down for a period of time
#when we failover to the backup mn
#when an HMC goes down
#when an HMC fails over to the backup hmc (if we even support this)


##Predefined conditions to support Failure analysis 
 
More predefined conditions, responses and sensors will be provided to monitor the p7 HW and HPC software. 

##Exploitation of batched event hierarchical support 
Events can be batched in RMC and only one response can be send out for batched event. Batched events are stored in a file. There are some attributes on the Condition class that indicate when a batched event file is ready to be processed.  xCAT will supply some new responses that will be installed on mn. When called, they go to the sn to get the batch event file and parse it, then call the action commands.