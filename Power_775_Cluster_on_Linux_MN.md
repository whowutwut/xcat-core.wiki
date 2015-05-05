<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Obtain additional packages for HFI network](#obtain-additional-packages-for-hfi-network)
- [Additional configuration for Power 775](#additional-configuration-for-power-775)
- [Install LoadLeveler](#install-loadleveler)
  - [**Initialize the LoadLeveler database configuration**](#initialize-the-loadleveler-database-configuration)
- [**Install Teal**](#install-teal)
- [**Install ISNM**](#install-isnm)
  - [**Install ISNM prerequisite software**](#install-isnm-prerequisite-software)
- [Discover and define hardware components](#discover-and-define-hardware-components)
- [Install and Configure ISNM](#install-and-configure-isnm)
  - [**Check the hardware component and site definitions.**](#check-the-hardware-component-and-site-definitions)
  - [**Hardware server connections**](#hardware-server-connections)
  - [** Start CNMD and setup Master ISR ID&nbsp;:**](#-start-cnmd-and-setup-master-isr-id&nbsp)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

If not using Power 775 Clusters, skip this section. 


[TOC]

### Obtain additional packages for HFI network

    
    /hfi/dd/kernel-2.6.32-*.ppc64.rpm
    /hfi/dd/kernel-headers-2.6.32-*.ppc64.rpm
    /hfi/dd/hfi_util-*.el6.ppc64.rpm
    /hfi/dd/hfi_ndai-*.el6.ppc64.rpm
    
    
    /hfi/dhcp/net-tools-*.el6.ppc64.rpm
    /hfi/dhcp/dhcp-*.el6.ppc64.rpm
    /hfi/dhcp/dhclient-*.el6.ppc64.rpm
    

### Additional configuration for Power 775

  * Increase /boot filesystem size for service nodes 

A customized kernel is required on service nodes to work with the HFI network. Since both the base and customized kernels will exist on the service nodes, the /boot filesystem will need be increased from the standard default when installing a service node. 

    Note, increasing /boot is a workaround for using the customized kernel. After this kernel is accepted by the Linux Kernel community, only one kernel will be required on the service node, and this step will no longer be needed. 

    Copy the service node Kickstart install template provided by xCAT to a custom location. For example: 
    
     cp /opt/xcat/share/xcat/install/rh/service.rhels6.ppc64.tmpl /install/custom/install/rh
    

Edit the copied file and change the line: 
    
     # From:
         part /boot --size 50 --fstype ext4&lt;/pre&gt;
     # To:
         part /boot --size 200 --fstype ext4&lt;/pre&gt;
    

### Install LoadLeveler


  * Create the loadl group and userid: 
    
      groupadd loadl
      useradd  -g loadl  -d /&lt;user_home&gt;/loadl loadl
    

  * Download the LoadLeveler packages to the xCAT management node and place in a directory such as: 
    
    /install/post/otherpkgs/rhels6/ppc64/loadl 
    

  * Make sure the following packages are installed on your management node: 

     compat-libstdc++-33.ppc64 
     libXmu.ppc64 
     libXtst.ppc64 
     libXp.ppc64 
     libXScrnSaver.ppc64 

  * Install the LoadLeveler license rpm: 
    
      cd /install/post/otherpkgs/rhels6/ppc64/loadl
      rpm -Uvh ./LoadL-full-license*.rpm
    

  * Accept the LoadLeveler license and install the product rpms: 
    
      /opt/ibmll/LoadL/sbin/install_ll -y -d .
    

Note: The LoadLeveler.scheduler fileset must be installed before installing teal-ll. 

#### **Initialize the LoadLeveler database configuration**


    
    llconfig -i -t &lt;cluster_configuration_file&gt;
    

### **Install Teal**

Download the Teal prerequisite rpm packages and the Teal product rpms to your xCAT management. The Teal product does have prerequisites on the LoadL resource manager. Place the packages in a directory such as: 
    
    /install/post/otherpkgs/rhels6/ppc64/teal
    

    
     gdbm-1.8.3-5
     readline-4.3-2
     python-2.6.2-2
     pyodbc-2.1.7-1   ***  this is in the latest xCAT deps package
    

    
     yum install gdbm.ppc64 readline.ppc64 python.ppc64 
    

    
    teal-base-1.1.0.0-1.ppc64.rpm -used with base Teal support 
    teal-ll-1.1.0.0-1.ppc64.rpm -used with LL teal 
    teal-sfp-1.1.0.0-1.ppc64.rpm -used with HMC Service focal point 
    teal-isnm-1.1.0.0-1.ppc64.rpm -used with isnm Teal
    teal-pnsd-1.1.0.0-1.ppc64.rpm -used with PE  pnsd teal 
    

    
    teal-gpfs-1.1.0.0-1.ppc64.rpm
    teal-gpfs-sn-1.1.0.0-1.ppc64.rpm   
    

    
     yum install pyodbc
     cd /install/post/otherpkgs/&lt;os&gt;/&lt;arch&gt;/teal
     rpm -Uvh ./teal*.rpm
    


tlchalert&nbsp;: close an alert that has been resolved. It will also close all duplicate alerts that have been reported. 
tlrmalert&nbsp;: remove select/all alerts that have been closed that are not associated with other alerts. 
tlrmevent&nbsp;: remove select/all events that are not associated with an alert that is still being saved in the alert log. 

    
    Resolve the active/open alerts and then close them with tlchalert
    tlrmalert --older-than &lt;timestamp&gt; to remove the alerts that are no longer required
    tlrmevent --older-than &lt;timestamp&gt; to remove the events that are no longer required
    

For more information on Teal please refer to the Teal documentation. (ptr) 

### **Install ISNM**

Download the ISNM packages to the xCAT MN and place them in a directory such as 
    
    /install/post/otherpkgs/&lt;os&gt;/ppc64/isnm
    

#### **Install ISNM prerequisite software**

  * Install RSCT 
    
     rpm –ivh rsct.core.utils-3.1.0.2-10266.ppc.rpm rsct.core-3.1.0.2-10266.ppc.rpm  src-1.3.1.1-10266.ppc.rpm
    

    
    https://www14.software.ibm.com/webapp/iwm/web/preLogin.do?lang=en_US&source=stg-rmc
    

  * Install unixODBC and pam (32 and 64 bit version) 

ISNM requires 32 bit rpms for the unixODBC and pam installed on xCAT MN. For RHEL 6 (ppc64): You will need to validate that both the pam-1.1.1-4.el6.ppc64 and the pam-1.1.1-4.el6.ppc rpm packages are installed on the xCAT MN. The RH6 yum package may install or update the 64 bit packages only. You manually need to install the 32 bit pam-1.1.1-4.el6.ppc rpm package. 

You then need to validate that both unixODBC-2.2.14-11.el6.ppc64 and unixODBC-2.2.14-11.el6.ppc rpms are installed on the xCAT. Make sure that unixODBC-2.2.14-11.el6.ppc64 rpm is installed first through yum, and then manually install the 32 bit unixODBC-2.2.14-11.el6.ppc rpm. Some files such as isql, odbc_config, and odbcinst, will be overwritten by the second rpm install. 

    
    /project/spreldenali/build/rdenali1107b/export/ppc64_redhat_6.0.0/usr/lib/libnetchmcx.so
    cp -p libnetchmcx.so /usr/lib
    

  


### Discover and define hardware components


### Install and Configure ISNM

Install the ISNM package: 
    
    cd /install/post/otherpkgs/&lt;os&gt;/&lt;arch&gt;/isnm 
    rpm -Uvh ./isnm-cnm*.rpm
    

Note: you should have already install hardware server as part of xCAT's DFM. 
    
    **NOTE**
    There should be pointer to the ISNM documentation in the High Performance Clustering 
    using 9125-F2C  that describes   HFI-ISR network for Power 775  cluster.
    This would be a good place to describe how the HFI is being used with xCAT.
    We can provide a pointer where the admin should locate the HFI device drivers. 
    If you are only trying to communicate over hfi from one octant to another in the same CEC,
    the CNM daemon must be running on the EMS.  and the master ISR ID must be loaded to the CEC. 
    If you are communicating over the HFI from one CEC to another, the HFI cable links 
    (Dlinks and/or LR links) must be physically configured between the Power 775 CECs.  
    
    

#### **Check the hardware component and site definitions.**
    
    **NOTE:** Check for what????
    


    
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

    
    mkhwconn frame17 -T fnm   (will make the HW connection for the frame17  frame and cecs (drawers))
    



  


#### ** Start CNMD and setup Master ISR ID&nbsp;:**

    
    /opt/isnm/cnm/bin/chnwm -d  (take down the CNM daemon)
    rpower cec  off             (power down all cecs)
    /opt/isnm/cnm/bin/chnwm -a   (activate the CNM daemon)
    

You can execute the Linux "service" command to activate or deactivite the CNM daemon for Linux EMS. 
    
    service cnmd stop     (take down the CNM daemon)
    rpower cec off        (power down all cecs)  
    service cnmd  start   (activate the CNM daemon) 
    

You can now load the HFI master ISR identifier on the Power 775 frame and cecs. This will be accomplished using the CNM command "chnwsvrconfig" . You will need to specify this command for each frame in you configuration. 
    
    /opt/isnm/cnm/bin/chnwsvrconfig  -f 17 -A   (will configure frame 17 and associated cecs withHFI data)
    

You can now verify that the CNM daemon and HFI configuration is working by executing the CNM command "nmcmd" to dump the drawer status information. This will list the current state of the drawers working with CNM. Please reference the HPC using the 9125-F2C guide for more detail about CNM commands, implementation, and debug. 
    
     /opt/isnm/cnm/bin/nmcmd -D -D 
     # nmcmd -D -D
     Frame 17  Cage 3 Supernode 0 Drawer 0 RUNTIME
     Frame 17  Cage 5 Supernode 0 Drawer 2 RUNTIME
     Frame 17  Cage 4 Supernode 0 Drawer 1 TERMINATE
    
