stat package installation.  
enable CACHELIB/IRISLIB database for R/W (^DATABASE terminal utility or system management portal).  
download and import stat.install.MAC (src/stat.install.mac.udl udl format or src/stat.install.mac.xml xml format) any way in %SYS namespace.   
return CACHELIB/IRISLIB database to R/O back if it was before installation.   
run do LoadGitZip^stat.install() in %SYS namespace.  
cache version >= 2016.2 supports udl format. Yearly version should use xml format.    
Note: currently changing R/W R/O LIB database is not implemented so R/W is required during do LoadGitZip^stat.install() call.   