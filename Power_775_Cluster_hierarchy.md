<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Setup of GPFS I/O Server nodes](#setup-of-gpfs-io-server-nodes)
- [Creation of Power 775 Octants in xCAT DB](#creation-of-power-775-octants-in-xcat-db)
- [Creation of System P LPARs using HMC](#creation-of-system-p-lpars-using-hmc)
  - [**Define the HMCs as xCAT nodes**](#define-the-hmcs-as-xcat-nodes)
  - [**Discover the LPARs managed by the HMCs**](#discover-the-lpars-managed-by-the-hmcs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[TOC]

### Setup of GPFS I/O Server nodes


### Creation of Power 775 Octants in xCAT DB


  
At this point we should have all the xCAT Service nodes and compute nodes should be defined in the xCAT DB. 

### Creation of System P LPARs using HMC


#### **Define the HMCs as xCAT nodes**


    
    _**mkdef -t node -o hmc01 groups="all" nodetype=ppc hwtype=hmc mgt=hmc username=hscroot password=abc123**_
    

#### **Discover the LPARs managed by the HMCs**


Use the **rscan** command to gather the LPAR information. This command can be used to display the LPAR information in several formats and can also write the LPAR information directly to the xCAT database. In this example we will use the "-z" option to create a stanza file that contains the information gathered by **rscan** as well as some default values that could be used for the node definitions. 

    
    _**rscan -z hmc01 &gt; mystanzafile**_
    



Since we are using service nodes there are several values that **must be set **for the node definitions. **You can set these values later, after the nodes have been defined, or you can modify the stanzas to include the values now. **(If you have many nodes it would be easier to do this later.) 
