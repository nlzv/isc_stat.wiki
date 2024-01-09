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
[] means optional, if value is duplicated it is shown as empty

primary (server)  
`[record types`  
`[time],type=g,mTrouble,WDPhase,md,mbsync,jfidgjrn,jfgjrnoff,dgjrn,dgjrnb,[jf]`  
`[time],type=i,index,name`
`[time],type=(s|a)jf,mjid,jf`  
`[time],type=s,index,jSid,jfSoff,jfAid,jfAof` 

mTrouble - mirror trouble flag  
WDPhase wdhase  
md - stat of d channel, MirrorClient make tcp connection and handshake. It is channel trasnfering piece of mirror journals
from primary to backup.  
mbsync  Active Backup, aka sync with journal
gjrn journal location if inserting new global in case it is journalled.  
gjrnid  journal id  
gjrnoff offset 
dgjrn  delta of gjrn
jEnd  journal location what is written to journal from journal buffers  
djEnd delta for jEnd for this and previous samples  
[jf] journal file matching to journal id

_index_ client index
_name_ of failover mirror node 
_mjid_ mirror journal id (it differs from gjrnid for the same journal file)  
_jf__ full journal file name matching mjid

s point of sending journal file  
a acknowledge journal location backup mirror accepted journals up to this point  
mjid and offset for journal location S and A.  

backup (client)  
... 