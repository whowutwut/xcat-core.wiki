If your nodes are already installed with the correct OS, and you are adding HPC software to the existing nodes, continue with these instructions and skip the next step to "Network boot the nodes".


Synchronize configuration files to your nodes (optional):

~~~~
   updatenode <noderange> -F
~~~~

Update the software on your nodes:

~~~~
   updatenode <noderange> -S  installp_flags="-agQXY"
~~~~

Run postscripts and postbootscripts on your nodes:

~~~~
   updatenode <noderange> -P
~~~~