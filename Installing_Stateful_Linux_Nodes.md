This section describes deploying stateful nodes.
There are two options to install your nodes as stateful (diskful) nodes: 

  1. Use ISOs or DVDs, follow the Option 1 , Installing Stateful Nodes using ISOs or DVDs below.
  2. Clone new nodes from a pre-installed/pre-configured node, follow the Option 2,Installing Stateful Nodes Using Sysclone below.


[TOC]



### Option 1: Installing Stateful Nodes Using ISOs or DVDs

This section describes the process for setting up xCAT to install nodes; that is how to install an OS on the disk of each node. 

#### **Create the Distro Repository on the MN**

The [copycds](http://xcat.sourceforge.net/man8/copycds.8.html) command copies the contents of the linux distro media to /install/&lt;os&gt;/&lt;arch&gt; so that it will be available to install nodes with or create diskless images. 

  * Obtain the Redhat or SLES ISOs or DVDs. 
  * If using an ISO, copy it to (or NFS mount it on) the management node, and then run: 
 
~~~~   
    copycds <path>/RHEL6.2-*-Server-x86_64-DVD1.iso
~~~~      

  * If using a DVD, put it in the DVD drive of the management node and run:
 
~~~~      
    copycds /dev/dvd       # or whatever the device name of your dvd drive is
~~~~      

Tip: if this is the same distro version as your management node, create a .repo file in /etc/yum.repos.d with content similar to: 

~~~~     
    [local-rhels6.2-x86_64]
    name=xCAT local rhels 6.2
    baseurl=file:/install/rhels6.2/x86_64
    enabled=1
    gpgcheck=0
~~~~      

This way, if you need some additional RPMs on your MN at a later, you can simply install them using yum. Or if you are installing other software on your MN that requires some additional RPMs from the disto, they will automatically be found and installed. 

#### **Select or Create an osimage Definition**

The copycds command also automatically creates several osimage defintions in the database that can be used for node deployment. To see them: 

~~~~  
    
    lsdef -t osimage          # see the list of osimages
    lsdef -t osimage <osimage-name>          # see the attributes of a particular osimage
~~~~      

From the list above, select the osimage for your distro, architecture, provisioning method (in this case install), and profile (compute, service, etc.). Although it is optional, we recommend you make a copy of the osimage, changing its name to a simpler name. For example: 

~~~~  
    
    lsdef -t osimage -z rhels6.2-x86_64-install-compute | sed 's/^[^ ]\+:/mycomputeimage:/' | mkdef -z
~~~~      

This displays the osimage "rhels6.2-x86_64-install-compute" in a format that can be used as input to mkdef, but on the way there it uses sed to modify the name of the object to "mycomputeimage". 

Initially, this osimage object points to templates, pkglists, etc. that are shipped by default with xCAT. And some attributes, for example otherpkglist and synclists, won't have any value at all because xCAT doesn't ship a default file for that. You can now change/fill in any [osimage attributes](http://xcat.sourceforge.net/man7/osimage.7.html) that you want. A general convention is that if you are modifying one of the default files that an osimage attribute points to, copy it into /install/custom and have your osimage point to it there. (If you modify the copy under /opt/xcat directly, it will be over-written the next time you upgrade xCAT.) 

But for now, we will use the default values in the osimage definition and continue on. (If you really want to see examples of modifying/creating the pkglist, template, otherpkgs pkglist, and sync file list, see the section [Using_Provmethod=osimagename]. Most of the examples there can be used for stateful nodes too.) 

#### **Install a New Kernel on the Nodes (Optional)**

Create a postscript file called (for example) updatekernel: 

~~~~  
    
    vi /install/postscripts/updatekernel
~~~~      

Add the following lines to the file: 

~~~~      
    #!/bin/bash
    rpm -Uivh data/kernel-*rpm
~~~~      

Change the permission on the file: 

~~~~      
    chmod 755 /install/postscripts/updatekernel
~~~~      

Make the new kernel RPM available to the postscript: 

~~~~      
    mkdir /install/postscripts/data
    cp <kernel> /install/postscripts/data
~~~~      

Add the postscript to your compute nodes: 

~~~~      
    chdef -p -t group compute postscripts=updatekernel
~~~~      

Now when you install your nodes (done in a step below), it will also update the kernel. 

Alternatively, you could install your nodes with the stock kernel, and update the nodes afterward using updatenode and the same postscript above, in this case, you need to reboot your nodes to make the new kernel be effective. 

#### **Customize the disk partitioning (Optional)**

By default, xCAT will install the operating system on the first disk in the node. However, you may choose to customize the disk partitioning during the install process and define a specific disk layout. You can do this in one of two ways: 

1\. Partitioning definition configuration file: Create a custom osimage file that contains the correct disk partitioning definition. The nodeset command will insert the contents of this file directly into the generated autoinst configuration file that will be used by the OS installer (e.g. kickstart for RedHat, AutoYaST for SLES). The file must be formatted for that installer. For example, for a SLES AutoYaST install, you might create a file called /install/custom/my-partitions, containing: 
    
      <drive>
         <device>XCATPARTITIONHOOK</device>
         <initialize config:type="boolean">true</initialize>
         <use>all</use>
         <partitions config:type="list">
           <partition>
             <create config:type="boolean">true</create>
             <filesystem config:type="symbol"<swap>/filesystem>
             <format config:type="boolean">true</format>
             <mount>swap</mount>
             <mountby config:type="symbol"<path>/mountby>
             <partition_nr config:type="integer"<1>/partition_nr>
             <partition_type>primary</partition_type>
             <size>32G</size>
           </partition>
           <partition>
             <create config:type="boolean">true</create>
             <filesystem config:type="symbol">ext3</filesystem>
             <format config:type="boolean">true</format>
             <mount>/</mount>
             <mountby config:type="symbol">path</mountby>
             <partition_nr config:type="integer"<2>/partition_nr>
             <partition_type>primary</partition_type>
             <size>64G</size>
           </partition>
         </partitions>
       </drive>
    

    Then use this file in your osimage: 

~~~~      

      chdef -t osimage <osimagename> partitionfile=/install/custom/my-partitions
~~~~      

    When nodeset runs and generates the /install/autoinst file for a node, it will replace the #XCAT_PARTITION_START#...#XCAT_PARTITION_END# directives from your osimage template with the contents of your custom partitionfile. 

2\. Partitioning definition script: Create a shell script that will be run on the node during the install process to dynamically create the disk partitioning definition. This script will be run during the OS installer %pre script execution and must write the correct partitioning definition into the file /tmp/partitionfile on the node. For example, for a RedHat kickstart install, you might create a file called /install/custom/my-partitions.sh, containing: 
 
~~~~     
     echo "part swap --size 1024" > /tmp/partitionfile
     echo "part / --size 1 --grow --fstype ext3" >> /tmp/partitionfile
~~~~ 
     
Then assign this script to your osimage: 

~~~~  
         chdef -t osimage <osimagename> partitionfile='s:/install/custom/my-partitions.sh'
~~~~  

    Note the 's:' preceding the filename tells nodeset that this is a script. When nodeset runs and generates the /install/autoinst file for a node, it will add the execution of the contents of this script to the %pre section of that file. The nodeset command will then replace the #XCAT_PARTITION_START#...#XCAT_PARTITION_END# directives from the osimage template file with "%include /tmp/partitionfile" to dynamically include the tmp definition file your script created. 

#### **\[SLES\] set the netwait kernel parameter (Optional)**

If there are quite a few(e.g. 12) network adapters on the SLES compute nodes, the os provisioning progress might hang because that the kernel would timeout waiting for the network driver to initialize. The symptom is the compute node could not find os provisioning repository, the error message is "Please make sure your installation medium is available. Retry?".

To avoid this problem, you could specify the kernel parameter "netwait" to have the kernel wait the network adapters initialization. On a node with 12 network adapters, the netwait=60 did the trick.

~~~~
  chdef <nodename> -p addkcmdline="netwait=60"
~~~~

#### **Update the Distro at a Later Time**

After the initial install of the distro onto nodes, if you want to update the distro on the nodes (either with a few updates or a new SP) without reinstalling the nodes: 

  * create the new repo using copycds: 

~~~~  
    
    copycds <path>/RHEL6.3-*-Server-x86_64-DVD1.iso
~~~~      

     Or, for just a few updated rpms, you can copy the updated rpms from the distributor into a directory under /install and run createrepo in that directory. 

  * add the new repo to the pkgdir attribute of the osimage: 

~~~~      
    chdef -t osimage rhels6.2-x86_64-install-compute -p pkgdir=/install/rhels6.3/x86_64
    
~~~~ 
 
     Note: the above command will add a 2nd repo to the pkgdir attribute. This is only supported for xCAT 2.8.2 and above. For earlier versions of xCAT, omit the -p flag to replace the existing repo directory with the new one. 

  * run the ospkgs postscript to have yum update all rpms on the nodes 

~~~~      
    updatenode compute -P ospkgs
~~~~      

### Option 2: Installing Stateful Nodes Using Sysclone

This section describes how to install or configure a diskful node (we call it a golden-client), capture an osimage from this golden-client, then the osimage can be used to install/clone other nodes. See [Using_Clone_to_Deploy_Server](Using_Clone_to_Deploy_Server) for more information.

Note: this support is available in xCAT 2.8.2 and above. 

#### **Install or Configure the Golden Client**

If you want to use the **sysclone** provisioning method, you need a golden-client. In this way, you can customize and tweak the golden-client’s software and configuration according to your needs, and verify it’s proper operation. Once the image is captured and deployed, the new nodes will behave in the same way the golden-client does. 

To install a golden-client, follow the section [Installing_Stateful_Linux_Nodes#Option_1:_Installing_Stateful_Nodes_Using_ISOs_or_DVDs](Installing_Stateful_Linux_Nodes/#option-1-installing-stateful-nodes-using-isos-or-dvds). 

To install the systemimager rpms on the golden-client, do these steps on the mgmt node: 

  * Download the xcat-dep tarball which includes systemimager rpms. (You might already have the xcat-dep tarball on the mgmt node.) 

    Go to [xcat-dep](http://sourceforge.net/projects/xcat/files/xcat-dep/2.x_Linux) and get the latest xCAT dependency tarball. Copy the file to the management node and untar it in the appropriate sub-directory of /install/post/otherpkgs. For example: 

~~~~   
    (For RH/CentOS):    
    mkdir -p /install/post/otherpkgs/rhels6.3/x86_64/xcat
    cd /install/post/otherpkgs/rhels6.3/x86_64/xcat
    tar jxvf xcat-dep-*.tar.bz2
     
    

    (For SLES):  
    mkdir -p /install/post/otherpkgs/sles11.3/x86_64/xcat
    cd /install/post/otherpkgs/sles11.3/x86_64/xcat
    tar jxvf xcat-dep-*.tar.bz2
~~~~      

  * Add the sysclone otherpkglist file and otherpkgdir to osimage definition that is used for the golden client, and then use updatenode to install the rpms. For example: 

~~~~  
    (For RH/CentOS): 
    chdef -t osimage -o <osimage-name> otherpkglist=/opt/xcat/share/xcat/install/rh/sysclone.rhels6.x86_64.otherpkgs.pkglist
    chdef -t osimage -o <osimage-name> -p otherpkgdir=/install/post/otherpkgs/rhels6.3/x86_64
    updatenode <my-golden-cilent> -S
    

 
    (For SLES):  
    chdef -t osimage -o <osimage-name> otherpkglist=/opt/xcat/share/xcat/install/sles/sysclone.sles11.x86_64.otherpkgs.pkglist
    chdef -t osimage -o <osimage-name> -p otherpkgdir=/install/post/otherpkgs/sles11.3/x86_64
    updatenode <my-golden-cilent> -S
~~~~      

#### **Capture image from the Golden Client **

On the mgmt node, use [imgcapture](http://xcat.sourceforge.net/man1/imgcapture.1.html) to capture an osimage from the golden-client. 
 
~~~~     
    imgcapture <my-golden-client> -t sysclone -o <mycomputeimage>
~~~~      

Tip: when imgcapture is run, it pulls the osimage from the golden-client, and creates the image files system and a corresponding osimage definition on the xcat management node.

~~~~
 lsdef -t osimage <mycomputeimage> to check the osimage attributes. 
~~~~

