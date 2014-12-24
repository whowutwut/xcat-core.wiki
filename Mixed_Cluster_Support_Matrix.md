![](http://sourceforge.net/p/xcat/wiki/XCAT_Documentation/attachment/Official-xcat-doc.png)

##Supported xCAT cross-distribution installation environments


<!---
begin_xcat_table;
numcols=7;
colwidths=20,20,20,20,20,20,20;
-->


|MN(SN)/CN  | RedHat on POWER | SLES on POWER | RedHat on system x | SLES on system x | Ubuntu on system x| AIX
------------|-----------------|---------------|--------------------|------------------|-------------------|-----------
|RedHat on POWER | yes | yes, verified with rh6.5(mn)/sles11.3(cn) and rh7(mn)/sles11.3(cn).<sup>1</sup> | should work but hasn't been verified. <sup>1</sup> | should work but hasn't been verified. <sup>1</sup> | no | no
|SLES on POWER | yes,verified with sles11.3(mn)/rh6.5(cn). <sup>1</sup> | yes | should work but hasn't been verified. <sup>1</sup> | yes,verified with sles11.1 <sup>1</sup> | no | no
|RedHat on system x | should work but hasn't been verified. <sup>1</sup> | should work but hasn't been verified. <sup>1</sup> | yes | yes | yes | no
|SLES on system x | should work but hasn't been verified.<sup>1</sup> | yes,verified with sles11.1 <sup>1</sup> | should work but hasn't been verified. <sup>1</sup> | yes | no | no
|Ubuntu on system x | should work but hasn't been verified. <sup>1</sup>| should work but hasn't been verified. <sup>1</sup>| should work but hasn't been verified. <sup>1</sup> | should work but hasn't been verified. <sup>1</sup> | yes | no
|AIX | no | no | no | no | no | yes

<!---
end_xcat_table
-->


Notes:

**1.** For diskless node, need another node to create diskless image

**2.** All the "supported" and "not supported" statements in the table are referring to os provisioning, for the general purpose management like hardware control and parellel commands, we do not see any obvious problem with any of the combination. &nbsp;

