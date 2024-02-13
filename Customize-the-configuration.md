The following instructions are valid for either the [SMS++ Project] that 
allows to fetch, configure and build the whole project at once, and its 
modules, that can be fetched, configured and built individually. Some 
modules may have additional configuration options.

The quickest way to build SMS++ and its modules is [CMake].
In most of the cases you don't need to customize its configuration but if you
do, you can add/change settings by passing custom variables to CMake,
like this:

```sh
cmake <source-tree> -D<VAR_NAME>=<var-value> # Note the D
```

> **Note:** for a better understanding on how CMake works, see
> [this tutorial](https://cmake.org/cmake-tutorial/).

If you are building SMS++ and/or its modules using the umbrella [SMS++ Project]
you can also set custom variables in the `CMakeSettings.txt` file,
using the [`set`] command like this:

```cmake
set(<VAR_NAME> <var-value>)
```

[`set`]: https://cmake.org/cmake/help/latest/command/set.html

## Build type

The build type changes the flags passed to the compiler.
To change the build type use [`CMAKE_BUILD_TYPE`], for example:

```sh
cmake <source-tree> -DCMAKE_BUILD_TYPE=Debug
```

The available build types are:

| Value            | Compiler flags    |
| ---------------- | ----------------- |
| `Debug`          | `-g`              |
| `MinSizeRel`     | `-Os -DNDEBUG`    |
| `Release`        | `-O3 -DNDEBUG`    |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` |

By default, [`CMAKE_BUILD_TYPE`] is empty, so no flags are applied.

[`CMAKE_BUILD_TYPE`]: https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html

## Location of required libraries

CMake automatically finds the required libraries if you installed them in
the system, for example using `apt` on Debian-based systems, homebrew on 
macOS, or `vcpkg` on Windows.
If you installed the required libraries using our [installation guide](Installing-SMS++)
you should be fine.
The following instructions are valid for either the [SMS++ Project] that 
allows to fetch, configure and build the whole project at once, and its 
modules, that can be fetched, configured and built individually. Some 
modules may have additional configuration options.

The quickest way to build SMS++ and its modules is [CMake].
In most of the cases you don't need to customize its configuration but if you
do, you can add/change settings by passing custom variables to CMake,
like this:

```sh
cmake <source-tree> -D<VAR_NAME>=<var-value> # Note the D
```

> **Note:** for a better understanding on how CMake works, see
> [this tutorial](https://cmake.org/cmake-tutorial/).

If you are building SMS++ and/or its modules using the umbrella [SMS++ Project]
you can also set custom variables in the `CMakeSettings.txt` file,
using the [`set`] command like this:

```cmake
set(<VAR_NAME> <var-value>)
```

[`set`]: https://cmake.org/cmake/help/latest/command/set.html

## Build type

The build type changes the flags passed to the compiler.
To change the build type use [`CMAKE_BUILD_TYPE`], for example:

```sh
cmake <source-tree> -DCMAKE_BUILD_TYPE=Debug
```

 The available build types are:

| Value            | Compiler flags    |
| ---------------- | ----------------- |
| `Debug`          | `-g`              |
| `MinSizeRel`     | `-Os -DNDEBUG`    |
| `Release`        | `-O3 -DNDEBUG`    |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` |

By default, [`CMAKE_BUILD_TYPE`] is empty, so no flags are applied.

[`CMAKE_BUILD_TYPE`]: https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html

## Location of required libraries

CMake automatically finds the required libraries if you installed them in
the system, for example using `apt` on Debian-based systems, homebrew on 
macOS, or `vcpkg` on Windows.
If you installed the required libraries using our [installation guide](Installing-SMS++)
you should be fine.

If you didn't install the required libraries in their default directories or
you didn't install them at all, you can provide their custom locations with
the following variables:

| Variable           | Path                                |
| ------------------ | ----------------------------------- |
| `CPLEX_STUDIO_DIR` | CPLEX Studio main directory         |
| `BOOST_ROOT`       | Boost main directory                |
| `EIGEN3_INC`       | Eigen3 include directory            |
| `NETCDF_INC`       | netCDF include directory            |
| `NETCDF_LIB`       | netCDF library directory            |
| `NETCDFCXX_INC`    | netCDF-C++ include directory        |
| `NETCDFCXX_LIB`    | netCDF-C++ library directory        |
| `COIN_INC`         | Coin-OR CoinUtils include directory |
| `COIN_LIB`         | Coin-OR CoinUtils library directory |
| `OSI_INC`          | Coin-OR Osi include directory       |
| `OSI_LIB`          | Coin-OR Osi library directory       |
| `CLP_INC`          | Coin-OR Clp include directory       |
| `CLP_LIB`          | Coin-OR Clp library directory       |
| `STOPT_INC`        | StOpt include directory             |
| `STOPT_LIB`        | StOpt library directory             |

For example, if you extracted Boost in `/my/custom/path` you should run CMake with:

```sh
cmake <source-tree> -DBOOST_ROOT="/my/custom/path"
```

## Build the unit tests

By default, CMake also builds the unit tests that come with the library.
You can save yourself some time by disabling them with:

```sh
cmake <source-tree> -DBUILD_TESTING=OFF
```

## Shared or static libraries

By default, static libraries will be built. To change this behavior, use:

```sh
cmake <source-tree> -DBUILD_SHARED_LIBS=ON
```

## Using the User Package Registry

You can let CMake export the library from the build directory into the
[User Package Registry] by setting the [`CMAKE_EXPORT_PACKAGE_REGISTRY`] variable:

```sh
cmake <source-tree> -DCMAKE_EXPORT_PACKAGE_REGISTRY=ON
```

By default, its value is `OFF`.
When a package is exported in the registry, CMake will be able to find it even
if it's not installed in the system.
This is particularly useful when we want to build SMS++ submodules without
having to install SMS++ first.

> **Note:** in the umbrella [SMS++ Project], `CMAKE_EXPORT_PACKAGE_REGISTRY`
> is set to `ON` by default. This is needed to build all modules at once
> without installing them.

[CMake]: https://cmake.org/
[SMS++ Project]: https://gitlab.com/smspp/smspp-project
[User Package Registry]: https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html#user-package-registry
[`CMAKE_EXPORT_PACKAGE_REGISTRY`]: https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_PACKAGE_REGISTRY.html

If you didn't install the required libraries in their default directories, 
specified in the `makefile-default-paths-*` files under `/extlib`, according 
to your OS, or you didn't install them at all, you can provide their custom 
locations with the following variables:

| Variable         | Path                             |
|------------------|----------------------------------|
| `BOOST_ROOT`     | Boost root directory             |
| `Eigen3_ROOT`    | Eigen3 root directory            |
| `netCDF_ROOT`    | netCDF root directory            |
| `netCDFCxx_ROOT` | netCDF-C++ root directory        |
| `StOpt_ROOT`     | StOpt root directory             |
| `CPLEX_ROOT`     | CPLEX root directory             |
| `SCIP_ROOT`      | SCIP root directory              |
| `GUROBI_ROOT`    | GUROBI root directory            |
| `HiGHS_ROOT`     | HiGHS root directory             |
| `CoinUtils_ROOT` | Coin-OR CoinUtils root directory |
| `Osi_ROOT`       | Coin-OR Osi root directory       |
| `Clp_ROOT`       | Coin-OR Clp root directory       |

For example, if you extracted Boost in `/my/custom/path` you should run CMake with:

```sh
cmake <source-tree> -DBOOST_ROOT="/my/custom/path"
```

or, if many of them need to be overridden, it could be more convenient to 
create a file called `makefile-default-paths` under `/extlib`, and override 
all here.

## Build the unit tests

By default, CMake also builds the unit tests that come with the library.
You can save yourself some time by disabling them with:

```sh
cmake <source-tree> -DBUILD_TESTING=OFF
```

## Shared or static libraries

By default, static libraries will be built. To change this behavior, use:

```sh
cmake <source-tree> -DBUILD_SHARED_LIBS=ON
```

## Using the User Package Registry

You can let CMake export the library from the build directory into the
[User Package Registry] by setting the [`CMAKE_EXPORT_PACKAGE_REGISTRY`] variable:

```sh
cmake <source-tree> -DCMAKE_EXPORT_PACKAGE_REGISTRY=ON
```

By default, its value is `OFF`.
When a package is exported in the registry, CMake will be able to find it even
if it's not installed in the system.
This is particularly useful when we want to build SMS++ submodules without
having to install SMS++ first.

> **Note:** in the umbrella [SMS++ Project], `CMAKE_EXPORT_PACKAGE_REGISTRY`
> is set to `ON` by default. This is needed to build all modules at once
> without installing them.

[CMake]: https://cmake.org/
[SMS++ Project]: https://gitlab.com/smspp/smspp-project
[User Package Registry]: https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html#user-package-registry
[`CMAKE_EXPORT_PACKAGE_REGISTRY`]: https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_PACKAGE_REGISTRY.html