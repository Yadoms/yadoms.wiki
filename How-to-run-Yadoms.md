#Yadoms Executable

Yadoms can be run by executing the file main executable. Its name is yadoms and its extension depends on the operating system.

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

Each value is really optional.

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

**If the file is invalid, Yadoms won't run correctly. :heavy_exclamation_mark:**

To ensure a file is valid, you can use online JSON validator like http://jsonlint.com

#Parameters

There is many line command optional arguments. You can relocate the database file, change the log level, ...

Here is the full list of parameters :

param | Description | Default value
---------- |------------ | -------------
port | set the web server port number | 8080
ip | use a specific web server ip address | 0.0.0.0 (all ethernet interfaces are used)
databaseFile | use a specific database file (absolute or relative path) | yadoms.db3
logLevel | set log level, accepted values are : **none**, **trace**, **debug**, **notice**, **information**, **warning**, **error**, **fatal**, **critical** | information
debug| activate the debug mode | false
noPassword| Disable password protection for web access (in case of password lost, this is a safe mode) | false
acquisitionLifetime| Specify the acquisition lifetime in days = number of days of acquisition history kept in database | 30


