Boost
==================================

Make sure you have g++ installed

~~~~~~~~~~~~~~~
	sudo apt-get install g++
~~~~~~~~~~~~~~~

Install package dependencies

~~~~~~~~~~~~~~~
	sudo apt-get install libbz2-dev python-dev
~~~~~~~~~~~~~~~

Download [boost_1_61_0.tar.bz2](http://sourceforge.net/projects/boost/files/boost/1.61.0/)
Extract it

~~~~~~~~~~~~~~~
	tar xvjf boost_1_61_0.tar.bz2
~~~~~~~~~~~~~~~

Create bootstrap

~~~~~~~~~~~~~~~
	cd boost_1_61_0
	./bootstrap.sh
~~~~~~~~~~~~~~~

Build boost

~~~~~~~~~~~~~~~
   ./b2 --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-thread --with-system link=static
~~~~~~~~~~~~~~~

OpenSSL
==================================

Download the latest openssl version (be carefull, openssl 1.1.x and greaters are compatible with poco 1.7.7 and greater)
Extract

~~~~~~~~~~~~~~~
   wget https://www.openssl.org/source/openssl-1.1.0d.tar.gz
   tar xzf openssl-1.1.0d.tar.gz
~~~~~~~~~~~~~~~

Configure for static build

~~~~~~~~~~~~~~~
   cd openssl-OpenSSL_1_1_0d
   ./config no-shared
~~~~~~~~~~~~~~~

Build

~~~~~~~~~~~~~~~
   make
   sudo make install
~~~~~~~~~~~~~~~


Poco
==================================

download and build poco (**complete edition**)
1. Go to http://pocoproject.org/ ,download the **complete edition** and extract it.

~~~~~~~~~~~~~~~
    tar xzf poco-1.7.7-all.tar.gz
~~~~~~~~~~~~~~~

2. Open and build Poco : in the extracted folder :

~~~~~~~~~~~~~~~
    cd poco-1.7.7-all/
    ./configure --static --include-path=/path/to/openssl/include --omit=CppUnit,CppUnit/WinTestRunner,Data,Data/SQLite,Data/ODBC,Data/MySQL,MongoDB,PageCompiler,PageCompiler/File2Page --no-samples --no-tests 
    make -s
~~~~~~~~~~~~~~~

Protobuf
==================================

Protobuf compiler is already installed on the system, but its version is too old for us.
To install newer version, we need first to uninstall the existing one :

~~~~~~~~~~~~~~~
	sudo apt-get purge libprotoc-dev protobuf-compiler
~~~~~~~~~~~~~~~

Next, install some prerequisites :

~~~~~~~~~~~~~~~
    sudo apt-get install autoconf libtool
~~~~~~~~~~~~~~~


Download Protobuf on [[https://github.com/google/protobuf/releases]]
Extract it

~~~~~~~~~~~~~~~
    wget https://github.com/google/protobuf/releases/download/v3.1.0/protobuf-cpp-3.1.0.tar.gz
    tar xzf protobuf-cpp-3.1.0.tar.gz
~~~~~~~~~~~~~~~

Build Protobuf :

~~~~~~~~~~~~~~~
   cd protobuf-3.1.0-cpp
   mkdir build
   ./autogen.sh
   ./configure --enable-shared=no --prefix=/fullPathToProtobuf-3.1.0-cpp/build
   make
~~~~~~~~~~~~~~~

Install :

~~~~~~~~~~~~~~~
    sudo make install
~~~~~~~~~~~~~~~

Unfortunately, the last command doesn't install protoc at the right place, we need to add a link :

~~~~~~~~~~~~~~~
	sudo ln -s /usr/local/bin/protoc /usr/bin/protoc
~~~~~~~~~~~~~~~

Finish install and check installation :

~~~~~~~~~~~~~~~
	sudo ldconfig
	protoc --version
~~~~~~~~~~~~~~~

should answer :

~~~~~~~~~~~~~~~
    libprotoc 3.1.0
~~~~~~~~~~~~~~~


libudev
=====================================

Install libudev (needed for ZWave plugin)

~~~~~~~~~~~~~~~
	sudo apt-get install libudev-dev
~~~~~~~~~~~~~~~



SWIG
=====

To install swig 3 (apt-get give swig 2); you must install prerequisites.

PCRE
---------

~~~~~~~~~~
sudo apt-get install libpcre3 libpcre3-dev
~~~~~~~~~~

SWIG
-----------

Download swig source tarball from http://www.swig.org/download.html

~~~~~~~~~~
tar xzf swig-3.0.7.tar.gz
cd swig-3.0.7
./configure
make
sudo make install
~~~~~~~~~~


Python
=================

On recent Ubuntu distro python is already installed. 

You must install python-dev :

For python 2.x 

~~~~~~~~~~
sudo apt-get install python-dev
~~~~~~~~~~

CMake
=====================================

We need CMake v3.x, which is not provided by apt-get depots.
So download it and built it :

~~~~~~~~~~~~~~~
   wget https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz
   tar zxvf cmake-3.7.1.tar.gz
   cd cmake-3.7.1
   ./bootstrap && make
   sudo make install
~~~~~~~~~~~~~~~

For CMake versions before 3.9, override installed FindProtobuf.cmake file :
~~~~~~~~~~~~~~~
   wget https://raw.githubusercontent.com/Kitware/CMake/next/Modules/FindProtobuf.cmake
   sudo mv /usr/local/share/cmake-3.7/Modules/FindProtobuf.cmake /usr/local/share/cmake-3.7/Modules/FindProtobuf.cmake.old
   sudo mv FindProtobuf.cmake /usr/local/share/cmake-3.7/Modules/
~~~~~~~~~~~~~~~

Yadoms
=====================================

Grap sources
---------------------------

~~~~~~~~~~~~~~~
 git clone https://github.com/Yadoms/yadoms.git yadoms
~~~~~~~~~~~~~~~

Configure repo
---------------------------

Create the sources/CMakeListsUserConfig.txt (from the CMakeListsUserConfig.sample.txt) and change paths (Boost, Poco, etc...) according to your configuration (don't forget to remove #). Example with Boost :
set(BOOST_ROOT "/path/to/boost/boost_1_61_0")

Generate makefile
---------------------------

~~~~~~~~~~~~~~~
	cd yadoms/
	cd trunk/
	chmod +x cmake_linux.sh
	./cmake_linux.sh
~~~~~~~~~~~~~~~

Build Yadoms
---------------------------

~~~~~~~~~~~~~~~
	cmake --build projects
~~~~~~~~~~~~~~~


Alternatively, if you are using a multi cores CPU, you can increase the build speed by using `-j2` commutator for two cores ( `-j3` for three cores,...)

~~~~~~~~~~~~~~~
        cd projects
        make -j2
~~~~~~~~~~~~~~~


Run Yadoms
----------------------------

~~~~~~~~~~~~~~~
	cd ..
	cd build
	./yadoms
~~~~~~~~~~~~~~~

Developing with Eclipse (Ubuntu)
=====================================

Installation
----------------------------
Install Eclipse v3.8.x
Install "C/C++ developpement tools for Eclipse" package

Import project
----------------------------
Open Eclipse
Do File->New->Makefile Project With Existing Code
Set "Project Name" at "yadoms"
Set "Existing Code Location" at "{path_of_yadoms}"
Click "Finish"

Configure build
----------------------------
On the "Project Explorer" window, right-click, "Properties"
In "C/C++ Build", select the "Builder settings" tab, change "Build directory" to "${workspace_loc:/yadoms/projects}/"

Configure debugger
----------------------------
On the "Project Explorer" window, right-click, "Properties"
In "Run/Debug settings", select "yadoms Default", and click on "Edit..."
In the "Main" tab : set "C/C++ Application" to "{path_of_yadoms}/builds/yadoms"

On the module(s) you want to debug, active the debug :
On the "Project Explorer" window, open "Prokects/CMakeFiles/{module_to_debug}.dir/flags.make" file
- Add "-g" option for CXX_FLAGS variable
- Add "-DDEBUG" for CXX_DEFINES variable