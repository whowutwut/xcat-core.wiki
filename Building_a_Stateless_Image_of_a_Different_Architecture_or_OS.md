**Note: the procedure below only works with xCAT 2.8.1 and later, for earlier xCAT versions, see [Building_a_Stateless_Image_of_a_Different_Architecture_or_OS_Old]**

The genimage command that builds a stateless image needs to be run on a node of the same architecture and OS major release level as the nodes that will ultimately be booted with this image. Usually the management node is the same architecture and OS as the compute nodes, so you can run genimage on the management node. This is the easiest case because all of the information that genimage needs is right there. But if you need to build an image for an architecture or OS level different than the management node, follow the steps below. For example, if your management node was RHEL6.3 and you wanted to build images for RHEL5.7, you would need to follow this process. You would have to genimage on a node installed with RHEL5.7. 

This example is for building the same OS but a different architecture. In the example commands below, the management node name is xcatmn. It is also assumed that you already defined your osimage object on the management node using RHEL 6.3 and the compute profile and you copied compute.rhels6.x86_64.pkglist and compute.exlist from /opt/xcat/share/xcat/netboot/rh/ to /install/custom/netboot/rh/ in order to customize them. 

On xCAT management node, select or create an osimage for your distro, architecture, provisioning method and profile. Although it is optional, we recommend you make a copy of the osimage, changing its name to a simpler name. For example: 

~~~~    
    lsdef -t osimage -z rhels6.3-x86_64-netboot-compute | sed 's/^[^ ]\+:/mycomputeimage:/' | mkdef -z
~~~~    

This displays the osimage "rhels6.3-x86_64-netboot-compute" in a format that can be used as input to mkdef, but on the way there it uses sed to modify the name of the object to "mycomputeimage". 

Then dry-run the image to get the syntax for generating the image from another machine. 

~~~~    
     genimage --dryrun &lt;mycomputeimage&gt;
     assuming the new image name is mycomputeimage.
~~~~    

The result will look like this: 
    
     Generating image:

~~~~
     cd /opt/xcat/share/xcat/netboot/rh
     ./genimage -a x86_64 -o rhels6.3 -p compute --permission 755 --srcdir /install/rhels6.3/x86_64 --pkglist /opt/xcat/share/xcat/netboot/rh/compute.rhels6.x86_64.pkglist --otherpkgdir /install/post/otherpkgs/rhels6.3/x86_64 --postinstall /opt/xcat/share/xcat/netboot/rh/compute.rhels6.x86_64.postinstall --rootimgdir /install/netboot/rhels6.3/x86_64/compute mycomputeimage
~~~~    

  
Login to a node or the correct architecture and make the management node's /install available to it: 

~~~~    
    ssh <node>
    mkdir /install
    mount xcatmn:/install /install     # the mount needs to be rw
~~~~    

Copy the executables and files needed from the Management Node: 

~~~~    
     mkdir -p /opt/xcat/share/xcat/
     cd /opt/xcat/share/xcat/
    scp -r xcatmn:/opt/xcat/share/xcat/netboot . 
~~~~ 
     
We copy all the files undr netboot  directory.  It is only  2m.

If there is any osimage configuration file that is not in directory /opt/xcat/share/xcat or /install, copy the file from the management node to the same directory on this node. You could use lsdef -t osimage to check if there is any osimage configuration file that is not in directory /opt/xcat/share/xcat or /install.

Generate the image. 

The genimage script used here is a lower level of genimage that doesn't have access to the xCAT database, so you have to pass all information to it. You can copy the dry-run output from the xCAT management node and paste here to start the genimage process. 

Here is an example:

~~~~
  cd /opt/xcat/share/xcat/netboot/rh
  ./genimage -a x86_64 -o rhels6.3 -p compute --permission 755 --srcdir /install/rhels6.3/x86_64 --pkglist /opt/xcat/share/xcat/netboot/rh/compute.rhels6.x86_64.pkglist --otherpkgdir /install/post/otherpkgs/rhels6.3/x86_64 --postinstall /opt/xcat/share/xcat/netboot/rh/compute.rhels6.x86_64.postinstall --rootimgdir /install/netboot/rhels6.3/x86_64/compute mycomputeimage

~~~~

Now return to the management node to run packimage and boot your nodes.    
