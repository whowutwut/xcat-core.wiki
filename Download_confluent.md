<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

  - [Download Confluent](#download-confluent)
    - [confluent](#confluent)
    - [confluent-dep](#confluent-dep)
  - [Installing confluent](#installing-confluent)
- [yum install xCAT-confluent](#yum-install-xcat-confluent)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**Disclaimer**
The documentation and packaging methodology is still a work in progress.


##Download Confluent

###confluent

The latest confluent packages are provided for your convenience at: [confluent](https://sourceforge.net/projects/xcat/files/confluent/rpms/).

** You have the following choices: **

+ download the rpms directly to the management node,
+ download the tar.gz file to create a local yum repo 
+ add the confluent.repo file to your yum repository (/etc/yum.repos.d) 


###confluent-dep

Confluent dependency packages are provided for your convenience at: [confluent-dep](https://sourceforge.net/projects/xcat/files/confluent-dep/). 

** You have the following choices: **

+ download the rpms directly to the management node,
+ download the tar.gz file to create a local yum repo 
+ add the confluent.repo file to your yum repository (/etc/yum.repos.d) 


*If the OS/architecture you are looking for is not provided under confluent-dep, please 
send an email to the xcat-users mailing list: <mailto:xcat-users@lists.sourceforge.net>*



Example: **rhels7.1** on **ppc64le**.  
Go to <https://sourceforge.net/projects/xcat/files/confluent-dep/rh7/ppc64le/>

~~~~
[configure local repo]
1. download the confluent-dep-rh7-ppc64le.tar.bz2
2. extract (tar -jxvf confluent-dep-rh7-ppc64le.tar.bz2)
3. execute the mklocalrepo.sh script which will configure a local yum repository

[configure public yum repo]
1. download the confluent-dep-rh7-ppc64le.repo file directly to 
   /etc/yum.repos.d/ on your management node
~~~~
&nbsp;

##Installing confluent


xCAT 2.9.1 began shipping a new rpm: **xCAT-confluent**.

Use the following commands to install xCAT-confluent and its confluent dependencies:

~~~~

# yum install xCAT-confluent
~~~~
&nbsp;

For convenience, it may be helpful to add the confluent paths into your system path:

~~~~
CONFLUENTROOT=/opt/confluent
export PATH=$CONFLUENTROOT/bin:$PATH
export MANPATH=$CONFLUENTROOT/share/man:$MANPATH
~~~~