#Yadoms Executable

Yadoms can be run by executing the file main executable. It name is yadoms and it extension depend on the operating system.

#Configuration file

The optional configuration file should be manually created, next to yadoms executable.

Filename : yadoms.json

Content with default values:
 
```json
{
   "server" : {
	  "port" : "8080",
	  "ip" : "0.0.0.0",
      "www" : "www",
	  "logLevel" : "information",
	  "databasePath" : "yadoms.db3",
	  "debug" : "false",
	  "noPassword" : "false",
	  "acquisitionLifetime" : "30"
   }
}
```

Each value is really optionnal.

Example :

```json
{
   "server" : {
	  "port" : "80",
	  "databasePath" : "path/to/database/yadoms.db3",
   }
}
```

#Validity

The configuration file must be in JSON format and valid.

**If the file is invalid, yadoms won't run correctly. :heavy_exclamation_mark:**

To ensure a file is valid, you can use online json validatoer like http://jsonlint.com

#Parameters

There is many line command optionnal arguments. You can relocate the database file, change the log level, ...

Here is the full list of parameters :

param | Description | Default value
---------- |------------ | -------------
port | set the web server port number | 8080
ip | use a specific web server ip address | 0.0.0.0 (all ethernet interfaces are used)
databaseFile | use a specific database file (absolute or relative path) | yadoms.db3
logLevel | set log level, accepted values are : none, trace, debug, notice, information, warning, error, fatal, critical | information
debug| activate the debug mode | false
noPassword| Disable password protection for web access (in case of password lost, this is a safe mode) | false
acquisitionLifetime| Specify the acquisition lifetime in days = number of days of acquisition history kept in database | 30


Windows
===================

On Windows system, yadoms can be run be executing the main executable file; but there is a way to register it as a windows service



Here is the full list of parameters for service management:

Long param | Description | Default value
---------- |------------ | -------------
--install | install Yadoms as a Windows Service.
--remove | remove Yadoms for Windows Services
--serviceStartType | When --install is specified, this option describe the service start type (2=AutoStart, 3=Manual Start, 4=Disabled) | 2 (AutoStart)
--serviceAccount | When --install is specified, this option describe the account the service will run as. | NT AUTHORITY\\LocalService
--servicePassword | When --install and --serviceAccount are specified, this option describe the account the service password | 

When installing Yadoms as a service, all application command line parameters are kept for starting the service.
i.e.:

~~~~~~~~~~~~~~~~
"yadoms.exe --install --logLevel=debug -w ../../www/"
~~~~~~~~~~~~~~~~

will register a service with 

~~~~~~~~~~~~~~~~
"yadoms.exe --logLevel=debug -w ../../www/"
~~~~~~~~~~~~~~~~