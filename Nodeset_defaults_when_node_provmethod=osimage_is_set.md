[Design_Warning](Design_Warning)


   

~~~~ 
       nodeset <noderange> osimage=<imagename>
 
~~~~   

It will set the nodetype.provmethod to the <imagename> 

However, when **nodetype.provmethod** is already an image name, it is cumbersome to have to type the os image name again because the os image names are usually very long. 

With this new feature, the nodeset command take the following format: 
  
~~~~  
       nodeset <noderange> osimage
~~~~    


