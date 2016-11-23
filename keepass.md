Provides a secure configuration store (_IConfigurationSource_) in dotnet.
To keep things simple, this is very opinionated about how configuration is stored.

1. The filename defaults to the Executing assembly name with __.kdbx__.

2. The key file used to access the Db has the same file name, but with extension __.key__.

2. Path search.
 2.1 **%HOMEPATH%.keepass** is searched first.
 2.2 Failing that CWD searched.  
 2.3 Failing that every parent directory of current is searched.
First found is used.

3. If no db found, an new one is created in CWD. 

4. A configuration Section corresponds to a Keepass group.

The namespace of a requested object reflects the configureation section.
e.G for a class **MyApp.Services.Config.AppOptions**
The _Keepass Db__ will use a group **/MyApp/Services/Config** inside
the group will be an entry **AppOptions**, the values in that entry 
will reflect the config values served up.