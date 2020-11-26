It collects isc server side stat during processing http request. Mechanism is based on EventClass of csp application.
If there is old it is saved and called.
Stats include timestamps request processing start/end, performance stat Gloref,Tokens, if isc kernel version supports GloUpd, PhyRef,
http request url,csp session. For linux cpurun, cpurunq, timeslices. cpurun* in seconds with millisecond precision.
Main purpose is performance problem analyze. This is module might be used standalone outside whole stat package. 

**Standalone Installation**  
load and compile sources stat.isc.class.udl stat.csp.inc.udl stat.cspAccessLog.class.xml stat.lib.mac.xml into %SYS namespace.  
  
do ##class(stat.csp).install()    
enable/disable collecting csp server stat do ##class(stat.csp).setEnabled(...)    
for details see documatic of stat.csp class.  

do ##class(stat.csp).uninstall()  
uninstall restore old csp application event class and remove stat.csp routine mappings.  

stat.cspAccessLog is stat loaded (or stored immediately by option) into database (currently it is CACHE database but later it will be settings).  
One of motivation is to use SQL for analyzing.

**Full stat package installation**  
do ^stat  
3). edit config    
10).  csp server stat ...    
1) install or uninstall csp server stat support   
3) csp log in file runtime=No  
5) csp log in db runtime=Bo  
set where to put csp server stat log
6) update runtime  
in order runtime settings will be applied   

**loading csp stat log file into SYSSTAT namespace**      
do ^stat  -> 4) tools ->  7) load csp server stat (aka stat.csp) for SQL projection   
After this sql for stat.cspAccessLog table might be used in %SYS namespace for csp server stat analyzing.   
If csp stat logging occurs into db then SQL might be used immediately.   