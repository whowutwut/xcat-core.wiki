<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Internal Code Changes of xCAT](#internal-code-changes-of-xcat)
  - [Schema.pm](#schemapm)
  - ["genimage" command](#genimage-command)
  - [anaconda.pm / sles.pm](#anacondapm--slespm)
  - [Postscript **enablekdump**](#postscript-enablekdump)
    - [Workaround for RHEL6](#workaround-for-rhel6)
    - [Workaround for SLES11](#workaround-for-sles11)
    - [Questions](#questions)
  - [Source Files involved](#source-files-involved)
- [Other Design Considerations](#other-design-considerations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

{{:Design Warning}} 

[TOC]

## Internal Code Changes of xCAT


### Schema.pm

Put the _dump_ attribute to the _linuximage_ schema. The user can use the **chdef** command to set/change the _dump_ attribute for the image. 

### "genimage" command

Disable the kdump service by default. 
    
     chroot $rootimg_dir chkconfig kdump off
    


### anaconda.pm / sles.pm

Update code for 
    
     nodeset &lt;nr&gt; osimage=&lt;imgname&gt;
    

or 
    
     nodeset &lt;nr&gt; netboot/statelite
    

If the _dump_ attribute is set for the corresponding image, then put the kernel parameter 
    
     crashkernel=128M@32M
    

to the boot config file. For the platforms using "yaboot", the config file is 
    
     /tftpboot/etc/&lt;nodename&gt;
    

, and then append another kernel parameter 
    
     dump=&lt;dump value&gt;
    

### Postscript **enablekdump**

When the node is booting up, The _enablekdump_ postscipt is used to start the kdump service; for RHEL6, it also do some workaround to generate the initial ramdisk for kdump. In the _enablekdump_ postscript, **/proc/kcmdline** will be parsed, if _dump=_ is found, its value will be parsed, and update the "/etc/kdump.conf" file. After the _/etc/kdump.conf_ file is updated, the _kdump_ service should be started by calling the command: 
    
     /etc/init.d/kdump start
    

For SLES11, it alse need workaround to generate the inital ramdisk for kdump. In the _enablekdump_ postscript, **/proc/kcmdline** will be parsed, if _dump=_ is found, its value will be parsed, and update the "/etc/sysconfig/kdump" file. After the "/etc/sysconfig/kdump" file is updated, the _kdump_ service should be started by calling the command: 
    
     /etc/init.d/boot.kdumpstart
    

  


#### Workaround for RHEL6

Before _kdump_ service is started the NFS directory is mounted to the **/var/tmp** which is used as a temp directory for the _mkdumprd_ command to generate the intial ramdisk for kdump. The NFS directory is read-writeable. The **$xcatmaster:/install/kdump/tmp** will be created when the _xCAT_ package is installed, since the _/install_ directory is exported by default, the **$xcatmaster:/install/kdump/tmp** directory is read-writeable, too. After the _kdump_ service is started successfully, this NFS directory will be umounted from the **/var/tmp** directory, so this workaround won't affect the running of the node. 

For rhels6.1 the _kdump_ service needs _/tmp_ instead of _/var/tmp_ for this workaround. 


#### Workaround for SLES11

    
      echo 1 &gt; /proc/sys/kernel/sysrq ; echo c &gt; /proc/sysrq-trigger
    


#### Questions

For hirarchical diskless environment, the _/install_ directory of the Service Node is mounted from the Management Node. When the node is starting up, the **$xcatmaster:/install/kdump/tmp** directory cannot be mounted because NFS denies re-mount action. How can we do for such a scenario? 

### Source Files involved

     xCAT/xCAT.spec 
     perl-xCAT/xCAT/Schema.pm 
     xCAT-server/share/xcat/netboot/rh/genimage 
     xCAT-server/share/xcat/netboot/add-on/statelite/rc.statelite 
     xCAT-server/lib/xcat/plugins/anaconda.pm 
     xCAT-server/lib/xcat/plugins/sles.pm 
     xCAT/postscripts/enablekdump 

## Other Design Considerations

  * Required reviewers: Bruce Potter 
  * Required approvers: Bruce Potter 
  * Database schema changes: N/A 
  * Affect on other components: N/A 
  * External interface changes, documentation, and usability issues: N/A 
  * Packaging, installation, dependencies: N/A 
  * Portability and platforms (HW/SW) supported: N/A 
  * Performance and scaling considerations: N/A 
  * Migration and coexistence: N/A 
  * Serviceability: N/A 
  * Security: N/A 
  * NLS and accessibility: N/A 
  * Invention protection: N/A 
