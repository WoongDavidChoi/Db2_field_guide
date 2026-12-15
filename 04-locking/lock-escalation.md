# 2 types of Lock escalation

lock escalation with locklist and maxlocks  
<http://www-01.ibm.com/support/docview.wss?uid=swg21600309>  

1. Locklist-Full Escalation  
For simplicity, we will approximate that locklist-full escalation will occur when less than 2% of the LRBs remain in the unused pot.  

2. Maxlocks Escalation  
This type of escalation will occur when the number of locks (not LRBs) held by a particular application database connection exceeds the limit defined by MAXLOCKS.

