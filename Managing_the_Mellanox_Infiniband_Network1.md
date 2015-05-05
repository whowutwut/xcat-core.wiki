<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

  - [Mellanox IB Drives Installation](#mellanox-ib-drives-installation)
    - [Prepare IB drivers/libraries](#prepare-ib-driverslibraries)
    - [Script to Install the IB Drivers Only required for RHEL, SLES and Ubuntu](#script-to-install-the-ib-drivers-only-required-for-rhel-sles-and-ubuntu)
    - [Install IB Drives during Node installation](#install-ib-drives-during-node-installation)
      - [Configuration for diskfull installation](#configuration-for-diskfull-installation)
      - [Configuration for diskless installation](#configuration-for-diskless-installation)
  - [Mellanox IB Interface Configuration](#mellanox-ib-interface-configuration)
  - [Mellanox Switch Configuration](#mellanox-switch-configuration)
    - [Setup the xCAT Database](#setup-the-xcat-database)
- [switch,...,sshusername,sshpassword,switchtype,....](#switchsshusernamesshpasswordswitchtype)
    - [Setup ssh connection to the Mellanox Switch](#setup-ssh-connection-to-the-mellanox-switch)
    - [Setup syslog on the Switch](#setup-syslog-on-the-switch)
    - [Configure xdsh for Mellanox Switch](#configure-xdsh-for-mellanox-switch)
    - [Commands Supported for the Mellanox Switch](#commands-supported-for-the-mellanox-switch)
    - [Send SNMP traps to xCAT Management Node](#send-snmp-traps-to-xcat-management-node)
  - [UFM Configuration](#ufm-configuration)
    - [Setup xdsh to UFM and backup](#setup-xdsh-to-ufm-and-backup)
    - [Consolidate syslogs](#consolidate-syslogs)
    - [Send SNMP traps to xCAT Management Node](#send-snmp-traps-to-xcat-management-node-1)
  - [Mellanox Switch and Adapter Firmware Update](#mellanox-switch-and-adapter-firmware-update)
    - [Adapter Firmware Update](#adapter-firmware-update)
      - [AIX OS image](#aix-os-image)
      - [Linux OS image](#linux-os-image)
    - [Mellanox Switch Firmware Upgrade](#mellanox-switch-firmware-upgrade)
      - [Update via Browser](#update-via-browser)
      - [Firmware Update using CLI](#firmware-update-using-cli)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

[TOC]

## Mellanox IB Drives Installation

For AIX, the IB drivers/libraries have been installed in the system. This section "Mellanox IB Drives Installation" is only needed for RHEL, SLES and Ubuntu.

### Prepare IB drivers/libraries

Mellonax provides different ISOs named like MLNX_OFED_LINUX-<packver1>-<packver2>-<osver>-<arch>.iso to contain IB drivers/libraries needed by different operating system. So you need to prepare correct Mellonax OFED ISO, such as MLNX_OFED_LINUX-1.5.3-3.0.0-sles11sp1-x86_64.iso, MLNX_OFED_LINUX-1.5.3-3.0.0-rhel6.1-x86_64.iso and MLNX_OFED_LINUX-2.3-1.0.1-ubuntu14.04-ppc64le.iso, according your OS before below steps. 

Mount the Mellonax OFED ISO onto suggested target location on the xCAT MN according your OS and ARCH: 

~~~~
 mkdir -p /install/post/otherpkgs/<osver>/<arch>/ofed
 mount -o loop MLNX_OFED_LINUX-<packver1>-<packver2>-<osver>-<arch>.iso \
               /install/post/otherpkgs/<osver>/<arch>/ofed

~~~~


~~~~
  mkdir -p /install/post/otherpkgs/sles11.1/x86_64/ofed/
  mount -o loop MLNX_OFED_LINUX-1.5.3-3.0.0-sles11sp1-x86_64.iso \
      /install/post/otherpkgs/sles11.1/x86_64/ofed/

~~~~


~~~~
  mkdir -p /install/post/otherpkgs/ubuntu14.04.1/ppc64el/ofed
  
  mount -o loop MLNX_OFED_LINUX-2.3-1.0.1-ubuntu14.04-ppc64le.iso \
      /install/post/otherpkgs/ubuntu14.04.1/ppc64el/ofed
~~~~

### Script to Install the IB Drivers Only required for RHEL, SLES and Ubuntu

XCAT provides one sample postscript -- ** mlnxofed_ib_install** to install the Mellanox OFED IB driver. This shell script is /opt/xcat/share/xcat/ib/scripts/Mellanox/mlnxofed_ib_install, and for both RHELS 6.x, SLES11.x and Ubuntu14.04.01 (both diskfull and diskless). When using it, you should copy it into /install/postscripts, such as&nbsp;:

~~~~
 cp /opt/xcat/share/xcat/ib/scripts/Mellanox/mlnxofed_ib_install \
    /install/postscripts/mlnxofed_ib_install

~~~~


~~~~
       mlnxofed_options='--force'
       export  mlnxofed_options
~~~~


For diskless, you should put the variable before mlnxofed_ib_install in &lt;profile&gt;.postinstall:

~~~~
 installroot=$1 ofeddir=/install/post/otherpkgs/<osver>/<arch>/ofed/ \
   NODESETSTATE=genimage  mlnxofed_options=--force /install/postscripts/mlnxofed_ib_install

~~~~

### Install IB Drives during Node installation


~~~~
 cp /opt/xcat/share/xcat/ib/scripts/Mellanox/mlnxofed_ib_install \ 
    /install/postscripts/mlnxofed_ib_install

~~~~

#### Configuration for diskfull installation

1 set script 'mlnxofed_ib_install' as post boot script

~~~~
      chdef xcat01 -p postbootscripts=mlnxofed_ib_install
~~~~


[Note] step 2-4 only needed by RHEL and SLES
2 Copy the pkglist to the custom directory:

~~~~
     cp /opt/xcat/share/xcat/install/<ostype>/compute.<osver>.<arch>.pkglist   \
 /install/custom/install/<ostype>/compute.<osver>.<arch>.pkglist

~~~~

3 Edit your /install/custom/install/&lt;ostype&gt;/compute.&lt;osver&gt;.&lt;arch&gt;.pkglist and add:

~~~~
     #INCLUDE:/opt/xcat/share/xcat/ib/netboot/<ostype>/ib.<osver>.<arch>.pkglist#
~~~~


4 Make sure the related osimage use the customized pkglist.

~~~~
     lsdef -t osimage -o  <osver>-<arch>-install-compute
~~~~

if not, change it:

~~~~
     chdef  -t osimage -o <osver>-<arch>-install-compute  \
pkglist=/install/custom/install/<ostype>/compute.<osver>.<arch>.pkglist
~~~~

5 install node

~~~~
    nodeset <nodename> osimage=<osver>-<arch>-install-compute
    rsetboot <nodename> net
    rpower <nodename> reset
~~~~


#### Configuration for diskless installation

[Note] step 1 only need by  RHEL and SLES
1 Copy the pkglist to the custom directory:

~~~~
     cp /opt/xcat/share/xcat/netboot/<ostype>/compute.<osver>.<arch>.pkglist \
 /install/custom/netboot/<ostype>/compute.<osver>.<arch>.pkglist

~~~~

Edit your /install/custom/netboot/&lt;ostype&gt;/&lt;profile&gt;.pkglist and add:

~~~~
     #INCLUDE:/opt/xcat/share/xcat/ib/netboot/<ostype>/ib.<osver>.<arch>.pkglist#
~~~~


Edit the /install/custom/netboot/sles11.1/x86_64/compute/compute.sles11.1.x86_64.pkglist and add:

~~~~
     #INCLUDE:/opt/xcat/share/xcat/ib/netboot/sles/ib.sles11.1.x86_64.pkglist#
~~~~


2 prepare postinstall scripts:

~~~~   
     mkdir  -p /install/custom/netboot/<ostype>/
     cp /opt/xcat/share/xcat/netboot/<ostype>/<profile>.postinstall /install/custom/netboot/<ostype>/
     chmod +x /install/custom/netboot/<ostype>/<profile>.postinstall
~~~~

[Note] Ubuntu14.4.1 share sles's <profile>.postinstall, if your target OS is ubuntu14.4.1, you should run:

~~~~   
    mkdir  -p /install/custom/netboot/ubuntu14.04.1/
    cp /opt/xcat/share/xcat/netboot/sles/compute.postinstall /install/custom/netboot/ubuntu14.04.1/
    chmod +x /install/custom/netboot/ubuntu14.04.1/compute.postinstall
~~~~

Edit your /install/custom/netboot/&lt;ostype&gt;/&lt;profile&gt;.postinstall and add:

~~~~
      installroot=$1 ofeddir=/install/post/otherpkgs/<osver>/<arch>/ofed/   \
NODESETSTATE=genimage /install/postscripts/mlnxofed_ib_install

~~~~

Edit the /install/custom/netboot/sles/compute.postinstall and add:

~~~~
      installroot=$1 ofeddir=/install/post/otherpkgs/sles11.1/x86_64/ofed/ \
NODESETSTATE=genimage /install/postscripts/mlnxofed_ib_install

~~~~

3 Set the related osimage use the customized pkglist and customized compute.postinsall

~~~~
     chdef  -t osimage -o <osver>-<arch>-netboot-compute \
pkglist=/install/custom/netboot/<ostype>/compute.<osver>.<arch>.pkglist \
postinstall=/install/custom/netboot/<ostype>/<profile>.postinstall
~~~~

[Note] Ubuntu14.4.1 doesn't need pkglist attribute.

4 generate and package image for diskless installation

~~~~
    genimage   <osver>-<arch>-netboot-compute 
    packimage  <osver>-<arch>-netboot-compute 
~~~~

5 install node

~~~~
    nodeset <nodename> osimage=<osver>-<arch>-netboot-compute 
    rsetboot <nodename> net
    rpower <nodename> reset
~~~~

## Mellanox IB Interface Configuration

XCAT provided two sample postscripts - configiba.1port and configiba.2ports to configure the IB secondary adapter before xcat 2.8, these tow scripts still work but will be in maintenance mode. So if you keep using this way to configure IB interface, please refer to [IB_Interface_Configuration_ON_Management_node] and [IB_Interface_Configuration_ON_MN_part2].

A new postscript /install/postscripts/configib is shipped with xCAT 2.8, the configib postscript works with the new "nics" table and confignic postscript which where introduced in xCAT 2.8 also. xcat recommends you to use new configib script from now on.

IB Interface is a kind of additional adapters for Xcat, so the process of configuring Mellanox IB interface complies with the process of [Configuring_Secondary_Adapters].

Below are an simple example to configure Mellanox IB in ubuntu14.4.1 on p8le, for more details please refer to [Configuring_Secondary_Adapters].

If your target Mellanox IB adapter has 2 ports, and you plan to give port ib0 4 different IPs, 2 are IPV4 (20.0.0.3 and 30.0.0.3) and another 2 are IPV6 (1:2::3 and 2:2::3).

1 define your networks in networks table

~~~~
    chdef -t network -o ib0ipv41 net=20.0.0.0 mask=255.255.255.0 mgtifname=ib0 
    chdef -t network -o ib0ipv42 net=30.0.0.0 mask=255.255.255.0 mgtifname=ib0
    chdef -t network -o ib0ipv61 net=1:2::/64 mask=/64 mgtifname=ib0 gateway=1:2::2
    chdef -t network -o ib0ipv62 net=2:2::/64 mask=/64 mgtifname=ib0 gateway=
~~~~

2 define IPs for ib0

~~~~
    chdef <nodename> nicips.ib0="20.0.0.3|30.0.0.3|1:2::3|2:2::3" nicnetworks.ib0="ib0ipv41|ib0ipv42|ib0ipv61|ib0ipv62" nictypes.ib0="Infiniband"
~~~~

3 configure ib0 

~~~~
    updatenode <nodename> -P "confignics --ibaports=2"
~~~~


## Mellanox Switch Configuration

### Setup the xCAT Database

**The Mellanox Switch is only supported in xCAT Release 2.7 or later.**

  * Add the switch ip address in the /etc/hosts file
  * Define IB switch as a node

~~~~
    chdef -t node -o mswitch groups=all nodetype=switch mgt=switch
~~~~


  * Add the login user name and password to the switches table:

~~~~
tabch switch=mswitch switches.sshusername=admin \
   switches.sshpassword=admin switches.switchtype=MellanoxIB

~~~~


~~~~
#switch,...,sshusername,sshpassword,switchtype,....  
"mswitch",,,,,,,"admin","admin","MellanoxIB",,

~~~~

If there is only one admin and one password for all the switches then put the entry in the xCAT passwd table for the admin id and password to use to login.

~~~~
    tabch key=mswitch  passwd.username=admin passwd.password=admin
~~~~



~~~~
    #key,username,password,cryptmethod,comments,disable
    "mswitch","admin","admin",,,

~~~~

### Setup ssh connection to the Mellanox Switch


~~~~
    mkdir -p /var/opt/xcat/IBSwitch/Mellanox
    cd /var/opt/xcat/IBSwitch/Mellanox
    cp /opt/xcat/share/xcat/ib/scripts/Mellanox/config .
~~~~




~~~~
    [main]
    [xdsh]
    pre-command=cli
    post-command=NULL
~~~~



~~~~
    rspconfig mswitch sshcfg=enable
~~~~


  * Note: For Mellanox switch in manufacturing defaults status, the user need to answer 'no' for the initial configuration wizard prompt as follows before run 'rspconfig'.

~~~~
    [s1mn][/](/)> ssh -l admin mswitch
    Mellanox MLNX-OS Switch Management
    Password:
    Last login: Wed Feb 20 20:09:50 2013 from 1.2.3.4
    Mellanox Switch
    Mellanox configuration wizard
    Do you want to use the wizard for initial configuration? **no**
    To return to the wizard from the CLI, enter the "configuration jump-start"
    command from configure mode. Launching CLI...
    switch-xxxxxx [standalone: unknown] > exit
~~~~


### Setup syslog on the Switch

Use the following command to consolidate the syslog to the Management Node or Service Nodes, where ip is the addess of the MN or SN as known by the switch.

~~~~
    rspconfig mswitch logdest=<ip>
~~~~





### Configure xdsh for Mellanox Switch



For the Mellanox Switch the --devicetype is "IBSwitch::Mellanox". See xdsh man page: http://xcat.sourceforge.net/man1/xdsh.1.html for details.

Now you can run the switch commands from the mn using xdsh. For example:

xdsh mswitch -l admin --devicetype IBSwitch::Mellanox 'enable;configure terminal;show ssh server host-keys'

### Commands Supported for the Mellanox Switch

Setup the snmp alert destination:

~~~~
    rspconfig <switch> snmpdest=<ip> [remove]
~~~~

where "remove" means to remove this ip from the snmp destination list.


Enable/disable setting the snmp traps.

~~~~
    rspconfig <switch> alert=enable/disable
~~~~


Define the read only community for snmp version 1 and 2.

~~~~
    rspconfig <switch> community=<string>
~~~~


Enable/disable snmp function on the swithc.

~~~~
     rspconfig <switch> snmpcfg=enable/disable
~~~~


Enable/disable ssh-ing to the switch without password.

    rspconfig <switch> sshcfg=enable/disable


Setup the syslog remove receiver for this switch, and also define the minimum level of severity of the logs that are sent. The valid levels are: emerg, alert, crit, err, warning, notice, info, debug, none, remove. "remove" means to remove the given ip from the receiver list.

~~~~
    rspconfig <switch> logdest=<ip> [<level>]
~~~~


For doing other tasks on the switch, use xdsh. For example:

~~~~
     xdsh mswitch -l admin --devicetype IBSwitch::Mellanox  'show logging'
~~~~


Interactive commands are not supported by xdsh. For interactive commands, use ssh.

### Send SNMP traps to xCAT Management Node

First, get http://www.mellanox.com/related-docs/prod_ib_switch_systems/MELLANOX-MIB.zip, unzip it. Copy the mib file MELLANOX-MIB.txt to /usr/share/snmp/mibs directory on the mn and sn (if the sn is the snmp trap destination.)



~~~~
     monadd snmpmon
     moncfg snmpmon <mswitch>
~~~~



~~~~
     monstart snmpmon <mswitch>
~~~~



~~~~
     monstop snmpmon <mswitch>
~~~~



~~~~
     mondecfg snmpmon <mswitch>
~~~~


For more details on monitoring the cluster:
[Monitoring_an_xCAT_Cluster/#snmp-monitoring](Monitoring_an_xCAT_Cluster/#snmp-monitoring)

## UFM Configuration

UFM server are just regular Linix boxes with UFM installed. xCAT can help install and configure the UFM servers. The xCAT mn can send remote command to UFM through xdsh. It can also collect SNMP traps and syslogs from the UFM servers.

### Setup xdsh to UFM and backup

Assume we have two hosts with UFM installed, called host1 and host2. First define the two hosts in the xCAT cluster. Usually the network that the UFM hosts are in a different than the compute nodes, make sure to assign correct servicenode and xcatmaster in the noderes table. And also make sure to assign correct os and arch values in the nodetype table for the UFM hosts. For example:

~~~~
     mkdef -t node -o host1,host2 groups=ufm,all os=sles11.1 arch=x86_64 servicenode=10.0.0.1 xcatmaster=10.0.0.1
~~~~



~~~~
     xdsh host1,host2 -K
~~~~


Now we can run xdsh on the UFM hosts.

~~~~
     xdsh ufm date
~~~~





### Consolidate syslogs

Run the following command to make the UFM hosts to send the syslogs to the xCAT mn:

~~~~
     updatenode ufm -P syslog
~~~~



~~~~
     logger xCAT "This is a test"
~~~~





### Send SNMP traps to xCAT Management Node

You need to have the Advanced License for UFM in order to send SNMP traps.

1\. Copy the mib file to /usr/share/snmp/mibs directory on the mn.

~~~~
      scp ufmhost:/opt/ufm/files/conf/vol_ufm3_0.mib /usr/share/snmp/mibs
~~~~


where ufmhost is the host where UFM is installed.


2\. On the UFM host, open the /opt/ufm/conf/gv.cfg configuration file. Under the [Notifications] line, set

~~~~
     snmp_listeners = <IP Address 1>[:<port 1>][,<IP Address 2>[:<port 2>].]
~~~~


the default port is 162. For example:

~~~~
       ssh ufmhost
       vi /opt/ufm/conf/gv.cfg

       ....
       [Notifications]
       snmp_listeners = 10.0.0.1
~~~~

     where 10.0.0.1 is the the ip address of the management node.



3\. On the UFM host, restart the ufmd.

~~~~
     service ufmd restart
~~~~



4\. From UFM GUI, click on the "Config" tab; bring up the "Event Management" Policy Table. Then select the SNMP check boxes for the events you are interested in to enable the system to send an SNMP traps for these events. Click "OK".

5\. Make sure snmptrapd is up and running on mn and all monitoring servers.

It should have the '-m ALL' flag.

~~~~
     ps -ef |grep snmptrapd
     root 31866 1 0 08:44 ? 00:00:00 /usr/sbin/snmptrapd -m ALL
~~~~


If it is not running, then run the following commands:

~~~~
     monadd snmpmon
     monstart snmpmon
~~~~


## Mellanox Switch and Adapter Firmware Update

### Adapter Firmware Update


#### AIX OS image


~~~~
     lscfg -vp -l iba*
~~~~



~~~~
      lscfg -vp -l iba0 |grep ROM
~~~~



Burn new firmware on each ibaX:

~~~~
       diag -cd iba0 -T "download -f"
~~~~


Verify download successful :

~~~~
       diag -d iba0 -T disp_mcode
~~~~


 Activate the new firmware :

~~~~
       reboot the image
~~~~


Note: the above iba0 device id was used as an example only. it is not meant to imply that there is only one device id.

#### Linux OS image


~~~~
        lspci | grep -i mel
~~~~



~~~~
        mstflint -d 0002:01:00.0 q | grep FW
~~~~



Burn new firmware on each ibaX:

~~~~
        mstflint -d 0002:01:00.0 -i <image location> b
~~~~


Note: if this is a PureFlex MezzanineP adapater then you must select the correct image for each ibaX device. Note the difference in the firmware image at end of filename: *_0.bin (iba0/iba2) &amp; *_1.bin (iba1/iba3)

Verify download successful:

~~~~
        mstflint -d 0002:01:00.0 q
~~~~


Activate the new firmware :

~~~~
        reboot the image
~~~~


Note: the above 0002:01:00.0 device location was used as an example only. it is not meant to imply that there is only one device location or that your device will have the same device location.

### Mellanox Switch Firmware Upgrade


#### Update via Browser


After logging into the switch (id=admin, pwd=admin)

Select the "System" tab and then the "MLNX-OS Upgrade" option

Under the "Install New Image", select the "Install via scp"
URL: scp://userid@fwhost/directoryofimage/imagename

Select "Install Image"






#### Firmware Update using CLI

Login to the IB switch:

~~~~
       ssh admin@<switchipaddr>
       enable  (get into correct CLI mode. You can use en)
       configure terminal (get into correct CLI mode. You can use co t)
~~~~


List current images and Remove older images to free up space:

~~~~
        show image
        image delete <ibimage>
~~~~
       (you can paste in ibimage name from show image for image delete)


Get the new IB image using fetch with scp to a server that contains new IB image. An example of IB3161 image would be "image-PPC_M460EX-SX_3.2.0291.img" Admin can use different protocol . This image fetch scp command is about 4 minutes.

~~~~
        image fetch ?
        image fetch scp://userid:password@serveripddr/<full path ibimage location>
~~~~


Verify that new IB image is loaded, then install the new showIB image on IB switch. The install image process goes through 4 stages Verify image, Uncompress image, Create Filesystems, and Extract Image. This install process takes about 9 minutes.

~~~~
        show image
        image install <newibimage>
~~~~
       (you can paste in new IB image from "show image" to execute image install)



~~~~
        image boot next
        show image
~~~~


Save the changes made for new IB image:

~~~~
        configuration write
~~~~


Activate the new IB image (reboot switch):

~~~~
        reload

~~~~
