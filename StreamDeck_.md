#  Presentation
  
  
This plugin allows to control all the device supported by yadoms, using [Stream Deck](https://www.elgato.com/fr/gaming/stream-deck ) keys.
<div style="text-align:center"><img src="images/StreamDeck/streamDeck.png" /></div>
  
#  Supported devices
  
  
| Device                 |     Supported   |    Tested     |
| :--------------------- | :-------------: |:-------------:|
| Stream Deck Original   | Yes             |Yes            |
| Stream Deck Original V2| Yes             |No             |
| Stream Deck Mini       | Yes             |No             |
| Stream Deck XL         | Yes             |No             |
  
#  Configuration
  
| Plateform              |     Root permissions   |
| :--------------------- | :--------------------: |
| Windows                | No                     |
| MacOS                  | No                     |
| All linux plateforms   | Yes                    |
  
To get root permissions under linux : 
  
1. Add your user to the 'plugdev' group:
  
```
sudo usermod -a -G plugdev `yadoms`
```
2. Add the udev rules using your text editor:
```
sudoedit /etc/udev/rules.d/99-streamdeck.rules
# If that doesn't work, try:
sudo nano /etc/udev/rules.d/99-streamdeck.rules
```
3. Paste the following lines:
```
SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0060", MODE:="660", GROUP="plugdev"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0063", MODE:="660", GROUP="plugdev"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006c", MODE:="660", GROUP="plugdev"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006d", MODE:="660", GROUP="plugdev"
```
  
4. Reload the rules:
```
sudo udevadm control --reload-rules
```
  
:warning: Make sure you unplug and replug your device before continuing.
  
This rules are from [streamdeck-ui repository](https://github.com/timothycrosley/streamdeck-ui ). 
Thank you [Timothy Edmund Crosley](https://github.com/timothycrosley )
#  Yadoms plugin
  
  
1. Create a new plugin "Stream Deck" : 
  
<div style="text-align:center"><img src="images/StreamDeck/add_new_plugin.PNG" /></div>
  
2. Select you device : 
  
<div style="text-align:center"><img src="images/StreamDeck/plugin_conf.PNG" /></div>
  
Hit ok!
  
3. Make sure that all keys are declared under Devices/Stream Deck
  
<div style="text-align:center"><img src="images/StreamDeck/keys.PNG" /></div>
  
  
  
  
It provides 2 pairing mode in both of them you have to get API_key, this key is needed and provided by sign up on [Lametric website](https://developer.lametric.com/user/devices ).
  
<div style="text-align:center"><img src="images/LametricTime/LametricDevloperWebSite.png" /></div>
  
You can switch between modes by hitting the combo box.
  
1. Automatic pairing mode
  
This mode use UPNP protocol to detect all connected devices automatically. Each device will be declared as follow : DeviceName + IP address.
  
<div style="text-align:center"><img src="images/LametricTime/plugin_configuration_paring_mode_auto.PNG" /></div>
  
We recommend to use secure way to communication between the device and Yadoms via https using port 4343.
  
2. Manual pairing mode
  
In this mode you must fill in the IP address :
  
<div style="text-align:center"><img src="images/LametricTime/plugin_configuration_paring_mode_manual.PNG" /></div>
  
You can find your device IP address easily by using Lametric Time mobile application (Your smartphone should be connected to the same wifi as your device !) :
  
<div style="text-align:center"><img src="images/LametricTime/mobile_app.png" /></div>
  
##  Sample Script
  
  
We wrote a simple script to send notification (The level of the battery) when the fakeSensor1 battery level becomes lower then 20%
  
<div style="text-align:center"><img src="images/LametricTime/sample-script.PNG" /></div>
  
you have the possibilty to add some of the available icons by setting IconType enumerator.
Available icons are listed bellow
  
##  Available Icons
  
  
| Enum Name           |                                                                         Icons                                                                         |
| :------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------: |
| Yadoms              |                                <div style="text-align:center"><img src="images/LametricTime/icons/yadoms.png" /></div>                                |
| Beer                |                                 <div style="text-align:center"><img src="images/LametricTime/icons/beer.png" /></div>                                 |
| BeerAnimated        |    <div style="text-align:center"><img src="images/LametricTime/icons/beerAnimated.gif" width="85" height="85" style="border-radius: 10%" /></div>    |
| Email               |                                <div style="text-align:center"><img src="images/LametricTime/icons/email.png" /></div>                                 |
| Battery100          |                              <div style="text-align:center"><img src="images/LametricTime/icons/battery100.png" /></div>                              |
| Battery80           |                              <div style="text-align:center"><img src="images/LametricTime/icons/battery80.png" /></div>                               |
| Battery60           |                              <div style="text-align:center"><img src="images/LametricTime/icons/battery60.png" /></div>                               |
| Battery40           |                              <div style="text-align:center"><img src="images/LametricTime/icons/battery40.png" /></div>                               |
| Battery20           |                              <div style="text-align:center"><img src="images/LametricTime/icons/battery20.png" /></div>                               |
| BatteryLowAnimated  | <div style="text-align:center"><img src="images/LametricTime/icons/BatteryLowAnimated.gif" width="85" height="85" style="border-radius: 10%" /></div> |
| ThermometerLow      |                              <div style="text-align:center"><img src="images/LametricTime/icons/thermo_low.png" /></div>                              |
| ThermometerOutdoor  |                            <div style="text-align:center"><img src="images/LametricTime/icons/thermo_outdoor.png" /></div>                            |
| ThermometerAnimated |  <div style="text-align:center"><img src="images/LametricTime/icons/thermo.animated.gif" width="85" height="85" style="border-radius: 10%" /></div>   |
| WaterDrop           |                              <div style="text-align:center"><img src="images/LametricTime/icons/waterDrop.png" /></div>                               |
| WaterDropAnimated   | <div style="text-align:center"><img src="images/LametricTime/icons/WaterDropAnimated.gif" width="85" height="85" style="border-radius: 10%" /></div>  |
| Sun                 |                                 <div style="text-align:center"><img src="images/LametricTime/icons/Sun.png" /></div>                                  |
| CloudlySunAnimated  | <div style="text-align:center"><img src="images/LametricTime/icons/CloudySunAnimated.gif" width="85" height="85" style="border-radius: 10%" /></div>  |
  
##  The plugin in action
  
  
When the notifications is sent, Lametric will display Yadoms_logo + YADOMS in the first frame :
  
<div style="text-align:center"><img src="images/LametricTime/yadoms.PNG" /></div>
  
and in the second frame Yadoms_logo + customize text (Here is the FakeSensor1 battery level)
  
<div style="text-align:center"><img src="images/LametricTime/the_plugin_in_action2.PNG" /></div>
  