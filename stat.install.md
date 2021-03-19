stat package installation.  
enable CACHELIB/IRISLIB database for R/W (^DATABASE terminal utility or system management portal).  
download and import stat.install.MAC (src/stat.install.mac.udl udl format or src/stat.install.mac.xml xml format) any way in %SYS namespace.   
return CACHELIB/IRISLIB database to R/O back if it was before installation.   
run do LoadGitZip^stat.install() in %SYS namespace.  
cache version >= 2016.2 supports udl format. Yearly version should use xml format.    
Note: run do LoadGitZip^stat.install(,1) in %SYS namespace additionally update %Library.zip   
   
Other way to load source.   
Downlowd zip from github. Unpack it to dir. load and compile ./src/stat.install.mac.[udl|xml].  
do LoadDir^stat.install(dir,1)   
It might be used if LoadGitZip has problem to download source from guthub.   