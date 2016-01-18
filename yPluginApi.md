The plugin API provides some services to plugins :

* Declaring, checking if already declared, getting details on devices
* Declaring, checking if already declared, getting details on keywords for a device
* Getting the event handler, used to received events from Yadoms
* Indicating the plugin current state to Yadoms
* Historizing new data acquisitions
* Getting the informations (provided in the package.json) about the plugin
* Getting the current configuration of the plugin instance

See IYPluginApi.h file for full API documentation (located in yadoms/sources/shared/shared/plugin/yPluginApi).