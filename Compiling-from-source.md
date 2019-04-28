# Dependencies
netXpert python bindings maybe compiled for Python 2.7 or Python 3.6. Just follow the described instructions in the SWIG section.

The following third party libraries are included in the netxpert repository in /libs:
* [cereal](https://github.com/USCiLab/cereal)
* [ESRI FileGDBAPI 1.5.1](https://github.com/Esri/file-geodatabase-api/tree/master/FileGDB_API_1.5.1)
  * Linux: FileGDB_API_1_5_1-64gcc51
* [GEOS 3.6.3](https://trac.osgeo.org/geos)
* [LEMON 1.3.1](https://lemon.cs.elte.hu/trac/lemon/wiki/Downloads)
* [SQliteCPP 1.3.0](https://github.com/SRombauts/SQLiteCpp)
* [SQLite Amalgamation 3.9.2](https://www.sqlite.org/download.html)

In order to compile netxpert you have to install these components:
* [SpatiaLite > 4.3.0](https://www.gaia-gis.it/fossil/libspatialite/index):  **mod_spatialite**  [explanation of mod_spatialite vs libspatialite](https://www.gaia-gis.it/fossil/libspatialite/wiki?name=mod_spatialite)
* [Boost > 1.57](https://www.boost.org/)
* [SWIG > 2.0](http://www.swig.org/)

You may choose your IDE or compiling environment as you will. We use Codeblocks IDE and so the compiling chain is explained with it.
* [Codeblocks IDE](http://www.codeblocks.org/)

## Installing prerequisites
### Debian/Ubuntu
```
sudo apt install libboost-dev python2.7-dev swig libsqlite3-mod-spatialite
```
optional:
```
sudo apt install codeblocks
```

* compile GEOS
```
cd libs/geos-3.6.3
./configure
make
sudo make install
```
* copy libfgdbunixrtl.so and libFGDBAPI.so from libs/FileGDB_API/lib to /usr/local/lib
* run ldconfig with `sudo ldconfig`
* configure swig call in codeblocks (environments -> last register -> advanced -> configure extension for *.i)
<br>

change
```
swig -c++ -lua -o $file_dir/$file_name_wrap.cpp -outdir $file_dir $file
```

to
```
swig -c++ -python -threads -o $file_dir/$file_name_wrap.cpp -outdir $file_dir $file
```

### Windows

**TODO**

# Macros

The following macros have to be defined in the compiling environment in order to compile netxpert properly.
```
SQLITE_ENABLE_RTREE=1
SQLITECPP_ENABLE_ASSERT_HANDLER
LEMON_ONLY_TEMPLATES=1
``` 
The last macro is needed for DEBUG compiling (=without optimizations)

Furthermore there are special netxpert macros that enable or disable certain features in netxpert.

```NETX_WEB```

This Macro is for compiling a version on netxpert to deploy on a web service. It will set some aggressive SQLite optimzations and ensure that netxpert will run single threaded. It is more safely to run web services single threaded per web service process. The embedding service framework may scale according to the work load per process or per thread but internally netxpert will be single threaded.

```NETX_ENABLE_CONTRACTION_HIERARCHIES```

Contraction hierarchies are experimental at the moment. This macro enables the compilation against the LEMON contrib module CH from Daniel Gobor which has been modified.

## Compiler Flags
### Linux with GCC

**Release Mode:**

```g++ -Wfatal-errors -Wall -std=c++14 -m64 -fexceptions -fPIC -fopenmp -Wno-unknown-pragmas -Wno-deprecated -Wno-effc++ -DSQLITE_ENABLE_RTREE=1 -DSQLITECPP_ENABLE_ASSERT_HANDLER -DLEMON_ONLY_TEMPLATES=1 -DNETX_ENABLE_CONTRACTION_HIERARCHIES -DNETX_WEB -O2```

**Debug Mode:**

```g++ -Wfatal-errors -Wall -std=c++14 -m64 -fexceptions -fPIC -fopenmp -Wno-unknown-pragmas -Wno-deprecated -Wno-effc++ -DSQLITE_ENABLE_RTREE=1 -DSQLITECPP_ENABLE_ASSERT_HANDLER -DLEMON_ONLY_TEMPLATES=1 -DNETX_ENABLE_CONTRACTION_HIERARCHIES -DNETX_WEB -g -DDEBUG```

**SWIG** has to be called in the compiling chain before linking it all together to a single library.
 
**Python Version**
  There is no need to add the -py3 switch for SWIG. Just make sure you point to the Python include directory (/usr/include/python2.7 or /usr/include/python3.6) and the library in the linker (e.g. lpython2.7 or lpython3.6m) section of the version you want to support.

```swig -c++ -python -threads -o $file_dir/$file_name_wrap.cpp -outdir $file_dir $file```

**Linker:**
The following will set the path to search for the netxpert library.

```-Wl,-rpath=/usr/local/lib```

### Windows with VC++

#### Prerequisites

  * compile geos_static

**DEBUG**

```/GS /TP /analyze- /W4 /Zc:wchar_t /I"C:\dev\netxpert\libs\geos-3.4.2\include" /I"C:\dev\netxpert\libs\geos-3.4.2\build\capi" /I"C:\dev\netxpert\libs\geos-3.4.2\build\include" /Zi /Gm- /Od /Ob0 /Fd"geos-static.dir\Debug\vc120.pdb" /fp:precise /D "WIN32" /D "_WINDOWS" /D "_DEBUG" /D "GEOS_INLINE" /D "CMAKE_INTDIR=\"Debug\"" /D "_MBCS" /errorReport:prompt /WX- /Zc:forScope /RTC1 /GR /Gd /Oy- /MDd /Fa"Debug/" /EHsc /nologo /Fo"geos-static.dir\Debug\" /Fp"geos-static.dir\Debug\libgeos.pch" /D "NOMINMAX"```

**RELEASE**

```/GS /TP /analyze- /W4 /Zc:wchar_t /I"C:\dev\netxpert\libs\geos-3.4.2\include" /I"C:\dev\netxpert\libs\geos-3.4.2\build\capi" /I"C:\dev\netxpert\libs\geos-3.4.2\build\include" /Gm- /O2 /Ob2 /Fd"geos-static.dir\Release\vc120.pdb" /fp:precise /D "WIN32" /D "_WINDOWS" /D "NDEBUG" /D "GEOS_INLINE" /D "CMAKE_INTDIR=\"Release\"" /D "_MBCS" /errorReport:prompt /WX- /Zc:forScope /GR /Gd /Oy- /MD /Fa"Release/" /EHsc /nologo /Fo"geos-static.dir\Release\" /Fp"geos-static.dir\Release\libgeos.pch" /D "NOMINMAX"```

  * install boost

  * compile geos.dll

**DEBUG**

```/GS /TP /analyze- /W4 /Zc:wchar_t /I"C:\dev\netxpert\libs\geos-3.4.2\include" /I"C:\dev\netxpert\libs\geos-3.4.2\build\capi" /I"C:\dev\netxpert\libs\geos-3.4.2\build\include" /Zi /Gm- /Od /Ob0 /Fd"geos.dir\Debug\vc120.pdb" /fp:precise /D "WIN32" /D "_WINDOWS" /D "_DEBUG" /D "GEOS_INLINE" /D "CMAKE_INTDIR=\"Debug\"" /D "GEOS_DLL_EXPORT" /D "_WINDLL" /D "_MBCS" /D "NOMINMAX" /errorReport:prompt /WX- /Zc:forScope /RTC1 /GR /Gd /Oy- /MDd /Fa"Debug/" /EHsc /nologo /Fo"geos.dir\Debug\" /Fp"geos.dir\Debug\geos.pch"```

**RELEASE**

```/GS /TP /analyze- /W4 /Zc:wchar_t /I"C:\dev\netxpert\libs\geos-3.4.2\include" /I"C:\dev\netxpert\libs\geos-3.4.2\build\capi" /I"C:\dev\netxpert\libs\geos-3.4.2\build\include" /Gm- /O2 /Ob2 /Fd"geos.dir\Release\vc120.pdb" /fp:precise /D "WIN32" /D "_WINDOWS" /D "NDEBUG" /D "GEOS_INLINE" /D "CMAKE_INTDIR=\"Release\"" /D "GEOS_DLL_EXPORT" /D "_WINDLL" /D "_MBCS" /D "NOMINMAX" /errorReport:prompt /WX- /Zc:forScope /GR /Gd /Oy- /MD /Fa"Release/" /EHsc /nologo /Fo"geos.dir\Release\" /Fp"geos.dir\Release\geos.pch"```

### Compiling netxpert

**DEBUG - Win32**

```/GS /TP /analyze- /W3 /Zc:wchar_t /I"C:\dev\netxpert\include" /I"D:\dev\winboost" /I"C:\dev\netxpert\libs" /I"C:\dev\netxpert\libs\geos-3.4.2\include" /ZI /Gm /Od /Fd"Debug\vc120.pdb" /fp:precise /D "WIN32" /D "_DEBUG" /D "SQLITE_ENABLE_RTREE=1" /D "SQLITECPP_ENABLE_ASSERT_HANDLER" /D "_UNICODE" /D "UNICODE" /errorReport:prompt /WX- /Zc:forScope /RTC1 /Gd /Oy- /MDd /Fa"Debug\" /EHsc /nologo /Fo"Debug\" /Fp"Debug\NetXpert.pch"```

**Linker**

```/OUT:"C:\dev\netxpert\Debug\NetXpert.lib" "geos.lib" "FileGDBAPI.lib" /NOLOGO /LIBPATH:"D:\dev\winboost\lib32-msvc-12.0" /LIBPATH:"C:\dev\netxpert\libs\geos-3.4.2\build\lib\Debug" /LIBPATH:"C:\dev\1_libs\FileGDBAPI\lib"```

**Deployment**
Copy the following DLLs into the out folder containing the netxpert library.
* msvcp120d.dll
* msvcr120d.dll
* geos.dll
* FileGDBAPI.dll SpatiaLite
* libfreexl-1.dll
* libgcc_s_dw2-1.dll
* libgeos_c-1.dll
* libgeos-3-3-1.dll
* libgeos-3-4-0dev.dll
* libiconv-2.dll
* libproj-0.dll
* libspatialite-4.dll
* libsqlite3-0.dll
* libstdc++-6.dll

**RELEASE - Win32**

```/GS /analyze- /W3 /Zc:wchar_t /I"C:\dev\netxpert\include" /I"D:\dev\winboost" /I"C:\dev\netxpert\libs" /I"C:\dev\netxpert\libs\geos-3.4.2\include" /Zi /Gm- /O2 /Fd"Release\vc120.pdb" /fp:precise /D "WIN32" /D "NDEBUG" /D "SQLITE_ENABLE_RTREE=1" /D "SQLITECPP_ENABLE_ASSERT_HANDLER" /D "_UNICODE" /D "UNICODE" /errorReport:prompt /WX- /Zc:forScope /Gd /Oy- /MD /Fa"Release\" /EHsc /nologo /Fo"Release\" /Fp"Release\NetXpert.pch"```

**Linker**

```/OUT:"C:\dev\netxpert\Release\NetXpert.lib" "geos.lib" "FileGDBAPI.lib" /NOLOGO /LIBPATH:"D:\dev\winboost\lib32-msvc-12.0" /LIBPATH:"C:\dev\netxpert\libs\geos-3.4.2\build\lib\Release" /LIBPATH:"C:\dev\1_libs\FileGDBAPI\lib"```

**Deployment**
Copy the following DLLs into the out folder containing the netxpert library.
* msvcp120.dll
* msvcr120.dll
* geos.dll
* FileGDBAPI.dll SpatiaLite
* libfreexl-1.dll
* libgcc_s_dw2-1.dll
* libgeos_c-1.dll
* libgeos-3-3-1.dll
* libgeos-3-4-0dev.dll
* libiconv-2.dll
* libproj-0.dll
* libspatialite-4.dll
* libsqlite3-0.dll
* libstdc++-6.dll
