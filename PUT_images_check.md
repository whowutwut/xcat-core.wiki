check an AIX osimage created by xCAT.  
optional parameters:  
clean&nbsp;: Remove any older versions of the rpms. Keep the version with the latest timestamp.  
For more introduction, refer [the man page of chkosimage](http://xcat.sourceforge.net/man1/chkosimage.1.html).  
  
Examples:  

    
    PUT https://myserver/xcatws/images/61img/check?userName=xxx&password=xxx

  


  

    
    PUT https://myserver/xcatws/images/61img/check?userName=xxx&password=xxx

  
With data: 
    
    ["clean"]

  


