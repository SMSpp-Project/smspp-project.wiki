If you are new to SMS++ and you are looking for a zero-waste way to install all
dependencies in the default locations, we suggest using the ad-hoc INSTALL
files.

If you have not yet cloned the SMS++ repository, you can launch the script directly:

```powershell
# Windows (from a PowerShell as administrator)
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& ([scriptblock]::Create((New-Object System.Net.WebClient).DownloadString('https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.ps1'))) -installRoot <your-custom-path>
```

or:

```sh
# Linux
# using curl
curl -s https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | sudo bash -s -- --install-root=<your-custom-path>
# using  wget
wget -qO- https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | sudo bash -s -- --install-root=<your-custom-path>

# macOS
# using curl
curl -s https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | bash -s -- --install-root=<your-custom-path>
# using  wget
wget -qO- https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | bash -s -- --install-root=<your-custom-path>
```

if not specified, the default installation root path is `/opt` for Linux (or
`$HOME` if the current user is not sudoer), and `/Library` for macOS.

If you do not want to install some SMS++ dependency, you can run:

```powershell
# Windows (from a PowerShell as administrator)
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& ([scriptblock]::Create((New-Object System.Net.WebClient).DownloadString('https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.ps1'))) -installRoot <your-custom-path> -without<some-dependency>
```

or:

```sh
# Linux
# using curl
curl -s https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | sudo bash -s -- --install-root=<your-custom-path> --without-<some-dependency>
# using  wget
wget -qO- https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | sudo bash -s -- --install-root=<your-custom-path> --without-<some-dependency>

# macOS
# using curl
curl -s https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | bash -s -- --install-root=<your-custom-path> --without-<some-dependency>
# using  wget
wget -qO- https://gitlab.com/smspp/smspp-project/-/raw/develop/INSTALL.sh | bash -s -- --install-root=<your-custom-path> --without-<some-dependency>
```

according to the following options table:

| Unix               | Windows          | Description               |
|--------------------|------------------|---------------------------|
| `--without-cplex`  | `-withoutCplex`  | skip CPLEX installation   |
| `--without-gurobi` | `-withoutGurobi` | skip Gurobi installation  |
| `--without-scip`   | `-withoutScip`   | skip SCIP installation    |
| `--without-highs`  | `-withoutHiGHS`  | skip HiGHS installation   |
| `--without-stopt`  | `-withoutStOpt`  | skip StOpt installation   |
| `--without-coinor` | `-withoutCoinOr` | skip COIN-OR installation |
| `--without-smspp`  | `-withoutSMSpp`  | skip SMS++ installation   |

Otherwise, if you are already inside the cloned repository, you can run the
script via:

```powershell
# Windows (from a PowerShell as administrator)
.\INSTALL.ps1
```

or:

```sh
# Linux
sudo ./INSTALL.sh

# macOS
./INSTALL.sh
```

using the same flag options according to the OS, if needed.

If you need more detailed instructions about how to install the project's requirements, please refer to the following guide that contains detailed instructions to help you install the required tools and libraries needed to build SMS++.

[[_TOC_]]

## Required tools

Building SMS++ requires the following tools:

- A C++17-compliant C++ compiler. At the moment, SMS++ works with either [GCC] or [Clang];
- [CMake], suggested for SMS++ but required for building some requirements;
- [Git] and `make`.

