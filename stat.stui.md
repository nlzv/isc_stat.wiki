d ^stat in %SYS namespace to run utility for config, tools, start and stop collecting stats.   
**1) start|stop** to start or stop stat monitor which control stats collecting  
**2) show state**  show processes involved in stats collecting and state of [stat.csp](stat.csp)   
**3) edit config** edit config parameters   
**4) tools** enter further menu for using tools   
**5) exit** exit utility   
   
**edit config**   
***log directory*** set directory where all stuff be saved.   
***stat interval***  sample rate, number of seconds.   
***days to keep logs*** days to keep stat per days archived in one zip file.    
***run stat monitor at cache startup automatically***
start collecting stats when cache/iris is started.   
shutdown of cache/iris ends up in stat shutdown too.   
One is required to modify by adding to possibly existed code   
SYSTEM^%ZSTART   
 do startup^stat()   
 quit   
SYSTEM^%ZSTOP   
 do shutdown^stat()   
 quit   
   
**linux cpu stat /proc/stat=Yes** **linux disk stat /proc/diskstats=Yes**   
collecting low level linux  stat when stat monitor started.   