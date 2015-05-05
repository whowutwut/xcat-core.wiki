

  
Login to a node or the correct architecture and make the management node's /install available to it: 
    
    ssh &lt;node&gt;
    mkdir /install
    mount xcatmn:/install /install     # the mount needs to be rw
    

    
    cd /etc/yum.repos.d
    mkdir save
    mv *.repo save
    vi rhels6.repo
    

Put the following lines in /etc/yum.repos.d/rhels6.repo: 
    
    [rhels6]
    name=rhels6 $releasever - $basearch
    baseurl=file:///install/rhels6.3/x86_64
    enabled=1
    gpgcheck=0
    


    
    mkdir -p /opt/xcat/share/xcat/
    cd /opt/xcat/share/xcat/
    scp -r xcatmn:/opt/xcat/share/xcat/netboot .  
    
