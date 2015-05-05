<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
- [The synclist file](#the-synclist-file)
  - [**The Format of synclist file**](#the-format-of-synclist-file)
  - [**An example of synclist file**](#an-example-of-synclist-file)
    - [**postscript support**](#postscript-support)
    - [Advanced synclist file features (EXECUTE, EXECUTEALWAYS,APPEND, MERGE)](#advanced-synclist-file-features-execute-executealwaysappend-merge)
  - [The location of synclist file for updatenode and install process](#the-location-of-synclist-file-for-updatenode-and-install-process)
- [Run xdcp command to perform Syncing File action](#run-xdcp-command-to-perform-syncing-file-action)
- [Synchronizing Files during the installation process](#synchronizing-files-during-the-installation-process)
  - [Hierarchy and Service Nodes](#hierarchy-and-service-nodes)
  - [Diskfull installation](#diskfull-installation)
  - [Diskless Installation](#diskless-installation)
  - [Statelite Installation](#statelite-installation)
- [Run the Sync'ing File action in the creating diskless image process](#run-the-syncing-file-action-in-the-creating-diskless-image-process)
- [Run the Syncing File action in the updatenode process](#run-the-syncing-file-action-in-the-updatenode-process)
- [Run the Syncing File action periodically](#run-the-syncing-file-action-periodically)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](http://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png) 

[TOC]

## Overview

Synchronizing (sync) files to the nodes is a feature of xCAT used to distribute specific files from the management node to the new-deploying or deployed nodes. 


Generally, the specific files are usually the system configuration files for the nodes in the /etc/directory, like /etc/hosts, /etc/resolve.conf; it also could be the application programs configuration files for the nodes. The advantages of this function are: it can parallel sync files to the nodes or nodegroup for the installed nodes; it can automatically sync files to the newly-installing node after the installation. Additionally, this feature also supports the flexible format to define the synced files in a configuration file, called 'synclist'. 


  
xdcp command supplies the basic Syncing File function. If the '-F synclist' option is specified in the xdcp command, it syncs files configured in the synclist to the nodes. If the '-i PATH' option is specified with '-F synclist', it syncs files to the root image located in the PATH directory. (Note: the '-i PATH' option is only supported for Linux nodes) 

xdcp supports hierarchy where service nodes are used. If a node is serviced by a service node, xdcp will sync the files to the service node first, then sync the files from service node to the compute node. The files are place in an intermediate directory on the service node defined by the SNsyncfiledir attribute in the site table. The default is /var/xcat/syncfiles. 

Since 'updatenode -F' calls the xdcp to handle the Syncing File function, the 'updatenode -F' also supports the hierarchy. 

  
For a new-installing nodes, the Syncing File action will be triggered when performing the postscripts for the nodes. A special postscript named 'syncfiles' is used to initiate the Syncing File process. 


**If installing nodes in a hierarchical configuration, you must sync the Service Nodes first to make sure they are updated. The compute nodes will be sync'd from their service nodes. In 2.6 or later, you can use the updatenode &lt;computenodes&gt; -f command to sync all the service nodes for range of compute nodes provided.** ****

For an installed nodes, the Syncing File action happens when performing the 'updatenode -F' or 'xdcp -F synclist' command to update a nodes. If performing the 'updatenode -F', it figures out the location of the synclist files for all the nodes and classify the nodes which using same synclist file and then calls the 'xdcp -F synclist' to sync files to the nodes. 

## The synclist file

### **The Format of synclist file**


  

~~~~    
    path_of_src_file1 -> path_of_dst_file1
    path_of_src_file1 -> path_of_dst_directory ( must end in / if only one file to sync) 2.5 or later
    path_of_src_file1 path_of_src_file2 ... -> path_of_dst_directory
~~~~     

  



Since the synclist file is for common purpose, the target node need not be configured in it. 

  
Example: the following synclist formats are supported: 

  
sync file /etc/file2 to the file /etc/file2 on the node (with same file name) 
 
~~~~    
    /etc/file2 -> /etc/file2
~~~~     

sync file /etc/file2 to the file /etc/file3 on the node (with different file name) 

~~~~     
    /etc/file2 -> /etc/file3
~~~~     

sync file /etc/file4 to the file /etc/tmp/file5 on the node( different file name and directory). The directory will be automatically created for you. 

~~~~     
    /etc/file4 -> /etc/tmp/file5
~~~~     

sync the multiple files /etc/file1, /etc/file2, /etc/file3, ... to the directory /tmp/etc (/tmp/etc must be a directory when multiple files are synced at one time). If the directory does not exist, xdcp will create it. 

~~~~     
    /etc/file1 /etc/file2 /etc/file3 -> /tmp/etc
~~~~     

sync file /etc/file2 to the file /etc/file2 on the node ( with the same file name) (2.5 or later) 
 
~~~~    
    /etc/file2 -> /etc/
~~~~     

sync all files in /home/mikev to directory /home/mikev on the node (2.5 or later) 
  
~~~~   
    /home/mikev/* -> /home/mikev/
~~~~     

Note: Don't try to sync files to the read only directory on the target node. 

### **An example of synclist file**

Assume a user wants to sync files to a node as following, the corresponding entries should be added in a synclist file. 

Sync the file /etc/common_hosts to the two places on the target node: put one to the /etc/hosts, the other to the /tmp/etc/hosts. Following configuration entries should be added: 

~~~~     
    /etc/common_hosts -> /etc/hosts
    /etc/common_hosts -> /tmp/etc/hosts
~~~~     

  
Sync files in the directory/tmp/prog1 to the directory /prog1 on the target node, and the postfix '.tmpl' needs to be removed on the target node. (directory /tmp/prog1/ contains two files: conf1.tmpl and conf2.tmpl) Following configuration entries should be added: 

~~~~     
    /tmp/prog1/conf1.tmpl -> /prog1/conf1
    /tmp/prog1/conf2.tmpl -> /prog1/conf2
~~~~     

  
Sync the files in the directory /tmp/prog2 to the directory /prog2 with same name on the target node. (directory /tmp/prog2 contains two files: conf1 and conf2) Following configuration entries should be added: 

~~~~     
    /tmp/prog2/conf1 /tmp/prog2/conf2 -> /prog2
~~~~     

  
Sample synclist file 

~~~~     
    /etc/common_hosts -> /etc/hosts
    /etc/common_hosts -> /tmp/etc/hosts
    /tmp/prog1/conf1.tmpl -> /prog1/conf1
    /tmp/prog1/conf2.tmpl -> /prog1/conf2
    /tmp/prog2/conf1 /tmp/prog2/conf2 -> /prog2
    /tmp/* -> /tmp/ ( 2.5 or later)
    /etc/testfile -> /etc/ ( 2.5 or later)
~~~~     

If the above syncfile is performed by the updatenode/xdcp commands, or performed in a node installation process, the following files will exist on the target node with the following contents. 

~~~~     
    /etc/hosts(It has the same content with /etc/common_hosts on the MN)
    /tmp/etc/hosts(It has the same content with /etc/common_hosts on the MN)
    /prog1/conf1(It has the same content with /tmp/prog1/conf1.tmpl on the MN)
    /prog1/conf2(It has the same content with /tmp/prog1/conf2.tmpl on the MN)
    /prog2/conf1(It has the same content with /tmp/prog2/conf1 on the MN)
    /prog2/conf2(It has the same content with /tmp/prog2/conf2 on the MN)
~~~~     

#### **postscript support**

As of **xCAT 2.6**, after you define the files to rsync in the syncfile, you can add an **EXECUTE:** clause in the syncfile. The **EXECUTE:** clause will list all the postscripts that you would like to run after the files are sync'd to the node. The postscript file must be of the form **filename.post**, where filename is the name of the **from** file, reside in the same directory as **filename**, and be executable. If the file **filename** is rsync'd to the node, then the **filename.post** will automatically be run on the node. If the file **filename** is not updated on the node, the **filename.pos**t will not be run. 

Putting the **filename.post** in the rsyncfile to rsync to the node is required for hierarchical clusters. It is optional for non-hierarchical cluster. 

#### Advanced synclist file features (EXECUTE, EXECUTEALWAYS,APPEND, MERGE)

As of **xCAT 2.8**, after you define the files to rsync in the syncfile, you can add an **EXECUTEALWAYS** clause in the syncfile. The **EXECUTEALWAYS** clause will list all the postscripts you would always like to run after the files are sync'd, whether or not any file is actually updated. The files in this list must be added to the list of files to rsync, if hierarchical. 

For example, your rsyncfile may look like this. **Note: the path to the file to EXECUTE, is the location of the *.post file on the MN.**
 
~~~~    
    /tmp/share/file2  -> /tmp/file2
    /tmp/share/file2.post -> /tmp/file2.post (required for hierarchical clusters)
    /tmp/share/file3 -> /tmp/file3
    /tmp/share/file3.post -> /tmp/file3.post (required for hierarchical clusters)
    /tmp/myscript1 -> /tmp/myscript1
    /tmp/myscript2 -> /tmp/myscript2
    # the below are postscripts
    EXECUTE:
    /tmp/share/file2.post
    /tmp/share/file3.post
    EXECUTEALWAYS:  ( only in 2.8 and later)
    /tmp/myscript1
    /tmp/myscript2
~~~~     

If /tmp/file2 is updated on the node in /tmp/file2, then /tmp/file2.post is automatically run on that node. If /tmp/file3 is updated on the node in /tmp/filex, then /tmp/file3.post is automatically run on that node. 

As of xCAT 2.8, you can add an **APPEND** clause to your syncfile. 


For example, your synclist file may look like this: 

~~~~     
    /tmp/share/file2  ->  /tmp/file2
    /tmp/share/file2.post -> /tmp/file2.post
    /tmp/share/file3  ->  /tmp/filex
    /tmp/share/file3.post -> /tmp/file3.post
    /tmp/myscript -> /tmp/myscript
    # the below are postscripts
    EXECUTE:
    /tmp/share/file2.post
    /tmp/share/file3.post
    EXECUTEALWAYS:
    /tmp/myscript
    APPEND:
    /etc/myappenddir/appendfile -> /etc/mysetup/setup
    /etc/myappenddir/appendfile2 -> /etc/mysetup/setup2
~~~~     

When you use the APPEND clause, the file (left) of the arrow is appended to the file right of the arrow. In this example, /etc/myappenddir/appendfile is appended to /etc/mysetup/setup file, which must already exist on the node. The /opt/xcat/share/xcat/scripts/xdcpappend.sh is used to accomplish this. 


Note: no order of execution may be assumed by the order that the EXECUTE,EXECUTEALWAYS and APPEND clause fall in the synclist file. 

As of xCAT 2.8, you can add an **MERGE** clause to your syncfile. This is only supported on Linux. 


For example, your synclist file may look like this: 

~~~~     
    /tmp/share/file2  ->  /tmp/file2
    /tmp/share/file2.post -> /tmp/file2.post
    /tmp/share/file3  ->  /tmp/filex
    /tmp/share/file3.post -> /tmp/file3.post
    /tmp/myscript -> /tmp/myscript
    # the below are postscripts
    EXECUTE:
    /tmp/share/file2.post
    /tmp/share/file3.post
    EXECUTEALWAYS:
    /tmp/myscript
    MERGE:
    /etc/mydir/mergepasswd -> /etc/passwd
    /etc/mydir/mergeshadow -> /etc/shadow
    /etc/mydir/mergegroup -> /etc/group
~~~~     

When you use the MERGE clause, the file (left) of the arrow is merged into the file right of the arrow. It will replace any common userid's found in those files and add new userids. The /opt/xcat/share/xcat/scripts/xdcpmerge.sh is used to accomplish this. 

  


Note: no order of execution may be assumed by the order that the EXECUTE,EXECUTEALWAYS,APPEND and MERGE clause fall in the synclist file. 

### The location of synclist file for updatenode and install process

[The_location_of_synclist_file_for_updatenode_and_install_process](The_location_of_synclist_file_for_updatenode_and_install_process) 

## Run xdcp command to perform Syncing File action

xdcp command supplies three options '-F' , -s, and '-i' to support the Syncing File function. 

  * -F|--File rsync input file 

Specifies the full path to the synclist file that will be used to build the rsync command 

  * -s 

Specifies to rsync to the service nodes only for the input compute noderange. 

  * -i|--rootimg install image for Linux 

Specifies the full path to the install image on the local node. By default, if the -F option is specified, the 'rsync' command is used to perform the syncing file function. For the rsync in xdcp, only the ssh remote shell is supported for rsync.xdcp uses the '-Lpotz' as the default flags to call the rsync command. More flags for rsync command can be specified by adding '-o' flag to the call to xdcp. 

  
For example: 

  
Using xdcp '-F' option to sync files which are listed in the /install/custom/commonsyncfiles/compute.synclist directory to the node group named 'compute'. If the node group compute is serviced by servicenodes, then the files will be automatically staged to the correct service nodes, and then synced to the compute nodes from those service nodes. The files will be stored in /var/xcat/syncfiles directory on the service nodes by default, or in the directory indicated in the site.SNsyncfiledir attribute. See -s option below. 
  
~~~~   
    xdcp compute -F /install/custom/commonsynfiles/compute.synclist
~~~~     

For Linux nodes, using xdcp '-i' option with '-F' to sync files created in the /install/custom/install/sles11/compute.synclist to the osimage in the directory /install/netboot/sles11/ppc64/compute/rootimg 
    
~~~~  
   xdcp -i /install/netboot/sles11/ppc64/compute/rootimg -F /install/custom/install/sles11
     /compute.synclist
~~~~     

Using the xdcp '-s' option to sync the files only to the service nodes for the node group named 'compute'. The files will be placed in the default /var/xcat/syncfiles directory or in the directory as indicated in the site.SNsyncfiledir attribute. If you want the files synched to the same directory on the service node that they come from on the Management Node, set site.SNsyncfiledir=/. This can be setup before a node install, to have the files available to be synced during the install. 

  

~~~~     
    xdcp compute -s -F /install/custom/install/sles11/compute.synclist
~~~~     

## Synchronizing Files during the installation process


~~~~     
    tabdump policy
    #priority,name,host,commands,noderange,parameters,time,rule,comments,disable
    .
    .
    "4.6",,,"syncfiles",,,,"allow",,
    .
    .
~~~~     

### Hierarchy and Service Nodes

If using Service nodes to manage you nodes, you should make sure that the service nodes have been synchronized with the latest files from the Management Node before installing. As of xCAT 2.6.6, the updatenode command can do this for you. If you have a group of compute nodes (compute) that are going to be installed that are serviced by SN1, then run the following before the install to sync the current files to SN1. Note: the noderange is the compute node names, updatenode will figure out which service nodes need updating. 
  
~~~~   
    updatenode compute -f
~~~~     

### Diskfull installation


  


  * Create the synclist file with the entries indicating which files should be synced. Section 2.1 and 2.2 is a good example for how to create the synclist file.) 
  * For Linux:Put the synclist into the proper location for the node type (refer Linux part of 

[Sync-ing_Config_Files_to_Nodes/#the-location-of-synclist-file-for-updatenode-and-install-process](Sync-ing_Config_Files_to_Nodes/#the-location-of-synclist-file-for-updatenode-and-install-process)



Make sure your postscripts table has the syncfiles postscript listed: 

~~~~     
    tabdump postscripts
    #node,postscripts,postbootscripts,comments,disable
    "xcatdefaults","syslog,remoteshell,syncfiles","otherpkgs",,
~~~~     

  * For AIX:Set the full path of synclist file as the value of the osimage.synclists attribute. 

  


  


### Diskless Installation



Also the files will always be re-synced during the booting up of the diskless node. 

### Statelite Installation

**The function is not supported for NFS-based statelite installations.** For NFS-based statelite installations to sync files you should use the read-only option for files/directories listed in litefile table with source location specified in the litetree table. For more information on using setting up Statelite installs, see [XCAT_Linux_Statelite]. 

## Run the Sync'ing File action in the creating diskless image process

For the Linux and AIX nodes, different approaches are used to create the diskless image. The Sync'ing File action is also different. 

  
Linux:

For Linux nodes, the packimage command is used to prepare the root image files and package the root image. The Syncing File action is performed here. 

  
Steps to make the Sync'ing File working in the packimage command: 

  * Prepare the synclist file and put it into the appropriate location as describe above in
[Sync-ing_Config_Files_to_Nodes/#the-location-of-synclist-file-for-updatenode-and-install-process](Sync-ing_Config_Files_to_Nodes/#the-location-of-synclist-file-for-updatenode-and-install-process)


  * Run packimage as is normally done. 

AIX:

For AIX nodes, the xCAT mknimimage command may be used to synchronize files in an AIX diskless image. The will use the information in the “synclists” file to update the appropriate NIM SPOT resource. To have files automatically synchronized when creating an AIX diskless image. 

  


  * Prepare the synclist file. 
  * Run the **mknimimage** command to create the initial diskless image. Provide the name of the synclist file on the command line using an “attr=value” pair. ( ex. synclists=”/install/mysyncfile”) 


## Run the Syncing File action in the updatenode process

If run updatenode command with -F option, it syncs files which configured in the synclist to the nodes. updatenode does not sync images, use xdcp -i -F option to sync Linux images. 

updatenode can be used to sync files to to diskfull or diskless nodes. updatenode cannot be used to sync files to statelite nodes. 

  
Steps to make the Syncing File working in the 'updatenode -F' command: 

  1. Create the synclist file with the entries indicating which files should be synced. (Section 2.1 and 2.2 is a good example for how to create the synclist file.) 
  2. For Linux:Put the synclist into the proper location (refer to Linux part of section 2.3). 
  3. For AIX: Set the full path of synclist file as the value of the osimage.synclists attribute (refer to AIX part of section 2.3). 
  4. Run the 'updatenode node -F' command to initiate the Syncing File action. 

_Note: Since Syncing File action can be initiated by the 'updatenode -F' flag, the 'updatenode -P' does NOT support to re-run the 'syncfiles' postscript, even if you specify the 'syncfiles' postscript in the updatenode command line or set the 'syncfiles' in the postscripts.postscripts attribute._

## Run the Syncing File action periodically

If the admins want to run the Syncing File action automatically or periodically, the 'xdcp -F', 'xdcp -i -F' and 'updatenode -F' commands can be used in the script, crontab or FAM directly. 

  
For example: 

Use the cron daemon to sync files in the /install/custom/install/sles/compute.sles11.synclist to the nodegroup 'compute' every 10 minutes by the xdcp command by adding this to crontab. 

~~~~     
    */10 * * * * root /opt/xcat/bin/xdcp compute -F /install/custom/install
     /sles/compute.sles11.synclist
~~~~     

Use the cron daemon to sync files for the nodegroup 'compute' every 10 minutes by updatenode command. 

~~~~     
    */10 * * * * root /opt/xcat/bin/updatenode compute -F
~~~~     
