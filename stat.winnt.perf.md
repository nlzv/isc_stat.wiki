stat.winnt.perf module collects ms windows system performance metrics.   

d ^stat -> edit config -> ms system performance metrics  
**run msperf config**    
run or not run ms perf when stat monitor stars. If stat monitor stops it stops ms perf stat too.   
**msperf config file**  ms perfmon config file   
by default msperf.default.config is generated in mgr directory.   
But it is possible to supply alternate ms perfmon config file.
Every line is name of metric in form type\name or type(instance)\name.   
One is used english name of metrics i.e. those in codepage 437.   
Back engine - typeperf command.   
In order to collect ms perfmon cache/iris account service should be in
Local or Domain Policy -> User Rights Assignment -> Profile system performance.     
LOCALSYSTEM internal account satisfies this by design.   