In most cases, tools and requirements can be installed using a common package
managers like [`apt`](https://wiki.debian.org/Apt) for Debian-based
distributions, [`vcpkg`](https://vcpkg.io/en/) for Windows, or
[`homebrew`](https://brew.sh/) for macOS.

### macOS

Building stuff on *macOS* requires Apple's Command Line Tools. You can obtain
them by either installing [XCode] and launching it once or by running in
the terminal:

```sh
xcode-select --install
```

CLT includes the [Clang] C/C++ compiler, [Git], and `make`.

We suggest using `homebrew` for the other tools and requirements. Install it with:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Use it to install CMake:

```sh
brew install cmake
```

### Debian/Ubuntu

The required tools can be installed using `apt`:

```sh
sudo apt install build-essential cmake git
```

`build-essential` includes [GCC] and `make`. If you prefer [Clang], run:

```sh
sudo apt install clang
sudo update-alternatives --set cc /usr/bin/clang
sudo update-alternatives --set c++ /usr/bin/clang++
```

### Other UNIX/Linux systems

We do not actively support other UNIX and Linux systems, but you can
probably adapt the following instructions to your OS with little effort.

### Windows

There are two different ways to build SMS++ under Windows.

The first way is using the [WSL](https://learn.microsoft.com/en-us/windows/wsl/install),
so in this case please follow the *Debian/Ubuntu* part of this guide.

The second one is a native way, does not use any virtualization, and
needs:

- the [MSVC](https://visualstudio.microsoft.com/downloads/) toolchain,
  please check on/off the last version of the MS build tools for the
  command line and install it, notice that you will need admin rights.

- the [vcpkg](https://vcpkg.io/en/getting-started.html) package manager for Windows, better if installed under `C:\`.

The subsequent commands have to be executed in the directory where the vcpkg
has been installed to install some libs already present in the UNIX-based
systems:

```sh
vcpkg install zlib bzip2 pthreads getopt --triplet x64-windows
```

MSVC includes both [GCC] and [Clang] C/C++ compilers, and also a porting
of the UNIX `make` tool.
MSVC also includes [CMake], to install it check to on `C++ CMake for
Windows` under the `Desktop Development with C++` tools list.
Otherwise, manually install following the instructions [here](https://cmake.org/download/).

To install [Git] follow the instructions [here](https://git-scm.com/download/win).

## Getting started

Before installing the required libraries you should assess which SMS++
modules you need: different modules have different requirements, and
by excluding some modules you might avoid installing unnecessary software.

Depending on how many modules you need, you can proceed in two ways:

- Use the [SMS++ project] (aka *umbrella*) and comment out the modules you
  don't need from the `CMakeLists.txt` file.
  This is the best solution if you want to install everything except maybe a
  few modules.
- Fetch, build, and install the modules individually, starting from the
  [SMS++ core library].
  This is the best approach if you need only the library and a few other modules.

Once you decide which modules to install and how, you will need to install the
required software.

## Requirements

> **Note:** requirements are also specified in each module's `README` file.
> Moreover, the `CMakeLists.txt` file of the umbrella sums them up briefly.

The [SMS++ core library] requires the following libraries
([here](About-SMS++-requirements) is why they are needed):

- [Boost] (headers only, minimum version 1.72)
- [NetCDF-C++]
- [Eigen]

So, you will need at least those. The other submodules add the following
(nested) requirements:

- [BundleSolver]
    - [NDOSolver/FiOracle]: it's included as a subproject of BundleSolver,
      so it will be compiled with the umbrella by default.
      If you are installing BundleSolver individually, you will need to
      manually install this first.
      This library requires these libraries:
        - [CoinUtils], required by Clp and Osi;
        - [Clp] and [Osi], optional for NDOSolver/FiOracle but needed by BundleSolver;
        - [CPLEX] and/or [GUROBI], optional requirements for Osi, but needed by BundleSolver.

- [MCFBlock]
    - [MCFClass]: it's included as a subproject of MCFBlock, so it will be
      compiled with the umbrella by default.
      If you are installing MCFBlock individually, you will need to manually install this first.
      Optionally, MCFClass requires [CPLEX].

- [MILPSolver]
    - [CPLEX] (optional, minimum version 12.8.0)
    - [GUROBI] (optional minimum version 10.0.0)
    - [SCIP] (optional, minimum version 7.0.0)
    - [HiGHS] (optional, minimum version 1.5.3)

  Both requirements are optional, but you will need at least one of them to obtain a useful solver.

- [SDDPBlock]
    - [StOpt]
        - [Boost.system](https://www.boost.org/doc/libs/release/libs/system/),
          [Boost.timer](https://www.boost.org/doc/libs/release/libs/timer/) and
          [Boost.random](https://www.boost.org/doc/libs/release/libs/random/)
        - [Eigen]

Below you will find the steps for each requirement.

### Boost

On *macOS*, homebrew's repository includes an updated and working version:

```sh
brew install boost
```

On *Debian/Ubuntu*, if the repository has a supported version (at least 1.72)
you can install it with:

```sh
# For the core library:
sudo apt install libboost-dev

# For StOpt (SDDPBlock) also do:
sudo apt install libboost-system-dev libboost-timer-dev libboost-random-dev libboost-mpi-dev
```

On *Windows*, you can install it with:

```sh
# For the core library:
vcpkg install boost --triplet x64-windows

# For StOpt (SDDPBlock) also do:
vcpkg install boost-mpi --triplet x64-windows
```

> **Note:** In case of failure of the second command, execute
> `vcpkg\downloads\msmpisetup-<x.y.z>.exe` as suggested by the output error
> message.

Otherwise, you will need to build it from the source.
Download the source from [here](https://www.boost.org/users/download/)
and extract it, then navigate the extracted directory and run:

```sh
# If you only need SMS++ core library:
./bootstrap.sh --with-libraries=headers
sudo ./b2 install

# If you also need Boost.system, Boost.timer, Boost.random, and Boost.mpi for SDDPBlock:
./bootstrap.sh --with-libraries=headers,system,timer,random,mpi
sudo ./b2 install
```

You can find more details on how to obtain and build Boost
[here](https://www.boost.org/more/getting_started/unix-variants.html).

### NetCDF-C++

NetCDF-C++ is a wrapper library for NetCDF-C, so you will need both.

On *macOS*, homebrew's repository includes a single, updated package that
includes both NetCDF-C/C++:

```sh
brew install hdf5 netcdf netcdf-cxx
```

On *Windows* you can install them with:

```sh
vcpkg install netcdf-cxx4 --triplet x64-windows
```

On *Debian/Ubuntu* you can install them with:

```sh
sudo apt install libnetcdf-c++4-dev
```

In some Debian and Ubuntu versions, we found that the packages provided in the repositories were missing the configuration file needed by CMake to find the library while building SMS++.
If CMake can't find NetCDF-C/C++ while configuring SMS++, try following these instructions to build them manually.

1. First install NetCDF's requirements:

   ```sh
   # On Debian/Ubuntu
   sudo apt install libhdf5-dev libcurl4-openssl-dev
   
   # On macOS
   brew install hdf5
   ```

2. Download the latest NetCDF-C release from
   [here](https://github.com/Unidata/netcdf-c/releases) and extract it.

3. In the extracted directory, configure and build the library with CMake:

   ```sh
   mkdir build
   cd build
   cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_UTILITIES=OFF -DENABLE_TESTS=OFF ..
   cmake --build .
   cmake --install .
   ```

4. Download the latest NetCDF-C++ release from
   [here](https://github.com/Unidata/netcdf-cxx4/releases) and extract it.

5. In the extracted directory, configure and build the library with CMake:

   ```sh
   export CPATH="/usr/include/hdf5/serial/"
   mkdir build
   cd build
   cmake -DCMAKE_BUILD_TYPE=Release -DNCXX_ENABLE_TESTS=OFF ..
   cmake --build .
   cmake --install .
   ```

You can find more details on how to obtain and build NetCDF-C/C++
[here](https://www.unidata.ucar.edu/software/netcdf/docs/).

### Eigen

On *macOS*, homebrew's repository includes an updated and working version:

```sh
brew install eigen
```

On *Debian/Ubuntu*, the repository should contain an updated and working version:

```sh
sudo apt install libeigen3-dev
```

On *Windows*, Microsoft's vcpkg repository should contain an updated and
working version:

```sh
vcpkg install eigen3 --triplet x64-windows
```

Otherwise, you will need to install it from the source.

1. Download the latest Eigen release from
   [here](https://gitlab.com/libeigen/eigen/-/releases) and extract it.

2. In the extracted directory, configure and install the library with CMake:

   ```sh
   mkdir build
   cd build
   cmake ..
   cmake --build .
   cmake --install .
   ```

You can find more details on how to obtain and install Eigen
[here](https://eigen.tuxfamily.org/).

### CPLEX

Install CPLEX using the installer provided by IBM for your OS.
It's recommended to install it in the default directory, e.g.,
`/Applications/CPLEX_Studio<ver>` for macOS,
`/opt/ibm/ILOG/CPLEX_Studio<ver>` on Linux, or
`C:\Program Files\IBM\ILOG\CPLEX_Studio<ver>` for Windows.

For Windows, it's highly recommended to choose a space-free path,
i.e., `C:\IBM\ILOG\CPLEX_Studio<ver>`, to avoid resource path
linking problems in the Coin-OR Osi installation phase.

> **Note:** Under Windows, the CPLEX main lib is called `cplex<ver>.lib`, but
> the Makefiles assumes that is just called `cplex.lib`, so to build SMS++
> using them, it's necessary to define the following symlink using a cmd with
> admin rights from the CPLEX installation lib folder:
> ```sh
> cd C:\Program Files\IBM\ILOG\CPLEX_Studio1210\cplex\lib\x64_windows_msvc14\stat_mda (or C:\IBM\ILOG\CPLEX_Studio1210\cplex\lib\x64_windows_msvc14\stat_mda)
> mklink cplex.lib cplex<ver>.lib
> ```
>
> Under Linux, CPLEX might not be found at runtime, in that case, run:
> ```sh
> sh -c "echo '/opt/ibm/ILOG/CPLEX_Studio/cplex/lib/x86-64_linux' > /etc/ld.so.conf.d/cplex.conf"
> sudo ldconfig
> ```

### GUROBI

Install GUROBI using the installer you can find [here](https://www.gurobi.com/downloads/gurobi-software/).
It's recommended that you install it in the default directory, e.g.,
`/Library/gurobi<ver>` for macOS, `/opt/gurobi<ver>` for Linux, or
`C:\gurobi<ver>` for Windows.

> **Note:** Under Linux, GUROBI might not be found at runtime, in that case,
> run:
> ```sh
> sudo sh -c "echo '/opt/gurobi<ver>/linux64/lib' > /etc/ld.so.conf.d/gurobi.conf"
> sudo ldconfig
> ```
> Under macOS, if you install GUROBI elsewhere concerning the default location, i.e., `/Library/gurobi<ver>`, you will need to resign the library:
> ```sh
> GUROBI_HOME=<gurobi-dir> # env var
> GUROBI_LIB_DIR=`ls -bd1 $GUROBI_HOME/lib | tail -n1`
> GUROBI_VERSION=`ls $GUROBI_LIB_DIR | grep -E '^libgurobi[0-9]+\.dylib$' | sed -E 's/^libgurobi([0-9]+)\.dylib$/\1/' | head -n1`
> install_name_tool -id $GUROBI_LIB_DIR/libgurobi$GUROBI_VERSION.dylib" "$GUROBI_LIB_DIR/libgurobi$GUROBI_VERSION.dylib"
> codesign -s - -f "$GUROBI_LIB_DIR/libgurobi$GUROBI_VERSION.dylib" "$GUROBI_LIB_DIR/libgurobi$GUROBI_VERSION.dylib"
> ```

### SCIP

It's recommended to install the SCIP Optimization Suite using the installers
you can find [here](https://www.scipopt.org/index.php#download).
It's recommended to install it in the default directory, e.g.,
`/Library/scip` for macOS, `/opt/scip` for Linux, or
`C:\Program Files\SCIPOptSuite <ver>` for Windows.

Before installing the suite, you will need to install the requirements:

```sh
# On Debian/Ubuntu
sudo apt install gfortran libtbb-dev

# On macOS
brew install gcc tbb
```

Once you have downloaded the installer for your OS, launch it:

```sh
chmod u+x SCIPOptSuite-<ver>-<OS>.sh
./SCIPOptSuite-<ver>-<OS>.sh --prefix=/opt/scip --exclude-subdir --skip-license
```

> **Note:** Under Linux, SCIP might not be found at runtime, in that case, run:
> ```sh
> sudo sh -c "echo '/opt/scip/lib' > /etc/ld.so.conf.d/scip.conf"
> sudo ldconfig
> ```

### HiGHS

To install HiGHS you will need to build sources.
It's recommended to install it in the default directory, e.g.,
`/Library/HiGHS` for macOS, `/opt/HiGHS` for Linux, or
`C:\HiGHS` for Windows.

So, after placing in one of these folders, download the sources:

```sh
git clone https://github.com/ERGO-Code/HiGHS.git
```

then configure them:

```sh
cd HiGHS
mkdir build
cd build
# On Debian/Ubuntu
cmake -DFAST_BUILD=ON -DCMAKE_INSTALL_PREFIX=/opt/HiGHS ..
# On Windows
cmake -DFAST_BUILD=ON -DCMAKE_INSTALL_PREFIX=C:/HiGHS ..
```

finally, build:

```sh
# On Debian/Ubuntu
cmake --build .
# On Windows
cmake --build . --config Release
```

and, optionally, install:

```sh
cmake --install .
```

> **Note:** Under Linux, HiGHS might not be found at runtime, in that case, run:
> ```sh
> sudo sh -c "echo '/opt/HiGHS/lib' > /etc/ld.so.conf.d/highs.conf"
> sudo ldconfig
> ```

### COIN-OR CoinUtils

On *macOS*, homebrew's repository includes an updated version of CoinUtils.
This package has the following downside: it depends on OpenBLAS instead of
using macOS's own BLAS implementation, so you will install an otherwise
useless package.

If you are fine with that, you can do:

```sh
brew install coinutils
```

On *Debian/Ubuntu*, so you can do:

```sh
sudo apt install coinor-libcoinutils-dev
```

On *Windows*, in the `vcpkg` installation folder, you can do:

```sh
vcpkg install coinutils pybind11 --triplet x64-windows
```

Otherwise, you have two choices for installing it from the source:

- Use [coinbrew], COIN-OR's own installation helper
- Fetch and build the libraries manually

The complexity is more or less the same.

#### Coinbrew

`coinbrew` in a helper script that will fetch, build, and install
COIN-OR packages.
By default, it would also build and install some requirements such as BLAS
and LAPACK, but it's recommended to install them first with your package
manager to save some time:

1. On *Debian/Ubuntu*, install the requirements with `apt`:

   ```sh
   sudo apt install libbz2-dev liblapack-dev libopenblas-dev
   ```

   On *Windows*, install the requirements with `vcpkg`:

   ```sh
   vcpkg install blas lapack --triplet x64-windows
   ```

   macOS already has those requirements installed.

2. Get the `coinbrew` script with:

   ```sh
   curl -O https://raw.githubusercontent.com/coin-or/coinbrew/master/coinbrew
   chmod u+x coinbrew
   ```

3. Run `coinbrew` with the following parameters:

   ```sh
   ./coinbrew build CoinUtils --latest-release \
       --skip-dependencies \
       --prefix=/opt/coin-or \
       --tests=none
   ```

See the [coinbrew] page for further details.

#### Manual install

In case you need to build the libraries manually, follow these instructions.

1. On *Debian/Ubuntu*, install the requirements with `apt`:

   ```sh
   sudo apt install libbz2-dev liblapack-dev libopenblas-dev
   ```

   On *Windows*, install the requirements with `vcpkg`:

   ```sh
   vcpkg install blas lapack --triplet x64-windows
   ```

   macOS already has those requirements installed.

2. Download the latest CoinUtils release from
   [here](https://github.com/coin-or/CoinUtils/releases) and extract it.

3. In the extracted directory, configure and build the library with CMake:

   ```sh
   ./configure --prefix=/opt/coin-or
   cmake --build .
   cmake --install .
   ```

### COIN-OR Osi/Clp

The pre-compiled packages of these libraries have the following downside:
Osi packages do not come with CPLEX support, which is required by BundleSolver;
and since Clp packages depend on Osi ones, they cannot be used, either.

For installing Osi and Clp with CPLEX support you have two choices:

- Use [coinbrew], COIN-OR's own installation helper
- Fetch and build the libraries manually

The complexity is more or less the same.

#### Coinbrew

See above how to get `coinbrew` and install CoinUtils.
Then follow these steps.

1. Fetch and install Osi:

   ```sh
   # Set here your main CPLEX Studio directory
   CPLEX_HOME=<cplex-studio-dir>/cplex # env var
   CPLEX_LIB_DIR=`ls -bd1 $CPLEX_HOME/lib/*/static_pic | tail -n1`

   # Set here your main GUROBI directory
   GUROBI_HOME=<gurobi-dir> # env var
   GUROBI_LIB_DIR=`ls -bd1 $GUROBI_HOME/lib | tail -n1`
   GUROBI_INCLUDE_DIR=`ls -bd1 $GUROBI_HOME/*/include | tail -n1`

   # On Debian/Ubuntu
   GUROBI_VERSION=`ls $GUROBI_LIB_DIR | grep -E '^libgurobi[0-9]+\.so$' | sed -E 's/^libgurobi([0-9]+)\.so$/\1/' | head -n1`
   ./coinbrew build Osi --latest-release \
       --skip-dependencies \
       --prefix=/opt/coin-or \
       --tests=none \
       --with-cplex \
       --with-cplex-lib="-L$CPLEX_LIB_DIR -lcplex -lpthread -lm" \
       --with-cplex-incdir="$CPLEX_HOME/include/ilcplex" \
       --with-gurobi \
       --with-gurobi-lib="-L$GUROBI_LIB_DIR -lgurobi$GUROBI_VERSION" \
       --with-gurobi-incdir="$GUROBI_INCLUDE_DIR"

   # On macOS
   GUROBI_VERSION=`ls $GUROBI_LIB_DIR | grep -E '^libgurobi[0-9]+\.dylib$' | sed -E 's/^libgurobi([0-9]+)\.dylib$/\1/' | head -n1`
   ./coinbrew build Osi --latest-release \
       --skip-dependencies \
       --prefix=/opt/coin-or \
       --tests=none \
       --with-cplex \
       --with-cplex-lib="-L$CPLEX_LIB_DIR -lcplex -lm" \
       --disable-cplex-libcheck \
       --with-cplex-incdir="$CPLEX_HOME/include/ilcplex" \
       --with-gurobi \
       --with-gurobi-lib="-L$GUROBI_LIB_DIR -lgurobi$GUROBI_VERSION" \
       --disable-gurobi-libcheck \
       --with-gurobi-incdir="$GUROBI_INCLUDE_DIR"
   ```

   > **Note:** On macOS, the configuration script may not be able to properly check the CPLEX library via the `CPXgetstat()` symbol.
   > If you think that your `--with-cplex-lib` (or `--with-gurobi-lib`) flag is correct,
   > you can suppress the check with the `--disable-cplex-libcheck` (or `--disable-gurobi-libcheck`) flag.

2. Fetch and install Clp:

   ```sh
   ./coinbrew build Clp --latest-release \
       --skip-dependencies \
       --prefix=/opt/coin-or \
       --tests=none
   ```

See the [coinbrew] page for further details.

#### Manual install

On *Windows*, to be able to install the package `coin-or-osi` with the
interfaces to [CPLEX] and/or [GUROBI], we will need to modify its vcpkg
configuration file, so go to `vcpkg\ports\coin-or-osi\portfile.cmake` and
substitute:

```sh
--without-cplex
--without-gurobi
```

with something like this:

```sh
--with-cplex
--with-cplex-lib=C:\/IBM\/ILOG\/CPLEX_Studio<ver>\/cplex\/lib\/x64_windows_msvc<ver>\/stat_mda\/cplex<ver>.lib
--with-cplex-incdir=C:\/IBM\/ILOG\/CPLEX_Studio<ver>\/cplex\/include\/ilcplex
--with-cplex-cflags=-IC:\/IBM\/ILOG\/CPLEX_Studio<ver>\/cplex\/include\/ilcplex
--with-cplex-lflags=C:\/IBM\/ILOG\/CPLEX_Studio<ver>\/cplex\/lib\/x64_windows_msvc<ver>\/stat_mda\/cplex<ver>.lib
```

and this:

```sh
--with-gurobi
--with-gurobi-lib=C:\/gurobi<ver>\/win64\/lib\/gurobi<ver>.lib
--with-gurobi-incdir=C:\/gurobi<ver>\/win64\/include
--with-gurobi-cflags=-IC:\/gurobi<ver>\/win64\/include
--with-gurobi-lflags=C:\/gurobi<ver>\/win64\/lib\/gurobi<ver>.lib
```

respectively, with your paths to the same resources.

> **Note:** It may be needed to not have any white spaces in the paths for this to work properly.
> Also, notice that the `\/` for Windows path specification is not optional.

Then, from the `vcpkg` installation folder, you can finally install the packages:

```sh
vcpkg install coin-or-osi coin-or-clp glpk pybind11 --triplet x64-windows
```

In case you need to build the libraries manually, follow these instructions.

1. Download the latest Osi release from
   [here](https://github.com/coin-or/Osi/releases) and extract it.

2. In the extracted directory, configure and build the library with CMake:

   ```sh
   # Set here your main CPLEX Studio directory
   CPLEX_HOME=<cplex-studio-dir>/cplex # env var
   CPLEX_LIB_DIR=`ls -bd1 $CPLEX_HOME/lib/*/static_pic | tail -n1`

   # Set here your main GUROBI directory
   GUROBI_HOME=<gurobi-dir> # env var
   GUROBI_LIB_DIR=`ls -bd1 $GUROBI_HOME/lib | tail -n1`
   GUROBI_INCLUDE_DIR=`ls -bd1 $GUROBI_HOME/*/include | tail -n1`

   # On Debian/Ubuntu
   GUROBI_VERSION=`ls $GUROBI_LIB_DIR | grep -E '^libgurobi[0-9]+\.so$' | sed -E 's/^libgurobi([0-9]+)\.so$/\1/' | head -n1`
   ./configure --prefix=/opt/coin-or \
       --with-cplex \
       --with-cplex-lib="-L$CPLEX_LIB_DIR -lcplex -lpthread -lm" \
       --with-cplex-incdir="$CPLEX_HOME/include/ilcplex" \
       --with-gurobi \
       --with-gurobi-lib="-L$GUROBI_LIB_DIR -lgurobi$GUROBI_VERSION" \
       --with-gurobi-incdir="$GUROBI_INCLUDE_DIR"

   # On macOS
   GUROBI_VERSION=`ls $GUROBI_LIB_DIR | grep -E '^libgurobi[0-9]+\.dylib$' | sed -E 's/^libgurobi([0-9]+)\.dylib$/\1/' | head -n1`
   ./configure --prefix=/opt/coin-or \
       --with-cplex \
       --with-cplex-lib="-L$CPLEX_LIB_DIR -lcplex -lm" \
       --with-cplex-incdir="$CPLEX_HOME/include/ilcplex" \
       --disable-cplex-libcheck \
       --with-gurobi \
       --with-gurobi-lib="-L$GUROBI_LIB_DIR -lgurobi$GUROBI_VERSION" \
       --disable-gurobi-libcheck \
       --with-gurobi-incdir="$GUROBI_INCLUDE_DIR"

   cmake --build .
   cmake --install .
   ```

   > **Note:** On macOS, the configuration script may not be able to properly check the CPLEX library via the `CPXgetstat()` symbol.
   > If you think that your `--with-cplex-lib` (or `--with-gurobi-lib`) flag is correct,
   > you can suppress the check with the `--disable-cplex-libcheck` (or `--disable-gurobi-libcheck`) flag.

3. Download the latest Clp release from
   [here](https://github.com/coin-or/Clp/releases) and extract it.

4. In the extracted directory, configure and build the library with CMake:

   ```sh
   ./configure --prefix=/opt/coin-or
   cmake --build .
   cmake --install .
   ```

### StOpt

On the most recent *Debian/Ubuntu* distributions, the Stochastic Control
library is available with `apt`:

```sh
sudo apt install libstopt5 libstopt-dev
```

Otherwise, you will need to build and install from the source:

1. Install Eigen, Boost.system, Boost.timer, and Boost.random (see above).

2. On *Debian/Ubuntu*, install the requirements with `apt`:

   ```sh
   sudo apt install zlib1g-dev libbz2-dev
   ```

   macOS already has those requirements installed.

3. Download the latest [StOpt] source code:

   ```sh
   git clone https://gitlab.com/stochastic-control/StOpt
   ```

4. Then configure and build the library with CMake:

   ```sh
   cd StOpt
   mkdir build
   cd build
   cmake -DBUILD_PYTHON=OFF -DBUILD_TEST=OFF ..
   cmake --build .
   cmake --install . --prefix /opt/stopt
   ```

On *Windows*, to install the [StOpt] package we will need to install it before its
vcpkg registry since it is not available on the public Microsoft `vcpkg`
repository, so download:

```sh
git clone https://gitlab.com/stochastic-control/vcpkg-registry
```

and then, back to the `vcpkg` installation folder, and run:

```sh
vcpkg install stopt --overlay-ports=C:/vcpkg/vcpkg-registry/ports/stopt --triplet x64-windows
```

making attention to substitute the right vcpkg path with yours.

## SMS++

You can proceed in two ways, depending on how many modules you need:

- Use the umbrella to fetch multiple modules at once;
- Fetch, build and install the modules individually.

If you prefer, you can use the instructions in the `README` files of the
individual projects.

### Using the umbrella

1. Fetch the [SMS++ project] and all its modules at once, with the command:

   ```sh
   git clone -b develop --recurse-submodules https://gitlab.com/smspp/smspp-project.git # see note below
   cd smspp-project
   ```

   Alternatively, you can save some time by fetching only the modules you need:

   ```sh
   git clone -b develop https://gitlab.com/smspp/smspp-project.git # see note below
   cd smspp-project
   git submodule update --init SMS++ UCBlock tools # ...
   ```

   > **Note:** It is highly recommended to clone the develop branch directly,
   > i.e., `-b develop`, if any, without passing from the master one, since the
   > development of the SMS++ library is rapid, and the master branch quickly
   > becomes stale.

[//]: # (2. **Optional:** for the latest, unreleased code check out the develop branches:)

[//]: # ()
[//]: # (   ```sh)

[//]: # (   git submodule foreach --recursive "git checkout develop || git checkout master")

[//]: # (   ```)

2. **Optional:** edit the `CMakeLists.txt` file and comment the lines referring to the
   modules you don't need.

3. Use CMake to configure and build the project:

   ```sh
   # On Unix
   mkdir build
   cd build
   cmake ..

   # On Windows
   mkdir build
   cd build
   cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake .. # see note below
   ```

   paying attention to substitute the right vcpkg path with yours.

   You can specify some configuration options in the `cmake` command
   (see [here](Customize-the-configuration)).

   > **Note:** Consider using the CMake flag `-Wno-dev` to suppress warnings that are
   > intended for the developers of the CMake project and not the users.

4. Build and install the project with:

   ```sh
   cmake --build . --config Release
   cmake --install . --config Release # optional
   ```

Alternatively, you can build the project without using CMake.
See the *Build and install with makefiles* section in the `README` file of
the project.

### Build the individual modules

Repeat the following steps for each module you want to build (as an example, the steps apply to the [SMS++ core library]).

1. Fetch the module with the command:

   ```sh
   git clone -b develop https://gitlab.com/smspp/smspp.git # see note below
   cd smspp
   ```

   > **Note:** It is highly recommended to clone the develop branch directly,
   > i.e., `-b develop`, if any, without passing from the master one, since the
   > development of the SMS++ library is rapid, and the master branch quickly
   > becomes stale.

[//]: # (2. **Optional:** for the latest, unreleased code check out the develop branch:)

[//]: # ()
[//]: # (   ```sh)

[//]: # (   git checkout develop)

[//]: # (   ```)

3. Use CMake to configure the module:

   ```sh
   # On Unix
   mkdir build
   cd build
   cmake ..

   # On Windows
   mkdir build
   cd build
   cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake .. # see note below
   ```

   paying attention to substitute the right vcpkg path with yours.

   You can specify some configuration options in the `cmake` command
   (see [here](Customize-the-configuration)).

   > **Note:** Consider using the CMake flag `-Wno-dev` to suppress warnings that are
   > intended for the developers of the CMake project and not the users.

4. Build and install the project with:

   ```sh
   cmake --build . --config Release
   cmake --install . --config Release # see note below
   ```

   > **Note:** Installation is required for other modules to find the library.
   > As an alternative, you can use CMake's *User Package Registry*, see the relevant
   > section in the [customization guide](Customize-the-configuration).

## The test environment

You can find a good example of the above steps for the installation of SMS++
and its requirements in our [Test Environment].

You can either use the environment *as-is* or use its scripts as a reference for
installing SMS++ on your machine.
In particular, `smsbuild` script allows to building SMS++ in the two methods
described above (with or without the umbrella) and provides several customization options.

## Issues and troubleshooting

If you need support, you want to submit bugs or propose a new feature for an
individual module, see the *Getting help* section of the `README` for that module.

If you need support on the project installation that is not covered by
the [troubleshooting page](Troubleshooting), or want to propose a new module,
you can [open a new issue](https://gitlab.com/smspp/smspp-project/-/issues/new).


[SMS++ project]: https://gitlab.com/smspp/smspp-project
[SMS++ core library]: https://gitlab.com/smspp/smspp
[BundleSolver]: https://gitlab.com/smspp/bundlesolver
[MCFBlock]: https://gitlab.com/smspp/mcfblock
[SDDPBlock]: https://gitlab.com/smspp/sddpblock
[MILPSolver]: https://gitlab.com/smspp/milpsolver
[Test Environment]: https://gitlab.com/smspp/test-env
[MCFClass]: https://github.com/frangio68/Min-Cost-Flow-Class

[NDOSolver/FiOracle]: https://gitlab.com/frangio68/ndosolver_fioracle_project
[coinbrew]: https://coin-or.github.io/coinbrew/
[Osi]: https://github.com/coin-or/Osi
[Clp]: https://github.com/coin-or/Clp
[CoinUtils]: https://github.com/coin-or/CoinUtils
[StOpt]: https://gitlab.com/stochastic-control/StOpt

[Boost]: https://www.boost.org/
[NetCDF-C++]: https://www.unidata.ucar.edu/software/netcdf
[Eigen]: http://eigen.tuxfamily.org
[CPLEX]: https://www.ibm.com/products/ilog-cplex-optimization-studio
[GUROBI]: https://www.gurobi.com/
[SCIP]: https://scipopt.org/index.php
[HiGHS]: https://highs.dev/

[GCC]: https://gcc.gnu.org/
[Clang]: https://clang.llvm.org/
[CMake]: https://cmake.org/
[Git]: https://git-scm.com/
[XCode]: https://apps.apple.com/it/app/xcode/id497799835