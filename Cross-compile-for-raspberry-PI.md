This page explain how to cross compile yadoms on a linux computer and deploy executable to RaspberryPI.
This wiki page has been tested with

* Ubuntu 14.04.1 LTS 32 bits
* RaspberryPI with debian wheezy

Before starting
==================================

* RaspberryPI and Ubuntu are connected to network
* SSH is activated on Raspberry

We assume user know:

* Raspberry PI ip address
* Raspberry sudoer account (login and password); i.e. : pi / raspberry

Install cross compiler
==================================

Before you start you need to make sure the following is installed:

~~~~~~~~~~~~~~~
apt-get install git rsync cmake libssl-dev
~~~~~~~~~~~~~~~

If your Linux is 64 bits

~~~~~~~~~~~~~~~
apt-get install lib32stdc++6 lib32z1
~~~~~~~~~~~~~~~

Start with making a folder in your home directory called raspberrypi.
Go in to this folder and pull down the ENTIRE tools folder you mentioned above:

~~~~~~~~~~~~~~~
git clone git://github.com/raspberrypi/tools.git
~~~~~~~~~~~~~~~

You wanted to use the following of the 3 ones, gcc-linaro-arm-linux-gnueabihf-raspbian, if I did not read wrong.
Go into your home directory , edit the file ~/.bashrc and add the following file at end:

~~~~~~~~~~~~~~~
export PATH=$PATH:$HOME/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin
~~~~~~~~~~~~~~~

Now you can either log out and log back in (i.e. restart your terminal session), or run . ~/.bashrc in your terminal to pick up the PATH addition in your current terminal session.
Now, verify that you can access the compiler arm-linux-gnueabihf-gcc -v. You should get something like this:

~~~~~~~~~~~~~~~
arm-linux-gnueabihf-gcc –v
~~~~~~~~~~~~~~~


~~~~~~~~~~~~~~~
Using built-in specs.
COLLECT_GCC=arm-linux-gnueabihf-gcc
COLLECT_LTO_WRAPPER=/home/tudhalyas/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin/../libexec/gcc/arm-linux-gnueabihf/4.7.2/lto-wrapper
Target: arm-linux-gnueabihf
Configured with: /cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf-raspbian-linux/.b
 uild/src/gcc-linaro-4.7-2012.08/configure --build=i686-build_pc-linux-gnu --host=i686-build_pc-
 linux-gnu --target=arm-linux-gnueabihf --prefix=/cbuild/slaves/oort61/crosstool-ng/builds/arm-l
 inux-gnueabihf-raspbian-linux/install --with-sysroot=/cbuild/slaves/oort61/crosstool-ng/builds/
 arm-linux-gnueabihf-raspbian-linux/install/arm-linux-gnueabihf/libc --enable-languages=c,c++,fo
 rtran --disable-multilib --with-arch=armv6 --with-tune=arm1176jz-s --with-fpu=vfp --with-float=
 hard --with-pkgversion='crosstool-NG linaro-1.13.1+bzr2458 - Linaro GCC 2012.08' --with-bugurl=
 https://bugs.launchpad.net/gcc-linaro --enable-__cxa_atexit --enable-libmudflap --enable-libgom
 p --enable-libssp --with-gmp=/cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf-rasp
 bian-linux/.build/arm-linux-gnueabihf/build/static --with-mpfr=/cbuild/slaves/oort61/crosstool-
 ng/builds/arm-linux-gnueabihf-raspbian-linux/.build/arm-linux-gnueabihf/build/static --with-mpc
 =/cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf-raspbian-linux/.build/arm-linux-
 gnueabihf/build/static --with-ppl=/cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf
 -raspbian-linux/.build/arm-linux-gnueabihf/build/static --with-cloog=/cbuild/slaves/oort61/cros
 stool-ng/builds/arm-linux-gnueabihf-raspbian-linux/.build/arm-linux-gnueabihf/build/static --wi
 th-libelf=/cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf-raspbian-linux/.build/a
 rm-linux-gnueabihf/build/static --with-host-libstdcxx='-L/cbuild/slaves/oort61/crosstool-ng/bui
 lds/arm-linux-gnueabihf-raspbian-linux/.build/arm-linux-gnueabihf/build/static/lib -lpwl' --ena
 ble-threads=posix --disable-libstdcxx-pch --enable-linker-build-id --enable-plugin --enable-gol
 d --with-local-prefix=/cbuild/slaves/oort61/crosstool-ng/builds/arm-linux-gnueabihf-raspbian-li
 nux/install/arm-linux-gnueabihf/libc --enable-c99 --enable-long-long
Thread model: posix
gcc version 4.7.2 20120731 (prerelease) (crosstool-NG linaro-1.13.1+bzr2458 - Linaro GCC 2012.08
 ) 
~~~~~~~~~~~~~~~


Boost 1.59
==================================
Boost must be cross compiled because the apt-get do not provide all requested libraries.


