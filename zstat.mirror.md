zstat.mirror monitoring performance between primary and backup mirror nodes.  
(source code is not provided)  
  
to start monitor  
`start^zstat.monitor(delay=1,logdir="",optSwLog=1,optKeepDays=0)`  
_delay_ time in seconds between 2 samples.  
_logdir_ directory where to put log, default is mgr subdirectory.  
_optSwLog_ switch log per day.  
_optKeepDays_ how many days to keep logs, '' or 0 forever.  

to stop monitor  
`stop^zstat.monitor()`  
  
Automatic start might be added on cache/iris start  
`SYSTEM^%ZSTART`  
` do start^zstat.monitor(,,,7)`  
` quit`  


metrics  
[] means optional, if value is duplicated or zero it be shown as empty  

primary (server)  
`record types`  
`[time],type=g,mTrouble,WDPhase,md,mbsync,gjrnid,gjrnoff,jEnd,dgjrn,dEnd,[jf]`  
`[time],type=i,index,name`  
`[time],type=(s|a)jf,mjid,jf`  
`[time],type=s,index,jSid,jfSoff,jfAid,jfAof` 
  
type=s  
_mTrouble_ - mirror trouble flag  
_WDPhase_ - 5 writing to wij, 8 to databases  
_md_ - stat of d channel, MirrorClient make tcp connection and handshake. It is channel trasnfering piece of mirror journals
from primary to backup.  
_mbsync_  - Active Backup, aka sync with journal  
gjrn journal location of inserting new global in case it is journaled.  
_gjrnid_  journal id  
_gjrnoff_ - offset  
_jEnd_  - journal location what is written to journal from journal buffers  
_dgjrn_  - delta of gjrn  
_djEnd_ - delta for jEnd for this and previous samples  
_jf_  - journal file name matching to journal id gjrnid  

type=i  
_index_ - client index  
_name_ - of backup mirror node  
_mjid_ - mirror journal id (it differs from gjrnid for the same journal file)  
_jf_ - full journal file name matching mjid  

type=(s|a)jf  
binding mirror journal id and full file name  

type=s  
s point of sending journal location on primary 
a acknowledge journal location acknowledged by backup mirror mode  what is accepted by tcp up to this point  
mjid and offset for journal location S and A.  
  
backup (client)  
... 