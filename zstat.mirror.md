zstat.mirror monitoring performance between primary and backup mirror nodes.  
(source code is not provided)  
  
to start monitor  
`start^zstat.monitor(delay=1,logdir="",optSwLog=1,optKeepDays=0)`  
  
to stop monitor  
`stop^zstat.monitor()`  
  
It automatic start might be added on cache/iris start  
`SYSTEM^%ZSTART`  
` do start^zstat.monitor()`  
` quit`  


metrics  
primary (server)   

backup (client)  