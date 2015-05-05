xCAT HAMN requires that the operating system version, xCAT version and database version all be identical on the two management nodes. 


Since the management node needs to provide IP services through broadcast such as DHCP to the compute nodes, the primary management node and standby management node should be in the same subnet to ensure the network services will work correctly after failover. 



  

  
_Primary Management Node: aixmn1(9.114.47.103) running AIX 6.1L and DB2 9.7_

_Standby Management Node: aixmn2(9.114.47.104) running AIX 6.1L and DB2 9.7_

  
You need to substitute the hostnames and ip address with your own values when setting up your HAMN environment. 
