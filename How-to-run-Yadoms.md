#Yadoms Executable

Yadoms can be run by executing the file main executable. It name is yadoms and it extension depend on the operating system.

#Optional parameters

There is many line command optionnal arguments. You can relocate the database file, change the log level, ...

Here is the full list of parameters :

Short Param | Long param | Description | Default value
----------- | ---------- |------------ | -------------
-h | --help | produce help message
-p | --port | set the web server port number | 8080
-i | --webServerIp | use a specific web server ip address | 127.0.0.1
-w | --webServerPath | use a specific path for web server | www
-l | --logLevel | set log level, accepted values are : trace, debug, info, warning, error, fatal | info
-D | --databaseFile | use a specific dataBase file | yadoms.db3
-P | --pluginsPath| use a specific path for plugins | plugins
-W | --widgetsPath| use a specific path for widgets | widgets
 | debug| activate the debug mode (log files are separated by thread) | 

These options can also be set by a configuration file "yadoms.cfg". If an option is set in both configuration file and command-line, the command-line option value is taken.
Syntax used for this file is .INI like ([see boost documentation](http://www.boost.org/doc/libs/1_55_0/doc/html/program_options/overview.html#idp163379208))
In the file, options must be specified with their long name.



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
