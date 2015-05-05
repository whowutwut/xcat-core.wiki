<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
- [Installing AIX nodes (using standard NIM rte method)](#installing-aix-nodes-using-standard-nim-rte-method)
  - [**Create an operating system image**](#create-an-operating-system-image)
  - [**Create an image_data resource (optional)**](#create-an-image_data-resource-optional)
  - [**Add additional software**](#add-additional-software)
    - [**Create NIM installp_bundle resources**](#create-nim-installp_bundle-resources)
    - [**Copy the software to the lpp_source resource**](#copy-the-software-to-the-lpp_source-resource)
    - [**Check the osimage**](#check-the-osimage)
  - [**Define xCAT networks**](#define-xcat-networks)
  - [**Create additional NIM network definitions (optional)**](#create-additional-nim-network-definitions-optional)
  - [**Define the HMC as an xCAT node**](#define-the-hmc-as-an-xcat-node)
  - [**Discover the LPARs managed by the HMC**](#discover-the-lpars-managed-by-the-hmc)
  - [**Define xCAT cluster nodes**](#define-xcat-cluster-nodes)
  - [**Add IP addresses and hostnames to /etc/hosts**](#add-ip-addresses-and-hostnames-to-etchosts)
  - [**Define xCAT groups (optional)**](#define-xcat-groups-optional)
  - [**Set up customization scripts (optional)**](#set-up-customization-scripts-optional)
    - [**Add NTP setup script**](#add-ntp-setup-script)
    - [**Add secondary adapter configuration script**](#add-secondary-adapter-configuration-script)
    - [**Configure NIM to use nimsh and SSL.**](#configure-nim-to-use-nimsh-and-ssl)
  - [**Create prescripts (optional)**](#create-prescripts-optional)
  - [**Gather MAC information for the install adapters.**](#gather-mac-information-for-the-install-adapters)
  - [**Create NIM client &amp; group definitions**](#create-nim-client-&amp-group-definitions)
  - [**Initialize the AIX/NIM nodes**](#initialize-the-aixnim-nodes)
  - [**Open a remote console (optional)**](#open-a-remote-console-optional)
  - [**Initiate a network boot**](#initiate-a-network-boot)
  - [**Verify the deployment**](#verify-the-deployment)
- [Cleanup](#cleanup)
  - [**Removing NIM machine definitions**](#removing-nim-machine-definitions)
  - [**Removing NIM resources**](#removing-nim-resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

[TOC]

## Overview


NIM is an AIX tool that enables a cluster administrator to centrally manage the installation and configuration of AIX and optional software on machines within a networked environment. This document assumes you are familiar with NIM. For more information about NIM, see the IBM AIX Installation Guide and Reference. (&lt;http://www-03.ibm.com/servers/aix/library/index.html&gt;)


Before starting this process it is assumed you have completed the following.

  * An AIX system has been installed to use as an xCAT management node.
  * The cluster network is configured. (The Ethernet network that will be used to perform the network boot of the nodes.)
  * xCAT and prerequisite software has been installed and configured on the management node.
  * Any logical partitions that will be used have already been created using the HMC interfaces.

## Installing AIX nodes (using standard NIM rte method)

### **Create an operating system image**

Use the xCAT **mknimimage** command to create an xCAT osimage definition as well as the required NIM installation resources. An xCAT osimage definition is used to keep track of a unique operating system image and how it will be deployed. In order to use NIM to perform a remote network boot of a cluster node the NIM software must be installed, NIM must be configured, and some basic NIM resources must be created. Install the bos.sysmgt.nim.spot and bos.sysmgt.nim.master filesets. Then initialize the NIM master. The **mknimimage** comnand will handle all the NIM setup as well as the creation of the xCAT osimage definition. It will not attempt to reinstall or reconfigure NIM if that process has already been completed. See the **mknimimage man** page for additional details.

**Note:** If you wish to install and configure NIM manually you can run the AIX **nim_master_setup** command (Ex. "nim_master_setup -a mk_resource=no -a device=&lt;source directory&gt;").

**Note:** For various reasons it is recommended that you make sure that the primary hostname of the management node is the interface that you will be using to install the nodes. If you do this before you configure NIM then NIM will automatically use it to define the NIM primary network. This will mean that you will not have to create any additional NIM network definitions and could avoid additional complications.

By default, the **mknimimage** command will create the NIM resources in subdirectories of /install. Some of the NIM resources are quite large (1-2G) so it may be necessary to increase the files size limit. For example, to set the file size limit to "unlimited" for the user "root" you could run the following command.

~~~~
    /usr/bin/chuser fsize=-1 root
~~~~


When you run the command you must provide a source for the installable images. This could be the AIX product media, a directory containing the AIX images, or the name of an existing NIM lpp_source resource. You must also provide a name for the osimage you wish to create. This name will be used for the NIM SPOT resource that is created as well as the name of the xCAT osimage definition. The naming convention for the other NIM resources that are created is the osimage name followed by the NIM resource type, (ex. " 61cosi_lpp_source").

For example, to create an osimage named "610image" using the images contained in the /myimages directory you could run the following command. This will create resources for installing a NIM "standalone" type machine using the NIM "rte" install method. This is the default type created with **mknimimage** command. This type and others can be specified explicitly via flags on the command line. See the **mknimimage** manpage for more details. This command takes a while to complete.

By default the command will create NIM lpp_source, spot, and bosinst_data resources. You can specify alternate or additional resources using the "attr=value" option, ("&lt;nim resource type&gt;=&lt;resource name&gt;"). Additional resources will need to be created in advance via nim and created under /install/nim. An example would be /install/nim/resolv_conf/610image_resolv_conf/resolv.conf.

For example:

~~~~
    mknimimage -s /myimages 610image resolv_conf=610image_resolv_conf
~~~~


**Note**: To populate the /myimages directory you could copy the software from the AIX product media using the AIX gencopy command. For example you could run "gencopy -U -X -d /dev/cd0 -t /myimages all".

**Note**: Another alternative is to run **mknimimage** without the additional resources and then simply add them to the xCAT osimage definition later. You can add or change the osimage definition at any time. When you initialize and install the nodes xCAT will use whatever resources are specified in the osimage definition.

When the command completes it will display the osimage definition which will contain the names of all the NIM resources that were created. The naming convention for the NIM resources that are created is the osimage name followed by the NIM resource type, (ex. " 610image_lpp_source"), except for the SPOT name. The default name for the SPOT resource will be the same as the osimage name.

For example:

~~~~
    lsdef -t osimage -l 610image

    Object name: 610image
    bosinst_data=610image_bosinst_data
    imagetype=NIM
    lpp_source=610image_lpp_source
    nimmethod=rte
    nimtype=standalone
    osname=AIX
    resolv_conf=610image_resolv_conf
    spot= 610image
~~~~





~~~~
    lsnim -l 610image
~~~~



~~~~
    nim -o showres 610image
~~~~


**Note**: The **mknimimage** command will take care of the NIM master installation and configuration automatically, however, you can also do this using the standard AIX support. See the AIX documentation for details on using the **nim_master_setup** command or the SMIT "eznim" interface.

### **Create an image_data resource (optional)**

Starting with xCAT 2.5 support has been added for NIM image_data resources. A NIM image_data resource is a file that contains stanzas of information that is used when creating file systems on the node. To use this support you must create the file , define it as a NIM resource, and add it to the xCAT osimage definition. To help simplify this process xCAT ships a sample image_data file called /opt/xcat/share/xcat/image_data/xCATsnData. This file assumes you will have at least 70G of disk space available. It also sets the physical partition size to 128M.


~~~~
    /var -> 5G
    /opt -> 10G
    / -> 30G
    /usr -> 4G
    /tmp -> 3G
    /home -> 0.12G
    /admin -> 0.12 G
    /livedump -> 0.25G
~~~~



~~~~
    nim -o define -t image_data -a server=master -a location= /install/nim/image_data/myimage_data myimage_data
~~~~


Add this resources to your xCAT osimage definition run:

~~~~
    chdef -t osimage -o 610SNimage image_data=myimage_data
~~~~


For more information on using the image_data resource refer the the AIX/NIM documentation.

### **Add additional software**


#### **Create NIM installp_bundle resources**


Note: If you are using an older version of xCAT you can find sample bundle files included in the core-aix-&lt;version&gt;.tar.gz tar file.

Note: There are two versions of perl-Net_SSLeay.pm rpm listed in the sample bundle files, use perl-Net_SSLeay.pm-1.30-3* for AIX 7.1.2 and older version, use perl-Net_SSLeay.pm-1.55-3* for AIX 7.1.3 and above, see details in xCATaixCN71.bnd and xCATaixSN71.bnd.

Define the bundle file(s) as NIM resources and add them to the xCAT osimage definition.

~~~~
    nim -o define -t installp_bundle -a server=master -a location=/install/nim/installp_bundle/xCATaixCN61.bnd xCATaixCN61
~~~~


Verify the bundle resource was created.

~~~~
    lsnim -l xCATaixCN61
~~~~


Add the bundle resources to your xCAT osimage definition.

~~~~
    chdef -t osimage -o 610image installp_bundle=xCATaixCN61
~~~~


#### **Copy the software to the lpp_source resource**


In this example the xCAT dependency rpms were under /install/xCAT/xcat-dep/6.1. The required installp filesets from the AIX media were copied to /install/post/otherpkgs/aix/ppc64/base. Additional user specified filesets were under /install/post/otherpkgs/aix/ppc64/other. Add them to the lpp_source.

~~~~
    nim -o update -a packages=all -a source=/install/xCAT/xcat-dep/6.1 610imagelpp-source_
    nim -o update -a packages=all -a source=/install/post/otherpkgs/aix/ppc64/base 610image_lpp_source
    nim -o update -a packages=all -a source=/install/post/otherpkgs/aix/ppc64/other 610image_lpp_source
~~~~


**Note:** In newer versions of the dep-aix-&lt;version&gt;.tar.gz tar file the packges are found in subdirectories corresponding to the AIX OS version (ex. 6.1, 71. etc).

#### **Check the osimage**


~~~~
    lsnim -l 610image_lpp_source
~~~~


If your bundle files include rpm entries that use a wildcard (*) you must make sure the lpp_source directory does not contain multiple packages that will match that entry. (NIM will attempt to install multiple version of the same package and produce an error!) To find the location of the lpp_source directories run the "lsnim -l &lt;lpp_source_name&gt;" command. For example:

If the location of your lpp_source resource is "/install/nim/lpp_source/610image_lpp_source/" then you would find rpm packages in "/install/nim/lpp_source/610image_lpp_source/RPMS/ppc" and you would find your installp and emgr packages in "/install/nim/lpp_source/610image_lpp_source/installp/ppc".

Starting with xCAT version 2.4.3 you can use the xCAT **chkosimage** command to do this checking. For example:

~~~~
    chkosimage -V 610image
~~~~


See the **chkosimage** man page for details.

### **Define xCAT networks**


    **net** The network address.
    **mask** The network mask.
    **gateway** The network gateway.



You can use the xCAT **makenetworks** command to gather cluster network information and create xCAT network definitions. See the **makenetworks** man page for details.


In our example we will assume that all the cluster node management interfaces and the xCAT management node interface are on the same network. You can use the xCAT **mkdef** command to define the network.


For example:




~~~~
    mkdef -t network -o net1 net=9.114.113.224 mask=255.255.255.224 gateway=9.114.113.254
~~~~





  * **Note**: The xCAT definition should correspond to the NIM network definition. If multiple cluster subnets are needed then you will need an xCAT and NIM network definition for each one.

### **Create additional NIM network definitions (optional)**

For the processs described in this document we are assuming that the xCAT management node and the LPARs are all on the same network.

However, depending on your specific situation, you may need to create additional NIM network and route definitions.

NIM network definitions represent the networks used in the NIM environment. When you configure NIM, the primary network associated with the NIM master is automatically defined. You need to define additional networks only if there are nodes that reside on other local area networks or subnets. If the physical network is changed in any way, the NIM network definitions need to be modified.


For example, to create the NIM definitions corresponding to the xCAT "clstr_net" network you could run the following command.

~~~~
    xcat2nim -V -t network -o clstr_net
~~~~



**Manual method**


**Step 1**


~~~~
nim -o define -t ent -a net_addr=10.0.0.0 -a snm=255.0.0.0 -a routing1='default 10.0.0.247' clstr_net
~~~~

**Step 2**


~~~~
    nim -o change -a if2='clstr_net xcataixmn 0' -a cable_type2=N/A master
~~~~


**Step 3 - (optional)**

If the new subnet is not directly connected to a NIM master network interface then you should create NIM routing information


~~~~
    nim -o change -a routing2='master_net 10.0.0.241 8.124.37.24' clstr_net
~~~~


**Step 4**

Verify the definitions by running the following commands.

~~~~
    lsnim -l master
    lsnim -l master_net
    lsnim -l clstr_net
~~~~



See the NIM documentation for details on creating additional network and route definitions. (IBM AIX Installation Guide and Reference. &lt;http://www-03.ibm.com/servers/aix/library/index.html&gt;)

### **Define the HMC as an xCAT node**



~~~~
    mkdef -t node -o hmc01 groups="hmc,all" nodetype=ppc hwtype=hmc mgt=hmc username=hscroot password=abc123
~~~~



If xCAT Management Node is in the same service network with HMC, you will be able to discover the HMC and create an xCAT node definition for the HMC automatically.

~~~~
    lsslp -w -s HMC
~~~~



~~~~
    chdef -t node -o hmc01 username=hscroot password=abc123
~~~~


For more details with hardware discovery feature in xCAT, please refer to document:

[XCAT_AIX_Cluster_Overview_and_Mgmt_Node]

[XCAT_System_p_Hardware_Management_for_HMC_Managed_Systems]

### **Discover the LPARs managed by the HMC**


Use the **rscan** command to gather the LPAR information. This command can be used to display the LPAR information in several formats and can also write the LPAR information directly to the xCAT database. In this example we will use the "-z" option to create a stanza file that contains the information gathered by **rscan** as well as some default values that could be used for the node definitions.


~~~~
    rscan -z hmc01 > mystanzafile
~~~~



**Note**: The stanza file will contain stanzas for things other than the LPARs. This information must also be defined in the xCAT database. It is not necessary to modify the non-LPAR stanzas in any way.


~~~~
    Server-9117-MMA-SN10F6F3D:
    objtype=node
    nodetype=ppc
    hwtype=fsp
    id=5
    model=9118-575
    serial=02013EB
    hcp=hmc01
    pprofile=
    parent=Server-9458-10099201WM_A
    groups=fsp,all
    mgt=hmc
    node01:
    objtype=node
    nodetype=ppc,osi
    hwtype=lpar
    id=9
    hcp=hmc01
    pprofile=lpar9
    parent=Server-9117-MMA-SN10F6F3D
    groups=lpar,all
    mgt=hmc
    node02:
    objtype=node
    nodetype=ppc,osi
    hwtype=lpar
    id=7
    hcp=hmc01
    pprofile=lpar6
    parent=Server-9117-MMA-SN10F6F3D
    groups=lpar,all
    mgt=hmc

~~~~


**Note**: The **rscan** command supports an option to automatically create node definitions in the xCAT database. To do this the LPAR name gathered by **rscan** is used as the node name and the command sets several default values. If you use the "-w" option make sure the LPAR name you defined will be the name you want used as your node name.

### **Define xCAT cluster nodes**



Since we have put all the node information in a stanza file we can now pass the contents of the file to the **mkdef** command to add the definitions to the database.




~~~~
    cat mystanzafile | mkdef -z
~~~~


You can use the xCAT **lsdef** command to check the definitions (ex. "lsdef -l node01"). After the node has been defined, you can use the **chdef** command to make any additional updates to the definitions, if needed.

### **Add IP addresses and hostnames to /etc/hosts**

Make sure all node hostnames are added to /etc/hosts. See the following doc:

[XCAT_AIX_Cluster_Overview_and_Mgmt_Node/#populate-the-etchosts-file](XCAT_AIX_Cluster_Overview_and_Mgmt_Node/#populate-the-etchosts-file)

### **Define xCAT groups (optional)**

XCAT supports both static and dynamic node groups. See the following doc for using node groups.

[Node_Group_Support]

### **Set up customization scripts (optional)**

xCAT supports the running of customization scripts on the nodes when they are installed.


  * The running of a set of default customization scripts that are required by xCAT.
You can see what scripts xCAT will run by default by looking at the "xcatdefaults" entry in the xCAT "postscripts" database table. ( I.e. Run "tabdump postscripts".). You can change the default setting by using the xCAT **chtab** or **tabedit** command. The scripts are contained in the /install/postscripts directory on the xCAT management node.
  * The optional running of customization scripts provided by xCAT.
  * The optional running of user-provided customization scripts.


  1. Put a copy of your script in /install/postscripts on the xCAT management node. (Make sure it is executable.)
  2. Set the "postscripts" attribute of the node definition to include the comma separated list of the scripts that you want to be executed on the nodes. The order of the scripts in the list determines the order in which they will be run. For example, if you want to have your two scripts called "foo" and "bar" run on node "node01" you could use the **chdef** command as follows.

~~~~
    chdef -t node -o node01 -p postscripts=foo,bar
~~~~


(The "-p" means to add these to whatever is already set.)

**Note: **The customization scripts are run during the boot process (out of /etc/inittab).

#### **Add NTP setup script**



For example, if all your nodes belong to the group "compute" then you could add **setupntp** to the group definition by running the following command.

~~~~
    chdef -p -t group -o compute postscripts=setupntp
~~~~





#### **Add secondary adapter configuration script**


#### **Configure NIM to use nimsh and SSL.**



Although **nimsh** eliminates the need for **rsh**, in the default configuration it does not provide trusted authentication based on key encryption. To use cryptographic authentication with NIMSH, you can configure NIMSH to use OpenSSL in the NIM environment. When you install OpenSSL on a NIM client, SSL socket connections are established during NIMSH service authentication. Enabling OpenSSL provides SSL key generation and includes all cipher suites supported in SSL version 3.


In order to facilitate the setup of **nimsh**, xCAT provides a sample customization called "confignimsh" that can be used to configure **nimsh** on the cluster nodes.







  * Make sure the AIX openssl fileset gets installed on the management node and all the other cluster nodes. (Which should be done in any case.)
  * On the xCAT management node run the following command.nimconfig -c


You must also run this command on any service nodes that are being used.

  * Add "confignimsh" to the list of scripts you want run on the nodes


For example, if all your nodes belong to the group "compute" then you could add **confignimsh** to the group definition by running the following command.

~~~~
    chdef -p -t group -o compute postscripts=confignimsh
~~~~



After the nodes boot up you can verify that **nimsh** was set up correctly by running a NIM command such as: "nim -o lslpp &lt;nodename&gt;".



~~~~
    "nimquery -a host=<nodename>".
~~~~



Example:




~~~~
    > nimquery -a host=xcatn11
    host:xcatn11.cluster.com:addr:10.2.0.104:mask:255.255.0.0:gtwy:
    10.2.0.200:pif:en0:_ssl:yes:_psh:no:_res:no:asyn:no:mac:163D0DDAE202:_sslver:OpenSSL 0.9.8k 25 Mar 2009:
~~~~





Note: You could also set up **nimsh** at any time using the xCAT **updatenode** command to run the **confignimsh** script on the nodes.

### **Create prescripts (optional)**

Starting with xCAT 2.5, prescript support is provided to run user-provided scripts during the node initialization process. These scripts can be used to help set up specific environments on the servers that handle the cluster node deployment. The scripts will run on the install server for the nodes. (Either the management node or a service node.) A different set of scripts may be specified for each node if desired.




You can specify a script to be run at the beginning of the **nimnodeset** or **mkdsklsnode** command by setting the prescripts-begin node attribute.


You can specify a script to be run at the end of the commands using the prescripts-end node attribute.



    **[action1]:s1,s2...[|action2:s3,s4,s5...]...**


where:

    **action*** is either "standalone" or "diskless"
    **s1,s2..**are the prescripts to run for this action





For example, if you wish to run the foo and bar prescripts at the beginning of the **nimnodeset** command you would run a command similar to the following.




~~~~
    chdef -t node -o node01 prescripts-begin="standalone:foo,bar"
~~~~


When you run the **nimnodeset** command it will start by checking each node definition and will run any scripts that are specified by the prescripts-begin attributes.


Similarly, the last thing the command will do is run any scripts that were specified by the prescripts-end attributes.


For more information about using the xCAT prescript support refer to the following documentation: [Postscripts_and_Prescripts]

### **Gather MAC information for the install adapters.**

[Gather_MAC_information_for_the_node_boot_adapters](Gather_MAC_information_for_the_node_boot_adapters)

### **Create NIM client &amp; group definitions**

You can use the xCAT **xcat2nim** command to automatically create NIM machine and group definitions based on the information contained in the xCAT database. By doing this you synchronize the NIM and xCAT names so that you can use the same target names when running either an xCAT or NIM command.






~~~~
     xcat2nim -t node aixnodes
~~~~




~~~~
    xcat2nim -t group -o aixgrp
~~~~







~~~~
    xcat2nim -t node -l -o node01-node03
~~~~


### **Initialize the AIX/NIM nodes**

You can use the xCAT **nimnodeset** command to initialize the AIX standalone nodes. This command uses information from the xCAT osimage definition and default values to run the appropriate NIM commands.


For example, to set up all the nodes in the group "aixnodes" to install using the osimage named "610image" you could issue the following command.




~~~~
    nimnodeset -V -i 610image aixnodes
~~~~






~~~~
    lsnim -l node01
~~~~



### **Open a remote console (optional)**

You can open a remote console to monitor the boot progress using the xCAT **rcons** command. This command requires that you have **conserver** installed and configured.

**If you wish to monitor a network installation you must run rcons before initiating a network boot.**


~~~~
    makeconservercf
~~~~



~~~~
    rcons node01
~~~~


**Note: You must always run makeconservercf after you define new cluster nodes.**

### **Initiate a network boot**

Initiate a remote network boot request using the xCAT **rnetboot** command. For example, to initiate a network boot of all nodes in the group "aixnodes" you could issue the following command.

~~~~
    rnetboot aixnodes
~~~~


**Note**: If you receive timeout errors from the **rnetboot** command, you may need to increase the default 60-second timeout to a larger value by setting ppctimeout in the site table:

~~~~
    chdef -t site -o clustersite ppctimeout=180
~~~~


### **Verify the deployment**

  * You can use the AIX **lsnim** command to see the state of the NIM installation for a particular node, by running the following command on the NIM master:

~~~~
     lsnim -l <clientname>
~~~~


  * Retry and troubleshooting tips:
  * For p6 lpars, it may be helpful to bring up the HMC web interface in a browser and watch the lpar status and reference codes as the node boots.
  * Verify network connections
  * If the **rnetboot** returns "unsuccessful" for a node, verify that bootp/dhcp and tftp is configured and running properly.
  * For bootp, view /etc/bootptab to make sure an entry exists for the node.
For dhcp, view /etc/dhcpsd.cnf to make sure an entry exists for the node.
  * Verify that the information in /tftpboot/&lt;node&gt;.info is correct.
  * Stop and restart inetd:

~~~~
    stopsrc -s inetd
    startsrc -s inetd
~~~~


  * Stop and restart tftp:

~~~~
    stopsrc -s tftp
    startsrc -s tftp

~~~~




  * Verify NFS is running properly and mounts can be performed with this NFS server:
  * View /etc/exports for correct mount information.
  * Run the showmount and exportfs commands.
  * Stop and restart the NFS and related daemons:

~~~~
    stopsrc -g nfs
    startsrc -g nfs
~~~~


  * Attempt to mount a filesystem from another system on the network.

## Cleanup





### **Removing NIM machine definitions**

Use the xCAT **xcat2nim** command to remove all NIM machine definitions that were created for the specified xCAT nodes. This command will not remove the xCAT node definitions.


For example, to remove the NIM machine definition corresponding to the xCAT node named "node01" you could run the command as follows.




~~~~
    xcat2nim -t node -r node01
~~~~




### **Removing NIM resources**

Use the xCAT **rmnimimage** command to remove all the NIM resources associated with a given xCAT osimage definition. The command will only remove a NIM resource if it is not allocated to a node. You should always clean up the NIM node definitions before attempting to remove the NIM resources. The command will also remove the xCAT osimage definition that is specified on the command line.

For example, to remove the "610image" osimage definition along with all the associated NIM resources run the following command.

~~~~
    rmnimimage -x 610image
~~~~


If necessary, you can also remove the NIM definitions directly by using NIM commands. See the AIX/NIM documentation for details.

