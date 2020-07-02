It collects isc server side stat during processing http request. Mechanism is based on EventClass of csp application.
If there is old they saved and called.
It includes timestamp request processing start/end, performance stat Gloref,Tokens, if isc kernel version supports GloUpd, PhyRef,
http request url,csp session. If platform allows then cpurun, cpurunq, timeslices. cpurun* in seconds with millisecond precision.
Main purpose is analyzing performance problem. This is module might be used standalone. 

**Standalone Installation**  
load and compile sources stat.isc.class.udl stat.csp.inc.udl stat.cspAccessLog.class.xml stat.lib.mac.xml into %SYS namespace.  
  
do ##class(stat.csp).install()    
enable/disable collecting csp server stat do ##class(stat.csp).setEnabled(...)    
for details see documatic of stat.csp class.    

stat.cspAccessLog is stat loaded into database (currently CACHE but later it will be settings).  
One of motivation is to use SQL for analyzing.
