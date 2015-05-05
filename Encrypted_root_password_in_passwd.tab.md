  
  
  
1) Create encrypted password  
$ perl -e 'print crypt("password","Xa") . "\n";'  
X238sbasdasdsajksjasd  
2) Edit password tab file  
$ vi passwd.tab  
rootpw X238sbasdasdsajksjasd  
3) Edit template file   
  
$ vi compute.tmpl  
rootpw --iscrypted #TABLE:passwd.tab:rootpw:1# 

  
  
\- dtripp 1/07 

'''NOTE:'''  
-gja 4/25 
