stat.winnt.perf module collects ms windows system performance metrics.   

d ^stat -> edit config -> ms system performance metrics  
**run msperf config**    
run or not run ms perf when stat monitor starts. If stat monitor stops it stops ms perf stat too.   
**msperf config file**  ms perfmon config file   
by default msperf.default.config is generated in mgr directory.   
But it is possible to supply alternate ms perfmon config file.
Every line is name of metric in form type\name or type(instance)\name.   
English name of metrics uses some trick.
Back engine - typeperf command.   
In order to collect ms perfmon cache/iris account service should be in
Local or Domain Policy -> User Rights Assignment -> Profile system performance.     
LOCALSYSTEM internal account satisfies this by design.   

English metric names codepage 437 trick works for some language.  
If it doesn't work try perf*.dat trick. This works for some kind of metrics
and it is enough for metrics used in default profile.  
install do installEnglishPerfDat^stat.tool.perfmon(1)  
unsinstall do uninstallEnglishPerfDat^stat.tool.perfmon(1)  
cache/iris process should run under Administrator account.  
For french and german cases use perf*.dat trick (french has been tested, german expected to have same behaviour).  