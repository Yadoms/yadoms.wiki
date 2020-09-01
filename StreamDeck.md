# Presentation

With [Stream Deck](https://www.elgato.com/fr/gaming/stream-deck), you can trigger unlimited actions with its LCD keys. Take control of all devices supported by yadoms.

Use Stream Deck plugin to customize key actions, then personalized them using the icons and text of your choice.

This plugin can let you control your philips hue lights, increase/descrese their brithness and even more actions ...
<p align="center">
    <img src="images/StreamDeck/streamDeck.png" />
</p>

# Supported devices

| Device                 |     Supported   |    Tested     |
| :--------------------- | :-------------: |:-------------:|
| Stream Deck Original   | Yes             |Yes            |
| Stream Deck Original V2| Yes             |No             |
| Stream Deck Mini       | Yes             |No             |
| Stream Deck XL         | Yes             |No             |

 Please [let us know](http://yadoms.com/forum/) if you success to run this plugin with a none tested device.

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

<p align="center"><img src="images/StreamDeck/add_new_plugin.PNG" /></p>

2. Select you device : 

<p align="center"><img src="images/StreamDeck/plugin_conf.PNG" /></p>

Hit ok!

3. Make sure that all keys are declared under Devices/Stream Deck
 
<p align="center"><img src="images/StreamDeck/keys.PNG" /></p>

The Keys are enumerated from the top right corner as following :

<p align="center"><img src="images/StreamDeck/keys_enum.PNG" /></p>

4. Under Devices ==> Stream Deck ==> Actions ==> cog

<p align="center"><img src="images/StreamDeck/device_config.PNG" /></p>

You can select you desired keys by checking their boxs. For each key you can choose a personalize icons and the associated custom text if desired.

:warning: If the key box is not ckecked. The key will be empty.

<p align="center"><img src="images/StreamDeck/device_config_keys.PNG" /></p>

In this configuration we will get something like : 

<p align="center"><img src="images/StreamDeck/keys_demo.png" /></p>

Available icons are listed at the end of the article

5. Stream Deck plugin alows you to upload your owns icons too: 
Under Stream Deck plugin actions hit "create a key"

<p align="center"><img src="images/StreamDeck/create_key.PNG" /></p>

<p align="center"><img src="images/StreamDeck/custom_key_creation.PNG" /></p>

- Choose your desired key;
- Add custom text to be displayed bellow you icon;
- Select your icon;

In our example we choose key#0 with yadoms icon :
<p align="center"><img src="images/StreamDeck/keys_in_actions.png" /></p>

## Sample Script

We wrote a simple script to set fakeController1 value to run when key#0 is pressed

<p align="center"><img src="images/StreamDeck/script.PNG" /></p>

Know you can controll all supported devices using your Stream Deck !! ENJOY :dancers:

## Available Icons

All icons are from the official stream deck [keycreator](https://www.elgato.com/fr/gaming/keycreator)


| Enum Name           |                                                                         Icons                                           |
| :------------------ | :---------------------------------------------------------------------------------------------------------------------: |
| BrightnessDecrease  | <div style="text-align:center"><img src="images/StreamDeck/icons/BrightnessDecrease.png" width="75" height="75"/></div> |
| BrightnessHigh      | <div style="text-align:center"><img src="images/StreamDeck/icons/BrightnessHigh.png" width="75" height="75" /></div>    |
| BrightnessLow       | <div style="text-align:center"><img src="images/StreamDeck/icons/BrightnessLow.png" width="75" height="75"/></div>    |
| BrightnessMax       | <div style="text-align:center"><img src="images/StreamDeck/icons/BrightnessMax.png" width="75" height="75"/></div>    |
| BrightnessMin       | <div style="text-align:center"><img src="images/StreamDeck/icons/BrightnessMin.png" width="75" height="75"/></div>    |
| Duration            | <div style="text-align:center"><img src="images/StreamDeck/icons/Duration.png" width="75" height="75"/></div>    |
| Folder              | <div style="text-align:center"><img src="images/StreamDeck/icons/Folder.png" width="75" height="75"/></div>    |
| MediaMute           | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaMute.png" width="75" height="75"/></div>    |
| MediaNextTrack      | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaNextTrack.png" width="75" height="75" /></div>    |
| MediaPlayPause      | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaPlayPause.png" width="75" height="75"/></div>   |
| MediaPrevTrack      | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaPrevTrack.png" width="75" height="75"/></div>    |
| MediaStop           | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaStop.png" width="75" height="75"/></div>    |
| MediaUnMute         | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaUnMute.png" width="75" height="75"/></div>    |
| MediaVolumeDown     | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaVolumeDown.png" width="75" height="75"/></div>    |
| MediaVolumeUp       | <div style="text-align:center"><img src="images/StreamDeck/icons/MediaVolumeUp.png" width="75" height="75" /></div>    |
| OpenWebsite         | <div style="text-align:center"><img src="images/StreamDeck/icons/OpenWebsite.png" width="75" height="75"/></div>    |
| ToggleMicro         | <div style="text-align:center"><img src="images/StreamDeck/icons/ToggleMicro.png" width="75" height="75"/></div>    |
| ToggleMicroInactive | <div style="text-align:center"><img src="images/StreamDeck/icons/ToggleMicroInactive.png" width="75" height="75"/></div>    |
| MixerPostMessage    | <div style="text-align:center"><img src="images/StreamDeck/icons/MixerPostMessage.png" width="75" height="75"/></div>    |
| MixerToggleSlowchat | <div style="text-align:center"><img src="images/StreamDeck/icons/MixerToggleSlowchat.png" width="75" height="75"/></div>    |
| ToggleHotkey        | <div style="text-align:center"><img src="images/StreamDeck/icons/ToggleHotkey.png" width="75" height="75"/></div>    |
| ToggleHotkeyOff     | <div style="text-align:center"><img src="images/StreamDeck/icons/ToggleHotkeyOff.png" width="75" height="75"/></div>    |
| Minus               | <div style="text-align:center"><img src="images/StreamDeck/icons/Minus.png" width="75" height="75"/></div>    |
| Plus                | <div style="text-align:center"><img src="images/StreamDeck/icons/Plus.png" width="75" height="75"/></div>    |
| Off                 | <div style="text-align:center"><img src="images/StreamDeck/icons/Off.png" width="75" height="75"/></div>    |
| On                  | <div style="text-align:center"><img src="images/StreamDeck/icons/On.png" width="75" height="75"/></div>    |
| ColorBrightness     | <div style="text-align:center"><img src="images/StreamDeck/icons/ColorBrightness.png" width="75" height="75"/></div>    |
| ColorTemperature    | <div style="text-align:center"><img src="images/StreamDeck/icons/ColorTemperature.png" width="75" height="75"/></div>    |
| Contrast            | <div style="text-align:center"><img src="images/StreamDeck/icons/Contrast.png" width="75" height="75"/></div>    |
| LightColor          | <div style="text-align:center"><img src="images/StreamDeck/icons/LightColor.png" width="75" height="75"/></div>    |
| LightOff            | <div style="text-align:center"><img src="images/StreamDeck/icons/LightOff.png" width="75" height="75"/></div>    |
| SystemBack          | <div style="text-align:center"><img src="images/StreamDeck/icons/SystemBack.png" width="75" height="75"/></div>    |
| PartyPopper         | <div style="text-align:center"><img src="images/StreamDeck/icons/PartyPopper.png" width="75" height="75"/></div>    |