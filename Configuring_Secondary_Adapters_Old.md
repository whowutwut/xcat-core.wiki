


** Define Hostnames for the Secondary Adapters **

If you are defining secondary adapters on a whole range of nodes, it can be easier to put a single regular expression in the xCAT **hosts** table that represents the hostnames and IP addresses of the whole range. (It is not required to put this info in the hosts table. The only thing that is really required is that the information gets into the /etc/hosts table and DNS.) If you want to put a regular expression in the xCAT hosts table, here is an example: 
    
    chdef -t group sn ip='|\D+(\d+)$|10.1.1.(0+$1)|' otherinterfaces='|\D+(\d+)$|-eth1:10.2.1.(0+$1)|'

If you have a group called **sn** that includes sn1, sn2, sn3, the above chdef command will give sn1 an IP address of 10.1.1.1 and an otherinterfaces setting of "-eth1:10.2.1.1". It will give sn2 an IP address of 10.1.1.2 and an otherinterfaces setting of "-eth1:10.2.1.2", etc. For a more detailed explanation of regular expressions in xCAT tables, see http://xcat.sf.net/man5/xcatdb.5.html . 

    
    makehosts sn
    

and it will put these entries in the /etc/hosts table: 
    
    10.1.1.1  sn1 sn1.cluster.com
    10.2.1.1  sn1-eth1 sn1-eth1.cluster.com
    10.1.1.2  sn2 sn2.cluster.com
    10.2.1.2  sn2-eth1 sn2-eth1.cluster.com
    10.1.1.3  sn3 sn3.cluster.com
    10.2.1.3  sn3-eth1 sn3-eth1.cluster.com
    

If you don't want to use regular expressions in the xCAT hosts table, you can put the secondary adapter IP addresses and hostnames directly in the /etc/hosts file by hand. 

Assuming you are using DNS for name resolution throughout the cluster (and not just using /etc/hosts), run the following command to copy the hostname/IP pairs from /etc/hosts to DNS: 
    
    makedns
    

Verify that DNS now knows the hostname/IP of the secondary adapters: 
    
    nslookup sn1-eth1
    

If you are not using DNS for name resolution in your cluster, you need to ensure that the updated /etc/hosts file will get to the nodes during node deployment. 

** Modify and Use the configeth Postscript **

Make a copy of the sample configeth postscript so you can customize it for your site: 
    
    cd /install/postscripts
    cp configeth snconfigeth1
    chmod 755 snconfigeth1

Edit snconfigeth1 and set the variables **$nic_num** and **$netmask** appropriately for your site. For example: 
    
    my $nic_num = 1;
    my $netmask = '255.255.0.0';

Put snconfigeth1 in the postscripts table: 
    
    chdef -t group sn -p postscripts=snconfigeth1

If one of your nodes is already installed/booted, you can test your postscript using updatenode: 
    
    updatenode sn1 -V -P snconfigeth1


Note: Do not forget that the new adapter interface hostnames must be resolvable on the node. To accomplish this on AIX you can use the NIM resolve.conf resource to automatically create a resolv.conf file on the nodes when they are installed/booted. On linux, DHCP will create the resolv.conf file. 

  
If you wish to configure IB interfaces please refer to: [Managing_the_Mellanox_Infiniband_Network] or [Managing the QLogic Infiniband Network](Managing_the_Infiniband_Network). 
