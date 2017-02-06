# Tools needed

Tool  | Version
------------- | -------------
[CMake](http://www.cmake.org/)  | v3.7 min
[Microsoft Visual Studio](http://www.visualstudio.com/)  | 2013 (v12) or 2015 (v14)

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
b2.exe --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-thread --with-system link=static runtime-link=static
```

Output libraries should be found in stage folder.

Then, our cmake needs to know the BOOST_ROOT folder. 
There are two ways to do it:

1. Either : create the BOOST_ROOT environment variable 
2. Or : edit/add the file "sources/CMakeListsUserConfig.txt" by adding such a line : set(BOOST_ROOT "D:/dev/boost_x_yy_z")

OpenSSL
---------------------
OpenSSL must be built before Poco. Because we use static libraries linked with static runtime libraries, these libraries must be built with the same compiler than for Yadoms build.

1. Go to [openssl.org](https://www.openssl.org), download openssl sources and extract it.

2. Download and install [Perl](https://www.activestate.com/ActivePerl) (x86 version)

3. 




##################### TODO virer ce qui suit


1. Install OpenSSL (full version) available here : https://slproweb.com/products/Win32OpenSSL.html .

> Be careful, Poco doesn't build with OpenSSL version v1.1.0c (32/64 bits), neither with all 64 bits version. So choose a v1.0.2x 32-bits version.

> Tested with [this version](https://slproweb.com/download/Win32OpenSSL-1_0_2j.exe).

2. Build Poco (see above).
3. Tell Yadoms where to find OpenSSL setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :

```
set(OPENSSL_ROOT "C:/OpenSSL")
```

Poco
----------------------

Go to http://pocoproject.org/ , download the complete edition and extract it.

Edit the file named "components". Erase all lines and write only those ones:

```
Foundation
Xml
JSON
Util
Net
Zip
Crypto
NetSSL_OpenSSL
```

Save and close the file.

Edit the file named "build_vs140.cmd" (140 is for Visual Studio 15, select the correct file for your IDE) to replace :

```
buildwin 140 build shared both Win32 samples
```

by

```
buildwin 140 build static_mt both Win32 samples
```

Save and close the file.

To tell Poco where to find OpenSSL, edit buildwin.cmd to set OPENSSL_DIR variable to where you installed OpenSSL, ie:

```
set OPENSSL_DIR=C:\OpenSSL-Win32
```



Build Poco libraries by launching build_vs{XXX}.cmd ( {XXX} is the compiler version you want to use, build_vs120.cmd for VisualStudio 2013)



Tell Yadoms where to find Poco install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :


```
set(POCO_ROOT "D:/dev/poco-1.7.3-all")
```


Protobuf
----------------------

Download ProtoBuf sources here : [[https://github.com/google/protobuf/releases]]

Unzip it and build :

```
md vsprojects
cd vsprojects
cmake ..\cmake
cmake --build .
cmake --build . --config Release
```


Tell Yadoms where to find Protobuf install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :


```
set(PROTOBUF_ROOT "D:/dev/protobuf-3.1.0")
```


Python (optional, needed by python script interpreter)
-----------------------------

1. Download the latest 2.7.x version of python (2.7.11 at the document redaction)
https://www.python.org/downloads/

2. Install python

3. Tell Yadoms where to find python setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(PYTHON_ROOT "C:\Python27\")
```


Swig (optional, needed by python script interpreter)
-----------------------------

1. Download the [last version of swig](http://sourceforge.net/projects/swig/files/swigwin/) (3.0.8 at the document redaction)

2. Extract the package into a directory

3. Tell Yadoms where to find Swig setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
```
set(SWIG_ROOT "D:/dev/swigwin/")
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