Download boost_1_59_0.tar.bz2 from http://www.boost.org
Extract it

~~~~~~~~~~~~~~~
	tar xjf boost_1_59_0.tar.bz2
~~~~~~~~~~~~~~~

Create bootstrap

~~~~~~~~~~~~~~~
	cd boost_1_59_0
	./bootstrap.sh
~~~~~~~~~~~~~~~

Create the user-config.jam in the user directory  (cd ~)

~~~~~~~~~~~~~~~
	vi ~/user-config.jam

        using gcc : arm : arm-linux-gnueabihf-g++ ;

~~~~~~~~~~~~~~~

Cross compile boost (only useful libraries)

~~~~~~~~~~~~~~~
	./b2 --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-serialization --with-thread --with-system --no-samples --no-tests toolset=gcc-arm link=shared toolset=gcc-arm
~~~~~~~~~~~~~~~


Cross compile OpenSSL
==================================

Download the latest stable version of openssl
Tested with : 1.0.2 stable

Extract the package

~~~~~~~~~~~~~~~
	tar xzf openssl-1.0.2e.tar.gz
~~~~~~~~~~~~~~~

and add these two lines a the end of the document


~~~~~~~~~~~~~~~
apt-get source libunwind
~~~~~~~~~~~~~~~

Compile the sources

~~~~~~~~~~~~~~~

export cross=arm-linux-gnueabihf-

./Configure dist --prefix=/usr/local/rpi os/compiler:arm-linux-gnueabihf

make CC="${cross}gcc" AR="${cross}ar r" RANLIB="${cross}ranlib"

sudo make install
~~~~~~~~~~~~~~~

Cross compile POCO 
==================================
Download the POCO **complete** package from http://pocoproject.org/ (take the linux package)

Tested with : 1.6.1

Extract the package

~~~~~~~~~~~~~~~
	tar xzf poco-1.6.1-all.tar.gz
~~~~~~~~~~~~~~~

In order to make it cros compile, we need to define the RaspberriPI platform.

~~~~~~~~~~~~~~~
	cd poco-1.6.1-all
	cd build
	cd config
	cp ARM-Linux RaspberryPI
~~~~~~~~~~~~~~~

Edit the file RaspberryPI (with any text editr : vi, nano, gedit,...)

In general settings, remove the lines starting with "STLPORT"
In general settings, change the tool

~~~~~~~~~~~~~~~
	TOOL               = arm-linux-gnueabihf
~~~~~~~~~~~~~~~

In System Specific Flags, remove the following flags

~~~~~~~~~~~~~~~
-I$(STLPORT_INCLUDE)
~~~~~~~~~~~~~~~

In System Specific Libraries, remove the following defines

~~~~~~~~~~~~~~~
-L$(STLPORT_LIB) -lstlport_arm-linux-gcc
~~~~~~~~~~~~~~~

and 

~~~~~~~~~~~~~~~
-lstlport_arm-linux-gcc
~~~~~~~~~~~~~~~

set the openssl directory
~~~~~~~~~~~~~~~
OPENSSL_INCLUDE    = /usr/local/rpi/include
OPENSSL_LIB        = /usr/local/rpi/lib
~~~~~~~~~~~~~~~

Save and return to poco root

~~~~~~~~~~~~~~~
	cd ../..
~~~~~~~~~~~~~~~

Configure POCO

~~~~~~~~~~~~~~~
./configure --config=RaspberryPI --no-samples --no-tests --omit=CppUnit,CppUnit/WinTestRunner,Data,Data/SQLite,Data/ODBCData/MySQL,MongoDB,PageCompiler,PageCompiler/File2Page
make -s
~~~~~~~~~~~~~~~

Cross compile Python (optional but recommended; only if you want to make python ScriptInterpreter)
============

First, download and extract python2.7.x

~~~~~~~~~~
tar xzf Python-2.7.11.tgz 

~~~~~~~~~~

Once extracted; go into Python2.7.x folder, then cross compile it with

~~~~~~~~~~
cd Python-2.7.11/

CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ AR=arm-linux-gnueabihf-ar RANLIB=arm-linux-gnueabihf-ranlib ./configure --host=arm-linux --build=arm-linux-gnueabihf --prefix=/python --disable-ipv6 ac_cv_file__dev_ptmx=no ac_cv_file__dev_ptc=no ac_cv_have_long_long_format=yes --enable-shared

make
~~~~~~~~~~

PCRE
=====================================

In order to build Swig you must have pcre

~~~~~~~~~~
svn co svn://vcs.exim.org/pcre2/code/trunk pcre
~~~~~~~~~~


To be continued ...
=====================================

Swig
=====================================
Download swig source tarball from http://www.swig.org/download.html

tar xzf swig-3.0.8.tar.gz
cd swig-3.0.8
CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ AR=arm-linux-gnueabihf-ar RANLIB=arm-linux-gnueabihf-ranlib ./configure --host=arm-linux --build=arm-linux-gnueabihf --prefix=/opt/yadoms/swig-3.0.8/pi


