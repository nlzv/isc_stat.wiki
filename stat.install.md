stat package installation.  
enable CACHELIB/IRISLIB database for R/W (^DATABASE terminal utility or system management portal).  
download and import stat.install.MAC (src/stat.install.mac.udl udl format or src/stat.install.mac.xml xml format) any way in %SYS namespace.   
return CACHELIB/IRISLIB database to R/O back if it was before installation.   
run do LoadGitZip^stat.install() in %SYS namespace.  
cache version >= 2016.2 supports udl format (as well as xml). Yearly version understand and will use xml format.    
Note: run do LoadGitZip^stat.install(,1) in %SYS namespace additionally update %Library.zip   
   
Other way to load source.   
Download zip or tar.gz from github.   
wget https://github.com/nlzv/isc_stat/archive/master.zip    
wget https://github.com/nlzv/isc_stat/archive/master.tar.gz  
Unpack it to dir. load and compile one of (version dependent) ./src/stat.install.mac.[udl|xml].  
do $SYSTEM.OBJ.Load(UnpackRootDir_"/src/stat.install.mac.xml","cdk")  
run installation   
do LoadDir^stat.install(dir,1)   
It might be used if LoadGitZip has problem to download source from github.   
It might be nuance here which might need to be fixed.  
%Library.zip also needs to be loaded similar way. 

In order to have stat package auto start/stop add code to %ZSTART/%ZSTOP routine  
  
%ZSTART  
SYSTEM  
 try { do startup^stat } catch { }  
 quit  
  
%ZSTOP  
SYSTEM  
 try { do shutdown^stat } catch { }  
 quit  


How to uninstall?  
While there is no do uninstall^stat.install but sources has stat.* prefix.  
It will be done.  

If you on iris and have installed [zpm](https://github.com/intersystems-community/zpm), run zpm 
(in any namespace)  
load https://github.com/nlzv/isc_stat  
Basically it is used to get stat.install.mac routine, run it and after zpm installation
completed, 'stat' zpm package is deleted.  

Installaton in one line from [[SergeyMi37|https://github.com/nlzv/isc_stat/commits?author=SergeyMi37]]   
set $namespace="%SYS", name="DefaultSSL" do:'##class(Security.SSLConfigs).Exists(name) ##class(Security.SSLConfigs).Create(name) set url="https://raw.githubusercontent.com/nlzv/isc_stat/master/src/stat.install.mac.xml" Do ##class(%Net.URLParser).Parse(url,.comp) set ht = ##class(%Net.HttpRequest).%New(), ht.Server = comp("host"), ht.Port = 443, ht.Https=1, ht.SSLConfiguration=name, st=ht.Get(comp("path")) quit:'st $System.Status.GetErrorText(st) set xml=##class(%File).TempFilename("xml"), tFile = ##class(%Stream.FileBinary).%New(), tFile.Filename = xml do tFile.CopyFromAndSave(ht.HttpResponse.Data) do ht.%Close(), $system.OBJ.Load(xml,"ck") do ##class(%File).Delete(xml) do LoadGitZip^stat.install()
set $namespace="%SYS", name="DefaultSSL" do:'##class(Security.SSLConfigs).Exists(name) ##class(Security.SSLConfigs).Create(name) set url="https://raw.githubusercontent.com/nlzv/isc_stat/master/src/stat.install.mac.xml" Do ##class(%Net.URLParser).Parse(url,.comp) set ht = ##class(%Net.HttpRequest).%New(), ht.Server = comp("host"), ht.Port = 443, ht.Https=1, ht.SSLConfiguration=name, st=ht.Get(comp("path")) quit:'st $System.Status.GetErrorText(st) set xml=##class(%File).TempFilename("xml"), tFile = ##class(%Stream.FileBinary).%New(), tFile.Filename = xml do tFile.CopyFromAndSave(ht.HttpResponse.Data) do ht.%Close(), $system.OBJ.Load(xml,"ck") do ##class(%File).Delete(xml) do LoadGitZip^stat.install()