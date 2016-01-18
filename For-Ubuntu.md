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

Download [boost_1_59_0.tar.bz2](http://sourceforge.net/projects/boost/files/boost/1.59.0/)
Extract it

~~~~~~~~~~~~~~~
	tar xvjf boost_1_59_0.tar.bz2
~~~~~~~~~~~~~~~

Create bootstrap

~~~~~~~~~~~~~~~
	cd boost_1_59_0
	./bootstrap.sh
~~~~~~~~~~~~~~~

Build boost

~~~~~~~~~~~~~~~
	./b2 --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-thread --with-system link=shared
~~~~~~~~~~~~~~~

Poco
==================================

download and build poco (**complete edition**)
1. Go to http://pocoproject.org/ ,download the **complete edition** and extract it.

~~~~~~~~~~~~~~~
    tar xzf poco-1.6.0-all.tar.gz
~~~~~~~~~~~~~~~

2. Install prerequisite
Openssl is already installed with linux distros.
In case it is not installed please refer to http://www.openssl.org/

In major cases, you have to install libssl-dev
Either install it from your software center, or install it manually

~~~~~~~~~~~~~~~
	sudo apt-get install libssl-dev
~~~~~~~~~~~~~~~
	


3. Open and build Poco : in the extracted folder :

~~~~~~~~~~~~~~~
    cd poco-1.6.0-all/
    ./configure --omit=CppUnit,CppUnit/WinTestRunner,Data,Data/SQLite,Data/ODBCData/MySQL,MongoDB,PageCompiler,PageCompiler/File2Page  --no-samples --no-tests
    make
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
tar xzf swig-3.0.5.tar.gz
cd swig-3.0.5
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

Libquickmail
=================
Install the libcurl library :

~~~~~~~~~~~~~~~
    sudo apt-get install libcurl4-openssl-dev
~~~~~~~~~~~~~~~

Download the last source code from https://sourceforge.net/projects/libquickmail/

extract the file :

~~~~~~~~~~~~~~~
    tar xzf libquickmail-0.1.xx.tar.xz
~~~~~~~~~~~~~~~

go to the directory:

~~~~~~~~~~~~~~~
    ./configure
    make
    sudo make install
~~~~~~~~~~~~~~~


CMake
=====================================

We need CMake v3.x, which is not provided by apt-get depots.
So download it and built it :

~~~~~~~~~~~~~~~
	wget http://www.cmake.org/files/v3.3/cmake-3.3.1.tar.gz
    tar zxvf cmake-3.3.1.tar.gz
    cd cmake-3.3.1
    ./bootstrap && make
    sudo make install
~~~~~~~~~~~~~~~

Yadoms
=====================================

Configure repo
---------------------------

Create the sources/CMakeListsUserConfig.txt (from the CMakeListsUserConfig.sample.txt) and change paths (Boost, Poco, etc...) according to your configuration (don't forget to remove #). Example with Boost :
set(BOOST_ROOT "/path/to/boost/boost_1_57_0")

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
	cd projects
	make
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
Set "Existing Code Location" at "{path_of_yadoms}/trunk"
Click "Finish"

Configure build
----------------------------
On the "Project Explorer" window, right-click, "Properties"
In "C/C++ Build", select the "Builder settings" tab, change "Build directory" to "${workspace_loc:/yadoms/projects}/"

Configure debugger
----------------------------
On the "Project Explorer" window, right-click, "Properties"
In "Run/Debug settings", select "yadoms Default", and click on "Edit..."
In the "Main" tab : set "C/C++ Application" to "{path_of_yadoms}/trunk/builds/yadoms"

On the module(s) you want to debug, active the debug :
On the "Project Explorer" window, open "Prokects/CMakeFiles/{module_to_debug}.dir/flags.make" file
- Add "-g" option for CXX_FLAGS variable
- Add "-DDEBUG" for CXX_DEFINES variable