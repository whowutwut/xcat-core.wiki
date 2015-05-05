<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Background](#background)
- [Basic Idea](#basic-idea)
- [External User Interface](#external-user-interface)
- [Internal Implementation](#internal-implementation)
  - [ddns.pm](#ddnspm)
- [Documentation Change](#documentation-change)
- [Other Design Considerations](#other-design-considerations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[Design_Warning](Design_Warning)

[TOC]

## Background 

https://sourceforge.net/p/xcat/bugs/3863/

## Basic Idea 

Using DDNS master/slave configuration can meet this requirement, after making corresponding configuration on DNS master/slave(/etc/named.conf), the master allows to transfer DNS zones to the DNS slaves, it means when DNS records are updated dynamically(for example, makedns <noderange> is issued), the auto-sync will be done between the master and slaves without xcat's involvement. So this can make sure DNS records synced between MN and SNs, even MN goes down, SNs can be working for name resolution.

## External User Interface 

* add to the servicenode.nameserver attribute an additional valid value, 2, that means make it a slave dns (a value of 1 will still mean a forwarding dns).
* makedsn -n can check to see if there are any SNs defined in the servicenode table with nameserver=2, and if so, add them to MN's named.conf.
* if they add their SN definitions in the db after they initially ran makedns -n, then they need to run makedns -n again after adding the SNs.
* for the config of named.conf on the SN, it can still be done by AAsn.pm when xcatd starts on the SN.


## Internal Implementation 

### ddns.pm 


Modify the logic for /etc/named.conf generation, get servicenode.nameserver value, if it's 2, indicates servicenode.node(can be noderange or nodegroup) should be set as dns slave, generate /etc/named.conf as below (only list the difference here).

 # diff /etc/named.conf.master_slave /etc/named.conf.org
 7,9d6
 <         allow-transfer {<slave IP1>; <slave IP2>;...};
 <         notify yes;
 <         also-notify {<slave IP1>; <slave IP2>;...};
 45d41
 < 
 # 

=== AAsn.pm ===


In subroutine setup_DNS(), get all the SNs with servicenode.nameserver=2, if I'm in the list(my hostname should be my xcat nodename as known by the management node), then call make_named_conf_slave(), otherwise, keep the current logic($XCATROOT/sbin/makenamed.conf).


 # cat /etc/named.conf
 options {
        allow-transfer {none;};
 };
 
 zone "xx.xx" in {
        type slave;
        masters {<master_IP>; };
        file "db.xx.xx";
 };

## Documentation Change 

Since there is user interface change for this implementation, so the documentation  
[Cluster_Name_Resolution] needs to be updated accordingly.

Need to add comments in the Schema.pm file for the servicenode table ( nameserver attribute) for this new setting, so it will show up on man servicenode.

## Other Design Considerations 

* '''Required reviewers''':  xCAT ALL
* '''Required approvers''':  Bruce Potter
* '''Database schema changes''':  N/A
* '''Affect on other components''':  N/A
* '''External interface changes, documentation, and usability issues''':  Yes
* '''Packaging, installation, dependencies''':  N/A
* '''Portability and platforms (HW/SW) supported''':  N/A
* '''Performance and scaling considerations''':  N/A
* '''Migration and coexistence''':  Yes
* '''Serviceability''':  N/A
* '''Security''':  N/A
* '''NLS and accessibility''':  N/A
* '''Invention protection''':  N/A