I suspect map/parameter and maybe multi board system updates need to be done atomically.

I can think of a few ways:

1: pause/set/resume - simple: 
 * pause
  * * update 1
  * * update 2
 * resume


2: transaction start/commit - Nodes save the updates and apply in one shot at the end.
 * start transaction 
  * * update 1
  * * update 2
 * commit/end


3: transaction start/commit/end/rollback - If any of the waits time out, send a "rollback", nodes restore state, zorg whimpers. 

 * start transaction 
 * wait for ready to send from all relevant nodes 
  * * update 1
  * * update 2
 * wait for ready to commit (nodes save current state)
 * commit  
 * wait for done 
 * end transaction 

