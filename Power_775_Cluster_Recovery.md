<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
  - [P775 Cluster Overview](#p775-cluster-overview)
- [IBM Power 775 Availability Plus (P775A+, FIP)](#ibm-power-775-availability-plus-p775a-fip)
  - [P775 Octant Failures](#p775-octant-failures)
  - [Recovery Commands and Tasks](#recovery-commands-and-tasks)
  - [P775A+ (FIP) xCAT Administrator Scenarios](#p775a-fip-xcat-administrator-scenarios)
  - [P775A+ (FIP) Compute Node Implementation](#p775a-fip-compute-node-implementation)
    - [P775A+ Hot Swap Compute Node Scenario](#p775a-hot-swap-compute-node-scenario)
    - [P775A+ Warm Swap Compute Node Scenario](#p775a-warm-swap-compute-node-scenario)
    - [P775A+ Cold Swap Compute Node Scenario](#p775a-cold-swap-compute-node-scenario)
  - [P775A+ (FIP) Login Node Implementation](#p775a-fip-login-node-implementation)
    - [Login node Replace Ethernet/HFI Scenario](#login-node-replace-ethernethfi-scenario)
  - [P775A+ (FIP) xCAT Service Node Implementation](#p775a-fip-xcat-service-node-implementation)
    - [xCAT Service Node Ethernet/HFI scenario in same CEC](#xcat-service-node-ethernethfi-scenario-in-same-cec)
    - [xCAT Service Node Disk Replacement scenario on a Different CEC](#xcat-service-node-disk-replacement-scenario-on-a-different-cec)
  - [P775A+ GPFS I/O Node Implementation](#p775a-gpfs-io-node-implementation)
    - [GPFS I/O Node Replacement scenario in the same CEC](#gpfs-io-node-replacement-scenario-in-the-same-cec)
    - [GPFS I/O Node replacement scenario on a different CEC](#gpfs-io-node-replacement-scenario-on-a-different-cec)
  - [Updating and Recovery of BPA/FSP Firmware](#updating-and-recovery-of-bpafsp-firmware)
    - [BPC and GFW Update Scenario](#bpc-and-gfw-update-scenario)
    - [BPC and GFW Recovery Scenario](#bpc-and-gfw-recovery-scenario)
  - [Replace hdisk configuration for GPFS nodes](#replace-hdisk-configuration-for-gpfs-nodes)
- [Hardware Service Support Activities](#hardware-service-support-activities)
- [Preparation Procedures](#preparation-procedures)
  - [CEC Down Preparation](#cec-down-preparation)
  - [Compromised SuperNode Preparation](#compromised-supernode-preparation)
  - [Frame Down Preparation ( Non Concurrency )](#frame-down-preparation--non-concurrency-)
  - [Frame Down Preparation ( Concurrency )](#frame-down-preparation--concurrency-)
  - [Frame Low Power Preparation](#frame-low-power-preparation)
  - [Filesystem Down Preparation](#filesystem-down-preparation)
  - [PCI Resource Preparation](#pci-resource-preparation)
  - [Compute Node Preparation](#compute-node-preparation)
  - [Service Node Preparation](#service-node-preparation)
  - [Storage Node Preparation](#storage-node-preparation)
  - [Login Node Preparation](#login-node-preparation)
  - [Other Node Preparation](#other-node-preparation)
  - [Verify backup DE STOR connectivity is available](#verify-backup-de-stor-connectivity-is-available)
- [Recovery Procedures](#recovery-procedures)
  - [Recover from A+ QCM failure](#recover-from-a-qcm-failure)
    - [Compute Node Scenario](#compute-node-scenario)
    - [Login node scenario](#login-node-scenario)
    - [Service node scenario](#service-node-scenario)
    - [GPFS I/O node scenario](#gpfs-io-node-scenario)
  - [Recover from A+ HFI Hub failure](#recover-from-a-hfi-hub-failure)
    - [Compute node scenario](#compute-node-scenario)
    - [Login node scenario](#login-node-scenario-1)
    - [Service node scenario](#service-node-scenario-1)
    - [GPFS I/O node scenario](#gpfs-io-node-scenario-1)
  - [Frame Down Recovery Procedure ( Non Concurrency )](#frame-down-recovery-procedure--non-concurrency-)
  - [BPA Down Recovery Procedure](#bpa-down-recovery-procedure)
  - [Frame Low Power Recovery Procedure](#frame-low-power-recovery-procedure)
  - [CEC Recovery Procedure](#cec-recovery-procedure)
  - [PCI Resource Recovery](#pci-resource-recovery)
  - [Compute Node Recovery Procedure](#compute-node-recovery-procedure)
  - [Service Node Recovery Procedure](#service-node-recovery-procedure)
  - [Storage Node Recovery Procedure](#storage-node-recovery-procedure)
  - [Login Node Recovery Procedure](#login-node-recovery-procedure)
  - [Other Node Type Recovery Procedure](#other-node-type-recovery-procedure)
  - [Swapping node images](#swapping-node-images)
  - [VPD card replacement recovery procedure](#vpd-card-replacement-recovery-procedure)
  - [System VPD Recovery procedure](#system-vpd-recovery-procedure)
  - [Verifying Processor Speeds](#verifying-processor-speeds)
  - [Verify D-link Repair](#verify-d-link-repair)
  - [Verify LR-link Repair](#verify-lr-link-repair)
  - [Check for hardware problems](#check-for-hardware-problems)
  - [Verify File System](#verify-file-system)
  - [Verify Disk Enclosure](#verify-disk-enclosure)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](http://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

[TOC]

## Overview


### P775 Cluster Overview



## IBM Power 775 Availability Plus (P775A+, FIP)




Note: There was a P775 product naming change from P775 Fail In Place (FIP) to IBM Power 775 Availability Plus (P775A+) very late in the release schedule, so you may see P775A+ referenced as FIP iterated through this document.

### P775 Octant Failures







For non compute octant failures with xCAT SN and GPFS I/O server nodes, the administrators may need to move PCI cards to a different P775 octant based on the type of octant failure. If the current P775 CEC does not contain a functional P775A+ octant in the same P775 CEC, the IBM PE service rep may need to move PCI cards to a P775A+ node in a different P775 CEC. This will require the xCAT administrator to logically swap the LPAR node of the failed octant to now take over the P775 octant location information of the FIP octant in the xCAT DB. The first attempt should be to swap a bad octant to a FIP octant in the same P775 CEC since the xCAT administrator only needs to power down one P775 CEC for its recovery. If that's not possible, and we need to use a different P775 CEC, the xCAT administrator will need to power down both P775 CECs as part of the recovery.


### Recovery Commands and Tasks


  * [swapnodes](http://xcat.sourceforge.net/man1/swapnodes.1.html) \- swap the I/O and location information in the xCAT db between two nodes. This command will assign the IO adapters from the bad octant over to the specified good FIP octant, where the current LPAR node name is not changed. This would mean that any pertinent I/O assignments is still contained in the current node object, but the octant LPAR id, and possibly MTMS information is swapped. The failed octant is then listed as a bad FIP node and should not be referenced until it is repaired. The swapnodes command will make updates for the ppc and nodepos table attributes. It is very important that the PE rep communicates what the real physical octant location when I/O resources are moved to the new FIP location.
  * [chvm](http://xcat.sourceforge.net/man1/chvm.1.html)/[lsvm](http://xcat.sourceforge.net/man1/lsvm.1.html) \- For Power 775, chvm is used to change the octant configuration values for the I/O slots assignment to LPARs within the same CEC. The administrator should use lsvm to get the profile content as a file, edit the content file, and node name with ":" manually before the I/O information which will be assigned to each node. The profile content can be piped into the chvm command, or modified with the chvm -p flag.
  * [rinv](http://xcat.sourceforge.net/man1/rinv.1.html) \- retrieves hardware configuration information for firmware and deconfigured resources from the Service Processor for P775 CECs. The administrator needs to check for any deconfigured resources (deconfig) for each P7 CEC node objects. The admin will use the rinv to check the current power code (BPA)and firmware FSP) levels and setings using the "firm" option.
  * [rvitals](http://xcat.sourceforge.net/man1/rvitals.1.html) \- retrieves hardware configuration and environmental information for Frame, CEC and LPARs from the Service Processor for P775 CECs. It provides rack status environmental data working with Frame. It provide the power status, system state, and LCD status when working with Frame, CEC, and LPARs.
  * gatherfip - script used by xCAT admin gather P775A+ (FIP) data and service events from TEAL. This script places service events for ISNM, SFP, and deconfigured resources to files and a tar package in /var/log directory which is sent to IBM service team.




Writing CNM Alerts in TEAL to  file /var/log/gatherfip.CNM.Events
Writing CNM Link Down information to /var/log/gatherfip.CNM.links.down
Writing deconfigred resource information to /var/log/gatherfip.guarded.resources
Writing Hardware service events information to /var/log/gatherfip.hardware.service.events

  * [lsdef](http://xcat.sourceforge.net/man1/lsdef.1.html) \- the lsdef command is used the list attributes for xCAT table definitions. For P775A+ and service recovery, it is important to know the VPD information that is listed for the Frame and CECs in the P775 cluster. The important attributes for vpd are hcp (hardware control point), id (frame id # or cage id #), mtm (model type, machine) serial (serial #). The lsdef command is also used to validate the P775 LPAR or octant information. The important attributes listed with LPARs are cons (console), hcp (hardware control point), id (LPAR/octant id #), mac (Ethernet or HFI MAC address), parent (CEC object), os (operating system), xcatmaster (installation server xCAT SN or xCAT EMS).


~~~~
      lsdef frame -i hcp,id,mtm,serial
      Object name: frame17
       hcp=frame17
       id=17
       mtm=9458-100
       serial=BPCF017
~~~~



~~~~
      lsdef f17c04  -i hcp,id,mtm,serial
      Object name: f17c04
       hcp=f17c04
       id=6
       mtm=9125-F2C
       serial=02D8B55
~~~~



~~~~
      lsdef c250f03c01ap01-hf0 -i cons,hcp,id,mac,os,parent,xcatmaster
      Object name: c250f03c01ap01-hf0
       cons=fsp
       hcp=cec01
       id=1
       mac=020000000004
       os=AIX
       parent=cec01
       xcatmaster=c250f03c10ap01-hf0
~~~~


  * [rflash](http://xcat.sourceforge.net/man1/rflash.1.html) \- this command is used to update and recover the License Internal Code (LIC) firmware for CEC (fsp), and power code for frame (bpa). It uses the activate option to load new firmware levels. There are other options to commit firmware, and execute recovery which may be needed if the BPA or FSP has booting issues.
  * [rpower](http://xcat.sourceforge.net/man1/rpower.1.html) \- this command is used at times to logically power off/on LPARs (octants), CEC (fsp), and frame (bpa). It has different attributes based on the hardware type of the node object being targeted:

      For Frame objects: rpower noderange [rackstandby|exit_rackstandby|stat|state]
      For CEC objects:  rpower noderange [on|off|stat|state|lowpower]
      For LPAR objects: rpower noderange [on|off|stat|state|reset|boot|of|sms]



  * [mkhwconn](http://xcat.sourceforge.net/man1/mkhwconn.1.html)/[rmhwconn](http://xcat.sourceforge.net/man1/rmhwconn.1.html) \- these commands create and removes hardware connections for FSP and BPA nodes to HMC nodes or hardware server from the xCAT EMS. As part of service recovery, you may need to remove and recreate HW connections to if there were changes being made to a BPA or FSP.
  * [rbootseq](http://xcat.sourceforge.net/man1/rbootseq.1.html) \- This command sets the network or hfi device as the first boot device for the specified PPC LPARs. The boot order may change after IO re-assignment, so the administrators need to run rbootseq to set the boot string for the current_node.

### P775A+ (FIP) xCAT Administrator Scenarios





~~~~
    mkdef -t group -o fip_defective  (create a fip_defective group that should be empty)
    mkdef -t group -o fip_available members="node1,node2,node3" (create a fip_available group with nodes node1,node2,node3)

~~~~




~~~~
     # gatherfip
     Writing CNM Alerts in TEAL to  file /var/log/gatherfip.CNM.Events
     Writing CNM Link Down information to /var/log/gatherfip.CNM.links.down
     Writing deconfigred resource information to /var/log/gatherfip.guarded.resources
     Writing Hardware service events information to /var/log/gatherfip.hardware.service.events
     Created compressed tar FIP based file /var/log/<xCAT EMS>.gatherfip.<date_time>.tar.gz
~~~~




~~~~
     #rinv frame03 firm        (P775  frame)
      frame03: Release Level  : 02AP730
      frame03: Active Level   : 033
      frame03: Installed Level: 033
      frame03: Accepted Level : 032
      frame03: Release Level A: 02AP730
      frame03: Level A        : 033
      frame03: Current Power on side A: temp
      frame03: Release Level B: 02AP730
      frame03: Level B        : 033
      frame03: Current Power on side B: temp
     # rinv cec01 firm        (P775 CEC)
     cec01: Release Level  : 01AS730
     cec01: Active Level   : 035
     cec01: Installed Level: 035
     cec01: Accepted Level : 034
     cec01: Release Level Primary: 01AS730
     cec01: Level Primary  : 035
     cec01: Current Power on side Primary: temp
     cec01: Release Level Secondary: 01AS730
     cec01: Level Secondary: 035
     cec01: Current Power on side Secondary: temp
     # rinv cec01 deconfig   (P775 CEC)
     cec01: Deconfigured resources
     cec01: Location_code                RID   Call_Out_Method    Call_Out_Hardware_State    TYPE
     cec01: U78A9.001.1147006-P1         800
~~~~



~~~~
     For Frame objects: rpower noderange [rackstandby|exit_rackstandby|stat|state]
     For CEC objects:  rpower noderange [on|off|stat|state|lowpower]
     For LPAR objects: rpower noderange [on|off|stat|state|reset|boot|of|sms]

     # rpower frame03 state    (P775 Frame)
     frame03: BPA state - Both BPAs at standby
     # rpower cec01  state     (P775 CEC)
     cec01: operating
     # rpower c250f03c01ap01-hf0 state   (P775 LPAR)
     c250f03c01ap01-hf0: Running
~~~~




~~~~
     # lsdef frame03 -i hcp,id,mtm,serial,parent   (P775 Frame)
     Object name: frame03
       hcp=frame03
       id=3
       mtm=78AC-100
       parent=
       serial=BD50095
~~~~



~~~~
     # lsdef cec01 -i hcp,id,mtm,serial,parent  (P775 CEC)
     Object name: cec01
       hcp=cec01
       id=3
       mtm=9125-F2C
       parent=frame03
       serial=02A5CE6
~~~~


For xCAT LPARs(octants), it is important to reference a different set of attributes. The important xCAT attributes are hcp, cons, lpar/octant id, MAC address, OS, parent, and xcatmaster (install server). To gather vpd information about LPARs (octants) you need to reference the CEC node object listed as the parent.

~~~~
     # lsdef c250f03c01ap01-hf0 -i cons,hcp,id,mac,os,parent,xcatmaster  (P775 diskless LPAR)
     Object name: c250f03c01ap01-hf0
       cons=fsp
       hcp=cec01
       id=1
       mac=020000000004
       os=AIX
       parent=cec01
       xcatmaster=c250f03c10ap01-hf0
~~~~




~~~~
     # lsvm cec10  (P775 CEC with I/O resources)
       1: 569/U78A9.001.114M005-P1-C1/0x21010239/2/1
       1: 568/U78A9.001.114M005-P1-C2/0x21010238/2/1
       1: 561/U78A9.001.114M005-P1-C3/0x21010231/2/1
       1: 560/U78A9.001.114M005-P1-C4/0x21010230/2/1
       1: 553/U78A9.001.114M005-P1-C5/0x21010229/2/1
       1: 552/U78A9.001.114M005-P1-C6/0x21010228/2/1
       1: 545/U78A9.001.114M005-P1-C7/0x21010221/2/1
       1: 544/U78A9.001.114M005-P1-C8/0x21010220/2/1
       1: 537/U78A9.001.114M005-P1-C9/0x21010219/2/1
       1: 536/U78A9.001.114M005-P1-C10/0x21010218/2/1
       1: 529/U78A9.001.114M005-P1-C11/0x21010211/2/1
       1: 528/U78A9.001.114M005-P1-C12/0x21010210/2/1
       1: 521/U78A9.001.114M005-P1-C13/0x21010209/2/1
       1: 520/U78A9.001.114M005-P1-C14/0x21010208/2/1
       1: 514/U78A9.001.114M005-P1-C17/0x21010202/2/1
       1: 513/U78A9.001.114M005-P1-C15/0x21010201/2/1
       1: 512/U78A9.001.114M005-P1-C16/0x21010200/2/1
       cec10: PendingPumpMode=1,CurrentPumpMode=1,OctantCount=8:
       OctantID=0,PendingOctCfg=2,CurrentOctCfg=2,PendingMemoryInterleaveMode=2,CurrentMemoryInterleaveMode=2;
       OctantID=1,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=2,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=3,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=4,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=5,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=6,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
       OctantID=7,PendingOctCfg=1,CurrentOctCfg=1,PendingMemoryInterleaveMode=0,CurrentMemoryInterleaveMode=0;
     # lsvm c250f03c10ap01  (P775 xCAT SN LPAR)
       1: 569/U78A9.001.114M005-P1-C1/0x21010239/2/1
       1: 568/U78A9.001.114M005-P1-C2/0x21010238/2/1
       1: 561/U78A9.001.114M005-P1-C3/0x21010231/2/1
       1: 560/U78A9.001.114M005-P1-C4/0x21010230/2/1
       1: 553/U78A9.001.114M005-P1-C5/0x21010229/2/1
       1: 552/U78A9.001.114M005-P1-C6/0x21010228/2/1
       1: 545/U78A9.001.114M005-P1-C7/0x21010221/2/1
       1: 544/U78A9.001.114M005-P1-C8/0x21010220/2/1
       1: 537/U78A9.001.114M005-P1-C9/0x21010219/2/1
       1: 536/U78A9.001.114M005-P1-C10/0x21010218/2/1
       1: 529/U78A9.001.114M005-P1-C11/0x21010211/2/1
       1: 528/U78A9.001.114M005-P1-C12/0x21010210/2/1
       1: 521/U78A9.001.114M005-P1-C13/0x21010209/2/1
       1: 520/U78A9.001.114M005-P1-C14/0x21010208/2/1
       1: 514/U78A9.001.114M005-P1-C17/0x21010202/2/1
       1: 513/U78A9.001.114M005-P1-C15/0x21010201/2/1
       1: 512/U78A9.001.114M005-P1-C16/0x21010200/2/1
~~~~


### P775A+ (FIP) Compute Node Implementation


When the compute node has lost CPU/memory resources or HFI link connections where the node is no longer appropriate to be used as a compute node with LoadLeveler application activity, then the xCAT administrator will need to remove the bad octant (node) from the LoadL resource pool so the node is no longer scheduled for any applications. Depending on the swap policy, the admin will decide which action is required.

  * hot swap policy - the administrator just removes the bad node from the LoadL resource pool and places the bad octant/node in the P775A+ (FIP) failed node group fip_defective.
  * warm swap policy - the administrator removes the bad node from the LoadL resource pool, places the bad octant/node in the P775A+ (FIP) failed node group fip_defective. They may then set up an additional FIP available compute node to be included in the LoadL resource pool.
  * cold swap policy - the administrator removes the bad node from the LoadL resource pool, places the bad octant/node in the P775A+ (FIP) failed node group fip_defective. Then they may need to power up the CEC that the FIP available node is in (if it is not already on), power on the octant to diskless boot the compute node, and then place the compute nodes in LoadL resource pool.


[Setting_up_LoadLeveler_in_a_Statelite_or_Stateless_Cluster](Setting_up_LoadLeveler_in_a_Statelite_or_Stateless_Cluster)

#### P775A+ Hot Swap Compute Node Scenario



    *  Admin has noted a failure with compute node (f1c1lp25) with bad octant (25) in cec1 where resources (HFI, memory, CPU)
       have made the octant no longer is usable with the LoadL cluster. The P775 admin can note issues with resources through
       deconfigured resources found in the specified P775 cecs.
         rinv cec1 deconfig
    (1) The P775 admin should first "drain" the compute node octant f1c1lp25 from LoadL on cec1 if node is still active on a job,
        and then shutdown the bad octant. In most cases the LoadL environment may automatically execute this activity. The admin
        should then vacate "flush" this bad octant so it does not try to restart on the LoadL queue
         llctl -h  f1c1lp25 drain     (drain CN from LoadL)
         rpower f1c1lp25  off         (shutdown CN)
         llctl -h  f1c1lp25 flush     (flush CN from LoadL)
    (2) The admin will then want to remove the bad compute node octant f1c1lp25 from the LoadL "feature" configuration file.
        The admin may want to modify the feature configuration working with generated string, and then make sure the LoadL
        service and compute nodes pickup the new feature configuration file missing the bad octant.

~~~~
         llconfig -N -h f1c1lp25  -d feature
         llconfig -N-h f1c1lp25  -c feature="feature list"
         xdsh llservice llctl reconfig
         xdsh llcompute llrctl reconfig
~~~~

    (3) The admin can now place this bad CN octant in the fip_defective node group where it no longer is referenced until
        the resources are fixed by IBM service team.

~~~~
         chdef -p -t node -o f1c1lp25 groups="fip_defective"
~~~~


#### P775A+ Warm Swap Compute Node Scenario

Warm spares, consume less power and cooling energy because they are booted to partition standby and therefore are not used by applications. They come to full partition boot much more quickly than spare nodes that are powered off. 
*  Admin has noted a failure with compute node (f1c1lp25) with bad octant (25) in cec1 where resources (HFI, memory, CPU) have made the octant no longer is usable with the LoadL cluster. The P775 admin can note issues with resources through deconfigured resources found in the specified P775 cecs.

~~~~
  rinv cec1 deconfig
~~~~

Since the warm node is of standby state, the admin will need to power up the P775 cec12, install the new octants and allocate these new octant resources to be available into the LoadL resource configurations. We also need to execute through the same  hot process specified above.
(1) The P775 admin should first "drain" the compute node octant f1c1lp25 from LoadL on cec1 if node is still active on a job,  and then shutdown the bad octant. In most cases the LoadL environment may automatically execute this activity. The admin  should then vacate "flush" this bad octant so it does not try to restart on the LoadL queue

~~~~
        llctl -h  f1c1lp25 drain     (drain CN from LoadL)
        rpower f1c1lp25  off         (shutdown CN)
        llctl -h  f1c1lp25 flush     (flush CN from LoadL)
~~~~

(2) The admin need to bring the spare resource on-line from the partition standby state. The admin needs to power up the  P775A+ FIP available "cec12", and validate that all expected resources are avaialble.

~~~~
          rpower  cec12 on
          lsvm    cec12
~~~~

(3) The admin needs to update all the cec12 node definitions  making sure they have the appropriate node attributes defined  for hardware control, xCAT MN/SN, and installation. The admin then needs setup the proper diskless installation environment on the xCAT EMS and target xCAT SN, where all the compute nodes are installed to appropriate levels for HPC applications. The admin should reference the installation setup and execution specified in the xCAT Hierarchical Cluster documentation  in sections where they describe "Define and Install cluster Nodes".

[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]

(4) The admin can now update the LoadL resource configurations to add the new cec12 nodes, and remove bad CN octant f1c1lp25 to selected LoadL feature configuration files and resource pools. Please reference LoadL documentation for details.


~~~~
        llconfig -N -h f1c1lp25  -d feature
        llconfig -N -h f1c1lp25  -c feature="feature list"
        llconfig -N -h c12nodes  -c feature="feature list"
        xdsh llservice llctl reconfig
        xdsh llcompute llrctl reconfig
~~~~

(5) The admin can now place this bad CN octant in the fip_defective node group where it no longer is referenced until  the resources are fixed by IBM service team.

~~~~
        chdef -p -t node -o f1c1lp25 groups="fip_defective"
~~~~

#### P775A+ Cold Swap Compute Node Scenario



*  Admin has noted a failure with compute node (f1c1lp25) with bad octant (25) in cec1 where resources (HFI, memory, CPU)  have made the octant no longer is usable with the LoadL cluster. The P775 admin can note issues with resources through  deconfigured resources found in the specified P775 cecs.

~~~~
         rinv cec1 deconfig
~~~~

Since there are only P775A+ FIP cold nodes available, the admin will need to power up the P775 cec12, install the new octants  and allocate these new octant resources to be available into the LoadL resource configurations. We also need to execute through the same hot/warm process specified above.
(1) The P775 admin should first "drain" the compute node octant f1c1lp25 from LoadL on cec1 if node is still active on a job,  and then shutdown the bad octant. In most cases the LoadL environment may automatically execute this activity. The admin  should then vacate "flush" this bad octant so it does not try to restart on the LoadL queue

~~~~
         llctl -h  f1c1lp25 drain     (drain CN from LoadL)
         rpower f1c1lp25  off         (shutdown CN)
         llctl -h  f1c1lp25 flush     (flush CN from LoadL)
~~~~

(2) The admin need to Re-IPL the drawer with xCAT.s rpower command. The admin needs to power up the P775A+ FIP
available "cec12", and validate that all expected resources are avaialble.

~~~~
         rpower cec12 off
         rpower cec12 on
         lsvm   cec12
~~~~

(3) The admin needs to update all the cec12 node definitions  making sure they have the appropriate node attributes defined  for hardware control, xCAT MN/SN, and installation. The admin then needs setup the proper diskless installation environment  on the xCAT EMS and target xCAT SN, where all the compute nodes are installed to appropriate levels for HPC applications.

[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]

(4) The admin can now update the LoadL resource configurations to add the new cec12 nodes, and remove bad CN octant f1c1lp25 to selected LoadL feature configuration files and resource pools. Please reference LoadL documentation for details. The admin will then want to remove the bad compute node octant f1c1lp25 from the LoadL "feature" configuration file.  The admin may want to modify the feature configuration working with generated string, and then make sure the LoadL service and compute nodes pickup the new feature configuration file for cec12 nodes and remove the bad octant.

~~~~
         llconfig -N -h f1c1lp25  -d feature
         llconfig -N -h f1c1lp25  -c feature="feature list"
         llconfig -N -h c12nodes  -c feature="feature list"
         xdsh llservice llctl reconfig
         xdsh llcompute llrctl reconfig
~~~~

(5) The admin can now place this bad CN octant in the fip_defective node group where it no longer is referenced until  the resources are fixed by IBM service team.

~~~~
         chdef -p -t node -o f1c1lp25 groups="fip_defective"

~~~~


### P775A+ (FIP) Login Node Implementation


#### Login node Replace Ethernet/HFI Scenario


    *  Admin has noted a failure with cec3 octant0 where communication is lost to HFI and ethernet on P775 login node "logincec3n1.
       It was found that node logincec3n1 seeing decongifured resources in octant 0 for cec3.

~~~~
        rinv cec1 deconfig

~~~~
    (1) Admin has notified cluster users that P775 login node is down and users should be using another available login node.
    (2) Admin contacts IBM Service indicating that there is a bad login node octant where a PE person will be available to
        physically move the I/O resources from octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec3.
    (3) Admin will then power off cec3 if IBM service needs to replace the adapter and allocate to another octant.
        rpower cec3  off
    (4) PE Rep will do physical update to cec3 where the ethernet adapter is replaced and, I/O resources allocated to octant 1
       (LPARid 5). The IBM PE service team needs to note which I/O slots resources have been moved.
    (5) Admin executes the xCAT commands swapnode command to have login node logincec3n1 to now use FIP node fipcec3n5
        octant 1 (lpar id 5) resources in xCAT DB. The P775A+ FIP node fipcec3n5 will now take ownership of the bad octant 0.
        It is also a good time to make updates to the FIP node groups fip_defective and fip_available for node "fipcec3n5"

~~~~
          rpower cec3 on
          rpower logincec3n1 off
          rpower cec305 off
          swapnodes -c logincec3n1 -f fipcec3n5
          chdef -p -t node -o fipcec3n5 groups="fip_defective"
          chdef -m -t node -o fipcec3n5 groups="fip_available"
~~~~

    (6) Admin executes lsvm cec3 to note octant resources. If changes
        are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
        Admin then executed inputs the file working with chvm command.

~~~~
         lsvm    cec3
         lsvm    logincec3n1
         The steps below(lsvm, chvm) are only needed if the two nodes are in different CEC.
         lsvm   logincec3n1 >/tmp/logincec3n1.info
         edit /tmp/logincec3n1.info .. Make updates for octant information, and save file
         cat  /tmp/logincec3n1.info | chvm  logincec3n1.info
         lsvm  logincec3n1
~~~~

    (7) Admin executes "getmacs"  command to retrieve the new HFI MAC address of the new HFI adapter. Make sure this MAC address
        is placed in the logincec3n1 node object. The admin will want to double check all the installation settings are properly
        set, and then recreate logincec3n1 on the xCAT SN to reflect new HFI MAC and ethernet for the node installation.

~~~~
          getmacs  logincec3n1
          lsdef logincec3n1
          mkdsklsnode -f logincec3n1  (For AIX)
          nodeset logincec3n1 netboot (For Linux)
~~~~

    (8) The admin should execute diskless node install for the P775 login node using the new octant. Make sure the login node
        environments (ssh, HPC) are working properly.

~~~~
           rnetboot logincec3n1
           ssh root@logincec3n1   (try to login and validate OS and xCAT command)
~~~~

    (9) Once the admin has validated that the P775 login node is running properly, they can schedule the appropriate time to have
        the users start using the login node.


### P775A+ (FIP) xCAT Service Node Implementation


[Setting_Up_a_Linux_Hierarchical_Cluster]
[Setting_Up_an_AIX_Hierarchical_Cluster]



For a new ethernet adapter, they will need to retrieve new ethernet MAC address for the xCAT SN. For a new replaced SAS disk, the xCAT admin will reinstall the xCAT SN using the same xCAT OS disk full image used by the previous xCAT SN octant. If the xCAT SN needs to be moved to a different P775 CEC, than the admin needs to make sure the VPD and the remote power attributes are reflected in the xCAT SN object. Once the new xCAT SN is properly up and running to the satisfaction of the xCAT administrator they can plan to execute the xCAT SN fail over tasks to move the xCAT compute nodes back to the rebuilt primary xCAT SN.




#### xCAT Service Node Ethernet/HFI scenario in same CEC


*  Admin has noted a failure with cec1 octant0 where communication is lost to HFI and ethernet on xCAT SN "xcatsn1".
It was found that xcatsn1 is seeing decongifured resources in octant 0 for cec1.

~~~~
        rinv cec1 deconfig 
~~~~

(1)Admin has executed manual xCAT SN fail over using multiple xCAT commands including "snmove" to have compute nodes use the  backup xCAT SN. These tasks are defined in the Hierarchical Cluster documentation in section "Using a backup service node".

[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]

(2) Admin contacts IBM Service indicating that there is a bad xCAT SN octant where a PE person will be available to    physically move the I/O resources from octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec1.
(3) Admin will execute a LoadL drain any compute notes found on cec1 and temporarily make them unavailable to LoadL resources.  If the xcat SN is also the LoadL manager server, make sure that LoadL is properly working on the LoadL backup server.

~~~~
         llctl -h  cec1nodes drain     (drain CNs from LoadL)
         rpower cec1nodes  off         (shutdown CNs)
         rpower xcatsn1 off
         rpower cec1  off
~~~~

(4) PE Rep will do physical update to cec1 where the ethernet adapter is replaced and, I/O resources allocated to octant 1 (LPARid 5). The IBM PE service team needs to note which I/O slots resources have been moved.
(5) Admin executes the xCAT swapnodes command to have xCAT SN xcatsn1 to now use P775A+ (FIP) node fipcec1n5
 octant 1 (lpar id 5) resources in xCAT DB. The P775A+ FIP node fipcec1n5 will now take ownership of the bad octant 0.  It is also a good time to make updates to the P775A+ FIP node groups fip_defective and fip_available for node "fipcec1n5"

~~~~
          rpower cec1 on
          swapnodes -c xcatsn1 -f fipcec1n5
          chdef -p -t node -o fipcec1n5 groups="fip_defective"
          chdef -m -t node -o fipcec1n5 groups="fip_available"
~~~~

(6) Admin powers up cec1 to standby so resources can be seen. He executes lsvm cec1 to note octant resources. If changes are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.  Admin then executed inputs the file working with chvm command.

~~~~
         rpower  cec1 onstandby
         lsvm    cec1
         The steps below(lsvm, chvm) are only needed if the two nodes are in different CEC.
         lsvm   xcatsn1 >/tmp/xcatsn1.info
         edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
         cat  /tmp/xcatsn1.info | chvm  xcatsn
         lsvm  xcatsn1
~~~~

(7) Admin executes "getmacs"  command to retrieve the new MAC address of the new ethernet adapter. Make sure this MAC address  is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC interface if  working with AIX cluster.

~~~~

          getmacs  xcatsn1 -D
          lsdef xcatsn1 -i mac
          xcat2nim xcatsn1 -f  (AIX only)
~~~~

(8) Since the disk subsystem was not affected, there is a good chance that you should be able to power up the xCAT SN and other   compute  node octants located on the cec1. The admin should do a thorough checkout making sure all xCAT xCAT SN   environments (ssh, DB2, and installation) are working properly.  It is a good test to execute xCAT updatenode command   against the xCAT SN.  If the xCAT SN is not working properly, the admin may want to do a reinstall on the xCAT SN.

~~~~
           rpower xcatsn1  on
           ssh root@xcatsn1   (try to login and validate OS and xCAT commands)
           updatenode  xcatsn1
~~~~

(9) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute  manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN.  If the xCAT SN was also a   LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the  diskless compute nodes working with the rebuilt "xcatsn1". The P775 admin should check that bad FIP node "fipcec1n5" used for xCAT SN  and now defected is not referenced in "cec1nodes" xCAT node group, and in the LoadL configuration. The admin can then reinstate all the good compute nodes in cec1 into the LL configuration as good resources.

~~~~
          mkdsklsnode cec1nodes
          rnetboot  cec1nodes
          llctl -h  cec1nodes resume
~~~~

(10) xCAT SN need to setup hardware server manually for the hardware management
 Refer the document to download and install hardware server
           [XCAT_Power_775_Hardware_Management]
After installing, start the hardware server manually if it doesn't start:

~~~~
          service hdwr_svr start (on Linux)
          startsrc -s hdwr_svr (on AIX)

~~~~


#### xCAT Service Node Disk Replacement scenario on a Different CEC


    *  Admin has noted a failure with cec1 octant0 where communication is lost to HFI and the disk is bad on xCAT SN "xcatsn1".
        It was found that xCAT SN xcatsn1 is seeing deconfigured resources in octant 0 for cec1.
        rinv cec1 deconfig
    (1)Admin has executed manual xCAT SN fail over using multiple xCAT commands including "snmove" to have compute nodes use the
       backup xCAT SN. These tasks are defined in the Hierarchical Cluster documentation in section "Using a backup service node".
[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]
    (2) Admin contacts IBM Service indicating that there is a bad xCAT SN octant where a PE person will be available to
        physically move the I/O resources from octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec1.
    (3) Since the admin needs to use the P775A+ available node on a different CEC, we need to drain any compute nodes on cec1
        and cec2, and temporarily disable them from the LoadL resources. If the xcat SN is also the LoadL manager server, make
        sure that LoadL is properly working on the LoadL backup server. The admin needs to shutdown all the affected
        compute nodes, xCAT SN, and then power off cec1 and cec2.
          llctl -h  cec1nodes,cec2nodes drain     (drain cec1and cec2 CNs from LoadL)
          rpower cec1nodes,cec2nodes  off         (shutdown CNs)
          rpower xcatsn1 off
          rpower cec1,cec2  off
    (4) PE Rep will do physical update to cec1 where the disk is replaced, and xCAT SN required I/O resources ethernet and disk
        adapters are physically installed and  allocated to octant 0 in cec2. We will use the HFI interfaces in octant 0 in cec2.
        The IBM PE service team needs to note which I/O slots resources have been moved.
    (5) Admin executes the xCAT commands swapnode command to have xCAT SN xcatsn1 to now use P775A+ node fipcec2n1 settings with cec2
        octant 0 (lpar id 1) resources in xCAT DB. This will indicate that xCAT SN xcatsn1 will have a new VPD and MTMS attributes.
        The FIP node fipcec2n1 will now take ownership of the bad octant 0 in cec1.
        It is also a good time to make updates to the P775A+ FIP node groups fip_defective and fip_available for node "fipcec2n1"

~~~~
          swapnodes -c xcatsn1 -f fipcec1n5
          chdef -p -t node -o fipcec1n5 groups="fip_defective"
          chdef -m -t node -o fipcec1n5 groups="fip_available"
~~~~

    (6) Admin powers up cec1 and cec2 so resources can be seen. He executes lsvm cec2 to note octant resources. If changes
        are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
        Admin then executed inputs the file working with chvm command.

~~~~
         rpower  cec1,cec2 on
         lsvm    cec2
         lsvm   xcatsn1 >/tmp/xcatsn1.info
         edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
         cat  /tmp/xcatsn1.info | chvm  xcatsn
         lsvm  xcatsn1
~~~~

    (7) Admin executes "getmacs"  command to validate that proper MAC address of the ethernet adapter is found. Make sure this
        MAC address is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC
        interface if working with AIX cluster.

~~~~
          getmacs  xcatsn1 -D
          lsdef xcatsn1 -i mac
          xcat2nim xcatsn1 -f  (AIX only)
~~~~

    (8) Since the disk subsystem was affected, we will need to reinstall the xCAT SN xcatsn1 on the new disk. The admin will
        need to validate all of the service node and installation attributes are properly defined. The admin executes
        a diskful installation on the xCAT SN. Please reference the proper xCAT SN Hierarchical Cluster documentation.
        The admin should do a thorough checkout making sure all xCAT xCAT SN environments (ssh, DB2, and installation) are working
        properly after the xCAT SN installation.

~~~~
          lsdef xcatsn1       (check all install and SN  attributes)
          rnetboot xcatsn1    (execute network boot to reinstall xcatsn1 on cec2)
          ssh root@xcatsn1   (try to login and validate OS and xCAT commands)
~~~~

    (9) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute
        manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN. If the xCAT SN was also a
        LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the
        diskless compute nodes working with the rebuilt xcatsn1. The P775 admin should check that bad FIP node "fipcec2n1" used for
        xCAT SN  and now defected is not referenced "cec2nodes" node group, and in the LoadL configuration. The admin can then
        reinstate all the good compute nodes in cec1 and cec2 into the LL configuration as good resources .

~~~~
          mkdsklsnode cec1nodes,cec2nodes
          rnetboot  cec1nodes,cec2nodes
          llctl -h  cec1nodes,cec2nodes resume

~~~~


### P775A+ GPFS I/O Node Implementation




If an IO node fails, it will be redeployed where a Compute node was originally deployed, and the Compute node will be redeployed in the failing node position. In other words, the IO node and Compute node functions are swapped between physical hardware. If an IO node experiences a failure in a processor, it can be swapped with up to 7 Compute nodes in the same drawer before it needs to be redeployed outside of that drawer. In that case, the adapter cards and cables will also have to be redeployed. If there is an adapter card failure, the adapter card is serviced in the typical manner and does not fall within the domain of the FIP policy. If an adapter slot fails and there are no spares in the drawer, or there is no more Compute resource within the drawer to be swapped wit the IO node, the IO node, adapter cards and cables can be redeployed to the backup drawer. While disk failures fall into the category of Fail in place, they are managed in a different manner. Recovery is done in the software RAID function in GPFS. Once the number of failures reaches the Refresh Threshold, GPFS reports the problem as a serviceable event and IBM service can then be dispatched to repair the failures.

#### GPFS I/O Node Replacement scenario in the same CEC


    *  Admin has noted a failure with cec9 octant0 on P775 I/O node " Iocec9n1. with bad octant in cec9 where resources (HFI, memory, CPU) have made the octant no
    longer is usable. The P775 admin can note issues with resources through deconfigured resources found in the specified P775 cecs.
      rinv cec9 deconfig .
    (1) Admin has notified cluster users that P775 I/O node is down.
       Reference the GPFS document:http://publib.boulder.ibm.com/infocenter/clresctr/vxrx/index.jsp
    (2) Admin contacts IBM Service indicating that there is a bad I/O node octant where a PE person will be available to physically move the I/O resources from
    octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec9.
    (3) Admin will then power off cec9 if IBM service needs to replace the adapter and allocate to another octant.
       rpower cec9 off
    (4) PE Rep will do physical update to cec9 where the adapter cards and cables is redeployed from the octant 0 to the octant 1 (LPARid 5).
    (5) Admin executes the xCAT commands swapnode command to have I/O node Iocec9n1 to now use FIP node octant 1 (lpar id 5) resources in xCAT DB. The P775A+
    FIP node fipcec9n5 will now take ownership of the bad octant 0.
       It is also a good time to make updates to the FIP node groups fip_defective and fip_available for node "fipcec9n5"

~~~~
         rpower  cec9 on
         swapnodes -c Iocec9n1 -f fipcec9n5
         chdef -p -t node -o fipcec9n5 groups="fip_defective"
         chdef -m -t node -o fipcec9n5 groups="fip_available"
~~~~

    (6) Admin executes lsvm cec9 to note octant resources.
        lsvm    cec9
    (7) Admin setup a new GPFS I/O node in the new GPFS I/O node Iocec9n1 follow the document
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]


#### GPFS I/O Node replacement scenario on a different CEC


    *  Admin has noted a failure with cec9 octant0 on P775 I/O node "Iocec9n1. with adapter card failure. The P775 admin can note issues with resources
    through deconfigured resources found in the specified P775 cecs.
       rinv cec9 deconfig .
    (1) Admin has notified cluster users that P775 I/O node is down.
       Reference GPFS document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf
    (2) Admin contacts IBM Service indicating that there is a bad I/O node octant where a PE person will be available to physically move the I/O resources
    from octant 0 (LPARid 1) to another octant 0 (LPARid 1) in cec10.
    (3) Admin will then power off cec9 if IBM service needs to replace the adapter and allocate to another octant.

~~~~
       rpower cec9  off
       rpower cec10 off
~~~~

    (4) PE Rep will do physical update to cec9 where the adapter cards and cables is redeployed from the cec9 ocatnt 0 to the cec10 ocatnt 0.
    (5) Admin executes the xCAT commands swapnode command to have I/O node Iocec9n1 to now use FIP node octant 0 of cec10 resources in xCAT DB. The P775A+
    FIP node fipcec10n1 will now take ownership of the bad octant 0.
    It is also a good time to make updates to the FIP node groups fip_defective and fip_available for node "fipcec10n0"

~~~~
         rpower cec9 on
         rpower Iocec9n1 off
         rpower cec10 on
         rpower fipcec10n0 off
         swapnodes -c Iocec9n1 -f fipcec9n5
         chdef -p -t node -o fipcec10n0 groups="fip_defective"
         chdef -m -t node -o fipcec10n0 groups="fip_available"
~~~~

    (6) Admin executes lsvm cec9 and cec10 to note octant resources.

~~~~
         rpower Iocec9n1 on
         rpower fipcec10n0 on
         lsvm    cec9
         lsvm    cec10
~~~~

    (7) Admin setup a new GPFS I/O node in the new GPFS I/O node Iocec9n1 follow the document
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]


### Updating and Recovery of BPA/FSP Firmware


#### BPC and GFW Update Scenario


    The admin checks the current levels of the power code being used for the target P775 frame.
    The information provided back for the BPC will contain the following BPC power code data.

~~~~
     rinv frame17 firm
     frame17: Release Level  : 02AP730
     frame17: Active Level   : 042
     frame17: Installed Level: 042
     frame17: Accepted Level : 037
     frame17: Release Level A: 02AP730
     frame17: Level A        : 042
     frame17: Current Power on side A: temp
     frame17: Release Level B: 02AP730
     frame17: Level B        : 042
     frame17: Current Power on side B: temp
    >
    The admin now checks the current levels of the GFW being used for the target P775 CECs.
    The information provided back for the CEC will contain the following GFW firmware data.
     rinv f17c02  firm
     f17c02: Release Level  : 01ZS730
     f17c02: Active Level   : 042
     f17c02: Installed Level: 042
     f17c02: Accepted Level : 036
     f17c02: Release Level Primary: 01ZS730
     f17c02: Level Primary  : 042
     f17c02: Current Power on side Primary: temp
     f17c02: Release Level Secondary: 01ZS730
     f17c02: Level Secondary: 042
     f17c02: Current Power on side Secondary: temp

~~~~



    (1) rinv  command  was executed above
    (2) Admin creates a /tmp/fw directory on the xCAT EMS, where they can place GFW updateimages.
        Admin downloads the latest P775 power code and GFW from IBM Fix Central http://www-933.ibm.com/support/fixcentral/
        Microcode update package and associated XML files from the IBM Web site:
         Product Group = Power
         Product = Firmware, SDMC, and HMC
         Machine type-model = 9125-F2C
    (3) Admin schedules the appropriate down time for the LPARs, CECs, on the target P775 frames. They shutdown the applications
        and then power off the LPARs and CECs on the cecs for the target frame.

~~~~
         rpower f17lpars off
         rpower f17cecs  off
~~~~

    (4) Admin executes the rflash command with the --activate flag to update the frame power code updates.

~~~~
         rflash frame17 -p /tmp/fw --activate disruptive    (updates frame17 BPC aproximatley 45 mins)
         rinv   frame17 firm                   (Validate BPC power code got updated)
~~~~

    (5) Admin executes the rflash command with the --activate flag to update the CEC GFW updates.

~~~~
         rflash f17cecs -p /tmp/fw --activate disruptive    (updates cecs on frame17 aproximatley 75 mins)
         rinv   f17cecs firm                   (Validate GFW firmware got updated on the cecs)
~~~~

    ** If there are errors during the rflash execution, the admin needs to recover the GFW working with rflash recovery procedure.
    ** The process of recover the BPC power code is similar.


#### BPC and GFW Recovery Scenario


    (1) Admin checks if the current power on side is permanent (P-side) with the rinv command:

~~~~

         rinv cec01 firm   (cec  indicate GFW is using P-side  and not T-side)
~~~~

    (2) Admin executed rspconfig command to first check, and then update to make sure the pending power is on T-side:

~~~~

         rspconfig cec01 pending_power_on_side    (indicates pending_power_on_side=perm)
         rspconfig cec01 pending_power_on_side=temp

~~~~

    (3) Admin needs to remove, then recreate the DFM hardware connection to cec.

~~~~

         rmhwconn cec01
         mkhwconn cec01 -t  (It may take several minutes to complete the CEC HW connection)

~~~~

    (4) Admin validates that the DFM hardware connections indicates a LINE UP state:

~~~~

         lshwconn cec01     (Validate there is a "LINE UP" for cec )

~~~~

    (5) Admin executes the rflash command to recover the P775 cec to be set back to the T-side

~~~~

         rflash  cec01  --recover

~~~~

    (6) Admin checks if the current power on side is now temporary (T-side)

~~~~

         rinv cec01 firm

~~~~

    **  The admin now has the capability to execute the "rflash" command to load in the new GFW update on the P775 cec


### Replace hdisk configuration for GPFS nodes


## Hardware Service Support Activities

In HPC clusters in general, and those specifically using p775 systems, there are certain configuration characteristics that must be maintained in order to maintain customer use of the cluster. These characteristics require you to assess the impact of a service action on running cluster, and determine any preparations required during the service action, and any recovery actions at the cluster level that must be performed after the service action is performed. Hardware service actions may require preparation and recovery procedures that are performed by the system administrator in support of the System Service Representative (SSR). There are several sections below that cover preparation and recovery procedures. The SSR should inform the system administrator regarding the action that he is performing so that the appropriate procedures may be run. The administrator will then go to the appropriate section and review the required preparation procedures and recovery procedures to support the hardware service action.

Preparation actions and procedures are performed before a hardware service action is performed by an SSR.

Recovery actions and procedures are performed after a hardware service action is performed by an SSR.

## Preparation Procedures


### CEC Down Preparation


    (1) Admin checks processor speeds for each node in the CEC drawer and store them

~~~~

         renergy cec1nodes  CPUspeed       (provide CPU speed data for each node in CEC1)

~~~~

    (2) Admin executed xCAT command to determine the node type for each node

~~~~

         lsdef cec1nodes -i groups         (determine the node type from its group)

~~~~



### Compromised SuperNode Preparation


  * For a compute node you want to preparation, the procedure is easy, and the steps only contained draining the LoadLeveler jobs and move the compute nodes from LoadL resource pool

to make it can be used by LoadL again.

  * For a service node, admin should determine if it is necessary to remove it from operation. Quite often this is not the case, simply because of the reduction of HFI network operation.

If it is the case, reference the section of Service Node Preparation below.

  * For a storage node, because of the impact to HFI network performance, admin should implement the procedure described in the section of the I/O node Preparation below.
  * For a login node, it generally do not require full HFI network performance, no preparation should be necessary, unless the CEC drawer for the login must come down, in which case,

reference the section of Login Node Preparation below.

### Frame Down Preparation ( Non Concurrency )


For each CEC drawer perform CEC Down Preparation by reference the section CEC Down Preparation. The admin may wish to perform the referenced node preparation steps for each node type rather than breaking it down by CEC drawer.

    Admin executed xCAT command to determine the node type for each node

~~~~

         lsdef frame1nodes -i groups         (determine the node type from its group)

~~~~



### Frame Down Preparation ( Concurrency )


    (1) Archive the xCAT database

~~~~

           /opt/xcat/sbin/dumpxCATdb -p <directory>

~~~~

    (2) Save the current dhcp address assignments (only for AIX):

~~~~

           dadmin -s > /tmp/dhcpsd.out.b4

~~~~

    (3) If possible, record the MAC address from the new BPCH
       You will need to know the xcat node Object Name for the frame where the BPCH is being replaced.
       If the error presented has the serial number, you can obtain the frame name from the query.
       For example,the BPCH MTMS 78AC-100/9920062

~~~~

           lsdef frame -w serial=9920062 | grep Object
        Object name: frame53

~~~~



### Frame Low Power Preparation


Admin should store some important data for later use.


~~~~

     rvitals frame1 all > /tmp/rvresult.txt    (provides rack data for admin and IBM PE)
     renergy f1cecs CPUspeed  > /tmp/speed.txt   (provided CPU speed data for each cec in frame 1)

~~~~



Admin should consider if the the CECs are need to be turn off to save power during the operation.

For all compute nodes in the frame, admin should follow the procedure that Compute Node Preparation procedure.

### Filesystem Down Preparation


    (1) The P775 admin should first "drain" the compute node octants f1c1ln from LoadL on cec1 if node is still active on a job,
       and then shutdown the bad octant. In most cases the LoadL environment may automatically execute this activity. The admin
       should then vacate "flush" this bad octant so it does not try to restart on the LoadL queue

~~~~

        llctl -h  f1c1ln drain     (drain CN from LoadL)
        llctl -h  f1c1ln flush     (flush CN from LoadL)

~~~~

    (2) The admin should use use GPFS procedures for quiescing the filesystem.
        Reference the GPFS service document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf


### PCI Resource Preparation


If the PCI resource is used to connect to a p775 disk enclosure, admin should go back to the hardware service table and look for that resource among the DE FRU Types and follow that procedure. Reference the GPFS service document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf

If an Ethernet card or SAS card attached to a disk enclosure is used by a Service Node, you must prepare for that service node to go down. Admin should take activities reference the section of Service Node Preparation.

If this PCI resource is an Ethernet card used by a login node, the login node will no longer be accessible. Admin should take activities reference the section of Login Node Preparation.

If the PCI resource is used to connect to a disk enclosure other than a p775 disk enclosure and it is required by the filesystem, follow similar procedures as for the p775 disk enclosure. Typically these will be SAS or Fibre Channel cards. Go back to the hardware service table and look for that resource among the DE FRU Types and follow that procedure. Reference the GPFS service document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf

### Compute Node Preparation


    (1) The P775 admin should first "drain" the compute node octant f1c1lp25 from LoadL on cec1 if node is still active on a job. In most cases the LoadL environment may automatically execute this
    activity. The admin should then vacate "flush" this bad octant so it does not try to restart on the LoadL queue

~~~~

        llctl -h  f1c1lp25 drain     (drain CN from LoadL)
        llctl -h  f1c1lp25 flush     (flush CN from LoadL)

~~~~

    (2) The admin will then want to remove the bad compute node octant f1c1lp25 from the LoadL "feature" configuration file.
       The admin may want to modify the feature configuration working with generated string, and then make sure the LoadL
       service and compute nodes pickup the new feature configuration file missing the bad octant.

~~~~

        llconfig -N -h f1c1lp25  -d feature
        llconfig -N-h f1c1lp25  -c feature="feature list"
        xdsh llservice llctl reconfig
        xdsh llcompute llrctl reconfig

~~~~

    (3) Admin should store some important data for later use.

~~~~

        rvitals frame1 all > /tmp/rvresult.txt    (provides rack data for admin and IBM PE)
        renergy f1cecs CPUspeed  > /tmp/speed.txt   (provided CPU speed data for each cec in frame 1)

~~~~



### Service Node Preparation



~~~~

    snmove will change the compute nodes serviced by xcatsn01(with nic eth1) to xcatsn02(with nic eth2)
    snmove -s xcatsn01 -S xcatsn01-eth1 -d xcatsn02 -D xcatsn02-eth1

~~~~



### Storage Node Preparation


    For setting up a GPFS I/O node, reference the document:
[Setting_up_GPFS_in_a_Stateful_Cluster]
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]


### Login Node Preparation


    For setting up a login node, refer xCAT document:
[Setting_Up_IBM_HPC_Products_on_a_Statelite_or_Stateless_Login_Node]
[Setting_Up_IBM_HPC_Products_on_a_Stateful_Login_Node]


### Other Node Preparation

xCAT only support the node types that are mentioned before, if there is another node type outside of the base node types, correlate it as best the admin can to one of the base types and perform similar actions. Otherwise, admin must develop your own procedure to protect the function of that node type during the service operation.

### Verify backup DE STOR connectivity is available

## Recovery Procedures


### Recover from A+ QCM failure


    Aadmin should make the hardware which is replaced be known to the firmware.There are two ways to make the hardware configuration, first is
    use ASMI, the second is use xCAT command "rspconfig procdecfg=configure:processingunit:id". The steps below describes how to set the QCM
    "configuration" through ASMI.
     1.The HMC can be accessed via the keyboard/display that resides in the management rack or by plugging a laptop into the BPCH of the rack
     where the service will be performed. If you chose to plug a laptop into the BPCH refer to "Connecting Laptop to BPCH to access HMC."
     2.Select System Management:
     3.The sub-window will be presented.
      1)Select 'Server', all the servers will be presented
      2)Select the Server (CEC Drawer) whose FRU is being serviced.
      3)Select "Tasks"
      4)Select "Operations"
      5)Select "Launch Advanced System Management (ASM)"
     4.The window shows the IP address will be presented select "OK".
     5.The ASM login window will be presented
      1)Enter User ID. Consult with the system administrator for User ID and password
      2)Enter password
      3)Press "Log in"
     6.Select the + of "System Configuration"
     7.Select "Hardware Deconfiguration"
     8.select " Deconfiguration Policies","Processor Deconfiguration", then configurate the deconfiguration resource.
    The admin needs to Re-IPL the CEC, and make sure that all expected resources are avaialble.

~~~~

      rpower cec1 off
      rpower cec1 on
      lsvm cec1

~~~~

    Then the admin need to determine node type by excuting the xCAT command to require the type of the node whose QCM has been recovered.

~~~~

      lsdef nodename -i groups


~~~~


#### Compute Node Scenario


    (1) If the node is a compute node, you need to boot the node first.

~~~~

     rpower cn1 on

~~~~

    (2) And the admin can use lsvm to check the hardware resource of the compute node, use chdef to remove the node from the group "fip_defective".

~~~~

     lsvm cn1

~~~~

    (3) Then the admin could make compute node to be included in the LoadL resource pool. So that the node can be assigned LoadL job again.

~~~~

     llctl -h  cec1nodes resume

~~~~



#### Login node scenario


    (1) The admin can use lsvm to check the hardware resource of the compute node, assign the IO to the login node, and use chdef to remove the node from the group "fip_defective".
       Note that when running xCAT "chvm", you should make sure that the node is in "power off" status. You can use "rpower node1 state" to check the node status.

~~~~

       lsvm   logincec3n1 >/tmp/logincec3n1.info
       edit /tmp/logincec3n1.info .. Make updates for octant information, and save file
       cat  /tmp/logincec3n1.info | chvm  logincec3n1.info
       lsvm  logincec3n1

~~~~

    (2) Boot the node. Make sure the login node environments (ssh, HPC) are working properly.

~~~~

       rnetboot logincec3n1
       ssh root@logincec3n1

~~~~

    (3) Once the admin has validated that the P775 login node is running properly, they can schedule the appropriate time to have the users start using the login node.


#### Service node scenario


    (1) The admin can use lsvm to check the hardware resource of the compute node, assign the IO to the service node, and use chdef to remove the node from the group "fip_defective".
       Note that when running xCAT "chvm", you should make sure that the node is in "power off" status. You can use "rpower node1 state" to check the node status.

~~~~

       lsvm   xcatsn1 >/tmp/xcatsn1.info
       edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
       cat  /tmp/xcatsn1.info | chvm  xcatsn
       lsvm  xcatsn1

~~~~

    (2) Boot the node, make sure the service node environments (ssh, HPC) are working properly.

~~~~

       lsdef xcatsn1       (check all install and SN  attributes)
       rnetboot xcatsn1    (execute network boot to reinstall xcatsn1 on cec2)
       ssh root@xcatsn1   (try to login and validate OS and xCAT commands)

~~~~

    (3) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to have the selected compute nodes move from the backup xCAT SN. If the xCAT SN was also
    a LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the diskless compute nodes working with the rebuilt xcatsn1. The P775 admin should
    check that bad FIP node "fipcec2n1" used for xCAT SN  and now defected is not referenced "cec2nodes" node group, and in the LoadL configuration. The admin can then reinstate all the good compute nodes in
    cec1 and cec2 into the LL configuration as good resources .

~~~~

       mkdsklsnode cec1nodes,cec2nodes
       rnetboot  cec1nodes,cec2nodes
       llctl -h  cec1nodes,cec2nodes resume

~~~~



#### GPFS I/O node scenario


    (1) If the node is a GPFS I/O node, you need to boot the node first.

~~~~

        rpower cn1 on

~~~~

    (2) And the admin can use lsvm to check the hardware resource of the GPFS I/O node, use chdef to remove the node from the group "fip_defective".

~~~~

        lsvm cn1

~~~~

    (3) Admin setup a new GPFS I/O node in the new GPFS I/O node Iocec9n1 follow the document
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]





### Recover from A+ HFI Hub failure


#### Compute node scenario


    (1) If the node is a compute node, you need to boot the node first.

~~~~

      rpower cn1 on

~~~~

    (2) And the admin can use lsvm to check the hardware resource of the compute node, use chdef to remove the node from the group "fip_defective".

~~~~

      lsvm cn1

~~~~

    (3) Then the admin could make compute node to be included in the LoadL resource pool. So that the node can be assigned LoadL job again.


#### Login node scenario


    (1) The admin can use lsvm to check the hardware resource of the compute node, assign the IO to the login node, and use chdef to remove the node from the group "fip_defective".
      Note that when running xCAT "chvm", you should make sure that the node is in "power off" status. You can use "rpower node1 state" to check the node status.

~~~~

      lsvm   logincec3n1 >/tmp/logincec3n1.info
      edit /tmp/logincec3n1.info .. Make updates for octant information, and save file
      cat  /tmp/logincec3n1.info | chvm  logincec3n1.info
      lsvm  logincec3n1

~~~~

    (2) Boot the node. Make sure the login node environments (ssh, HPC) are working properly.

~~~~

      rnetboot logincec3n1
      ssh root@logincec3n1

~~~~

    (3) Once the admin has validated that the P775 login node is running properly, they can schedule the appropriate time to have the users start using the login node.


#### Service node scenario


    (1) The admin can use lsvm to check the hardware resource of the compute node, assign the IO to the service node, and use chdef to remove the node from the group "fip_defective".
      Note that when running xCAT "chvm", you should make sure that the node is in "power off" status. You can use "rpower node1 state" to check the node status.

~~~~

      lsvm   xcatsn1 >/tmp/xcatsn1.info
      edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
      cat  /tmp/xcatsn1.info | chvm  xcatsn
      lsvm  xcatsn1

~~~~

    (2) Boot the node, make sure the service node environments (ssh, HPC) are working properly.

~~~~

      lsdef xcatsn1       (check all install and SN  attributes)
      rnetboot xcatsn1    (execute network boot to reinstall xcatsn1 on cec2)
      ssh root@xcatsn1   (try to login and validate OS and xCAT commands)

~~~~

    (3) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to have the selected compute nodes move from the backup xCAT SN. If the xCAT SN
    was also a LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the diskless compute nodes working with the rebuilt xcatsn1. The P775
    admin should check that bad FIP node "fipcec2n1" used for xCAT SN  and now defected is not referenced "cec2nodes" node group, and in the LoadL configuration. The admin can then reinstate all the
    good compute nodes in cec1 and cec2 into the LL configuration as good resources .

~~~~

      mkdsklsnode cec1nodes,cec2nodes
      rnetboot  cec1nodes,cec2nodes
      llctl -h  cec1nodes,cec2nodes resume

~~~~



#### GPFS I/O node scenario


    (1) If the node is a GPFS I/O node, you need to boot the node first.

~~~~

        rpower cn1 on

~~~~

    (2) And the admin can use lsvm to check the hardware resource of the GPFS I/O node, use chdef to remove the node from the group "fip_defective".

~~~~

        lsvm cn1

~~~~

    (3) Admin setup a new GPFS I/O node in the new GPFS I/O node Iocec9n1 follow the document
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]


### Frame Down Recovery Procedure ( Non Concurrency )




    If the P775 frame brought down supports an xCAT service node (SN), you need to bring down the compute nodes being
    served by the xCAT SN. The admin can reference the xCAT SN recovery scenario that is listed in this document if they
    want to execute a fail over the backup xCAT SN.

    If the P775 frame brought down supports a GPFS I/O server node, the P775 admin should reference the GPFS service manuals
    to properly fail over the GPFS environment.


    If the P775 frame brought down only supports compute nodes, the P775 admin can make a decision to temporarily remove
    the compute nodes from the LoadLeveler resource group and run applications without the compute nodes brought down.



When the frame is in a clean state, the admin should make sure that the hardware connections are properly made available for the P775 CECs with mkhwconn/lshwconn for both the lpar/fnm tool type on the frame. The admin should execute xCAT command "lsslp" to see if there are any updates for the the CECs that are located in the frame, and use "chdef" to update any attributes. The P775 admin may need to execute command "chnwsvrconfig" to make sure CNM data is properly loaded in the P775 CEC. The P775 admin may also want to check to see if the P775 CEC requires new GFW firmware loaded while the CECs are powered off. The P775 admin can now power up the P775 CECs and then bring up the xCAT SN, GPFS I/O Server, and all the remaining compute LPARs on the frame. The admin can now allocate all the compute LPARs back into the LoadL environment.

    (1) Admin notices that only one BPA is currently active on frame1 and contacts IBM Service indicating that there is an issue
        with BPCH. IBM service checks SFP failures on HMC, and it indicates that BPA Side B is failing and needs to be replaced.
        The admin schedules the down time with IBM service and cluster users.
    (2) Admin schedules the down time for all LPARs on the frame. This requires all compute node LPARs to be drained from LoadL,
        and any compute nodes in the bad frame can not be scheduled for applications.
        If there is a GPFS I/O server node affected, the admin will want to shutdown all xCAT CNs served by GPFS I/O server, OR
        reference the GPFS documentation to allow a different GPFS server support the compute nodes.
        If there is an xCAT SN affected on the failed frame, the admin will want to shutdown all xCAT CNs served by xCAT SN, OR
        execute a manual xCAT SN fail over using xCAT commands "snmove" to have compute nodes use the backup xCAT SN. These tasks
        are defined in the Hierarchical Cluster documentation in section "Using a backup service node".
[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]
    (3) Drain any compute notes found on frame1 and remove compute nodes from the LL resource group. Admin shuts down all LPARs
        using rpower with node group "f1nodes", with other I/O server nodes,then power off all CECs in frame1 node group "f1cecs".

~~~~

        ll command to drain compute nodes
        rpower f1nodes off
        rpower xcatsn1 off
        rpower f1cecs  off

~~~~

    (4) PE Rep will do red switch to frame1 where the BPCH BPA side B is replaced and validates new BPA part is working in frame1.
        The IBM PE service team specifies any new parts that were replaced to the P775 admin.
    (5) The admin checks the current state of frame1 running rpower and lsslp commands. The rpower should note that frame1
        is now in rack_standby which means it is in a low power state where no CECs are powered on. The lsslp command provides
        hardware discovery information about VPD, and network information. Since the BPA was replaced, it will contain a new
        etherent MAC address for BPCH side B BPAs. You should also note that the BPA IPs is now referencing a new dynamic IP.

~~~~

        rpower frame1 state   (will  note "Both BPAs at rack standby"
        lsslp frame1 -m -z    (will proved stanza output for frame1 and related BPAs)

~~~~

        ** Compare lsslp output to the current frame1 BPA node objects, and note any differences **
    (6) Since the BPA  has a different MAC and dynamic IPs, we need to update frame BPA side B node objects attributes "mac" and
        "otherinterfaces" in the xCAT DB. We then need to update the DHCP server on the xCAT EMS to reference the new MAC address
        working with updated BPA node objects. After DHCP is updated, we now can execute an update to the replaced BPA using the
        "rspconfig" command to contain the same "permanent" BPA IPs, and update related passwords used by frame1.

~~~~

         chdef  f1BPAB0 mac=<new lsslp mac> otherinterfaces=<lsslp dynamic IP>  ** keep the ip attribute as permanent BPA IP)


         chdef  f1BPAB1 mac=<new lsslp mac> otherinterfaces=<lsslp dynamic IP>
         makedhcp  frame1    (this will update the DHCP server for changed BPA IPs)
         rspconfig frame1 --resetnet  (this will update BPA IPs to reference BPA permanent IPs)

~~~~

    (7) The admin should check that there were no other updates to the Frame and BPA VPD information. If you note differences,
        make sure that you update the frame1 or BPA node object using the "chdef" command. This will update changes to the "ppc"
        table in the xCAT data base. The admin should execute the "rspconfig" command check that the frame number is correct.
        If it is not, then  rspconfig  can be used to update the frame number. The rspconfig command is also used to update
        the passwords used for FSP  userids HMC, admin, and general.

~~~~

          rspconfig frame1  frame    (provides the listed frame number for BPAs)
          rspconfig frame1  frame=1  (changes the frame number of frame1 to be 1)

~~~~

    (8) The admin should validate the Power code levels of the Frame  with the "rinv" command. This is a good opputunity to update
        new firmware levels for the frame1 using the "rflash" command.

~~~~

         rinv  frame1  firm
         rflash frame1 -p  <GFW location on EMS>  -activate disruptive

~~~~

    (9) The admin now can bring the frame out of rack standby (low power) state by using the "rpower" command. The admin should sync
        in with the IBM Service PE, to check out the rack environmental settings working with "rvitals" command. The IBM PE may need
        to validate that the frame1 is in a good working state.

~~~~

         rpower frame1 exit_rackstandby  (reboots the BPA which may lose connection temporarily,and brings out of low power)
         rpower frame1 state         (after a few minutes, look for BPA state  "Both BPAs at standby"
         rvitals  frame1 all       (provide rack data for admin and IBM PE)

~~~~

         **  we should leave the frame 1 cecs in a power off state at this time  **
    (10)The admin will now make the proper HW connections from the xCAT EMS  and the frame1 BPAs and CECs (FSPs) by executing
        the "mkhwconn" command for both the lpar (default) and fnm tool types. You validate that the HW connection by using the

~~~~

        "lshwconn" which will indicate "Line UP" if the connections are good.
         mkhwconn frame1  -t        (make connections to frame1 BPAs and CECs for xCAT EMS)
         mkhwconn frame1  -t -T fnm   (make connections to frame1 BPAs and CECs from xCAT EMS for CNM)
         lshwconn frame1           (validates line up or errors for xCAT lpar tool type)
         lshwconn frame1  -T fnm   (validates line up or error for CNM fnm tool type)

~~~~

    (11)As we did with the frame, the admin should validate the LIC firmware levels for the frame 1 CECs. The admin may want to
        update new firmware levels for the frame1 CECs using the "rflash" command with cec node group "f1cecs".

~~~~

         rinv  f1cecs  firm
         rflash f1cecs -p  <GFW location on EMS>  -activate disruptive

~~~~

    (12)The admin should check and see if the CNM environment is properly set on the frame and CECs. If not, then admin needs to
        execute the CNM "chnwsvrconfig" command to make sure CNM Master ID data is loaded in the P775 CECs.
         /opt/isnm/cnm/bin/lsnwloc                 (checks for all active CNM connections)
         /opt/isnm/cnm/bin/chnwsvrconfig -f 1 -c 3   (configures cec 1 in frame 1 with Master ID data)
         ** You should execute load or Master ID  for cages 3-14 (CECs 1-12) in frame
    (13)The admin should now power up  all the frame1 CECs, then we need to activate the xCAT SN LPAR to be in a working state.
        The admin may also need to bring up the GPFS I/O server node referencing the GPFS documentation.

~~~~

         rpower f1cecs  onstandby
         rpower xcatsn1 on

~~~~

         ** Admin should check to make sure that xCAT SN is in a good working state.
    (14)The admin can then bring up the xCAT compute nodes after the xCAT SN and GPFS I/O servers are in a working state.
         After the nodes are up in a working state, you may now be able to schedule these nodes to LoadL pool.

~~~~

         rbootseq f1nodes hfi
         ll commands to setup compute nodes in LoadL pools

~~~~



### BPA Down Recovery Procedure


Before replacing the BPCH, admin should first determine the IP address of the defective BPCH, then release the IP address (DHCP lease) of the BPCH and verify the IP address has been released.

     During the process of replacing a defective BPC-H on a P775 frame,
     the IBM Service Representative will ask the xCAT administrator
     to run commands on the EMS to maintain management of the frame
     and its hardware components.

     If you have not recently archived your xcat database, do so now:

~~~~

     /opt/xcat/sbin/dumpxCATdb  -p <archive directory>

~~~~


    (1) Determine the frame name and side where the IBM Service Representative
     will be replacing the BPC-H. In this example, we are replacing the B-side
     BPCH for frame62.

     If there is redundant connectivity, there will be four BPA connections which
     can be view in the xcat database with the command:


~~~~

     /tmp/BPCH>  lsdef -z -S bpa -w parent=frame62

~~~~


     You will notice either two objects with side attributes, A-0 and B-0
     or four objects with side attributes A-0, A-1, B-0 and B-1.

     Save the current IP information for the frame and side for reference later.


~~~~

     /tmp/BPCH>  lsdef -z -S bpa -w parent=frame62 -w side=B-0 > frame62.B-0.bpa
     /tmp/BPCH> cat frame62.B-0.bpa
     # <xCAT data object stanza file>

     40.62.0.2:
         objtype=node
         groups=bpa,all
         hcp=40.62.0.2
         hidden=1
         hwtype=bpa
         id=62
         ip=40.62.0.2
         mac=00:1a:64:54:ef:1a
         mgt=bpa
         mtm=78AC-100
         nodetype=ppc
         otherinterfaces=40.62.0.2
         parent=frame62
         serial=992005X
         side=B-0

~~~~


     If there is redundant connections to your frames, there will also be a B-1 side:


~~~~

     /tmp/BPCH> lsdef -z -S bpa -w parent=frame62 -w side=B-1 > B1.out
     /tmp/BPCH> cat B1.out
     # <xCAT data object stanza file>

     41.62.0.2:
         objtype=node
         groups=bpa,all
         hcp=41.62.0.2
         hidden=1
         hwtype=bpa
         id=62
         ip=41.62.0.2
         mac=00:1a:64:54:ef:1b
         mgt=bpa
         mtm=78AC-100
         nodetype=ppc
         otherinterfaces=41.62.0.2
         parent=frame62
         serial=992005X
         side=B-1

~~~~


     (2)After the power is removed to the BPC-H, the xCAT administrator will be asked to release the IP address for both sides:

     Release the DHCP allocated IP address on Linux or AIX:

~~~~

       /tmp/BPCH> makedhcp -d <bpa ip address side B-0>
       /tmp/BPCH> makedhcp -d <bpa ip address side B-1>

~~~~


     Verify release of IP address on Linux:

~~~~

       /tmp/BPCH> service dhcpd restart

~~~~

     Verify the IP addresses are released, grep for each IP address in /var/lib/dhcpd/dhcpd.leases
     and verify there are no entries for the IP addresses in the lease file.


       Verify release of IP address on AIX:
       Check to see it the addresses have been freed:

~~~~

         dadmin -s | grep <bpa ip address>

        40.62.0.2     Free
       /tmp/BPCH> dadmin -s | grep 41.62.0.2
        41.62.0.2     Free

       /tmp/BPCH> dadmin -s | grep 40.62.0.2

~~~~




      At this point power is removed and the IP address is released.

      (3) Verify the state of the frame only shows the active side.

~~~~

       /tmp/BPCH>  lsslp frame62 -s FRAME -m
       device  type-model  serial-number  side  ip-addresses  hostname
       BPA     78AC-100    992005X        A-0   40.62.0.1     40.62.0.1
       BPA     78AC-100    992005X        A-1   41.62.0.1     41.62.0.1
       FRAME   78AC-100    992005X                            frame62

~~~~


     Indicate to the IBM Service Representative the IP address is released
     and the procedure can continue.

     **AFTER POWER IS RESTORED, ENTER THE NEW FRU MAC ADDRESS INTO THE DATABASE ON THE EMS**

     After IBM representative restores power to the BPR, there will be
     a prompt to update the MAC address into the database on the EMS.


     (4) It will take several minutes for the new BPC-H to request an
     IP address. Run the following command until you see information
     on the side that was replaced:


~~~~

     [root@c250mgrs35 B-side]# lsslp frame62 -s FRAME -m
     device  type-model  serial-number  side  ip-addresses  hostname
     BPA     78AC-100    992005X        A-0   40.62.0.1     40.62.0.1
     BPA     78AC-100    992005X        B-0   40.1.0.2      40.62.0.2
     BPA     78AC-100    992005X        A-1   41.62.0.1     41.62.0.1
     BPA     78AC-100    992005X        B-1   41.1.0.2      41.62.0.2
     FRAME   78AC-100    992005X                            frame62

~~~~


     You can either update your exising "bpa" stanzas, or create new
     stanza's for the entire frame.

     If you are unsure what course to take, compare the following
     information.

     Gather the actual frame information:

~~~~

     lsslp frame62 -s FRAME -m -z > /tmp/lsslp.frame62.z

~~~~


     Dump the xcat database information:

~~~~

     > lsdef -S bpa -w parent=parent62 -z > /tmp/lsdef.frame62.z

~~~~


     Compare stanzas, for instance:

~~~~

     # <xCAT data object stanza file>

     40.62.0.2:
         objtype=node
         groups=bpa,all
         hcp=40.62.0.2
         hidden=1
         hwtype=bpa
         id=62
         ip=40.62.0.2
         mac=00:1a:64:54:ef:1a
         mgt=bpa
         mtm=78AC-100
         nodetype=ppc
         otherinterfaces=40.62.0.2
         parent=frame62
         serial=992005X
         side=B-0

     40.62.0.2:
             objtype=node
             hcp=40.62.0.2
             nodetype=ppc
             mtm=78AC-100
             serial=992005X
             side=B-0
             ip=40.1.0.2
             groups=bpa,all
             mgt=bpa
             id=0
             parent=frame62
             mac=00:1a:64:54:ef:1a
             hidden=1
             otherinterfaces=40.1.0.2
             hwtype=bpa

~~~~



     It is easier if you can use the actual information to update xcat.
     This can simply be done by running:

~~~~

      > lsslp frame62 -s FRAME -m -z -w

~~~~


     (5)If the xCAT information is customized, you will need to
     update the "mac" and "otherinterfaces" attributes. This is
     done by taking the actual attributes from lsslp and updating
     them in the xCAT database:

~~~~

      /tmp/BPCH> chdef 40.62.0.2 mac=00:1a:64:54:ef:1a otherinterfaces=40.1.0.2
      /tmp/BPCH> chdef 41.62.0.2 mac=00:1a:64:54:ef:1b otherinterfaces=41.1.0.2

~~~~



     (6) Remake the DHCP entries for the frame with the mac address:

~~~~

          makedhcp frame62

~~~~



     (7) Reset the BPA IP information to the desired settings:

~~~~

     /tmp/BPCH> rspconfig 41.62.0.2,40.62.0.2 --resetnet

~~~~


     Start to reset network..

     Reset network failed nodes:

     Reset network succeed nodes:
     41.62.0.2,40.62.0.2

     Reset network finished.

     This will take several minutes to complete. You can verify
     the update has completed by pinging the new IP addresses.


~~~~


     /tmp/BPCH> lsslp frame62 -s FRAME -m
     device  type-model  serial-number  side  ip-addresses  hostname
     BPA     78AC-100    992005X        A-0   40.62.0.1     40.62.0.1
     BPA     78AC-100    992005X        B-0   40.62.0.2     40.62.0.2
     BPA     78AC-100    992005X        A-1   41.62.0.1     41.62.0.1
     BPA     78AC-100    992005X        B-1   41.62.0.2     41.62.0.2
     FRAME   78AC-100    992005X                            frame62

     (8) Verify the hardware connections are up:
     [root@c250mgrs35 B-side]# lshwconn frame62
     frame62: side=a,ipadd=40.62.0.1,alt_ipadd=41.62.0.1,state=LINE UP
     frame62: side=b,ipadd=40.62.0.2,alt_ipadd=41.62.0.2,state=LINE UP

~~~~


     (9) At this point inform the IBM Service representative to continue
     the replace procedure.

     (10) When the IBM Service Representative has completed the procedure,
     verify the firmware on both sides is the same.

~~~~

     rinv frame62 firm
     frame62: Release Level  : 02AP730
     frame62: Active Level   : 065
     frame62: Installed Level: 065
     frame62: Accepted Level : 054
     frame62: Release Level A: 02AP730
     frame62: Level A        : 065
     frame62: Current Power on side A: temp
     frame62: Release Level B: 02AP730
     frame62: Level B        : 065
     frame62: Current Power on side B: temp

~~~~

     If there is a difference between the firmware level on each side, follow the procedure for updating the frame firmware.


### Frame Low Power Recovery Procedure




~~~~

   rpower frame1 state         (Look for BPA state  "Both BPAs at standby")
    rvitals  frame1 all       (provides rack data for admin and IBM PE)
    renergy f1cecs  CPUspeed       (provided CPU speed data for each cec in frame 1)

~~~~



### CEC Recovery Procedure



    If the P775 CEC brought down supports an xCAT service node (SN), you need to bring down the compute nodes being served
    by the xCAT SN. The admin can reference the xCAT SN recovery scenario that is listed in this document if they want to
    execute a xCAT SN fail over to the backup xCAT SN.


    If the P775 CEC brought down supports a GPFS I/O server node, the P775 admin should reference the GPFS service manuals
    to properly fail over the GPFS environment.


    If the P775 CEC brought down only supports compute nodes, the P775 admin can make a decision to temporarily remove the
    compute nodes from the LoadLeveler resource group and run applications without the compute nodes brought down.



When the cec is in a clean state, the admin should make sure that the hardware connections are properly made available for the P775 CEC with mkhwconn/lshwconn for the lpar/fnm tool type. The P775 admin may need to execute command "chnwsvrconfig" to make sure CNM data is properly loaded in the CEC. The admin should execute the "renergy" command to the cec, and make sure the CEC environmental data is set properly. The admin should validate the CEC assigned I/O resources working with "lsvm" and if changes are required work with "chvm" command. The P775 admin can now power up the P775 CEC, and then bring up the xCAT SN, GPFS I/O Server, and compute LPARs on the cec. The admin can now allocate all the compute LPARs back into the LoadL environment.




    (1) Admin notices that only one FSP is currently active on cec1 and contacts IBM Service indicating that there is an issue
        with FSP2. IBM service checks SFP failures on HMC, and it indicates that a FSP2 is failing and needs to be replaced.
        The admin schedules the down time with IBM service and cluster users.
    (2) Admin schedules the down time for all LPARs on the cec1. This requires all compute node LPARs to be drained from LoadL,
        and any compute nodes in the bad cec can not be scheduled for applications.
        If there is a GPFS I/O server node affected, the admin will want to shutdown all xCAT CNs served by GPFS I/O server, OR
        reference the GPFS documentation to allow a different GPFS server support the compute nodes.
        If there is an xCAT SN affected on the failed cec, the admin will want to shutdown all xCAT CNs served by xCAT SN, OR
        execute a manual xCAT SN fail over using xCAT commands "snmove" to have compute nodes use the backup xCAT SN. These tasks
        are defined in the Hierarchical Cluster documentation in section "Using a backup service node".
[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster]
    (3) Drain any compute notes found on cec1 and remove compute nodes from the LL resource group. Admin shuts down all LPARs
        using rpower with node group "cec1nodes", then take down other I/O server nodes,then power off all cec1.

~~~~

        llctl -h cec1nodes drain
        rpower cec1nodes off
        rpower xcatsn1 off
        rpower cec1  off

~~~~

    (4) PE Rep will execute debug where it is noted that the FSP is replaced and validates new FSP part is working in cec1.
        The IBM PE service team specifies any new parts that were replaced to the P775 admin.
    (5) The admin checks the current state of cec1 running rpower and lsslp commands. The rpower should note that cec1
        is now in power off state. If replacing the FSP on the cec, the admin should remove the hardware connection to the cec
        from the xCAT EMS. The lsslp command provides hardware discovery information about VPD, and network information.
        Since the FSP was replaced, it will contain a new ethernet MAC address for FSPs. You should also note that the FSP IPs
        is now referencing a new dynamic IP.

~~~~

        rpower cec1 state   (will note power off)
        rmhwconn cec1       (remove HW connection for cec1)
        lsslp cec1 -m -z    (will proved stanza output for cec1 and related FSP)

~~~~

        ** Compare lsslp output to the current cec1 FSP node objects, and note any differences **
    (6) Since the FSP has a different MAC and dynamic IPs, we need to update cec1 FSP node objects attributes "mac" and
        "otherinterfaces" in the xCAT DB. We then need to update the DHCP server on the xCAT EMS to reference the new MAC address
        working with updated FSP node objects. After DHCP is updated, we now can execute an update to the replaced FSP using the
        "rspconfig" command to contain the same "permanent" FSP IPs, and update related passwords used by cec1.

~~~~

         chdef  f1c1fsp2a mac=<new lsslp mac> otherinterfaces=<lsslp dynamic IP>  ** keep the ip attribute as permanent FSP IP)

~~~~


~~~~

         chdef  f1c1fsp2b mac=<new lsslp mac> otherinterfaces=<lsslp dynamic IP>
         makedhcp  cec1    (this will update the DHCP server for changed FSP IPs)
         rspconfig cec1 --resetnet  (this will update FSP IPs to reference FSP permanent IPs)
         lsslp cec1  -m     (keep checking with lsslp to see when permanent IPs are active on the FSP)
         rspconfig cec1  <id>_passwd=,<your pw>  (update passwords for  HMC, admin, general)

~~~~

    (7) The admin should check that there were no other updates to the CEC VPD information. If you note differences,
        make sure that you update the cec1 or FSP node object using the "chdef" command. This will update changes to the "ppc"
        table in the xCAT data base.
    (8) The admin will now make the proper HW connections from the xCAT EMS to the cec1 FSPs by executing
        the "mkhwconn" command for both the lpar (default) and fnm tool types. You validate that the HW connection by using the

~~~~

        "lshwconn" which will indicate "Line UP" if the connections are good.
         mkhwconn cec1  -t        (make connections to CECs for xCAT EMS)
         mkhwconn cec1  -t -T fnm   (make connections to CECs from xCAT EMS for CNM)
         lshwconn cec1           (validates line up or errors for xCAT lpar tool type)
         lshwconn cec1  -T fnm   (validates line up or error for CNM fnm tool type)

~~~~

(9) The admin should validate the lic firmware levels of the cec with the "rinv" command. If the admin needs to update   new firmware levels for the cec1 using the "rflash" command.

~~~~
         rinv  cec1  firm
         rflash cec1 -p  <GFW location on EMS>  -activate disruptive
~~~~

(10)The admin should check and see if the CNM environment is properly set on the cec1. If not, then admin needs to  execute the CNM "chnwsvrconfig" command to make sure CNM Master ID data is loaded in the cec1.

~~~~
         /opt/isnm/cnm/bin/lsnwloc                 (checks for all active CNM connections)
         /opt/isnm/cnm/bin/chnwsvrconfig -f 1 -c 3   (configures cec1 in frame 1 with Master ID data)
~~~~

(11)The admin powers up cec1 to standby so resources can be seen. He executes lsvm cec1 to note octant resources. If changes  are needed, admin executes lsvm on selected node (xcatsn1) to produce an output file, then updates file to represent proper  I/O setting. Admin then executed inputs the file working with chvm command.

~~~~

         rpower  cec1 onstandby
         lsvm    cec1
         lsvm   xcatsn1 >/tmp/xcatsn1.info
         edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
         cat  /tmp/xcatsn1.info | chvm  xcatsn
         lsvm  xcatsn1

~~~~

    (12)The admin should power the CEC on and execute the renergy command to list and change the cec1 environmental values.

~~~~

         rpower cec1 on
         renergy  cec1 all    (this will list various CEC power and CPU settings)

~~~~

    (13)The admin should now activate the xCAT SN LPAR to be in a working state.
        The admin may also need to bring up the GPFS I/O server node referencing the GPFS documentation.
         rpower xcatsn1 on
         ** Admin should check to make sure that xCAT SN is in a good working state.
    (14)The admin can then bring up the xCAT compute nodes after the xCAT SN and GPFS I/O servers are in a working state.
         After the nodes are up in a working state, you may now be able to schedule these nodes to LoadL pool.

~~~~

         rbootseq cec1nodes hfi
         ll commands to setup compute nodes in LoadL pools


~~~~





### PCI Resource Recovery


  * If the PCI resource is used to connect to a p775 disk enclosure, admin should go back to the hardware service table and look for that resource

among the DE FRU Types and follow that procedure. Reference GPFS document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf

  * If an Ethernet card or SAS card attached to a disk enclosure is used by a Service Node, admin need to recover service node using service node recovery procedure. Admin should take activities reference the section of Service Node recovering.
  * If this PCI resource is an Ethernet card used by a login node, the login node will no longer be accessible. Admin should take activities reference the section of Login Node Recovery Procedure.
  * If the PCI resource is used to connect to a disk enclosure other than a p775 disk enclosure and it is required by the filesystem, follow similar procedures as for the p775 disk enclosure. Typically these will be SAS or Fibre Channel cards. Go back to the hardware service table and look for

that resource among the DE FRU Types and follow that procedure. Reference GPFS document http://publib.boulder.ibm.com/epubs/pdf/a7604134.pdf

  * If this is some other sort of PCI resource, consider the following:

o How do you test to be sure that the resource is visible to the operating system instance (LPAR) that needs it? o How do you test to be sure that the resource is fully functional and providing the intended function? o How is function restored to this resource if there was a failover to a redundant resource during the preparations or the service action? Is it automatic? Is it manual? o Consider looking over some of the procedures for other PCI resources for example recovery procedures.

### Compute Node Recovery Procedure


    (1) If the node is a compute node, you need to boot the node first.

~~~~

         rpower cn1 on

~~~~

    (2) And the admin can use lsvm to check the hardware resource of the compute node, use chdef to remove the node from the group "fip_defective".

~~~~

         lsvm cn1

~~~~

    (3) Then the admin could make compute node to be included in the LoadL resource pool. So that the node can be assigned LoadL job again.

~~~~

         llctl -h  cec1nodes resume

~~~~



### Service Node Recovery Procedure

*  If the hardware failure is about ethernet or DCCA, admin should implement the procedure of CEC Config Recovery Procedure. The service node can be rebuild in the same CEC by following the steps below:
(1) Admin powers up cec1 to standby so resources can be seen. He executes lsvm cec1 to note octant resources. If changes are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
Admin then executed inputs the file working with chvm command.

~~~~

  rpower  cec1 onstandby
  lsvm    cec1
  The steps below(lsvm, chvm) are only needed if the two nodes are in different CEC.
  lsvm  xcatsn1

~~~~

(2) Admin executes "getmacs"  command to retrieve the new MAC address of the new ethernet adapter. Make sure this MAC address  is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC interface if
       working with AIX cluster.

~~~~
  getmacs  xcatsn1 -D
  lsdef xcatsn1 -i mac
  xcat2nim xcatsn1 -f  (AIX only)

~~~~

(3) Since the disk subsystem was not affected, there is a good chance that you should be able to power up the xCAT SN and other  compute  node octants located on the cec1. The admin should do a thorough checkout making sure all xCAT xCAT SN  environments (ssh, DB2, and installation) are working properly.  It is a good test to execute xCAT updatenode command against the xCAT SN.  If the xCAT SN is not working properly, the admin may want to do a reinstall on the xCAT SN.

~~~~
   rpower xcatsn1  on
   ssh root@xcatsn1   (try to login and validate OS and xCAT commands)
   updatenode  xcatsn1

~~~~

(4) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute
       manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN.  If the xCAT SN was also a
       LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the
       diskless compute nodes working with the rebuilt "xcatsn1". The P775 admin should check that bad FIP node "fipcec1n5" used f
       or xCAT SN  and now defected is not referenced in "cec1nodes" xCAT node group, and in the LoadL configuration.
       The admin can then reinstate all the good compute nodes in cec1 into the LL configuration as good resources.

~~~~

         mkdsklsnode cec1nodes
         rnetboot  cec1nodes
         llctl -h  cec1nodes resume


~~~~


    *  If the hardware failure is about  disk action, , admin should implement the procedure of CEC Config Recovery Procedure. The service node can be rebuild in the backup CEC by following the steps
    below with the rebuild of the service node image:
(1) Admin powers up cec1 and cec2 so resources can be seen. He executes lsvm cec2 to note octant resources. If changes
       are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
       Admin then executed inputs the file working with chvm command.

~~~~

        rpower  cec1,cec2 on
        lsvm    cec2
        lsvm   xcatsn1 >/tmp/xcatsn1.info
        edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
        cat  /tmp/xcatsn1.info | chvm  xcatsn
        lsvm  xcatsn1

~~~~

(2) Admin executes "getmacs"  command to validate that proper MAC address of the ethernet adapter is found. Make sure this  MAC address is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC  interface if working with AIX cluster.

~~~~

         getmacs  xcatsn1 -D
         lsdef xcatsn1 -i mac
         xcat2nim xcatsn1 -f  (AIX only)

~~~~

(3) Since the disk subsystem was affected, we will need to reinstall the xCAT SN xcatsn1 on the new disk. The admin will need to validate all of the service node and installation attributes are properly defined. The admin executes a diskful installation on the xCAT SN. Please reference the proper xCAT SN Hierarchical Cluster documentation.The admin should do a thorough checkout making sure all xCAT xCAT SN environments (ssh, DB2, and installation) are working properly after the xCAT SN installation.

~~~~

   lsdef xcatsn1       (check all install and SN  attributes)
   rnetboot xcatsn1    (execute network boot to reinstall xcatsn1 on cec2)
   ssh root@xcatsn1   (try to login and validate OS and xCAT commands)

~~~~

(4) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN. If the xCAT SN was also a LoadL manager server, make sure that LoadL is properly working on the new xCAT SN. The admin should plan to reinstall the diskless compute nodes working with the rebuilt xcatsn1. The P775 admin should check that bad FIP node "fipcec2n1" used for xCAT SN  and now defected is not referenced "cec2nodes" node group, and in the LoadL configuration. The admin can then reinstate all the good compute nodes in cec1 and cec2 into the LL configuration as good resources .

~~~~

         mkdsklsnode cec1nodes,cec2nodes
         rnetboot  cec1nodes,cec2nodes
         llctl -h  cec1nodes,cec2nodes resume

~~~~



### Storage Node Recovery Procedure


    *  For rebuilding a new GPFS I/O node, admin should use xCAT command rpower on. Then use command lsvm to check the hardware information.
    (1) Admin executes deploy the OS for the note octant first.

~~~~

        rpower Iocec9n1 on

~~~~

    (2) Admin executes lsvm Iocec9n1 to note octant resources.

~~~~

       lsvm    Iocec9n1

~~~~

    (3) Admin setup a new GPFS I/O node in the new GPFS I/O node Iocec9n1 follow the document
[Setting_up_GPFS_in_a_Statelite_or_Stateless_Cluster]
[Setting_up_GPFS_in_a_Stateful_Cluster]


### Login Node Recovery Procedure


    *  For rebuilding a new login node, admin should use xCAT command rpower on. Then use command lsvm to check the hardware information.
    (1) Admin executes deploy the OS for the note octant first.

~~~~

         rpower logincec3n1 on

~~~~

    (2) Admin executes lsvm cec3 to note octant resources. If changes are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
       Admin then executed inputs the file working with chvm command.

~~~~

        lsvm    cec3
        lsvm    logincec3n1
        The steps below(lsvm, chvm) are only needed if the two nodes are in different CEC.
        lsvm   logincec3n1 >/tmp/logincec3n1.info
        edit /tmp/logincec3n1.info .. Make updates for octant information, and save file
        cat  /tmp/logincec3n1.info | chvm  logincec3n1.info
        lsvm  logincec3n1

~~~~

    (3) Admin executes "getmacs"  command to retrieve the new HFI MAC address of the new HFI adapter. Make sure this MAC address is placed in the logincec3n1 node object. The admin will want to double
    check   all the installation settings are properly set, and then recreate logincec3n1 on the xCAT SN to reflect new HFI MAC and ethernet for the node installation.

~~~~

         getmacs  logincec3n1
         lsdef logincec3n1
         mkdsklsnode -f logincec3n1  (For AIX)
         nodeset logincec3n1 netboot (For Linux)

~~~~

    (4) The admin should execute diskless node install for the P775 login node using the new octant. Make sure the login node environments (ssh, HPC) are working properly.

~~~~

          rnetboot logincec3n1
          ssh root@logincec3n1   (try to login and validate OS and xCAT command)

~~~~

    (5) Once the admin has validated that the P775 login node is running properly, they can schedule the appropriate time to have the users start using the login node.


### Other Node Type Recovery Procedure

xCAT only support the node types that are mentioned before, if there is another node type outside of the base node types, correlate it as best the admin can to one of the base types and perform similar actions. Otherwise, admin must develop your own procedure to protect the function of that node type during the service operation.

### Swapping node images


    (1) Admin use xCAT command to specify the image to the node node1.
        For Linux, admin should excute nodeset

~~~~

          nodeset node1 install

~~~~

        For AIX, admin should excute nimnodeset to swap the node image to a existed image:Imagename.

~~~~

          nimnodeset -i Imagename node1

~~~~

    (2) Admin use xCAT command to reinstall node1.

~~~~

          rpower node1 off
          rpower onde1 on

~~~~



### VPD card replacement recovery procedure



All other CEC drawers in the system can remain powered on. After a service action, the admin should use xCAT command to RE-IPL the CEC.

Admin should follow the procedure of CEC Recovery Procedure.

### System VPD Recovery procedure


    On AIX, admin executes chnwm to restart the ISNM:

~~~~

     chnwm -d
     chnwm -a

~~~~



    On Linux, admin should excute:

~~~~

     service cnmd restart

~~~~



### Verifying Processor Speeds


    Admin checks processor speeds for each node in the CEC drawer and store them

~~~~

        renergy cec1nodes  CPUspeed       (provide CPU speed data for each node in CEC1)

~~~~



### Verify D-link Repair


  * If the service action required a repair in a CEC drawer, first perform CEC Recovery Procedure.
  * Grep on the repaired D-link. Be sure that it is UP_OPERATIONAL.
  * Assure that there are no miswires.
  * Verify that no D-links attached to that CEC drawer or neighboring CEC drawers were accidently brought down.

    (1) Admin executes lsnwlinkinfo to grep on the state of the repaired D-link.

~~~~

        $ ./lsnwlinkinfo -s 0 -d 0 -t 0
        FR001-CG01-SN000-DR0-HB0-LL0 Status: DOWN_POWEROFF
        ExpNbr: FR001-CG01-SN000-DR0-HB3-LL0 ActualNbr: FR001-CG01-
        SN000- DR0-HB3-LL0
        FR001-CG01-SN000-DR0-HB0-LL1 Status: DOWN_POWEROFF
        ExpNbr: FR001-CG01-SN000-DR0-HB5-LL0 ActualNbr: FR001-CG01-
        SN000- DR0-HB5-LL0
        FR001-CG01-SN000-DR0-HB0-LL2 Status: DOWN_POWEROFF
        ExpNbr: FR001-CG01-SN000-DR0-HB3-LL2 ActualNbr: FR001-CG01-
        SN000- DR0-HB3-LL2
        FR001-CG01-SN000-DR0-HB0-LL3 Status: DOWN_POWEROFF
        ExpNbr: FR001-CG01-SN000-DR0-HB4-LL0 ActualNbr: FR001-CG01-
        SN000- DR0-HB4-LL0
        :
        .
        FR001-CG01-SN000-DR0-HB0-LR1 Status: DOWN_POWEROFF
        ExpNbr: : FR001-CG02-SN000-DR1-HB1-LR0 ActualNbr: FR001-CG02-
        SN000- DR1-HB1-LR0
        FR001-CG01-SN000-DR0-HB0-LR2 Status: DOWN_POWEROFF
        ExpNbr: : FR001-CG03-SN000-DR2-HB1-LR0 ActualNbr: FR001-CG03-
        SN000- DR2-HB1-LR0

~~~~

    (2) Admin executes lsnwmiswire to assure that there are no miswires

~~~~

        $ ./lsnwmiswire -s 0
        Loc: FR001-CG01-SN000-DR0-HB0-LR00 ExpNbr: FR001-CG02-SN000-DR1-
        HB0- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB0-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR01 ExpNbr: FR001-CG02-SN000-DR1-
        HB1- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB1-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR02 ExpNbr: FR001-CG02-SN000-DR1-
        HB2- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB2-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR03 ExpNbr: FR001-CG02-SN000-DR1-
        HB3- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB3-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR04 ExpNbr: FR001-CG02-SN000-DR1-
        HB4- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB4-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR05 ExpNbr: FR001-CG02-SN000-DR1-
        HB5- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB5-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR06 ExpNbr: FR001-CG02-SN000-DR1-
        HB6- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB6-LR00
        Loc: FR001-CG01-SN000-DR0-HB0-LR07 ExpNbr: FR001-CG02-SN000-DR1-
        HB7- LR00 ActualNbr: FR001-CG02-SN001-DR1-HB7-LR00
        :

~~~~

    (3) Admin executes lsnwdownhw and verify that no D-links attached to that CEC drawer or neighboring CEC drawers were accidently brought down.

~~~~

        lsnwdownhw -L -s 1 -d 2

~~~~



### Verify LR-link Repair


    * If the service action required a repair in a CEC drawer, first perform CEC Recovery Procedure.

    * Grep on the superNode that contains the repaired LR-link. Be sure that all LR-links in that superNode are UP_OPERATIONAL. If you use lsnwdownhw to look for problems, then you should also use lsnwlinkinfo to count the number of LR-links in the superNode.


     Admin executes lsnwlinkinfo to grep on the state of the repaired D-link.

~~~~

       lsnwlinkinfo -s [supernode number] | grep LR | wc -l

~~~~

    ** Note:  The result should equal 768 for 4 drawer supernodes, because there are 192 LR-link ports per drawer


### Check for hardware problems


    Admin use rinv to see the deconfiguration hardware. With the flag -x the admin could get the html format result.

~~~~

     rinv cec01 deconfig
     cec01: IH U78A9.001.0123456-P1 800 rinv node1 deconfig


~~~~



### Verify File System



~~~~

    Admin excute GPFS command mmlsfs to verify the file system
    #mmlsfs all -A
       File system attributes for /dev/fs1:
       ====================================
       flag value          description
       ---- -------------- ----------------------
        -A  yes            Automatic mount option


       File system attributes for /dev/fs2:
       ====================================
       flag value          description
       ---- -------------- ----------------------
        -A  yes            Automatic mount option


       File system attributes for /dev/fs3:
       ====================================
       flag value          description
       ---- -------------- ----------------------
        -A  no             Automatic mount option


~~~~


### Verify Disk Enclosure



~~~~

    Admin can use the command to list the disk enclosure state:
    gpfsDiskName
       is used to get the disk name.
    gpfsDiskFSName
       is used to get the name of is used to get the file system to which is used to get the disk belongs.
    gpfsDiskStgPoolName
       is used to get the name of is used to get the storage pool to which is used to get the disk belongs.
    gpfsDiskStatus
       is used to get the status of a disk (values: NotInUse, InUse, Suspended, BeingFormatted, BeingAdded, BeingEmptied, BeingDeleted, BeingDeleted-p, ReferencesBeingRemoved, BeingReplaced or Replacement).
    gpfsDiskAvailability
       is used to get the availability of is used to get the disk (Unchanged, OK, Unavailable, Recovering).
    gpfsDiskTotalSpaceL
       is used to get the total disk space in kilobytes (low 32 bits).
    gpfsDiskTotalSpaceH
       is used to get the total disk space in kilobytes (high 32 bits).
    gpfsDiskFullBlockFreeSpaceL
       is used to get the full block (unfragmented) free space in kilobytes (low 32 bits).
    gpfsDiskFullBlockFreeSpaceH
       is used to get the full block (unfragmented) free space in kilobytes (high 32 bits).
    gpfsDiskSubBlockFreeSpaceL
       is used to get the sub-block (fragmented) free space in kilobytes (low 32 bits).
    gpfsDiskSubBlockFreeSpaceH
       is used to get the sub-block (fragmented) free space in kilobytes (high 32 bits).



~~~~


