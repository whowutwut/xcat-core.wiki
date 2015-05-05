<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
- [Configuration considerations](#configuration-considerations)
  - [Data synchronization mechanism](#data-synchronization-mechanism)
  - [Manual failover VS automatic failover](#manual-failover-vs-automatic-failover)
- [Configuration Options](#configuration-options)
- [Obsolete Documents](#obsolete-documents)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](http://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

[TOC]

## Overview



## Configuration considerations

xCAT provides several configuration options for the HAMN, you can select one of the option based on your failover requirements and hardware configuration, the following configuration considerations should be able to help you to make the decision. 

### Data synchronization mechanism


  * xCAT database 
  * xCAT configuration files, like /etc/xcat, ~/.xcat, /opt/xcat 
  * The configuration files for the services that are required by xCAT, like named, DHCP, apache, nfs, ssh, etc. 
  * The operating systems images repository and users customization data repository, the /install directory contains these repositories in most cases. 


**1\. Move physical disks between the two management nodes**: if we could physically move the hard disks from the failed management node to the backup management node, and bring up the backup management node, then both the operating system and xCAT data will be identical between the new management node the failed management node. RAID1 or disk mirroring could be used to avoid the disk be a single point of failure. 

**2\. Shared data**: the two management nodes use the single copy of xCAT data, no matter which management node is the primary MN, the cluster management capability is running on top of the single data copy. The acess to the data could be done through various ways like shared storage, NAS, NFS, samba etc. Based on the protocol being used, the data might be accessable only on one management node at a time or be accessable on both management nodes in parellel. If the data could only be accessed from one management node, the failover process need to take care of the data access transition; if the data could be accessed on both management nodes, the failover does not need to consider the data access transition, it usually means the failover process could be faster. 

Warning: Running database through network file system has a lot of potential problems and is not practical, however, most of the database system provides database replication feature that can be used to synronize the database between the two management nodes. 

**3\. Mirroring**: each of the management node has its own copy of the xCAT data, and the two copies of data are syncronized through mirroring mechanism. DRBD is used widely in the high availability configuration scenarios, to provide data replication by mirroring a whole block device via network. If we put all the important data for xCAT onto the DRBD devices, then it could assure the data is synchronized between the two management nodes. Some parallel file system also provides capability to mirror data through network. 

### Manual failover VS automatic failover

When the primary management node fails, the backup management node could automatically take over, or the administrator has to perform some manual procedure to finish the failover. In general, the automatic failover takes less time to detect the failure and perform and failover, comparing with the manual failover, but the automatic failover requires more complex configuration. We could not say the automatic failover is better than the manual failover in all cases, the following factors should be considered when deciding the manual failover or automatic failover: 

**1\. How long the cluster could survive if the management node is down?**

If the cluster could not survive for more than several minutes, then the automatic failover might be the only option; if the compute nodes could run without the management node, at least for a while, then the manual failover could be an option. 

From xCAT perspective, if the management node needs to provide network services like DHCP, named, ntp or nfs to the compute nodes, then the cluster probably could not survive too long if the management node is down; if the management node only performs hardware control and some other management capabilities, then the failed management node may not cause too much trouble for the cluster. xCAT provides various options for configuring if the compute nodes rely on the network services on the management node. 

**2\. Configuration complexity**


**3\. Maintenance effort**


## Configuration Options


<!---
begin_xcat_table;
numcols=4;
colwidths=20,20,20,20
-->


|#                  | **Move physical disks** | **Shared data** | **Mirroring**
--------------------|-------------------------|-----------------|---------
|Manual Failover    | **1**                   | **2**           | 3
|Automatic Failover | 4                       | 5               | **6**

<!---
end_xcat_table
-->

  






## Obsolete Documents

During the HAMN investigation and implementation progress, several other options are worked out but it turned out that these are not appropriate options, so we decided to obsolete these options, here are the links for the obsoleted docs, just for your information. 

  * [Configure HAMN with TSA](Configure_HAMN_with_TSA) 
  * [Setup HA Mgmt Node With Database Replication](Setup_HA_Mgmt_Node_With_Database_Replication) 
  * [Setup HA Mgmt Node With NAS and Database Replication](Setup_HA_Mgmt_Node_With_NAS_and_Database_Replication) 
  * [Setup_HA_Mgmt_Node_With_Shared_Data](Setup_HA_Mgmt_Node_With_Shared_Data)
