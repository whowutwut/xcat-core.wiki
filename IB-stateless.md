[Howto_Warning](Howto_Warning)

For additional IB information, see also [Managing_the_Infiniband_Network]. 

Add IB to a stateless node 


Don't forget to copy the .mlnx or .&lt;something&gt; configuration file into that directory too. 

    
    IMGROOT=/install/netboot/rhels5.3/x86_64/compute-ib/rootimg
    yum --installroot=$IMGROOT -y install bind-utils rpm tcl tk glibc-devel.i386 pciutils expat
    IBROOT=/install/src/ofed1.4
    mount -o bind /proc $IMGROOT/proc
    mount -o bind /sys $IMGROOT/sys
    mount -o bind $IBROOT $IMGROOT/mnt
    chroot $IMGROOT /mnt/mlnxofedinstall --basic --without-ib-bonding
    umount $IMGROOT/mnt
    umount $IMGROOT/sys
    umount $IMGROOT/proc

    
    vim $IMGROOT/etc/rc.local
    
            ip_ib=`host $HOSTNAME-ib | awk '{ print $4 }'`
            ifconfig ib0 $ip_ib netmask 255.255.0.0

Pack your image and off you go! 
