> Tested with Ubuntu 20.04 (05/09/2021)

Make sure you have g++ installed, and install dependencies
~~~~~~~~~~~~~~~
sudo apt-get install -y g++ libbz2-dev python-dev python3-dev wget build-essential libssl-dev \
	autoconf automake libtool curl make g++ unzip \
	libpcre3 libpcre3-dev libpq5 \
	postgresql-server-dev-all git rpm zip \
	libreadline-dev libffi-dev build-essential \
	libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev \
	python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev \
	libudev-dev usbutils
~~~~~~~~~~~~~~~


Create a `dev` folder where to put all yadoms dependencies


Cmake
==================================
```
wget --no-verbose https://github.com/Kitware/CMake/releases/download/v3.20.1/cmake-3.20.1.tar.gz \
	&& tar xzf cmake-3.20.1.tar.gz && cd cmake-3.20.1 \
	&& ./bootstrap && make && sudo make install
```

Boost
==================================

~~~~~~~~~~~~~~~
wget --no-verbose https://boostorg.jfrog.io/artifactory/main/release/1.75.0/source/boost_1_75_0.tar.bz2 \
	&& tar xjf boost_1_75_0.tar.bz2 && cd boost_1_75_0 \
	&& ./bootstrap.sh \
	&& ./b2 --with-atomic --with-chrono --with-date_time --with-filesystem --with-locale --with-regex --with-test --with-thread --with-json --with-system link=static runtime-link=static --no-samples --no-tests cxxflags=-fPIC \
	&& rm -Rf bin.v2 \
	&& rm -Rf doc \
	&& rm -Rf libs \
	&& rm -Rf tools
~~~~~~~~~~~~~~~

OpenSSL
==================================
Change <YOUR_PATH> by your path
```
wget --no-verbose https://www.openssl.org/source/openssl-1.1.1k.tar.gz \
	&& tar xzf openssl-1.1.1k.tar.gz && cd openssl-1.1.1k \
	&& ./Configure --prefix=<YOUR_PATH>/dev/openssl -fPIC linux-x86_64\
	&& make \
	&& make install
```



Poco
==================================

1. Install prerequisites

~~~~~~~~~~~~~~~
sudo apt-get install openssl libssl-dev
~~~~~~~~~~~~~~~

download and build poco (**complete edition**)
2. Go to http://pocoproject.org/ ,download the **complete edition** and extract it.

~~~~~~~~~~~~~~~
tar xzf poco-1.9.0-all.tar.gz
~~~~~~~~~~~~~~~

3. Open

~~~~~~~~~~~~~~~
cd poco-1.9.0-all/
~~~~~~~~~~~~~~~

4. Configure

Edit build/config/Linux file, to set STATICOPT_CC and STATICOPT_CXX to -fPIC

~~~~~~~~~~~~~~~
STATICOPT_CC  =  -fPIC
STATICOPT_CXX =  -fPIC
~~~~~~~~~~~~~~~

5. Build Poco

~~~~~~~~~~~~~~~
./configure --static --omit=CppUnit,CppUnit/WinTestRunner,Data,Data/SQLite,Data/ODBCData/MySQL,MongoDB,PageCompiler,PageCompiler/File2Page --no-samples --no-tests --config=Linux
   make
~~~~~~~~~~~~~~~

Protobuf
==================================

Protobuf compiler can be already installed on the system, but its compilation is not suitable for Yadoms.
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
wget https://github.com/google/protobuf/releases/download/v3.7.1/protobuf-cpp-3.7.1.tar.gz 
tar xzf protobuf-cpp-3.7.1.tar.gz
~~~~~~~~~~~~~~~

Build Protobuf :

~~~~~~~~~~~~~~~
cd protobuf-3.7.1
./autogen.sh
./configure --enable-shared=no --with-pic
make
sudo make install
sudo ldconfig
cd ..
~~~~~~~~~~~~~~~

Check installation :

~~~~~~~~~~~~~~~
protoc --version
~~~~~~~~~~~~~~~

should answer :

~~~~~~~~~~~~~~~
libprotoc 3.7.1
~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~
./configure --prefix={libusb_unzipped_full_path}
make
make install
~~~~~~~~~~~~~~~


libudev
=====================================

Install libudev (needed for ZWave plugin)

~~~~~~~~~~~~~~~
sudo apt-get install libudev-dev
~~~~~~~~~~~~~~~



SWIG
=====

Install Swig 3

~~~~~~~~~~~~~~~
sudo apt-get install swig
~~~~~~~~~~~~~~~



PostgreSQL (optional)
-----------

~~~~~~~~~~
sudo apt-get install libpq5 postgresql-server-dev-all
~~~~~~~~~~


