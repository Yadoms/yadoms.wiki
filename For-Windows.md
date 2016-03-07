# Tools needed

Tool  | Version
------------- | -------------
[CMake](http://www.cmake.org/)  | v3.2 and latest
[Microsoft Visual Studio](http://www.visualstudio.com/)  | 2010 (v10), 2012 (v11), 2013 (v12) or 2015 (v14)

# Libraries needed

Library | Installation/Compilation
------------- | -------------
Boost  | BOOST_ROOT environment variable must point to Boost path. Some libraries must be compiled, see Cmake report
Poco | POCO_ROOT environment variable must point to Boost path. 
Protobuf | PROTOBUF_ROOT environment variable must point to Protobuf path. 

Refer to the [[How to build from sources]] page to get official versions of dependencies.

Boost
--------------------

Go to [boost.org](http://www.boost.org), download boost and extract it.

~~~~~~~~~~~~
bootstrap.bat
b2.exe --with-atomic --with-chrono --with-date_time --with-filesystem --with-regex --with-thread --with-system link=shared
~~~~~~~~~~~~

Output libraries should be found in stage folder.

Then, our cmake needs to know the BOOST_ROOT folder. 
There are two ways to do it:

1. Either : create the BOOST_ROOT environment variable 
2. Or : edit/add the file "sources/CMakeListsUserConfig.txt" by adding such a line : set(BOOST_ROOT "D:/projects/boost_x_yy_z")

OpenSSL (optional, needed for MailSender plugin)
---------------------
OpenSSL must be installed before Poco.

1. Install OpenSSL (full version) available here : https://slproweb.com/products/Win32OpenSSL.html . OpenSSL must be installed in C:\OpenSSL folder.
2. Build Poco (see above).
3. Tell Yadoms where to find OpenSSL setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :

~~~~~~~~~~~~~~~
set(OPENSSL_ROOT_DIR "C:/OpenSSL")
~~~~~~~~~~~~~~~

Poco
----------------------

Go to http://pocoproject.org/ , download the complete edition and extract it.

Edit the file named "components". Erase all lines and write only those ones:

~~~~~~~~~
Foundation
Xml
JSON
Util
Net
Zip
Crypto
NetSSL_OpenSSL
~~~~~~~~~

Note that Crypto and NetSSL_OpenSSL are optional, needed for mailSender plugin. In the case you want mailSender, install OpenSSL before Poco (see below).

Save and close the file
Build Poco libraries by launching build_vs{XXX}.cmd ( {XXX} is the compiler version you want to use, build_vs120.cmd for VisualStudio 2013)




Alternatively, you can build packages separately (! **debug_shared** and **release_shared** needed for each poco library):

1. Open and build Foundation/Foundation_xxxxx.sln   (**debug_shared** and **release_shared**)
2. Open and build Xml/Xml_xxxxx.sln (**debug_shared** and **release_shared**)
3. Open and build Json/Json_xxxxx.sln (**debug_shared** and **release_shared**)
4. Open and build Util/Util_xxxxx.sln    (xml must be built) (**debug_shared** and **release_shared**)
5. Open and build Net/Net_xxxxx.sln (**debug_shared** and **release_shared**)
6. Open and build Zip/Zip_xxxxx.sln (**debug_shared** and **release_shared**)


Then, our cmake needs to know the POCO_ROOT folder. 
There are two ways to do it:

1. Either : create the POCO_ROOT environment variable 
2. Or : edit/add the file "sources/CMakeListsUserConfig.txt" by adding such a line : SET(POCO_ROOT "D:/dev/poco-1.6.0-all")


Protobuf
----------------------

Download ProtoBuf sources here : [[https://developers.google.com/protocol-buffers/docs/downloads]]

Unzip it

Got to vsprojects folder and open protobuf.sln with your Visual Studio version (convert if necessary).
Depending on your Visual Studio versions, it should be necessary to do these operations to make build Protobuf (also to avoid warning when linking Yadoms) :
- Select all projects (in solution explorer window) for Debug configuration
- In project properties, set "Configuration Properties / C/C++ / General / Debug Information Format" to "Program database (/Zi)"
- Select all configurations
- Set "General / Intermediate Directory" to "$(OutDir)$(ProjectName)\"
- Prefix "Configuration Properties / C/C++ / Preprocessor / Preprocessor Definitions" with <br>
`_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1;`<br>
So it becomes<br>
`_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1;<different options>`<br>

Build the Debug and Release configurations.

Then, our cmake needs to know the PROTOBUF_ROOT folder. 
There are two ways to do it:

1. Either : create the PROTOBUF_ROOT environment variable 
2. Or : edit/add the file "sources/CMakeListsUserConfig.txt" by adding such a line : SET(PROTOBUF_ROOT "D:/dev/protobuf-2.6.1")

Python (optional, needed by python script interpreter)
-----------------------------

1. Download the latest 2.7.x version of python (2.7.11 at the document redaction)
https://www.python.org/downloads/

2. Install python

3. Tell Yadoms where to find python setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
~~~~~~~~~~~~~~~
#set(PYTHON_ROOT "C:\Python27\")
~~~~~~~~~~~~~~~


Python (optional, needed by python script interpreter)
-----------------------------

1. Download the latest 2.7.x version of python (2.7.11 at the document redaction)
https://www.python.org/downloads/

2. Install python

3. Tell Yadoms where to find python setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
~~~~~~~~~~~~~~~
#set(PYTHON_ROOT "C:\Python27\")
~~~~~~~~~~~~~~~


Swig (optional, needed by python script interpreter)
-----------------------------

1. Download the latest version of swig (3.0.8 at the document redaction)
http://sourceforge.net/projects/swig/files/swigwin/

2. Extract the package into a directory

3. Tell Yadoms where to find Swig setting install folder into the Yadoms file "sources/CMakeListsUserConfig.txt", by adding such a line :
~~~~~~~~~~~~~~~
set(SWIG_ROOT "C:/swigwin/")
~~~~~~~~~~~~~~~


# Build

First build the Visual Studio solution, by running our batch file :

~~~~~~
trunk/cmake_windows.cmd
~~~~~~

The projects and solution are generated in the trunk/projects folder.

# Debug

Change the working directory in the debugger properties of the project yadoms by :

~~~~~~
$(TargetDir)
~~~~~~