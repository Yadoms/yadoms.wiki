# Sigfox plugin

This plugin received callbacks from the [Sigfox](https://backend.sigfox.com/ target=_blanck) portal. 

## Features

It historizes messages received from callbacks create into the Sigfox backend portal. you will have all information about your Sigfox sensors centralised into Yadoms. 

## Configuration

Into the callback page, create a new callback, by clicking "new".

![](images/Sigfox/callbackPage.png)

The first thing from your Sigfox account is to create callbacks:

![](images/Sigfox/newCallback1.png)

Please choose the following parameters:                 
Type : DATA _or_ SERVICE, UPLINK.        
Channel : URL.                   
Enter the url pattern to your Yadoms server : _http://[name_server]/rest/plugin/xx/extraQuery/sigfox_        
* name_server is the server name into Internet.
* xx : is the plugin number, when created into Yadoms. This number could be retrieved from logs file, or the Yadoms console.

HTTP Method : POST               
Content type : application/json                 
The body will contain the json message to be sent to Yadoms.                     

The plugin SIGFOX treat two type of messages. Following structures must be configured into the body for the good operating.

## message DATA

The default message structure is the following one :                
`{`               
   `"time" : "{time}",`           
   `"type" : "data",`         
   `"device" : "{device}",`           
   `"data" : "{data}",`          
   `"rssi" : "{rssi}",`          
   `"snr" : "{snr}"`        
`}`          

Each embraced information are evaluated, and replaced by the final value by the Sigfox website.

## message SERVICE

The message service, could provide for Yadoms the battery information. The default message structure is the following one : 

`{`        
   `"type" : "service",`        
   `"device" : "{device}",`        
   `"battery" : "{batt}",`        
   `"rssi" : "{rssi}",`        
   `"snr" : "{snr}"`       
`}`       