Python
=================

On recent Ubuntu distro python is already installed. 

You must install python-dev :

For python 2.x 

~~~~~~~~~~
sudo apt-get install python-dev
~~~~~~~~~~

OpenCV (Optional)
==================================
Download OpenCV sources from [here](https://opencv.org/releases/)

Unzip the folder 

~~~~~~~~~~~~~~~
cd opencv-<version>
mkdir build
cd build
cmake -DWITH_EIGEN:BOOL="0" -DWITH_IMGCODEC_HDR:BOOL="0" -DBUILD_opencv_ts:BOOL="0" -DBUILD_opencv_video:BOOL="0" -DWITH_TIFF:BOOL="0" -DBUILD_PACKAGE:BOOL="0" -DBUILD_opencv_features2d:BOOL="0" -DBUILD_ITT:BOOL="0" -Dthunder:BOOL="0" -Dlzw:BOOL="0" -DCV_TRACE:BOOL="0" -DWITH_MSMF:BOOL="0" -DWITH_FFMPEG:BOOL="0" -DWITH_IMGCODEC_PXM:BOOL="0" -DWITH_MSMF_DXVA:BOOL="0" -DCPACK_SOURCE_ZIP:BOOL="0" -Dpackbits:BOOL="0" -DBUILD_opencv_apps:BOOL="0" -DBUILD_PROTOBUF:BOOL="0" -DBUILD_opencv_objdetect:BOOL="0" -DBUILD_IPP_IW:BOOL="0" -DBUILD_opencv_videoio:BOOL="0" -DBUILD_PERF_TESTS:BOOL="0" -Dmdi:BOOL="0" -DWITH_1394:BOOL="0" -DINSTALL_PDB:BOOL="0" -DWITH_OPENCL:BOOL="0" -DM_LIBRARY:FILEPATH="M_LIBRARY-NOTFOUND" -DUSE_WIN32_FILEIO:BOOL="1" -DCPACK_SOURCE_7Z:BOOL="0" -DBUILD_opencv_stitching:BOOL="0" -Dccitt:BOOL="0" -DVIDEOIO_ENABLE_STRICT_PLUGIN_CHECK:BOOL="0" -DWITH_IPP:BOOL="0" -DBUILD_opencv_dnn:BOOL="0" -DWITH_ITT:BOOL="0" -DCPACK_BINARY_NSIS:BOOL="0" -DBUILD_opencv_photo:BOOL="0" -DBUILD_opencv_calib3d:BOOL="0" -DWITH_QUIRC:BOOL="0" -DWITH_WEBP:BOOL="0" -DBUILD_opencv_python_bindings_generator:BOOL="0" -DWITH_PROTOBUF:BOOL="0" -DBUILD_JASPER:BOOL="1" -DWITH_OPENCLAMDBLAS:BOOL="0" -DBUILD_JAVA:BOOL="0" -DWITH_VTK:BOOL="0" -DBUILD_opencv_java_bindings_generator:BOOL="0" -DBUILD_opencv_highgui:BOOL="0" -DWITH_ARITH_DEC:BOOL="0" -DWITH_IMGCODEC_SUNRASTER:BOOL="0" -DWITH_ADE:BOOL="0" -DBUILD_OPENEXR:BOOL="0" -DWITH_OPENEXR:BOOL="0" -DWITH_OPENCLAMDFFT:BOOL="0" -DVIDEOIO_ENABLE_PLUGINS:BOOL="0" -DWITH_DSHOW:BOOL="0" -DOPENCV_DNN_OPENCL:BOOL="0" -DWITH_LAPACK:BOOL="0" -DWITH_IMGCODEC_PFM:BOOL="0" -Dlogluv:BOOL="0" -DINSTALL_PDB_COMPONENT_EXCLUDE_FROM_ALL:BOOL="0" -DBUILD_opencv_ml:BOOL="0" -DOPENCV_ENABLE_MEMALIGN:BOOL="0" -DBUILD_opencv_python_tests:BOOL="0" -DCV_ENABLE_INTRINSICS:BOOL="0" -DOPENCL_FOUND:BOOL="0" -DWITH_OPENCL_D3D11_NV:BOOL="0" -Dnext:BOOL="0" -DBUILD_opencv_gapi:BOOL="0" -DBUILD_opencv_flann:BOOL="0" -DBUILD_TESTS:BOOL="0" -DWITH_DIRECTX:BOOL="0" -DCMAKE_BUILD_TYPE=DEBUG ..
make -j8
cmake -DWITH_EIGEN:BOOL="0" -DWITH_IMGCODEC_HDR:BOOL="0" -DBUILD_opencv_ts:BOOL="0" -DBUILD_opencv_video:BOOL="0" -DWITH_TIFF:BOOL="0" -DBUILD_PACKAGE:BOOL="0" -DBUILD_opencv_features2d:BOOL="0" -DBUILD_ITT:BOOL="0" -Dthunder:BOOL="0" -Dlzw:BOOL="0" -DCV_TRACE:BOOL="0" -DWITH_MSMF:BOOL="0" -DWITH_FFMPEG:BOOL="0" -DWITH_IMGCODEC_PXM:BOOL="0" -DWITH_MSMF_DXVA:BOOL="0" -DCPACK_SOURCE_ZIP:BOOL="0" -Dpackbits:BOOL="0" -DBUILD_opencv_apps:BOOL="0" -DBUILD_PROTOBUF:BOOL="0" -DBUILD_opencv_objdetect:BOOL="0" -DBUILD_IPP_IW:BOOL="0" -DBUILD_opencv_videoio:BOOL="0" -DBUILD_PERF_TESTS:BOOL="0" -Dmdi:BOOL="0" -DWITH_1394:BOOL="0" -DINSTALL_PDB:BOOL="0" -DWITH_OPENCL:BOOL="0" -DM_LIBRARY:FILEPATH="M_LIBRARY-NOTFOUND" -DUSE_WIN32_FILEIO:BOOL="1" -DCPACK_SOURCE_7Z:BOOL="0" -DBUILD_opencv_stitching:BOOL="0" -Dccitt:BOOL="0" -DVIDEOIO_ENABLE_STRICT_PLUGIN_CHECK:BOOL="0" -DWITH_IPP:BOOL="0" -DBUILD_opencv_dnn:BOOL="0" -DWITH_ITT:BOOL="0" -DCPACK_BINARY_NSIS:BOOL="0" -DBUILD_opencv_photo:BOOL="0" -DBUILD_opencv_calib3d:BOOL="0" -DWITH_QUIRC:BOOL="0" -DWITH_WEBP:BOOL="0" -DBUILD_opencv_python_bindings_generator:BOOL="0" -DWITH_PROTOBUF:BOOL="0" -DBUILD_JASPER:BOOL="1" -DWITH_OPENCLAMDBLAS:BOOL="0" -DBUILD_JAVA:BOOL="0" -DWITH_VTK:BOOL="0" -DBUILD_opencv_java_bindings_generator:BOOL="0" -DBUILD_opencv_highgui:BOOL="0" -DWITH_ARITH_DEC:BOOL="0" -DWITH_IMGCODEC_SUNRASTER:BOOL="0" -DWITH_ADE:BOOL="0" -DBUILD_OPENEXR:BOOL="0" -DWITH_OPENEXR:BOOL="0" -DWITH_OPENCLAMDFFT:BOOL="0" -DVIDEOIO_ENABLE_PLUGINS:BOOL="0" -DWITH_DSHOW:BOOL="0" -DOPENCV_DNN_OPENCL:BOOL="0" -DWITH_LAPACK:BOOL="0" -DWITH_IMGCODEC_PFM:BOOL="0" -Dlogluv:BOOL="0" -DINSTALL_PDB_COMPONENT_EXCLUDE_FROM_ALL:BOOL="0" -DBUILD_opencv_ml:BOOL="0" -DOPENCV_ENABLE_MEMALIGN:BOOL="0" -DBUILD_opencv_python_tests:BOOL="0" -DCV_ENABLE_INTRINSICS:BOOL="0" -DOPENCL_FOUND:BOOL="0" -DWITH_OPENCL_D3D11_NV:BOOL="0" -Dnext:BOOL="0" -DBUILD_opencv_gapi:BOOL="0" -DBUILD_opencv_flann:BOOL="0" -DBUILD_TESTS:BOOL="0" -DWITH_DIRECTX:BOOL="0" ..
make -j8
sudo make install
~~~~~~~~~~~~~~~

Tell Yadoms where to find OpenCV into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding :
~~~~~~~~~~~~~~~
set(OPENCV_ROOT "/Users/yadoms/dev/opencv-<version>")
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
set(BOOST_ROOT "/path/to/boost/boost_1_69_0")

Generate makefile
---------------------------

~~~~~~~~~~~~~~~
cd yadoms/
cd trunk/
sh cmake_linux.sh
~~~~~~~~~~~~~~~

Build Yadoms
---------------------------

~~~~~~~~~~~~~~~
cmake --build projects
~~~~~~~~~~~~~~~


Alternatively, if you are using a multi cores CPU, you can increase the build speed by using `-j2` commutator (the number corresponds to the jobs running simultaneously)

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