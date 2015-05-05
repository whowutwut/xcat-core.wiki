<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [deps table](#deps-table)
- [function flow](#function-flow)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

{{:Design Warning}} 

Mini Design for Coordinated Cluster Shutdown &amp; Bringup 


  


## deps table



node,nodedep,msdelay,cmd,comments,disable 

"f1nodes","sn1","10000","on",, 

"sn1","f1nodes","10000","off",, 


## function flow


Let's describe the logic using an example: there are 10 nodes in the cluster, _ionode1_ is the I/O node, the _node1_ to _node9_ are the compute nodes, it means that the _node1_ to _node9_ depends on _ionode1_, the _ionode1_ must be powered on before the _node1_ to _node9_ are powered on, the _node1_ to _node9_ must be powered off before the _ionode1_ is powered off. The deps table should look like: 

  
node,nodedep,msdelay,cmd,comments,disable 

"cn","ionode1","10000","on",, 

"ionode1","cn","10000","off,softoff,reset",, 

Note: the node group _cn_ includes the node1 to node9. 

Here is the behavior of rpower command with different parameters: 

**1.rpower cn,ionode1 on**


**2.rpower cn,ionode1 off**


**3.rpower cn on**

Print a warning message to indicate the administrator should make sure the ionode1 is in correct state, and then power on the node1 to node9 

**4.rpower cn off**

Power off node1 to node9. 

**5.rpower ionode1 off**

Print a warning message to indicate that the administrator should make sure the node1 to node9 are in correct state, and then power off the ionode1 

**6.rpower ionode1 on**

Power on ionode1 

  
Note: Hierachy dependency is supported. for example, if the cn1 depends on sn1, and the sn1 depends on ionode1. rpower command will operate cn1 first and then sn1 and finally ionode1. 
