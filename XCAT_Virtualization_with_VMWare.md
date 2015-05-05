<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Introduction](#introduction)
- [Install the vmware sdk](#install-the-vmware-sdk)
  - [Download the vmware sdk](#download-the-vmware-sdk)
  - [Uncompress the vmware sdk tar ball](#uncompress-the-vmware-sdk-tar-ball)
  - [Install the vmware sdk](#install-the-vmware-sdk-1)
  - [Check the installation](#check-the-installation)
- [Install the ESXi](#install-the-esxi)
  - [Download the ESXi iso from vmware web site. (In this document, the ESXi4.1 will be used as an example)](#download-the-esxi-iso-from-vmware-web-site-in-this-document-the-esxi41-will-be-used-as-an-example)
  - [Run copycds command to copy the ESXi files into the xCAT installation directory](#run-copycds-command-to-copy-the-esxi-files-into-the-xcat-installation-directory)
  - [Define the node as ESXi host (The node name is esxihost)](#define-the-node-as-esxi-host-the-node-name-is-esxihost)
  - [Add the vmware entry in the passwd table](#add-the-vmware-entry-in-the-passwd-table)
  - [Run xCAT command to prepare and install the esxihost node](#run-xcat-command-to-prepare-and-install-the-esxihost-node)
  - [Check the installation result](#check-the-installation-result)
- [Define the virtual machines base on the ESXi host](#define-the-virtual-machines-base-on-the-esxi-host)
  - [Define a virtual machine node (The node name is vm1)](#define-a-virtual-machine-node-the-node-name-is-vm1)
  - [Using vCenter to perform the vm management](#using-vcenter-to-perform-the-vm-management)
  - [Define the vmstorage attribute for the virtual machine node](#define-the-vmstorage-attribute-for-the-virtual-machine-node)
    - [Use the NFS type of storage](#use-the-nfs-type-of-storage)
    - [Use the VMFS type of storage](#use-the-vmfs-type-of-storage)
  - [Define the vmnics attribute for a virtual machine node](#define-the-vmnics-attribute-for-a-virtual-machine-node)
  - [An example of virtual machine node which has been defined correctly](#an-example-of-virtual-machine-node-which-has-been-defined-correctly)
- [Create a virtual machine node](#create-a-virtual-machine-node)
- [Change the definition of a virtual machine node](#change-the-definition-of-a-virtual-machine-node)
  - [Add another disk](#add-another-disk)
  - [Remove a hard disk from a virtual machine node but keep the storage files.](#remove-a-hard-disk-from-a-virtual-machine-node-but-keep-the-storage-files)
  - [Remove a hard disk permanently from a virtual machine node](#remove-a-hard-disk-permanently-from-a-virtual-machine-node)
  - [Change the memory size to 1024M for the virtual machine node (The default unit is M)](#change-the-memory-size-to-1024m-for-the-virtual-machine-node-the-default-unit-is-m)
  - [Change the cpu number to 2 for a virtual machine node](#change-the-cpu-number-to-2-for-a-virtual-machine-node)
- [Remove a virtual machine node](#remove-a-virtual-machine-node)
  - [Remove the virtual machine vm1 but keep the related files of the vm1](#remove-the-virtual-machine-vm1-but-keep-the-related-files-of-the-vm1)
  - [Remove a virtual machine node and related files permanently](#remove-a-virtual-machine-node-and-related-files-permanently)
- [Clone a virtual machine node](#clone-a-virtual-machine-node)
  - [Create a vmmaster](#create-a-vmmaster)
  - [Clone two new virtual machine nodes from vmmaster vmm1](#clone-two-new-virtual-machine-nodes-from-vmmaster-vmm1)
- [Install a virtual machine node](#install-a-virtual-machine-node)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](http://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

[TOC]

## Introduction

ESXi is a .bare-metal. hypervisor architecture which can be used to create and manage the virtual machines. A .bare-metal. server which installed ESXi will be a host machine of virtual machines. A host machine can be used to create, remove and modify the virtual machine. For xCAT to manage the ESXi virtual machine, the ESXi has to be installed on a server first, and then use the ESXi to create the virtual machines. Base on the virtual machine, the Operating System can be deployed on the virtual machine.


## Install the vmware sdk

xCAT manages the vmware virtual machines through the vmware sdk, so the vmware sdk must be installed first before running the virtual machines management commands.


### Download the vmware sdk


~~~~
    http://communities.vmware.com/community/developer/forums/vsphere_sdk_perl
~~~~


For Linux, the name of vmware sdk tar ball looks like:VMware-vSphere-Perl-SDK-4.1.0-254719.x86_64.tar.gz


### Uncompress the vmware sdk tar ball

~~~~
    gunzip VMware-vSphere-Perl-SDK-4.1.0-254719.x86_64.tar.gz
    tar xvf VMware-vSphere-Perl-SDK-4.1.0-254719.x86_64.tar
~~~~


### Install the vmware sdk

~~~~
    cd vmware-vsphere-cli-distrib/
    ./vmware-install.pl
~~~~


### Check the installation

After the installation, you can find more tools and perl modules in the directory /usr/lib/vmware-vcli.


## Install the ESXi

Note: There are some hardware that are NOT supported by ESXi. For these kinds of hardware, the installation process will hang at loading install.vgz. The error message is .module install.vgz: MBI-0x00010018, entry=0x004024a..


### Download the ESXi iso from vmware web site. (In this document, the ESXi4.1 will be used as an example)

For evaluation, a no cost version of ESXi can be downloaded from the vmware web site:
https://www.vmware.com/tryvmware/index.php?p=free-esxi&amp;lp=1


### Run copycds command to copy the ESXi files into the xCAT installation directory

~~~~
copycds VMware-VMvisor-Installer-4.1.0-260247.x86_64.iso
~~~~



### Define the node as ESXi host (The node name is esxihost)

Define the node as a common xCAT node.
Following two attributes need to be set correctly:


~~~~
    chdef esxihost os=esxi4.1
    chdef esxihost profile=base
~~~~


### Add the vmware entry in the passwd table

~~~~
    chtab key=vmware passwd.username="root" passwd.password="cluster"
~~~~


### Run xCAT command to prepare and install the esxihost node

~~~~
    makedhcp esxihost
    makedns esxihost
    nodeset esxihost install
    rpower esxihost reset
~~~~



~~~~
     chdef esxihost netboot=xnba
     nodeset esxihost netboot=esxi5.5-x86_64-hypervisor
~~~~





### Check the installation result

After the installation, the ssh connection can be used to login the esxihost.
From the web browser, you can use the https://esxihost/mob to login the host machine. (The user and password are root:cluster)


## Define the virtual machines base on the ESXi host

### Define a virtual machine node (The node name is vm1)



~~~~
    chdef vm1 mgt=esx
~~~~




~~~~
    chdef vm1 vmhost=esxihost
~~~~


### Using vCenter to perform the vm management

xCAT is capable to execute most of xCAT commands for Esxi virtual machine without vCenter, but vCenter is required for certain capabilities restricted by vmware (e.g. live migration).  Run following commands to configure vCenter as the management point of hypervisor and virtual machines:

~~~~
    chdef esxihost hostmanager=<vcenterserver>
    chtab key=vcenter passwd.username=<vcenteruser> passwd.password=<vcenterpassword>
~~~~


### Define the vmstorage attribute for the virtual machine node

For each storage type, the storage model can be set by vmstoragemodel attribute. The storage model can be "ide" or "scsi". The "ide" is the default model.


#### Use the NFS type of storage

For example: the nfs server is 192.168.0.1, and the storage directory is /vms/vmware. Then the format of svmstorage value is .nfs://192.168.0.1/vms/vmware..


~~~~
    chdef vm1 vmstorage=nfs://192.168.0.1/vms/vmware
~~~~


#### Use the VMFS type of storage

A default data storage named datastore1 will be created for a ESXi host machine automatically. The datastore1 located at /vmfs/volumes/datastore1 on the host node (esxihost).


~~~~
    chdef vm1 vmstorage=vmfs://datastore1
~~~~


### Define the vmnics attribute for a virtual machine node



a. If mac attribute for the virtual machine node was not set and genmacprefix attribute in the site table was not set. Then a local mac address will be generated by random.
b. If the mac address was set manually in the mac attribute for a virtual machine node. (The value of mac attribute can have multiple mac addresses with .|. split) Then xCAT will get the mac address for each network card from the mac attribute for the virtual machine node when creating the virtual machine.
c. Set the genmacprefix attribute in the site table as the prefix to generate the mac address. This prefix should have three bytes, the left three bytes of mac address will be generated by random. If the prefix is set to "00:50:56", then a vmware reversed mac address will be generated.


### An example of virtual machine node which has been defined correctly

~~~~
    # lsdef vm1
    Object name: vm1
        arch=x86_64
        groups=vmware,vm,all
        mac=1a:b5:c0:a8:05:ca
        mgt=esx
        netboot=pxe
        os=fedora13
        postbootscripts=otherpkgs
        postscripts=syslog,remoteshell,syncfiles,otherpkgs
        primarynic=eth0
        profile=compute
        serialport=0
        serialspeed=115200
        vmhost=esxihost
        vmnics=vmn0
        vmstorage=vmfs://datastore1
~~~~

## Create a virtual machine node



~~~~
    mkvm vm1 -s 4G
~~~~


When the vm1 is created successfully, the files of virtual machine can be found in the data storage location.
If the storage type is NFS, the files for virtual machine vm1 can be found in the nfs://192.168.0.1/vms/vmware/vm1.
If the storage type if VMFS, the files of virtual machine vm1 can be found in the exsihost: /vmfs/volumes/datastore1/vm1


Display the virtual machine nodes which created on esxihost:


~~~~
    lsvm esxihost
~~~~


## Change the definition of a virtual machine node

As default, the mkvm will create a virtual machine which has 1 cpu, 1 harddisk and 512M memory. The chvm command can be used to change the definition of the virtual machine after the virual machine has been created by the mkvm command.
Note: Use the chvm command to change the "ide" modle of hard disk can only be run when the virtual machine node is in power off state.


### Add another disk
Add another hard disk with 2G size. After the running of chvm, you can find two new .vmdk files were created for the new hard disk.

~~~~
    chvm vm1 -a 2
~~~~


Use the rinv command to display the hard disk that created for a virtual machine node:

~~~~
    rinv vm1
~~~~




~~~~
    vm3: Hard disk 1 (d200:0): 4096 MB @ [datastore1] vm3/vm3.vmdk
    vm3: Hard disk 2 (d200:1): 2048 MB @ [datastore1] vm3/vm3_1.vmdk
~~~~


### Remove a hard disk from a virtual machine node but keep the storage files.



~~~~
    chvm vm1 -d "Hard disk 2"
~~~~


### Remove a hard disk permanently from a virtual machine node

~~~~
    chvm vm1 -p "Hard disk 2"
~~~~


### Change the memory size to 1024M for the virtual machine node (The default unit is M)

~~~~
    chvm vm1 --mem 1024
~~~~


### Change the cpu number to 2 for a virtual machine node

~~~~
    chvm vm3 --cpus 2
~~~~


## Remove a virtual machine node



### Remove the virtual machine vm1 but keep the related files of the vm1

~~~~
    rmvm vm1
~~~~




### Remove a virtual machine node and related files permanently

~~~~
    rmvm vm1 -p
~~~~


## Clone a virtual machine node



Note: Presently, only the NFS type of storage can be used for the vmmaster or new cloned virtual machines.


### Create a vmmaster

If you have a virtual machine vm1 which has been deployed Operating System and application has been install and configured, then it's time to create a vmmaster to keep the vm1 in current state to be a model for new virtual machine creating.
Note: Only one vmmaster can be created in one clonevm command.


~~~~
    clonevm vm1 -t vmm1
~~~~


### Clone two new virtual machine nodes from vmmaster vmm1

If there is a vmmaster named vmm, then multiple virtual machine nodes can be created from it.
Before cloning the new vms, the definition of vms should be created firstly.


~~~~
    mkdef vm2,vm3 groups=vmware,vm,all vmhost=esxihost mgt=esx
    clonevm -b vmm vm2,vm3
~~~~


## Install a virtual machine node

By default, the network is the first boot order for a virtual machine. You also can use the rsetboot command to change the boot order. Note: The stat action is not supported for rsetboot.


~~~~
    rsetboot vm1 net,hd
~~~~


Prepare and install the virtual machine node vm1.

(If vm1 has IP defined in /etc/hosts, then run 
~~~~
    makedhcp vm1  
~~~~


For diskfull install:

~~~~
    nodeset vm1 install
~~~~

For diskless netboot:

~~~~
    nodeset vm1 netboot
~~~~

~~~~
    rpower vm1 reset
~~~~


