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


Installiaton in one line from [[SergeyMi37|https://github.com/nlzv/isc_stat/commits?author=SergeyMi37]]   
set $namespace="%SYS", name="DefaultSSL" do:'##class(Security.SSLConfigs).Exists(name) ##class(Security.SSLConfigs).Create(name) set url="https://raw.githubusercontent.com/nlzv/isc_stat/master/src/stat.install.mac.xml" Do ##class(%Net.URLParser).Parse(url,.comp) set ht = ##class(%Net.HttpRequest).%New(), ht.Server = comp("host"), ht.Port = 443, ht.Https=1, ht.SSLConfiguration=name, st=ht.Get(comp("path")) quit:'st $System.Status.GetErrorText(st) set xml=##class(%File).TempFilename("xml"), tFile = ##class(%Stream.FileBinary).%New(), tFile.Filename = xml do tFile.CopyFromAndSave(ht.HttpResponse.Data) do ht.%Close(), $system.OBJ.Load(xml,"ck") do ##class(%File).Delete(xml) do LoadGitZip^stat.install()
set $namespace="%SYS", name="DefaultSSL" do:'##class(Security.SSLConfigs).Exists(name) ##class(Security.SSLConfigs).Create(name) set url="https://raw.githubusercontent.com/nlzv/isc_stat/master/src/stat.install.mac.xml" Do ##class(%Net.URLParser).Parse(url,.comp) set ht = ##class(%Net.HttpRequest).%New(), ht.Server = comp("host"), ht.Port = 443, ht.Https=1, ht.SSLConfiguration=name, st=ht.Get(comp("path")) quit:'st $System.Status.GetErrorText(st) set xml=##class(%File).TempFilename("xml"), tFile = ##class(%Stream.FileBinary).%New(), tFile.Filename = xml do tFile.CopyFromAndSave(ht.HttpResponse.Data) do ht.%Close(), $system.OBJ.Load(xml,"ck") do ##class(%File).Delete(xml) do LoadGitZip^stat.install()