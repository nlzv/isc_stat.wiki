zstat.mirror monitoring performance between primary and backup mirror nodes.  
(source code is not provided)  
  
to start monitor  
`start^zstat.monitor(delay=1,logdir="",optSwLog=1,optKeepDays=0)`  
_delay_ time in seconds between 2 samples  
_logdir_ directory where to pur logs, default mgr subdirectory  
_optSwLog_ switch log per day  
_optKeepDays_ how many days to keep logs, '' or 0 forever  

to stop monitor  
`stop^zstat.monitor()`  
  
It automatic start might be added on cache/iris start  
`SYSTEM^%ZSTART`  
` do start^zstat.monitor()`  
` quit`  


metrics  

primary (server)  
...  

backup (client)  
... 