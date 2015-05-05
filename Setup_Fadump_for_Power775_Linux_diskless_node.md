<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Overview](#overview)
- [Changes of xCAT Interface](#changes-of-xcat-interface)
  - [Modify the pkglist file](#modify-the-pkglist-file)
  - [Download the dracut, dracut-network, dracut-kernel and kexec-tools](#download-the-dracut-dracut-network-dracut-kernel-and-kexec-tools)
  - [Modify the other package list file](#modify-the-other-package-list-file)
  - [The exclude file](#the-exclude-file)
  - [Define dump attribute](#define-dump-attribute)
  - [The _crashkernelsize_ attribute](#the-_crashkernelsize_-attribute)
  - [The enablekdump postscript](#the-enablekdump-postscript)
  - [Provision](#provision)
  - [Notes](#notes)
  - [Testing](#testing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


[TOC]

## Overview

Fadump means "Firmware-Assisted Dump". The goal of firmware-assisted dump is to enable the dump of a crashed system, and to do so from a fully-reset system, and to minimize the total elapsed time until the system is back in production use. Can refer [Firmware-Assisted Dump](http://git.kernel.org/?p=linux/kernel/git/torvalds/linux-2.6.git;a=blob_plain;f=Documentation/powerpc/firmware-assisted-dump.txt;hb=HEAD) for more introduction. 

## Changes of xCAT Interface

### Modify the pkglist file

For RHEL6, there're two rpm packages should be **deleted**: 

  * dracut 
  * dracut-network 

    
    lsdef -t osimage -o &lt;osimage name&gt;
    

    
    chdef -t osimage -o &lt;osimage name&gt; pkglist=&lt;the customized pkglist file path&gt;
    

### Download the dracut, dracut-network, dracut-kernel and kexec-tools

Download the [dracut], [dracut-network], [dracut-kernel] and [kexec-tools]. Save all of these 4 rpms into other packages directory. Run the createrepo to create yum repo: 
    
    createrepo  &lt;the rpms save path&gt;
    


### Modify the other package list file

    
    dracut
    dracut-kernel
    dracut-network
    kexec-tools
    


### The exclude file


### Define dump attribute

    
    chdef -t osimage -o &lt;osimage name&gt; dump=fadump:nfs://&lt;nfs_server_ip&gt;/&lt;fadump_path&gt;
    

    
    chdef -t osimage -o &lt;osimage name&gt; dump=fadump:nfs:///&lt;fadump_path&gt;
    

### The _crashkernelsize_ attribute

If you do not set this attribute, the default value will be 
    
     256M@32M
    

When your node start, and meet the kdump start error like this 
    
     Your running kernel is using more than 70% of the amount of space you reserved for kdump, you should consider increasing your crashkernel
    

You should modify this attribute by chdef command: 
    
     chdef -t osimage &lt;image name&gt; crashkernelsize=512M@32M
    

If 512M@32M is not large enough, you should change the crashkernelsize larger like 1024M untill the error message disappear. For Power775, the suggested size is 3072M@32M. 

### The enablekdump postscript

    
     chdef -t node &lt;node range&gt; -p postscripts=enablekdump
    

### Provision

Run **genimage &lt;osimage name&gt;**, **packimage &lt;osimage name&gt;**, **nodeset &lt;node range&gt; osimage=&lt;osimage name&gt;** to deploy the nodes. 

### Notes


If the _dump_ attribute is not set, the fadump service will not be enabled. 

Please make sure the NFS remote path(**fadump:nfs://&lt;nfs_server_ip&gt;/&lt;kdump_path&gt;**) is exported and it is read-writeable to the node where fadump service is enabled. 

### Testing

Fadump testing method is same with fadump, refer [ How to trigger kernel panic on Linux](Kdump_over_Ethernet/HFI_for_Linux_diskless_nodes#How_to_trigger_kernel_panic_on_Linux_) 
