# Tools needed

Tool | Minimal version | Recommended version | Testing 
------------- | ------------- | ------------- | ------------- 
[Microsoft Visual Studio](http://www.visualstudio.com/)  | 2013 (v12)  |  2017 (v15), 2019 (v16) | -

# Libraries needed

Library | Installation/Compilation
------------- | -------------
Boost  | BOOST_ROOT environment variable must point to Boost path. Some libraries must be compiled, see Cmake report
Poco | POCO_ROOT environment variable must point to Boost path. 
Protobuf | PROTOBUF_ROOT environment variable must point to Protobuf path. 
OpenSSL | OPENSSL_ROOT environment variable must point to OpenSSL path. 

Refer to the [[How to build from sources]] page to get official versions of dependencies.


Boost
--------------------

Go to [boost.org](http://www.boost.org), download boost and extract it.

```
bootstrap.bat
b2.exe --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-thread --with-system --with-locale --with-test link=static runtime-link=static
```

Output libraries should be found in stage folder.

Then, our cmake needs to know the BOOST_ROOT folder. 
There are two ways to do it:

1. Either : create the BOOST_ROOT environment variable 
2. Or : edit/add the file "sources/CMakeListsUserConfig.txt" by adding such a line : set(BOOST_ROOT "D:/dev/boost_x_yy_z")

OpenSSL
---------------------

OpenSSL must be installed before Poco.

**warning only OpenSSL v1.x.y (32 bits) are supported (tested with 1.0.2s and 1.1.1d) **

1. Install OpenSSL (full version) available here : https://slproweb.com/products/Win32OpenSSL.html .

2. Build Poco (see below).

3. Tell Yadoms where to find OpenSSL setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :

```
set(OPENSSL_ROOT "C:/OpenSSL")
```

Poco
----------------------

1. Go to http://pocoproject.org/ , download the complete edition and extract it.

2. For Visual Studio 2019 or Visual Studio 2017 and Windows 10, open a developer command prompt

3. Go to the extracted folder, and build Poco solution files (**dont forget to indicate Openssl path**):

* Poco < 1.10.xx

```
cmake -DOPENSSL_ROOT_DIR="<path_to_>/OpenSSL-Win32" -DENABLE_SEVENZIP=OFF -DENABLE_MONGODB=OFF -DENABLE_REDIS=OFF -DENABLE_DATA=OFF -DENABLE_DATA_SQLITE=OFF -DENABLE_DATA_MYSQL=OFF -DENABLE_DATA_ODBC=OFF -DENABLE_PAGECOMPILER=OFF -DENABLE_PAGECOMPILER_FILE2PAGE=OFF -DPOCO_STATIC=ON  -DPOCO_MT=ON -DENABLE_MSVC_MP=ON -DFORCE_OPENSSL=ON -A Win32 .
```

* Poco >= 1.10.xx

```
cmake . -DOPENSSL_ROOT_DIR="<path_to_>/OpenSSL-Win32" -DENABLE_SEVENZIP=OFF -DENABLE_MONGODB=OFF -DENABLE_REDIS=OFF -DENABLE_DATA=OFF -DENABLE_DATA_SQLITE=OFF -DENABLE_DATA_MYSQL=OFF -DENABLE_DATA_ODBC=OFF -DENABLE_PAGECOMPILER=OFF -DENABLE_PAGECOMPILER_FILE2PAGE=OFF -DENABLE_JWT=OFF  -DBUILD_SHARED_LIBS=OFF -DPOCO_MT=ON -DFORCE_OPENSSL=ON -A Win32
```

4. Build Debug and Release libraries

```
cmake --build .
cmake --build . --config Release
```

5. Tell Yadoms where to find Poco install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :

```
set(POCO_ROOT "D:/dev/poco-1.9.0-all")
```


Protobuf
----------------------

Download ProtoBufCpp sources here : [[https://github.com/google/protobuf/releases]]

Unzip it and build :

```
md vsprojects
cd vsprojects
cmake ..\cmake -Dprotobuf_BUILD_TESTS=OFF  -A Win32
cmake --build .
cmake --build . --config Release
```

Tell Yadoms where to find Protobuf install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :


```
set(PROTOBUF_ROOT "D:/dev/protobuf-3.7.1")
```


Python (optional, needed by python script interpreter)
-----------------------------

1. Download the latest 2.7.x version of python *32bits only* (2.7.15 at the document redaction)
https://www.python.org/downloads/

2. Install python

3. Tell Yadoms where to find python setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(PYTHON_ROOT "C:\Python27\")
```


Swig (optional, needed by python script interpreter)
-----------------------------

1. Download the [last version of swig](http://sourceforge.net/projects/swig/files/swigwin/) (3.0.5 at the document redaction)

2. Extract the package into a directory

3. Tell Yadoms where to find Swig setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(SWIG_ROOT "D:/dev/swigwin/")
```


LibUsb (optional, needed by some plugins requiring USB support)
-----------------------------

1. Download the latest sources of libsub from https://github.com/libusb/libusb/releases

2. Open the solution corresponding to your Visual Studio version libusb-1.0.23\msvc\libusb_xxxx.sln

3. Build "libusb-1.0 (static)" project for Debug and Release configurations

3. Tell Yadoms where to find libusb into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(LIBUSB_ROOT "D:/dev/libusb/")
```


PostgreSQL (optional, if you want use PostgreSQL instead of SQLite as database engine)
-----------------------------

1. Download the [last version of PostgreSQL](http://www.enterprisedb.com/products-services-training/pgbindownload) (9.6.1 at the document redaction). Choose the 32-bits version.

2. Extract the package into a directory

3. Tell Yadoms where to find PostgreSQL setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(PostgreSQL_ROOT "D:/dev/pgsql")
```

4. Set PostgreSQL parameters in yadoms.ini file (in the Yadoms binary folder after Yadoms build)


# Build

First build the Visual Studio solution, by running our batch file :

```
cmake_windows.cmd
```

The projects and solution are generated in the `projects` folder.
To build, you can open `projects/yadoms.sln` with your IDE, or use this command line (from `projects` folder) :

```
cmake --build . --config Release
```

Replace `Release` by `Debug` to build debug version.

Binaries will be written into `builds` folder.


# Debug

Change the working directory in the debugger properties of the project yadoms by :

```
$(TargetDir)
```