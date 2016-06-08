# Table of Contents
- [Manual source installation](#commands)
- [Troubles](#troubles)

## Manual source installation
The solver depends on ALPSCore libraries and some Boost libraries (timer, chrono, system).
These libraries must be preinstalled.
Note that the Boost timer, chrono, system libraries are not header-file-only libraries and must be compiled.

The CT-HYB package can be obtained by following methods:
* Clone Git repository at Github
* From release tarball:
   1. Download a release tarball from


To install provide something like:
```
$ git clone https://github.com/ALPSCore/CT-HYB.git
$ mkdir build
$ cd build
$ cmake\
$     -DALPSCore_DIR=/path/to/ALPSCore \
$     -DCMAKE_INSTALL_PREFIX=/path/to/install/dir \
$     -DCMAKE_CXX_COMPILER=/path/to/C++/compiler \
$     -DBOOST_ROOT=/opt/boost_1_59_0 \
$    ../CT-HYB
$ make
$ make test
$ make install
```
If you want to enable parallelization, please use a MPI C++ compiler.

## Troubles
* CMake picks up a wrong Boost library.<br>
If your build generation seems to pick up the wrong Boost library, the following may help:
```
cmake ..  -DBOOST_NO_SYSTEM_PATHS=ON -DBoost_NO_BOOST_CMAKE=ON
```

* Some libraries are not found at runtime.<br>
When you install the executalbe to your installation path by "make install", CMake removes the paths of dynamic libraries from the binary.
When you launch "/path/to/install/dir/hybmat", some dynamic libraries which were visible in the build may not be found.
In this case, please set your environment variables correctly (e.g., LD\_LIBRARY\_PATH) so that the system can find these libraries at runtime. More information is found [here]
(https://cmake.org/Wiki/CMake_RPATH_handling).