#SmsDialer plugin

The aim of this plugin is to provide a cheap mean to send/receive SMS with Yadoms, using a phone or GSM stick, connected on serial/USB.

#Features

To support many phones, this plugin is based on the [Gammu library](http://fr.wammu.eu/gammu/) (v1.34 minimum).
It is able to :

* send notifications in SMS.
* receive SMS, to transmit commands to Yadoms.

#How to build from sources#SmsDialer plugin

The aim of this plugin is to provide a cheap mean to send/receive SMS with Yadoms, using a phone or GSM stick, connected on serial/USB.

#Features

To support many phones, this plugin is based on the [Gammu library](http://fr.wammu.eu/gammu/) (v1.38 minimum).
It is able to :

* send notifications in SMS.
* receive SMS, to transmit commands to Yadoms.

#How to build from sources

To build SmsDialer, you first need to build Gammu, then add the Gammu path to your CMakeListsUserConfig.txt (in your yadoms/sources folder).

## Build Gammu under Windows

[Download Gammu](http://fr.wammu.eu/download/gammu/source/), unzip it and open a console in the Gammu folder :
```
mkdir build
cd build
cmake ..
```

The Open Gammu.sln
Edit `libGammu`, `string` and `win32dirent` projects settings :
- For Debug configuration, change C/C++ / Code generation / Runtime library to Debug Multithread (/MTd)
- For Release configuration, change C/C++ / Code generation / Runtime library to Multithread (/MT)

Build only these projects (Debug and release configurations)


## Build Gammu under linux

Tested on Ubuntu and Raspberry-Pi.

[Download Gammu](http://fr.wammu.eu/download/gammu/source/), and extract it. Go to gammu folder and build it :

```
mkdir build
cd build
cmake ..
make
```

After Gammu is built, don't forget to set it's path in CMakeListsUserConfig.txt file.

To build SmsDialer, you first need to build Gammu, then add the Gammu path to your CMakeListsUserConfig.txt (in your yadoms/sources folder).

## Build Gammu under Windows

[Download Gammu](http://fr.wammu.eu/download/gammu/source/), unzip it and open a console in the Gammu folder :
```
cmake CMakeLists.txt
```

Then open Gammu.sln with Visual Studio, and build the solution (for the Debug and Release configurations).

## Build Gammu under linux

Tested on Ubuntu and Raspberry-Pi.

[Download Gammu](http://fr.wammu.eu/download/gammu/source/), and extract it. Go to gammu folder, create target dir :
```
   mkdir build
   cd build
```
Build :
```
   cmake .. -DBUILD_SHARED_LIBS=ON
   make
```
After Gammu is built, don't forget to set it's path in CMakeListsUserConfig.txt file and set USE_PKGCONFIG to OFF.