<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Install LoadLeveler](#install-loadleveler)
- [**Install Teal**](#install-teal)
- [**Install ISNM**](#install-isnm)
- [Downloading and Installing DFM](#downloading-and-installing-dfm)
- [Discover and define hardware components](#discover-and-define-hardware-components)
- [Configure ISNM](#configure-isnm)
  - [**Check the hardware component and site definitions.**](#check-the-hardware-component-and-site-definitions)
  - [**Hardware server connections**](#hardware-server-connections)
  - [** Start CNMD and setup Master ISR ID&nbsp;:**](#-start-cnmd-and-setup-master-isr-id&nbsp)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

If not using Power 775 Clusters, skip this section. 


[TOC]

### Install LoadLeveler

**Note**: The LoadLeveler.scheduler fileset must be installed before installing teal-ll. 

Refer to the following documentation for setting up LL in an HPC cluster: 

  * [Setting_up_LoadLeveler_in_a_Stateful_Cluster] 
  * [Setting_up_LoadLeveler_in_a_Statelite_or_Stateless_Cluster] 

### **Install Teal**

Download the Teal prerequisite rpm packages and the Teal installp file sets to your xCAT management. The packages should be available from Teal website: http://sourceforge.net/projects/pyteal/files/ 

Place the packages in a directory such as /install/post/otherpkgs/aix/ppc64/teal. 

    
    gdbm-1.8.3-5.aix5.2.ppc.rpm   
    readline-4.3-2.aix5.1.ppc.rpm
    pyodbc-2.1.7-1.aix6.1.ppc.rpm   ***  this is in the latest xCAT deps packaging
    python-2.6.2-2.aix5.3.ppc.rpm
    

    
    rpm -Uvh ./gdbm-1.8.3-5.aix5.2* readline-4.3-2.aix5.1* pyodbc-2.1.7-1.aix6.1*
    python-2.6.2-2.aix5.3
    

    
    teal.base   -used with base Teal support   
    teal.isnm   -used with isnm Teal
    teal.ll     -used with LL teal 
    teal.pnsd   -used with PE  pnsd teal 
    teal.sfp    -used with HMC Service focal point 
    

    
    teal.gpfs     -used with base GPFS 
    teal.gpfs-sn  -used with GPFS server nodes   
    

    
    cd /install/post/otherpkgs/aix/ppc64/teal
    inutoc .
    installp -aXgd . teal 
    


    
    tlchalert - this command will allow the user to close an alert that has been resolved. It will also close all duplicate
                alerts that have been reported as well
    tlrmalert - this will remove select/all alerts that have been closed that are not assocated with other alerts
    tlrmevent - this will remove select/all events not associated with an alert that is still being saved in the alert log
    

  
    
    Resolve the active/open alerts and then remove them with tlchalert
    /opt/teal/bin/tlrmalert --older-than &lt;timestamp&gt; to remove the alerts that are no longer required
    /opt/teal/bin/tlrmevent --older-than &lt;timestamp&gt; to remove the events that are no longer required
    

### **Install ISNM**

    
    isnm.cnm      
    isnm.hdwr_svr
    

Download the ISNM packages to the xCAT MN, and place them in a directory such as 
    
    /install/post/otherpkgs/aix/ppc64/isnm
    

Install the hdwr_svr and ISNM installp packages. 
    
    cd /install/post/otherpkgs/aix/ppc64/isnm
    inutoc .
    installp -acXYFd . isnm.hdwr_svr
    installp -acXYFd . isnm.cnm
    

### Downloading and Installing DFM

For most operations, the Power 775 is managed directly by xCAT, not using the HMC. This requires the **new xCAT Direct FSP Management plugin** (xCAT-dfm-*.ppc64.rpm), which is not part of the core xCAT open source, but is available as a free download from IBM. You must download this and install it on your xCAT management node (and possibly on your service nodes, depending on your configuration) before proceeding with this document. 

Download DFM and the pre-requisite hardware server package from [Fix Central](http://www-933.ibm.com/support/fixcentral/) (need more specific instructions here when it GAs): 

    
    installp -d . -agQXY isnm.hdwr_svr
    rpm –Uvh xCAT-dfm-2.6.0*.aix5.3.ppc.rpm
    

### Discover and define hardware components


Refer to the following doc [XCAT_Power_775_Hardware_Management] for general information on how to: 

  * connect the System P hardware Frames, CECs, and HMCs to the xCAT management node. 
  * setup DHCP for the hardeware service network. 
  * discover HMC, Frame/BPA, and CEC/FSP. 
  * setup the xCAT database with hardware node definitions. 
  * Apply firmware updates for System P Hardware 

Refer to the following doc [XCAT_Power_775_Hardware_Management] for implementation being used to support the Power 775 clusters. 

### Configure ISNM

#### **Check the hardware component and site definitions.**


    
     lsdef -t site -l | grep topology   (should be one of supported configs 8D, 32D, 128D)
    if there is no topology value found you can set the value with xCAT chdef  command
     chdef -t site  topology=32D
    

    
     lsdef  frame   (check id attribute for each frame object&gt;
     rspconfig frame17 frame=17  (sets "id" to 17 for frame17 node, and will update frame number to 17 in BPA  
    

  
    
     - lpars/octants should have the proper CEC node as the assigned parent attribute.
     - fsp node should have the proper CEC node as the assigned parent attribute
     - cec nodes should have the proper Frame node as the assigned parent attribute
     - bpa nodes should have the proper Frame node as the assigned parent attribute
     - frame nodes will have a building block number or will be empty 
    

    
     lsdef  cec  (check supernode and id attribute for each cec object)
     chdef  f17c01  supernode=0,0   (will set HFI supernode setting)
    

#### **Hardware server connections**

    
    mkhwconn frame17 -t -T fnm   (will make the HW connection for the frame17 (frame) and cecs (drawers))
    mkhwconn cec -t -T fnm
    



#### ** Start CNMD and setup Master ISR ID&nbsp;:**

    
    /opt/isnm/cnm/bin/chnwm -d  (take down the CNM daemon)
    rpower cec  off             (power down all cecs)
    /opt/isnm/cnm/bin/chnwm -a   (activate the CNM daemon)
    

You can execute the Linux "service" command to activate or deactivite the CNM daemon for Linux EMS. 
    
    service cnmd stop     (take down the CNM daemon)
    rpower cec off        (power down all cecs)  
    service cnmd  start   (activate the CNM daemon) 
    

You can now load the HFI master ISR identifier on the Power 775 frame and cecs. This will be accomplished using the CNM command "chnwsvrconfig" . The cecs in the frame should be in a powered off state prior to executing the chnwsvrconfig commands. You can specify the -A flag to enable all of the configured servers in the P775 cluster, or execute the -f (frame id) and -c (cage id) to configure the identifier one cec at a time. 
    
    /opt/isnm/cnm/bin/chnwsvrconfig   -A       (configures all associated cecs in cluster with HFI data)
    /opt/isnm/cnm/bin/chnwsvrconfig   -f 17 -c 3   (configures cec 1 in frame 17 with HFI data
    

You can now verify that the CNM daemon and HFI configuration is working by executing the CNM commands "lsnwloc" display frame-cage and supernode drawers information and "nmcmd" to dump the drawer status information. This will list the current state of the drawers working with CNM. Please reference the HPC using the 9125-F2C guide for more detail about CNM commands, implementation, and debug. 
    
    /opt/isnm/cnm/bin/lsnwloc
    FR0017-CG03-SN000-DR0 
    FR0017-CG04-SN000-DR1
    FR0017-CG05-SN000-DR2
    
    
    /opt/isnm/cnm/bin/nmcmd -D -D
    Frame 17  Cage 3 Supernode 0 Drawer 0 RUNTIME
    Frame 17  Cage 5 Supernode 0 Drawer 2 RUNTIME
    Frame 17  Cage 4 Supernode 0 Drawer 1 RUNTIME
    
