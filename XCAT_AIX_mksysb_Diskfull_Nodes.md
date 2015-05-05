<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
- [**Installing AIX using mksysb images**](#installing-aix-using-mksysb-images)
  - [**Define the HMC as an xCAT node**](#define-the-hmc-as-an-xcat-node)
  - [**Discover the LPARs managed by the HMC**](#discover-the-lpars-managed-by-the-hmc)
  - [**Define xCAT cluster nodes**](#define-xcat-cluster-nodes)
  - [**Add IP addresses and hostnames to /etc/hosts**](#add-ip-addresses-and-hostnames-to-etchosts)
  - [**Define xCAT groups (optional)**](#define-xcat-groups-optional)
  - [**Create an operating system image**](#create-an-operating-system-image)
  - [**Define xCAT networks**](#define-xcat-networks)
  - [**Create additional NIM network definitions (optional)**](#create-additional-nim-network-definitions-optional)
  - [**Gather MAC information for the install adapters**](#gather-mac-information-for-the-install-adapters)
  - [**Set up customization scripts (optional)**](#set-up-customization-scripts-optional)
    - [**Add NTP setup script**](#add-ntp-setup-script)
    - [**Add secondary adapter configuration script**](#add-secondary-adapter-configuration-script)
    - [**Configure NIM to use nimsh and SSL**](#configure-nim-to-use-nimsh-and-ssl)
  - [**Create prescripts (optional)**](#create-prescripts-optional)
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


A **mksysb** image is the system backup image created by the AIX **mksysb** command. You can use this image to install other machines or to restore the machine that was the source of the mksysb.


  1. NIM is an AIX tool that enables a cluster administrator to centrally manage the installation and configuration of AIX and optional software on machines within a networked environment. This document assumes you are somewhat familiar with NIM. For more information about NIM, see the IBM AIX Installation Guide and Reference. (&lt;http://www-03.ibm.com/servers/aix/library/index.html&gt;)


Before starting this process it is assumed you have completed the following.

  * An AIX system has been installed to use as an xCAT management node.
  * The cluster network is configured. (The Ethernet network that will be used to perform the network boot of the nodes.)
  * xCAT and prerequisite software has been installed and configured on the management node.
  * Any logical partitions that will be used have already been created using the HMC interfaces.

## **Installing AIX using mksysb images**

### **Define the HMC as an xCAT node**



~~~~
    mkdef -t node -o hmc01 groups="hmc,all" nodetype=ppc hwtype=hmc mgt=hmc username=hscroot password=abc123
~~~~


### **Discover the LPARs managed by the HMC**


Use the **rscan** command to gather the LPAR information. This command can be used to display the LPAR information in several formats and can also write the LPAR information directly to the xCAT database. In this example we will use the "-z" option to create a stanza file that contains the information gathered by **rscan** as well as some default values that could be used for the node definitions.


~~~~
    rscan -z hmc01 > mystanzafile
~~~~



**Note**: The stanza file will contain stanzas for things other than the LPARs. This information must also be defined in the xCAT database. It is not necessary to modify the non-LPAR stanzas in any way.


~~~~
    Server-9117-MMA-SN10F6F3D:
    objtype=node
    hwtype=cec
    nodetype=ppc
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



Since we have put all the node information in a stanza file we can now pass the contents of the file to the **mkdef** command to add the definitions to the xCAT database.




~~~~
    cat mystanzafile | mkdef -z
~~~~


You can use the xCAT **lsdef** command to check the definitions

~~~~
    lsdef -l node01
~~~~


After the node has been defined you can use the **chdef** command to make any additional updates to the definitions, if needed.

### **Add IP addresses and hostnames to /etc/hosts**

Make sure all node hostnames are added to /etc/hosts. Refer to the section titled "Add cluster nodes to the /etc/hosts file" in the following document for details. [XCAT_AIX_Cluster_Overview_and_Mgmt_Node]

### **Define xCAT groups (optional)**

XCAT supports both static and dynamic node groups. See the following  documents for details on using xCAT groups. [XCAT_AIX_Cluster_Overview_and_Mgmt_Node] and [Node_Group_Support]

### **Create an operating system image**

Before we can use a **mksysb** image to install a set of AIX nodes we need to create (or get) a **mksysb** image and define it as a NIM resource. Either a pre-existing image must be provided or some other NIM client machine must be provided as a source for creating the image.

Note: xCAT requires that openssl, openssh and other prerequisite software be installed on the cluster nodes. Make sure this software has been installed on the system that is used to create the **mksysb** backup. (The xCAT xCATaixSSL.bnd and xCATaixSSH.bnd installp bundles files may be of use when installing this software.)

**In this example we'll assume that you have created NIM installation resources and have already installed and configured an AIX node using NIM.** See the xCAT "How-To" "Installing AIX nodes" for details on how to install AIX standalone machines using the "rte" installation method in the following doc: [XCAT_AIX_RTE_Diskfull_Nodes]




**Note**: It is also possible to use an existing **mksysb** image.


An xCAT osimage definition is used to keep track of a unique operating system image. A different osimage definition should be created for each unique operating system that will be used in the cluster. (For example, you may have a specific image for your "I/O" nodes and another for your "compute" nodes.) The definition will be used by other xCAT commands to help automate the installation of the cluster nodes.

In order to use NIM to perform a remote network boot of a cluster node the NIM software must be installed, NIM must be configured, and some basic NIM resources must be created.


**Note:** If you wish to install and configure NIM manually you can run the AIX **nim_master_setup** command

~~~~
    nim_master_setup -a mk_resource=no -a device=<source directory>
~~~~


**Note:** For various reasons it is recommended that you make sure that the primary hostname of the management node is the interface that you will be using to install the nodes. If you do this before you configure NIM then NIM will automatically use it to define the NIM primary network. This will mean that you will not have to create any additional NIM network definitions and could avoid additional complications.

By default, the **mknimimage** command will create the NIM resources in subdirectories of /install. Some of the NIM resources are quite large (1-2G) so it may be necessary to increase the files size limit.

For example, to set the file size limit to "unlimited" for the user "root" you could run the following command.

~~~~
    /usr/bin/chuser fsize=-1 root
~~~~


**It may also be necessary to increase the amount of free space available in the file system that will contain the NIM resources.**

When you run the command you must provide the name of the target NIM machine to use to create the **mksysb** image. You must also provide a SPOT resource that is the same level as the software running on the node. (This is the SPOT resource that you originally used to install the target node.)

For example, to create an osimage named "610sysb" using a node named "node27" as the target source you could run the following command.

~~~~
    mknimimage -m mksysb -n node27 610sysb spot=610spot
~~~~


(Creating the NIM resources could take a while!)

**Note**: In some cases it may also be necessary to increase the file size limit on the target node.

By default the command will create NIM mksysb, spot, and bosinst_data resources. When the command completes it will display the osimage definition which will contain the names of all the NIM resources that were created. The naming convention for the NIM resources that are created is the osimage name followed by the NIM resource type, (ex. " 610sysb_bosinst_data").

For example:

~~~~
    Object name: 610sysb
    bosinst_data=610sysb_bosinst_data
    imagetype=NIM
    mksysb= 610sysb
    nimmethod=mksysb
    nimtype=standalone
    osname=AIX
    spot= 610sysb
~~~~


You can also specify alternate or additional resources on the command line using the "attr=value" option, ("&lt;nim resource type&gt;=&lt;resource name&gt;"). For example, if you want to include a NIM resolv_conf resource named my_resolv_conf you could run the command as follows.

~~~~
    mknimimage -m mksysb -n node27 610sysb spot=610spot resolv_conf= my_resolv_conf
~~~~


**Any additional NIM resources specified on the command line must be previously created using NIM interfaces. **(Which means NIM must already have been configured previously. )

**Note**: Another alternative is to run **mknimimage** without the additional resources and then simply add them to the xCAT osimage definition later. You can add or change the osimage definition at any time. When you initialize and install the nodes xCAT will use whatever resources are specified in the osimage definition.


In some cases you may also want to modify the contents of the NIM resources. For example, you may want to change the bosinst_data file or add to the resolv_conf file etc. For details concerning the NIM resources refer to the NIM documentation.

You can list NIM resource definitions using the AIX **lsnim** command. For example, if the name of your SPOT resource is "610image" then you could get the details by running:

~~~~
    lsnim -l 610image
~~~~



~~~~
    nim -o showres 610image
~~~~


**Note**: The **mknimimage** command will take care of the NIM installation and configuration automatically, however, you can also do this using the standard AIX support. See the AIX documentation for details on using the **nim_master_setup** command or the SMIT "eznim" interface.

### **Define xCAT networks**


**net** The network address.

**mask** The network mask.

**gateway** The network gateway.


In our example we will assume that all the cluster node management interfaces and the xCAT management node interface are on the same network. You can use the xCAT **mkdef** command to define the network.


For example:




~~~~
    mkdef -t network -o net1 net=9.114.113.224 mask=255.255.255.224 gateway=9.114.113.254
~~~~



**Note**: The xCAT definition should correspond to the NIM network definition. If multiple cluster subnets are needed then you will need an xCAT and NIM network definition for each one.

### **Create additional NIM network definitions (optional)**

For the processs described in this document we are assuming that the xCAT management node and the LPARs are all on the same network.

However, depending on your specific situation, you may need to create additional NIM network and route definitions.

NIM network definitions represent the networks used in the NIM environment. When you configure NIM, the primary network associated with the NIM master is automatically defined. You need to define additional networks only if there are nodes that reside on other local area networks or subnets. If the physical network is changed in any way, the NIM network definitions need to be modified.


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
    nim -o change -a routing2='master_net 10.0.0.247 8.124.37.24' clstr_net
~~~~


**Step 4**

Verify the definitions by running the following commands.

~~~~
    lsnim -l master
    lsnim -l master_net
    lsnim -l clstr_net
~~~~


See the NIM documentation for details on creating additional network and route definitions. (IBM AIX Installation Guide and Reference. &lt;http://www-03.ibm.com/servers/aix/library/index.html&gt;)

### **Gather MAC information for the install adapters**

[Gather_MAC_information_for_the_node_boot_adapters](Gather_MAC_information_for_the_node_boot_adapters)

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

See the following documentation for setting up pre,post and postboot scripts: [Postscripts_and_Prescripts].

#### **Add NTP setup script**



For example, if all your nodes belong to the group "compute" then you could add **setupntp** to the group definition by running the following command.

~~~~
    chdef -p -t group -o compute postscripts=setupntp
~~~~


#### **Add secondary adapter configuration script**


#### **Configure NIM to use nimsh and SSL**



Although **nimsh** eliminates the need for **rsh**, in the default configuration it does not provide trusted authentication based on key encryption. To use cryptographic authentication with NIMSH, you can configure NIMSH to use OpenSSL in the NIM environment. When you install OpenSSL on a NIM client, SSL socket connections are established during NIMSH service authentication. Enabling OpenSSL provides SSL key generation and includes all cipher suites supported in SSL version 3.


In order to facilitate the setup of **nimsh**, xCAT provides a sample customization called "confignimsh" that can be used to configure **nimsh** on the cluster nodes.







  * Make sure the AIX openssl fileset gets installed on the management node and all the other cluster nodes. (Which should be done in any case.)
  * On the xCAT management node run the following command.'

~~~~
    nimconfig -c
~~~~


You must also run this command on any service nodes that are being used.




  * Add "confignimsh" to the list of scripts you want run on the nodes


For example, if all your nodes belong to the group "compute" then you could add **confignimsh** to the group definition by running the following command.

~~~~
    chdef -p -t group -o compute postscripts=confignimsh
~~~~



After the nodes boot up you can verify that **nimsh** was set up correctly by running a NIM command such as:

~~~~
     nim -o lslpp <nodename>
~~~~




~~~~
    nimquery -a host=<nodename>
~~~~



Example:

~~~~
    > nimquery -a host=xcatn11
    host:xcatn11.cluster.com:addr:10.2.0.104:mask:255.255.0.0:gtwy:
      10.2.0.200:_pif:en0:_ssl:yes:_psh:no:_res:no:asyn:no:mac:163D0DDAE202:_sslver:
      OpenSSL 0.9.8k 25 Mar 2009:
~~~~





Note: You could also set up **nimsh** at any time using the xCAT **updatenode** command to run the **confignimsh** script on the nodes.

### **Create prescripts (optional)**

Starting with xCAT 2.5, prescript support is provided to run user-provided scripts during the node initialization process. These scripts can be used to help set up specific environments on the servers that handle the cluster node deployment. The scripts will run on the install server for the nodes. (Either the management node or a service node.) A different set of scripts may be specified for each node if desired.




You can specify a script to be run at the beginning of the **nimnodeset** or **mkdsklsnode** command by setting the prescripts-begin node attribute.


You can specify a script to be run at the end of the commands using the prescripts-end node attribute.

See the following documentation for setting up the prescripts: [Postscripts_and_Prescripts]





For example, if you wish to run the foo and bar prescripts at the beginning of the **nimnodeset** command you would run a command similar to the following.




~~~~
    chdef -t node -o node01 prescripts-begin="standalone:foo,bar"
~~~~


When you run the **nimnodeset** command it will start by checking each node definition and will run any scripts that are specified by the prescripts-begin attributes.


Similarly, the last thing the command will do is run any scripts that were specified by the prescripts-end attributes.

### **Create NIM client &amp; group definitions**

You can use the xCAT **xcat2nim** command to automatically create NIM machine and group definitions based on the information contained in the xCAT node and group definitions. By doing this you synchronize the NIM and xCAT names so that you can use the same target names when running either an xCAT or NIM command.






~~~~
    xcat2nim -t node -o aixnodes
~~~~




~~~~
    xcat2nim -t group -o aixnodes
~~~~







~~~~
    xcat2nim -t node -l -o node01-node03
~~~~


### **Initialize the AIX/NIM nodes**

You can use the xCAT **nimnodeset** command to initialize the AIX standalone nodes. This command uses information from the xCAT osimage definition and default values to run the appropriate NIM commands.


For example, to set up all the nodes in the group "aixnodes" to install using the osimage named "610sysb" you could issue the following command.




~~~~
    nimnodeset -i 610sysb aixnodes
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

Initiate a remote network boot request using the xCAT **rnetboot** command when working with servers supported by an HMC. For example, to initiate a network boot of all nodes in the group "aixnodes" you could issue the following command.

~~~~
    rnetboot aixnodes
~~~~


**Note**: If you receive timeout errors from the **rnetboot** command, you may need to increase the default 60-second timeout to a larger value by setting ppctimeout in the site table:

~~~~
    chdef -t site -o clustersite ppctimeout=180
~~~~


If you are working with an AIX Flex blade, you need to execute the **rbootseq** and **rpower** commands to initialize a remote network boot request after the flex blade has been powered on. For example, to initiate a network boot of Flex blades in the group "bladecmm1" you could issue the following command.

~~~~
    rbootseq bnladecmm1 net
    rpower bnladecmm1 reset
~~~~


### **Verify the deployment**

  * You can use the AIX **lsnim** command to see the state of the NIM installation for a particular node, by running the following command on the NIM master:
lsnim -l &lt;clientname&gt;
  * Retry and troubleshooting tips:
  * For p6 lpars, it may be helpful to bring up the HMC web interface in a browser and watch the lpar status and reference codes as the node boots.
  * Verify network connections
  * If the **rnetboot** returns "unsuccessful" for a node, verify that bootp and tftp is configured and running properly.
  * View /etc/bootptab to make sure an entry exists for the node.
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

For example, to remove the "610sysb" osimage definition along with all the associated NIM resources run the following command.

~~~~
    rmnimimage 610sysb
~~~~


If necessary, you can also remove the NIM definitions directly by using NIM commands. See the AIX/NIM documentation for details.


