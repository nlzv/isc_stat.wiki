Wrapper for cache [pButtons](https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=GCM_pbuttons) or iris [SystemPerformance](https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GCM_systemperf).  
When cache or iris is restarted then mgstat as cache/iris process is terminated.
Auto process calling Collect is terminated and it is required to track Collect for the given runid.  
Wrapper solves these issues. On one side it is a system task on the other side
it has entry points for SYSTEM^%ZSTART and SYSTEM^%ZSTOP.  
Optionally SystemPerfromance wrapper might compress the report file in zip format and keep reports a given number of days,
deleting too old reports.  
Installation:  
1 %SYS>do ##class(stat.SystemPerformance).install()  it creates system task.  
2 add code into SYSTEM^(%ZSTART|^%ZSTOP)  
 
`SYSTEM^%ZSTART`   
` try { do ##class(stat.SystemPerformance).startup() }`  
` catch { do $zu(9,"","stat.SystemPerformance $ZE="_$ZE) }`  
` quit  `  
`SYSTEM^%ZSTOP  `  
`  try { do ##class(stat.SystemPerformance).stopdown() }`  
`  catch { do $zu(9,"","stat.SystemPerformance $ZE="_$ZE) }`    
` quit`  


Collecting statistics  
might be stoped at any time by do ##class(stat.SystemPerformance).stopdown()  
might be resumed at aby time by do ##class(stat.SystemPerformance).startup()  
  
Before first usage  
do ##class(stat.SystemPerformance).installSystemTask()  
to create default system task.  
to remove system task  
do ##class(stat.SystemPerformance).uninstallSystemTask()  
Without appropriate system task existance  startup() and stopdown() doesn't work correctly.

standalone module. Might be used separately without stat package.