# Presentation

This plugin allows to control all the device supported by yadoms, using [Stream Deck](https://www.elgato.com/fr/gaming/stream-deck) keys.
<div style="text-align:center"><img src="images/StreamDeck/streamDeck.png" /></div>

# Supported devices

| Device                 |     Supported   |    Tested     |
| :--------------------- | :-------------: |:-------------:|
| Stream Deck Original   | Yes             |Yes            |
| Stream Deck Original V2| Yes             |No             |
| Stream Deck Mini       | Yes             |No             |
| Stream Deck XL         | Yes             |No             |

# Configuration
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

This rules are from [streamdeck-ui repository](https://github.com/timothycrosley/streamdeck-ui). 
Thank you [Timothy Edmund Crosley](https://github.com/timothycrosley)
# Yadoms plugin

1. Create a new plugin "Stream Deck" : 

<div style="text-align:center"><img src="images/StreamDeck/add_new_plugin.PNG" /></div>

2. Select you device : 

<div style="text-align:center"><img src="images/StreamDeck/plugin_conf.PNG" /></div>

Hit ok!

3. Make sure that all keys are declared under Devices/Stream Deck

<div style="text-align:center"><img src="images/StreamDeck/keys.PNG" /></div>

The Keys are enumerated from the top right corner as following :

<div style="text-align:center"><img src="images/StreamDeck/keys_enum.PNG" /></div>

4. Under Stream Deck plugin actions hit "create a key"

<div style="text-align:center"><img src="images/StreamDeck/create_key.PNG" /></div>

<div style="text-align:center"><img src="images/StreamDeck/create_key_2.PNG" /></div>

- Choose your desired key;
- Add custom text to be displayed bellow you icon;
- Select your icon;

In our example we choose key#0 with yadoms icon :
<div style="text-align:center"><img src="images/StreamDeck/keys_in_actions.png" /></div>

## Sample Script

We wrote a simple script to set fakeController1 value to run when key#0 is pressed

<div style="text-align:center"><img src="images/StreamDeck/script.PNG" /></div>

Know you can controll all supported devices using your Stream Deck !! ENJOY :dancers: