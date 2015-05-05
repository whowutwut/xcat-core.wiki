<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Introduction](#introduction)
  - [Overview](#overview)
    - [P775 Cluster Overview](#p775-cluster-overview)
  - [P775 Fail in Place (FIP)](#p775-fail-in-place-fip)
    - [P775 Octant Failures](#p775-octant-failures)
  - [P775 Recovery Commands and Tasks](#p775-recovery-commands-and-tasks)
  - [P775 FIP xCAT Administrator scenarios](#p775-fip-xcat-administrator-scenarios)
    - [P775 FIP xCAT Administrator Scenario](#p775-fip-xcat-administrator-scenario)
  - [P775 FIP Compute Node Implementation](#p775-fip-compute-node-implementation)
    - [Hot and Warm compute node scenario](#hot-and-warm-compute-node-scenario)
    - [Cold compute node scenario](#cold-compute-node-scenario)
  - [P775 FIP Login Node Implementation](#p775-fip-login-node-implementation)
    - [Login node Replace Ethernet/HFI scenario](#login-node-replace-ethernethfi-scenario)
  - [P775 FIP xCAT Service Node Implementation](#p775-fip-xcat-service-node-implementation)
    - [xCAT SN Ethernet/HFI scenario in same CEC](#xcat-sn-ethernethfi-scenario-in-same-cec)
    - [xCAT SN Disk replacement scenario on a Different CEC](#xcat-sn-disk-replacement-scenario-on-a-different-cec)
  - [FIP GPFS Node Implementation](#fip-gpfs-node-implementation)
    - [GPFS FC/SAS scenario](#gpfs-fcsas-scenario)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[TOC]

# Introduction

**Note: This document is no longer updated. Refer to** [Power_775_Cluster_Recovery] for current information. ****

## Overview


### P775 Cluster Overview



## P775 Fail in Place (FIP)




### P775 Octant Failures







For non compute octant failures with xCAT SN and GPFS I/O server nodes, the administrators may need to move PCI cards to a different P775 octant based on the type of octant failure. If the current P775 CEC does not contain a functional FIP octant in the same P775 CEC, the IBM PE service rep may need to move PCI cards to a FIP node in a different P775 CEC. This will require the xCAT administrator to logically swap the LPAR node of the failed octant to now take over the P775 octant location information of the FIP octant in the xCAT DB. The first attempt should be to swap a bad octant to a FIP octant in the same P775 CEC since the xCAT administrator only needs to power down one P775 CEC for its recovery. If that's not possible, and we need to use a different P775 CEC, the xCAT administrator will need to power down both P775 CECs as part of the recovery. 


## P775 Recovery Commands and Tasks

    
    swapnodes  - swap the I/O and location information in the xCAT db between two nodes. This command will assign the
    IO adapters from the bad octant over to the specified good FIP octant, where the current LPAR node name is not changed. 
    This would mean that any pertinent I/O assignments is still contained in the current node object, but the octant LPAR id,
    and possibly MTMS information is swapped.  The failed octant is then listed as a bad FIP node and should not be referenced 
    until it is repaired. The swapnodes command will make updates for the ppc and nodepos table attributes. It is very important
    that the PE rep communicates what the real physical octant location when I/O resources are moved to the new FIP location. 
    
    
    chvm/lsvm  - For Power 775, chvm is used to change the octant configuration values for the I/O slots assignment to LPARs  
    within the same CEC. The administrator should use lsvm to get the profile content as a file, edit the content file, and 
    node name with ":" manually before the I/O information which will be assigned to each node. The profile content can be piped 
    into the chvm command, or modified with the chvm -p flag.
    
    
    rinv    - retrieves hardware configuration information for firmware and deconfigured resources from the Service Processor 
    for P775 CECs. The administrator may want to check and see if there are any deconfigured resources for each P7 CEC node objects 
    
    
    gatherfip - script used by xCAT admin gather FIP and service events from TEAL. This script places current service events for 
    ISNM, SFP, and deconfigured resources into files and a tar package in /var/log directory which can sent to IBM service team.  
     Writing CNM Alerts in TEAL to  file /var/log/gatherfip.CNM.Events
     Writing CNM Link Down information to /var/log/gatherfip.CNM.links.down
     Writing deconfigred resource information to /var/log/gatherfip.guarded.resources
     Writing Hardware service events information to /var/log/gatherfip.hardware.service.events
     Created compressed tar FIP based file /var/log/&lt;xCAT EMS&gt;.gatherfip.&lt;date_time&gt;.tar.gz  
    
    
     lsdef   -  the lsdef command is used the list attributes for xCAT table definitions. For FIP and service recovery, it is  
     important to know the VPD information that is listed for the Frame and CECs in the P775 cluster. The important attributes 
     for vpd are  hcp (hardware control point), id (frame id # or cage id #), mtm (model type, machine) serial (serial #). 
     The lsdef command is also used to validate the P775 LPAR or octant information. The important attributes listed with 
     LPARs are cons (console), hcp (hardware control point), id (LPAR/octant id #), mac (Ethernet or HFI MAC address),
     parent (CEC object), os (operating system), xcatmaster (installation server xCAT SN or xCAT EMS).          
     
     To gather information about Frame objects 
       lsdef frame -i hcp,id,mtm,serial
      Object name: frame17
       hcp=frame17
       id=17
       mtm=9458-100
       serial=BPCF017 
    &gt;
     To gather information about CEC objects
       lsdef f17c04  -i hcp,id,mtm,serial
      Object name: f17c04
       hcp=f17c04
       id=6
       mtm=9125-F2C
       serial=02D8B55
    &gt;  
     To gather information about LPARs (octants), you need to reference different attributes.
       lsdef c250f03c01ap01-hf0 -i cons,hcp,id,mac,os,parent,xcatmaster
      Object name: c250f03c01ap01-hf0
       cons=fsp
       hcp=cec01
       id=1
       mac=020000000004
       os=AIX
       parent=cec01
       xcatmaster=c250f03c10ap01-hf0
    

  

    
     rpower   -  this command is used at times to logically power off/on LPARs (octants), CEC (fsp), and frame (bpa).
     It has different attributes based on the hardware type of the node object being targeted.   
      For Frame objects: rpower noderange [rackstandby|exit_rackstandby|stat|state]
      For CEC objects:  rpower noderange [on|off|stat|state|lowpower]
      For LPAR objects: rpower noderange [on|off|stat|state|reset|boot|of|sms] 
    

  

    
     mkhwconn/rmhwconn -   these commands create and removes hardware connections for FSP and BPA nodes to HMC nodes or
     hardware server from the xCAT EMS. As part of service recovery, you may need to remove and recreate HW connections to 
     if there were changes being made to a BPA or FSP.
    

## P775 FIP xCAT Administrator scenarios


  


### P775 FIP xCAT Administrator Scenario


    
    mkdef -t group -o fip_defective  (create a fip_defective group that should be empty)
    mkdef -t group -o fip_available members="node1,node2,node3" (create a fip_available group with nodes node1,node2node3)
      
    

    
     # gatherfip  
     Writing CNM Alerts in TEAL to  file /var/log/gatherfip.CNM.Events
     Writing CNM Link Down information to /var/log/gatherfip.CNM.links.down
     Writing deconfigred resource information to /var/log/gatherfip.guarded.resources
     Writing Hardware service events information to /var/log/gatherfip.hardware.service.events
     Created compressed tar FIP based file /var/log/&lt;xCAT EMS&gt;.gatherfip.&lt;date_time&gt;.tar.gz  
    


    
     #rinv frame03 firm        (P775  frame)
      frame03: Release Level  : 02AP730
      frame03: Active Level   : 033
      frame03: Installed Level: 033
      frame03: Accepted Level : 032
      frame03: Release Level A: 02AP730
      frame03: Level A        : 033
      frame03: Current Power on side A: temp
      frame03: Release Level B: 02AP730
      frame03: Level B        : 033
      frame03: Current Power on side B: temp
     # rinv cec01 firm        (P775 CEC)
     cec01: Release Level  : 01AS730
     cec01: Active Level   : 035
     cec01: Installed Level: 035
     cec01: Accepted Level : 034
     cec01: Release Level Primary: 01AS730
     cec01: Level Primary  : 035
     cec01: Current Power on side Primary: temp
     cec01: Release Level Secondary: 01AS730
     cec01: Level Secondary: 035
     cec01: Current Power on side Secondary: temp 
     # rinv cec01 deconfig   (P775 CEC)
     cec01: Deconfigured resources
     cec01: Location_code                RID   Call_Out_Method    Call_Out_Hardware_State    TYPE
     cec01: U78A9.001.1147006-P1         800
    

    
     For Frame objects: rpower noderange [rackstandby|exit_rackstandby|stat|state]
     For CEC objects:  rpower noderange [on|off|stat|state|lowpower]
     For LPAR objects: rpower noderange [on|off|stat|state|reset|boot|of|sms] 
     
     # rpower frame03 state    (P775 Frame)
     frame03: BPA state - Both BPAs at standby 
     # rpower cec01  state     (P775 CEC)
     cec01: operating
     # rpower c250f03c01ap01-hf0 state   (P775 LPAR)
     c250f03c01ap01-hf0: Running
    

    
     To gather hcp and vpd information about Frame objects 
     # lsdef frame03 -i hcp,id,mtm,serial,parent   (P775 Frame)
     Object name: frame03
       hcp=frame03
       id=3
       mtm=78AC-100
       parent=
       serial=BD50095
    &gt; 
     To gather hcp and vpd  information about CEC objects
     # lsdef cec01 -i hcp,id,mtm,serial,parent  (P775 CEC)
     Object name: cec01
       hcp=cec01
       id=3
       mtm=9125-F2C
       parent=frame03
       serial=02A5CE6   
    

For xCAT LPARs(octants), it is important to reference a different set of attributes. The important xCAT attributes are hcp, cons, lpar/octant id, MAC address, OS, parent, and xcatmaster (install server). To gather vpd information about LPARs (octants) you need to reference the CEC node object listed as the parent. 
    
     # lsdef c250f03c01ap01-hf0 -i cons,hcp,id,mac,os,parent,xcatmaster  (P775 diskless LPAR)
     Object name: c250f03c01ap01-hf0
       cons=fsp
       hcp=cec01
       id=1
       mac=020000000004
       os=AIX
       parent=cec01
       xcatmaster=c250f03c10ap01-hf0
    

  
    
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
    

## P775 FIP Compute Node Implementation


When the compute node has lost CPU/memory resources or HFI link connections where the node is no longer appropriate to be used as a compute node for LoadLeveler application activity. The xCAT administrator will need to remove the bad octant (node) from the LoadL resource pool so the node is no longer scheduled for any applications. Depending on the swap policy, the admin will decide which action is required. 
    
     - hot swap policy   -  the administrator just removes the bad node from the LoadL resource pool and places the bad 
       octant/node in the FIP failed node group fip_defective. 
     - warm swap polify  -  the administrator removes the bad node from the LoadL resource pool, places the bad octant/node  in the
       FIP failed node group fip_defective. They may place setup FIP available compute nodes to be included in LoadL resource pool.
     - cold swap policy  - the administrator removes the bad node from the LoadL resource pool, places the bad octant/node  in the
       FIP failed node group fip_defective. They need to power up the CEC/octant, setup and install FIP available nodes, then place
       the compute nodes in LoadL resource pool    
    

### Hot and Warm compute node scenario
    
    TBD  Need  LoadL  and xCAT  commands   
    

  


### Cold compute node scenario
    
    TBD  Need  LoadL  and xCAT  commands (include power up, and compute node installation)
    

## P775 FIP Login Node Implementation


### Login node Replace Ethernet/HFI scenario
    
    TBD  Need  LoadL  and xCAT  commands
    

## P775 FIP xCAT Service Node Implementation


    
[Setting_Up_a_Linux_Hierarchical_Cluster]
[Setting_Up_an_AIX_Hierarchical_Cluster] 
    


  


### xCAT SN Ethernet/HFI scenario in same CEC

    
    *  Admin has noted a failure with cec1 octant0 where communication is lost to HFI and ethernet on xCAT SN "xcatsn1".
        It was found that xcatsn1 is seeing decongifured resources in octant 0 for cec1.   
        rinv cec1 deconfig . 
    (1)Admin has executed manual xCAT SN fail over using multiple xCAT commands including "snmove" to have compute nodes use the
       backup xCAT SN. These tasks are defined in the Hierarchical Cluster documentation in section "Using a backup service node". 
[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster] 
    (2) Admin contacts IBM Service indicating that there is a bad xCAT SN octant where a PE person will be available to
        physically move the I/O resources from octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec1.
    (3)Drain any compute notes found on cec1 and remove the LL resource group. Admin will then power off cec1. 
        ll commands
        rpower cec1  off
    (4) PE Rep will do physical update to cec1 where the ethernet adapter is replaced and, I/O resources allocated to octant 1
       (LPARid 5). The IBM PE service team needs to note which I/O slots resources have been moved.
    (5) Admin executes the xCAT commands swapnode command to have xCAT SN xcatsn1 to now use FIP node fipcec1n5
        octant 1 (lpar id 5) resources in xCAT DB. The FIP node fipcec1n5 will now take ownership of the bad octant 0.
        It is also a good time to make updates to the FIP node groups fip_defective and fip_available for node "fipcec1n5"
          swapnodes -c xcatsn1 -f fipcec1n5
          chdef  -t group  -o fip_defective  members=fipcec1n5
          chdef  -t group  -o fip_available -d members=fipcec1n5
    (6) Admin powers up cec1 to standby so resources can be seen. He executes lsvm cec1 to note octant resources. If changes 
        are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
        Admin then executed inputs the file working with chvm command. 
         rpower  cec1 onstandby 
         lsvm    cec1 
         lsvm   xcatsn1 &gt;/tmp/xcatsn1.info
         edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
         cat  /tmp/xcatsn1.info | chvm  xcatsn
         lsvm  xcatsn1
    (7) Admin executes "getmacs"  command to retrieve the new MAC address of the new ethernet adapter. Make sure this MAC address
        is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC interface if
        working with AIX cluster.
          getmacs  xcatsn1 -D
          lsdef xcatsn1 -i mac
          xcat2nim xcatsn1 -f  (AIX only)
    (8) Since the disk subsystem was not affected, there is a good chance that you should beable to power up the xCAT SN and other  
        compute  node octants located on the cec1. The admin should do a thorough checkout making sure all xCAT xCAT SN 
        environments (ssh, DB2, and installation) are working properly.  It is a good test to execute xCAT updatenode command
        against the xCAT SN.  If the xCAT SN is not working properly, the admin may want to do a reinstall on the xCAT SN.
           rpower xcatsn1  on 
           ssh root@xcatsn1   (try to login and validate OS and xCAT commands) 
           updatenode  xcatsn1  
    (9) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute
        manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN.  This is the same activity
        that is described in step 1  of this scenario .
    

### xCAT SN Disk replacement scenario on a Different CEC

    
    *  Admin has noted a failure with cec1 octant0 where communication is lost to HFI and the disk is bad on xCAT SN "xcatsn1".
        It was found that xCAT SN xcatsn1 is seeing decongifured resources in octant 0 for cec1.   
        rinv cec1 deconfig   
    (1)Admin has executed manual xCAT SN fail over using multiple xCAT commands including "snmove" to have compute nodes use the
       backup xCAT SN. These tasks are defined in the Hierarchical Cluster documentation in section "Using a backup service node". 
[Setting_Up_an_AIX_Hierarchical_Cluster]
[Setting_Up_a_Linux_Hierarchical_Cluster] 
    (2) Admin contacts IBM Service indicating that there is a bad xCAT SN octant where a PE person will be available to
        physically move the I/O resources from octant 0 (LPARid 1) to octant 1 (LPARid 5) in cec1.
    (3) Since the admin needs to use the FIP available node on a different CEC,we need to drain any compute nodes found on cec1 and 
        and cec2, and remove them from the LL resource group. Admin will then need to power off cec1 and cec2. 
        ll commands
        rpower cec1,cec2  off
    (4) PE Rep will do physical update to cec1 where the disk is replaced, and xCAT SN required I/O resources ethernet and disk 
        adapters are physically installed and  allocated to octant 0 in cec2. We will use the HFI interfaces in octant 0 in cec2.
        The IBM PE service team needs to note which I/O slots resources have been moved.
    (5) Admin executes the xCAT commands swapnode command to have xCAT SN xcatsn1 to now use FIP node fipcec2n1 settings with cec2
        octant 0 (lpar id 1) resources in xCAT DB. This will indicate that xCAT SN xcatsn1 will have a new VPD and MTMS attributes.
        The FIP node fipcec2n1 will now take ownership of the bad octant 0 in cec1.
        It is also a good time to make updates to the FIP node groups fip_defective and fip_available for node "fipcec2n1"
          swapnodes -c xcatsn1 -f fipcec1n5
          chdef  -t group  -o fip_defective  members=fipcec2n1
          chdef  -t group  -o fip_available -d members=fipcec2n1
    (6) Admin powers up cec1 and cec2 so resources can be seen. He executes lsvm cec2 to note octant resources. If changes 
        are needed, admin executes lsvm on xCAT SN to produce output file, then updates file to represent proper I/O setting.
        Admin then executed inputs the file working with chvm command. 
         rpower  cec1,cec2 on 
         lsvm    cec2 
         lsvm   xcatsn1 &gt;/tmp/xcatsn1.info
         edit /tmp/xcatsn1.info .. Make updates for octant information, and save file
         cat  /tmp/xcatsn1.info | chvm  xcatsn
         lsvm  xcatsn1
    (7) Admin executes "getmacs"  command to validate that proper MAC address of the ethernet adapteris found. Make sure this
        MAC address is placed in the xcatsn1 node object. The admin will want to recreate xcatsn1 nim object to reflect new MAC
        interface if working with AIX cluster.
          getmacs  xcatsn1 -D
          lsdef xcatsn1 -i mac
          xcat2nim xcatsn1 -f  (AIX only)
    (8) Since the disk subsystem was affected, we will need to reinstall the xCAT SN xcatsn1 on the new disk. The admin will
        need to validate all of the service node and installation attributes are properly defined. They will need to executee
        a diskful installation on the xCAT SN. Please reference the proper xCAT SN Hierarchical Cluster documentation.  
        The admin should do a thorough checkout making sure all xCAT xCAT SN environments (ssh, DB2, and installation) are working
        properly after the xCAT SN installation. 
           lsdef xcatsn1       (check all install and SN  attributes)
           rnetboot xcatsn1    (execute network boot to reinstall xcatsn1 on cec2)
           ssh root@xcatsn1   (try to login and validate OS and xCAT commands)         
    (9) Once the admin has validated that the xCAT SN xcatsn1 is running properly, they can schedule the appropriate time to execute
        manual xCAT SN fail over task to have the selected compute nodes move from the backup xCAT SN.  This is the same activity
        that is described in step 1  of this scenario . The admin should plan to reinstall the diskless compute nodes working 
        with the rebuilt xcatsn1. They can also reinstate the good compute nodes in cec1 and cec2 into the LL resources except for
        bad octant 0 in cec1 (fipcec2n1).
    

## FIP GPFS Node Implementation

### GPFS FC/SAS scenario
    
    TBD  Need GPFS and xCAT  commands
    
