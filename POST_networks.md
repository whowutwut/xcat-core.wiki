### Create a new nerwok object
    
    POST https://127.0.0.1/xcatws/networks/xxx_xxx_xxx_0?userName=root&password=cluster

With data:  

    
    ["nameservers=xxx.xxx.xxx.xxx",...,"gateway=xxx.xxx.xxx.xxx"]

"
    
    xxx_xxx_xxx_0

" is the network object name. "
    
    nameservers

" and "
    
    gateway

" are attributes for the network object. For all currently supported attributes, you can refer the output of "
    
    lsdef -h -t network

".
