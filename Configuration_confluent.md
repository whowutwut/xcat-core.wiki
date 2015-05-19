<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
Table of Contents

- [Starting/Stopping confluent](#startingstopping-confluent)
- [Replacing conserver with confluent](#replacing-conserver-with-confluent)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

&nbsp;


### Starting/Stopping confluent 

To start confluent: 

~~~~
service confluent start
~~~~
&nbsp;

To stop confluent:
   
~~~~
service confluent stop
~~~~
&nbsp;

If you want confluent daemon to start automatically when the node boots, add confluent to chkconfig: 

~~~~
chkconfig --add confluent
~~~~
&nbsp;

### Replacing conserver with confluent 

A keyword has been added to the site table to allow control between 'conserver' and 'conflent' as the console service.  By default, if nothing is set, it will remain using 'conserver'.   

Set the consoleservice to confluent:

~~~~
chdef -t site consoleservice='confluent'
~~~~
&nbsp;

Run 'makeconfluentcfg' to create the confluent configuration files

~~~~
makeconfluentcfg
~~~~
&nbsp;

Use rcons to start a console session.  You should see a timestamp after the node name 

~~~~
rcons <singlenode>
~~~~
&nbsp;


To verify you are using confluent for consoles, you should see a timestamp appear after the node name.  
**Example:** If you started a session at 3:45pm using: ***rcons node1***, a console session would open with the title: 

~~~~
console:  node1 [15:45]
~~~~