make
sudo make install


CMake
=====================================

Depending the host operating system, cmake can already be installed.
Check it with

~~~~~~~~~~~~~~~
	cmake --version
~~~~~~~~~~~~~~~

Make sure cmake is at v2.8.12 or newer.


Install a newer version of CMake
===============================

G++
-------------------

Make sure gcc and g++ is installed (on ubuntu 14.04.1 g++ is not preinstalled)

If gcc not installed (try gcc -v)

~~~~
sudo apt-get install gcc-4.8
sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/gcc
~~~~

If g++ not installed (try g++ -v)

~~~~
sudo apt-get install g++-4.8
sudo ln -sf /usr/bin/g++-4.8 /usr/bin/g++
~~~~

CMake
------------------

Download Unix/Linux source package from cmake website (tar.gz)

~~~~
wget http://www.cmake.org/files/v3.1/cmake-3.1.0.tar.gz
tar xzf cmake-3.1.0.tar.gz
cd cmake
./configure
make
sudo make install
~~~~


Yadoms
=====================================

Download sources
------------------------

~~~~~~~~~~~~~~~
	svn checkout svn://svn.code.sf.net/p/yadoms/code/trunk yadoms
~~~~~~~~~~~~~~~



Configure repo
---------------------------

Create the sources/CMakeListsUserConfig.txt (from the .sample.txt) ans edit the boost root configuration (don't forget to remove #)

~~~~~~~~~~~~~~~
set(BOOST_ROOT "/path/to/raspberry/boost/boost_1_58_0")
~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~
set(POCO_ROOT "/path/to/poco-1.6.0")
~~~~~~~~~~~~~~~

To cross compile for Raspberry PI, set the three defines

~~~~~~~~~~~~~~~
SET(CC_RPI_GCC arm-linux-gnueabihf-gcc)
SET(CC_RPI_GXX arm-linux-gnueabihf-g++)
SET(CC_RPI_LIBS /path/to/raspberry/git/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc/usr/lib/arm-linux-gnueabihf/)
~~~~~~~~~~~~~~~

If something fails, try to specify full path for CC_RPI_GCC and CC_RPI_GXX



Generate makefile
---------------------------

~~~~~~~~~~~~~~~
	cd yadoms
	sh cmake_raspberry.sh c
~~~~~~~~~~~~~~~

Build Yadoms
---------------------------

To make using standard makefile:

~~~~~~~~~~~~~~~
	cd projects
	make
~~~~~~~~~~~~~~~

To make using "cotired" makefile (really much faster):

~~~~~~~~~~~~~~~
	cd projects
	make all_unity
~~~~~~~~~~~~~~~




Deploy Yadoms to Raspberry PI
----------------------------
Assume you know :
pi_login : for this example : pi
pi_address: 192.168.0.7

Create these directories on target where to copy files:

~~~~~~~~~~~~~~~
        ssh pi_login@pi_address
        mkdir /home/pi/dev/ccyadoms
        mkdir /home/pi/dev/ccyadoms/www
        mkdir /home/pi/lib_tmp
        exit
~~~~~~~~~~~~~~~


First step  : copy yadoms executable

~~~~~~~~~~~~~~~
        cd yadoms
        cd build
        scp -r * pi_login@pi_address:/home/pi/dev/ccyadoms
~~~~~~~~~~~~~~~


Second step  : copy shared files to target

As /usr/local/lib needs root rights, use the lib_tmp folder in home

~~~~~~~~~~~~~~~
        scp plugins/libyadoms-shared.so pi_login@pi_address:/home/pi/lib_tmp
        scp path/to/poco-1.6.0/lib/Linux/ARM/* pi_login@pi_address:/home/pi/lib_tmp
        scp path/to/boost_1_58_0/stage/lib/* pi_login@pi_address:/home/pi/lib_tmp
~~~~~~~~~~~~~~~


Third step  : copy web site files to target

~~~~~~~~~~~~~~~
        scp -r www/* pi_login@pi_address:/home/pi/dev/ccyadoms/www
~~~~~~~~~~~~~~~


Endly, go to the target to move shared files to /usr/local/lib

~~~~~~~~~~~~~~~
        ssh pi_login@pi_address
        sudo mv lib_tmp /usr/local/lib
        rmdir lib_tmp
        exit
~~~~~~~~~~~~~~~


On the target, do a ldconfig to update available libraries

~~~~~~~~~~~~~~~
ssh pi_login@pi_address
sudo ldconfig
~~~~~~~~~~~~~~~


Workaround for a known bug (will be fixed) : make logs directory

~~~~~~~~~~~~~~~
mkdir logs
~~~~~~~~~~~~~~~


Run yadoms

~~~~~~~~~~~~~~~
./yadoms
~~~~~~~~~~~~~~~
