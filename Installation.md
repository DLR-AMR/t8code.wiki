Here, we discuss how to build and install t8code from the GitHub repository on a Linux machine. The default
build system is CMake. The old build system autotools is declared deprecated and will be completely removed with the next
breaking release of t8code. Till then the install instructions can be found [here](https://github.com/DLR-AMR/t8code/wiki/Installation/#build-t8code-with-autotools).

# Build t8code with CMake

## Requirements

- [libsc](https://github.com/cburstedde/libsc) (Included in t8code's git repository)
- [p4est](https://github.com/cburstedde/p4est) (Included in t8code's git repository)
- CMake (>v3.16)
- make
- A CPP Compiler supporting C++20
- MPI (MPI support for t8code is enabled by default. Disable this option if linking against MPI is not required.)

## Installing with CMake

1. Clone the repository and fetch needed submodules:

```bash
git clone git@github.com:DLR-AMR/t8code.git
cd t8code
git submodule init
git submodule update
```

2. Create a build directory
CMake builds are done out-of-tree in a dedicated build directory. This is traditionally achieved by creating a ``build`` 
directory at the root of the repository:
```bash
mkdir build
cd build
```

2.5. Optional: specify the C and C++ compilers
This step is not mandatory as CMake is usually able to infer this on its own, but we recommend exporting these variables 
prior to invoking CMake:
```bash
export CC="your favorite C compiler"
export CXX="your favorite C++ compiler"
```
If you are compiling with MPI it can also be helpful to directly set them to the MPI compilers:
```bash
export CC=mpicc
export CXX=mpic++
```

3. Invoke CMake
Configure your build of CMake, and generate the corresponding Makefile:
```bash
cmake .. "append your build options here, see dedicated section"
```

A standard production build:
```bash
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="path/to/your/favorite/folder" -DT8CODE_BUILD_TUTORIALS=OFF -DT8CODE_BUILD_EXAMPLES=OFF
```

4. Build and install t8code
```bash
make install
```

## Known issues

- t8code uses the C++20 standard and older compiler versions might not support this. g++ for example supports it fully since version 10. 

## Build options

You can use the standard CMake options, including `CMAKE_CXX_FLAGS=FLAGS` and `CMAKE_C_FLAGS=FLAGS` to set compiler flags.

On top of the standard CMake options, we provide the following build options: 

| CMake option                             | Description                                                           | Default value  |
|:----------------------------------------:|:---------------------------------------------------------------------:|:--------------:|
| ``T8CODE_ENABLE_MPI``                    | Enable / disable MPI support                                          |   ``ON``       |
| ``T8CODE_ENABLE_VTK``                    | Enable / disable VTK support                                          |   ``OFF``      |
| ``T8CODE_ENABLE_OCC``                    | Enable / disable OpenCASCADE support                                  |   ``OFF``      |
| ``T8CODE_ENABLE_NETCDF``                 | Enable / disable netCDF support                                       |   ``OFF``      |
| ``T8CODE_BUILD_AS_SHARED_LIBRARY``       | Install as a dynamic library (``.so``) / as a static library (``.a``) |   ``ON``       |
| ``T8CODE_BUILD_WALL``                    | Compile t8code with `-Wall` as done in the GitHub CI             |   ``OFF``      |
| ``T8CODE_BUILD_PEDANTIC``               | Compile t8code with `-pedantic` as done in the GitHub CI             |   ``OFF``      |
| ``T8CODE_BUILD_WERROR``                  | Compile t8code with `-Werror` as done in the GitHub CI                |   ``OFF``      |
| ``T8CODE_BUILD_WEXTRA``                  | Compile t8code with `-Wextra`                                         |   ``OFF``      |
| ``T8CODE_USE_SYSTEM_SC``                 | Use system-installed sc library                                       |   ``OFF``      |
| ``T8CODE_USE_SYSTEM_P4EST``              | Use system-installed p4est library                                    |   ``OFF``      |
| ``T8CODE_BUILD_TESTS``                   | Build the automated test suite (required for ``ctest``)               |   ``ON``       |
| ``T8CODE_BUILD_TUTORIALS``               | Build the tutorials                                                   |   ``ON``       |
| ``T8CODE_BUILD_EXAMPLES``                | Build the examples                                                    |   ``ON``       |
| ``T8CODE_BUILD_BENCHMARKS``              | Build the benchmarks                                                  |   ``ON``       |
| ``T8CODE_BUILD_FORTRAN_INTERFACE``       | Build t8code's Fortran interface                                      |   ``OFF``      |
| ``T8CODE_BUILD_DOCUMENTATION``           | Build the documentation                                               |   ``OFF``      |
| ``T8CODE_BUILD_SPHINX_DOCUMENTATION``    | Build documentation using sphinx                                      |   ``OFF``      |
| ``T8CODE_BUILD_TPL_EXAMPLES``            | Build the examples from the third party libraries sc and p4est        |   ``OFF``      |
| ``T8CODE_BUILD_TPL_TESTS``               | Build the test suites from the third party libraries sc and p4est     |   ``OFF``       |
| ``T8CODE_EXPORT_COMPILE_COMMANDS``       | Export the compile commands as .json (used by some IDEs)              |   ``OFF``      |
| ``T8CODE_TEST_LEVEL``                    | How thoroughly/fast the test suite runs                               |   ``T8_TEST_LEVEL_FULL``        |
| ``T8CODE_CUSTOM_PARALLEL_TEST_COMMAND``  | Pass a custom test command to the parallel tests                      |``mpirun -np 4``|
| ``T8CODE_CUSTOM_SERIAL_TEST_COMMAND``    | Build the test suites from the third party libraries sc and p4est     |   none         |


## Linking against t8code in your own CMake-based project

1. Insert an ``add_subdirectory( path/to/t8code/sources )`` instruction in your top level ``CMakeLists.txt`` file
2. Add a ``target_link_libraries( your_target PRIVATE T8CODE::T8 )`` instruction for each target depending on t8code

If you have installed t8code with the CMake build system, you can alternatively add to your `CMakeLists.txt`:
```
find_package( T8CODE REQUIRED )
target_link_libraries( your_target PRIVATE T8CODE::T8 )
```
When launching CMake, you may have to provide the root directory of t8code's installation:
```
cmake /path/to/project -DT8CODE_ROOT=/path/to/t8code/install/dir
```
---

# Build t8code with autotools

**Autotools is considered deprecated and will be completely removed with the next breaking release.**

## Requirements

t8code uses autotools and you will basically need 

- [libsc](https://github.com/cburstedde/libsc) (Included in t8code's git repository)
- [p4est](https://github.com/cburstedde/p4est) (Included in t8code's git repository)
- automake
- libtool
- make
- MPI (MPI support for t8code is enabled by default. Disable this option if linking against MPI is not required.)

Optional
- The VTK library for advanced VTK output (basic VTK output is provided without linking against VTK)
- The NetCFD library for NetCFD file output
- The OpenCASCADE library for CAD-based refinement

## Installation

### Clone the repository or download the latest release

To install t8code from GitHub on a Linux machine, first clone the repository or download the latest release, for example with

```bash
git clone git@github.com:DLR-AMR/t8code.git
```
or
```bash
git clone https://github.com/DLR-AMR/t8code
```

#### Notes for cloning from a newly created fork
(Release) tags are not automatically copied to a fork. But since the configure script determines the t8code version through the git tags, they have to be present. Otherwise, the configure and make step will fail. Therefore, it may be necessary to set the [upsteam](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-repository-for-a-fork) remote repository and to update the tags on the fork:
``` bash
git fetch --tags upstream
git push --tags
```
By enabling the following option, tags get automatically pushed alongside with commits with `git push`. This way the tags will always be updated when the main branch of the fork is updated:
``` bash
git config push.followTags true
```
To enable the option globally for all git repositories on the computer just add a `--global`.
```bash
git config --global push.followTags true
```

### Initialize the submodules

t8code uses [libsc](https://github.com/cburstedde/libsc) and [p4est](https://github.com/cburstedde/p4est) as submodules.
To download and initialize these, use

```bash
git submodule init
git submodule update
```

### Bootstrap

Call the bootstrap script:

```bash
./bootstrap
```

### Configure t8code

You now created a configure script `./configure` in the `t8code` folder.
Executing this script will create the t8code Makefiles.

Create a folder where you wish to build t8code into.
Switch to it and execute the configure script.
For the sake of this tutorial, we will choose `~/t8code_build` and assume that the repository was cloned into `~/t8code`.

```bash
mkdir t8code_build
cd ~/t8code_build
../t8code/configure [OPTIONS]
```

You can choose from various options to configure t8code. To see a list of possible configure options, call
 
```bash
 ./configure -h
```

For a more elaborate overview please see the [Configure options](https://github.com/holke/t8code/wiki/Configure-Options) wiki page.

The most common options are

| Option                   | Description                                                            |
| ------------------------ | ---------------------------------------------------------------------- |
| --enable-mpi             | enable MPI parallel code                                               |
| --enable-debug           | enable debugging mode (Note: This will drastically reduce performance) |
| --with-LIB/--without-LIB | (enable/disable linking with LIB)                                      |
| --prefix=PATH            | Provide an installation prefix                                         |
| CFLAGS=                  | Provide C compiler flags                                               |
| CXXFLAGS=                | Provide C++ compiler flags                                             |
| CC=                      | Set the C compiler                                                     |
| CXX=                     | Set the C++ compiler                                                   |

For a quick release mode configuration we recommend:

```bash
configure CFLAGS="-O3" CXXFLAGS="-O3" --enable-mpi CC=mpicc CXX=mpicxx
```

For a debugging mode configuration (mostly used by developers), you can use

```bash
configure CFLAGS="-Wall -O0 -g" CXXFLAGS="-Wall -O0 -g" --enable-mpi --enable-debug --enable-static --disable-shared CC=mpicc CXX=mpicxx
```

Note: `enable-static` and `disable-shared` allow you to properly use debugging tools such as `gdb` or `valgrind`.

### Build t8code

The configure script should now have created the t8code Makefiles and you can build t8code.

```bash
make -j
make install -j
```

### Checking

After a new installation you should run the t8code test programs.
To do so, run

```bash
make check
```
or
```bash
make check -j
```

If any of the tests fail, something in the configuration or on your system does not work properly and you should not use t8code in this configuration.

If you cannot figure out, what causes the problem, feel free to contact the developers.

### Linking against t8code

To use t8code as an external library and link against it, first you need to install it according to the above instructions or obtain an installation via another way.
Your code must link against t8code, p4est, libsc, libz and libm.
Usually 
[p4est](www.github.com/cburstedde/p4est) and [libsc](www.github.com/cburstedde/sc) are shipped with t8code. If you did not obtain them with t8code you need to install them separately.

For the sake of the argument let's say the install folder is $HOME/t8code_install.
1. Add the library folder to `LD_LIBRARY_PATH`:
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/t8code_install/lib
```
2. Add these to your compile line
```bash
-I$HOME/t8code_install/include
-L$HOME/t8code_install/lib
-lt8 -lp4est -lsc -lm -lz
```