<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [**Defining Cluster Nodes**](#defining-cluster-nodes)
  - [**Using the mkdef command**](#using-the-mkdef-command)
  - [**Using an xCAT stanza file**](#using-an-xcat-stanza-file)
  - [**Discovering and defining pre-existing LPARs**](#discovering-and-defining-pre-existing-lpars)
    - [**Using rscan to discover LPARs**](#using-rscan-to-discover-lpars)
    - [**Using mkdef after rscan**](#using-mkdef-after-rscan)
  - [**Creating new LPARs and node definitions**](#creating-new-lpars-and-node-definitions)
    - [**Define the nodes**](#define-the-nodes)
    - [**Create new LPARs using mkvm**](#create-new-lpars-using-mkvm)
  - [**Using a cluster configuration file.**](#using-a-cluster-configuration-file)
  - [**Discover HMCs/frame/CECs, and define them in xCAT DB**](#discover-hmcsframececs-and-define-them-in-xcat-db)
    - [**Using the lsslp command**](#using-the-lsslp-command)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[TOC]

## **Defining Cluster Nodes**


### **Using the mkdef command**

You can use the xCAT **mkdef** command to create basic xCAT node definitions. 

For example: 
   
~~~~ 
    mkdef -t node -o clstrn27 mgt=hmc os=AIX nodetype=ppc,osi hwtype=lpar groups=lpar,all,compute
~~~~    

 
~~~~   
    lsdef -t node -h | pg
~~~~    

See the **mkdef** man page for more examples. ([mkdef ](http://xcat.sourceforge.net/man1/mkdef.1.html)) 

### **Using an xCAT stanza file**

A stanza file contains information that can be used to create xCAT data object definitions. A stanza file can be used as input to several xCAT commands. The stanza file contains one or more stanzas that provide information for individual object definitions. 

For example, a node definition stanza could look like the following. 
  
~~~~  
    compute02:
       objtype=node
       groups=lpar,all,compute
       hcp=c98m6hmc01
       id=102
       mac=163D0D02C202
       mgt=hmc
       nodetype=ppc,osi
       hwtype=lpar
       os=AIX
~~~~    

See the **xcatstanzafile** man page for more information and examples. ([xcatstanzafile ](http://xcat.sourceforge.net/man5/xcatstanzafile.5.html)) 

    
~~~~
    cat mystanzafile | mkdef -z
~~~~    

### **Discovering and defining pre-existing LPARs**

#### **Using rscan to discover LPARs**


Use the xCAT **rscan** command to collect node information from one or more hardware control points. 


  
~~~~  
    rscan -z hmc01 > mystanzafile
~~~~    


**Note**: The stanza file may contain stanzas for objects other than the LPARs. This information must also be defined in the xCAT database. It is not necessary to modify the non-LPAR stanzas in any way. 

#### **Using mkdef after rscan**


Since we have put all the node information in a stanza file we can now pass the contents of the file to the **mkdef** command to add the definitions to the database. 
  
~~~~  
    cat mystanzafile | mkdef -z
~~~~    

You can use the xCAT **lsdef** command to check the definitions (ex. "_lsdef -l node01_"). After the node has been defined you can use the **chdef** command to make any additional updates to the definitions, if needed. 

### **Creating new LPARs and node definitions**

You can use the xCAT **mkvm** command to create additional logical partitions. 

See the **mkvm** man page for more details and usage. ([mkvm](http://xcat.sourceforge.net/man1/mkvm.1.html)) 

Also see the following for a description of using **mkvm** with the xCAT DFM support. [xCAT_System_p_Hardware_Management_for_DFM_Managed_Systems] 

#### **Define the nodes**

Before running the **mkvm** command you must define the corresponding xCAT node definitions. 

At a minimum the "mgt" and "groups" attribute of the node definitions must be set. 

For example, to create a set of new node definitions you could run a command similar to the following. 
 
~~~~   
    mkdef -t node -o clstrn04-clstrn10 groups=all,aixnodes mgt=hmc
~~~~    

**Note**: In some cases you may want to use the **xcatsetup** command and a cluster configuration file to define the cluster nodes. See the section below for more information on using cluster configuration files. 

#### **Create new LPARs using mkvm**

   
~~~~ 
    mkvm -V clstn01 -i 4 -n clstrn04-clstrn10
~~~~
    

**Note**: In some cases it is necessary to re-boot the hardware after running the **mkvm** command. Refer to the man page and documentation listed above for a more complete description. 

### **Using a cluster configuration file.**
    
    **This support will be available in xCAT 2.6 and beyond.**
    

A cluster configuration file contains information that can be used to create initial xCAT cluster definitions for a new cluster. It can include hardware descriptions, node definitions, site information, naming conventions, IP addresses etc. 

A cluster configuration file can be used with the xCAT **xcatsetup** command to "prime" the xCAT database. 


   
~~~~ 
    xcatsetup > <cluster_config_file>
~~~~    

### **Discover HMCs/frame/CECs, and define them in xCAT DB**



See the **lsslp** man page for more details. ([lsslp](http://xcat.sourceforge.net/man1/lsslp.1.html)) 

Also see the following document for a complete description of the hardware discovery and management support. [XCAT_System_p_Hardware_Management_for_HMC_Managed_Systems] 
[xCAT_System_p_Hardware_Management_for_DFM_Managed_Systems]

#### **Using the lsslp command**


For example, to gather the HMC information and write it to a stanza file 
 
~~~~   
    lsslp -m -s HMC -z -i 192.168.200.205 > /defs/hmcstanzafile
~~~~    

Note: You need to execute the -m (multicast) flag to reference later supported HMC V7R35x/V7R71 levels. 

Review the stanza file and make modifications if necessary. 

You will need to include the **username** and **password** attributes being used by the target HMC node. Make sure that the HMC host name and ip address is resolvable in the xCAT cluster name resolution (/etc/hosts or DNS). 

  
~~~~  
    cat /defs/hmcstanzafile | mkdef -z
~~~~    
