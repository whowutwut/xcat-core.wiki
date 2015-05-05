[Howto_Warning](Howto_Warning)

  
First, the root admin must define the user and it's group and ensure that the uid and gid are the same across the cluster. It is also desirable to assign a password and distribute this across the cluster. We will be using ssh keys, but if the keys are not there, you can always login with a password.  
Since the home directory of all the users will be mounted on the nodes from the login node ( in our case /nfs01). The home directory must be exported as follows: /nfs01 -sec=sys:krb5p:krb5i:krb5:dh,rw. This ensures that only a user can write to their own directory ( not even root). This is required for the ssh keys in $HOME/.ssh to work. The user's home directory must have permission set to 0700 for ssh.  
So as root:  
\- created /u/xcat directory in a global mounted /u directory ( substitute "home" for "u" for AIX).  
\- for each user, generate the credential and store in this directory under the user name.  
/opt/xcat/share/xcat/scripts/setup-local-client.sh &lt;user&gt; /u/xcat/&lt;user&gt;

\- chown -R &lt;user&gt;:usr /u/xcat/&lt;user&gt;  
\- mv /u/xcat/&lt;user&gt;/.xcat /u/user/.xcat 

Mount the user home directories on the Management Node and nodes.  
Make sure that in the site table the attribute "useSSHonAIX","yes", if your logon node or your Management Node is AIX.  
\- mkdir /u/xcat/c906mgrs1/_ssh  
\- scp c906mgrs1:/install/postscripts/_ssh/* /u/xcat/c906mgrs1_ssh 

Now the user needs to generate their ssh keys on login node: 

/usr/bin/ssh-keygen -t rsa1. Hit enter to take defaults on all questions, do not set a passphrase.  
/usr/bin/ssh-keygen -t rsa . Hit enter to take all defaults.  
/usr/bin/ssh-keygen -t dsa. Hit enter to take all defaults.  
You should have public and private keys (identity, rsa,dsa) in $HOME/.ssh  
Make sure your $HOME directory permission is set to 0700. Make sure you $HOME/.ssh directory permission is set to 0700.  
cat identity.pub &gt; authorized_keys  
cat id_rsa.pub &gt; authorized_keys2  
cat id_dsa.pub &gt;&gt; authorized_keys2  
add roots keys:  
cat /u/xcat/c906mgrs1_ssh/authorized_keys &gt;&gt; authorized_keys  
cat /u/xcat/c906mgrs1_ssh/authorized_keys2 &gt;&gt; authorized_keys2  
chmod 0600 authorized_keys*  
At this point on the Login node, the user must "export XCATHOST=Management Node:3001", to run xCAT commands on the MN.  
\- Added entries to /etc/profile so this is set up for all users. Right now points to Linux mn. Will need to switch to point to AIX mn when we switch modes on the cluster.  
\- Also, users shouuld check their PATH and MANPATH for xCAT directories. These are set in /etc/profile, but many users override these settings in their private .profile files.  
Run nodels and xdsh &lt;some compute node&gt; date to verify the setup.  
\- Also run 'xdsh &lt;node&gt; -l root date' to verify root xdsh access. 
