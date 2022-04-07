## Notes:

### To verify efa fabric is available on a node:

```fi_info -p efa```

### Verified the following works on July 14, 2021:  
Setup the node and build an AMI from an instance that does not support EFA.  
Use that AMI for an EFA supported instance and EFA will work.

