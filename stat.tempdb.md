**stat.tempdb** standalone utility calculating size of the temporary globals.  

**report**(logfile) generate a report in the logfile  

**onDBSize**(szinc,delay,logfile, tempdbgszReportDir,gszReportBase)  
monitor checking temp database expansion every delay seconds  
if database expansion from previous iteration larger then szinc (MiB=10**6)  
then generates entry in log tempdbgszReportDir_logfile and global size report  
in log tempdbgszReportDir_gszReportBase_timestamp.log.  
It is used to figure what global is the cause of unexpected temp database growth.   
_logfile_ default tempdbsize.log.  
_tempdbgszReportDir_ default mgr directory of installation.  
_gszReportbase_ default tempdbgsz.  