This page collects solutions to the most common problems encountered while
building and running SMS++. For how to point CMake at libraries installed in
non-standard locations, see [Customize the configuration](Customize-the-Configuration);
for the full setup, see the [installation guide](Installing-SMS++).

[[_TOC_]]

## Configuration errors

- **`No CMAKE_CXX_COMPILER could be found.`**

  Your C++ compiler is not installed (or not found). Make sure a C++17-capable
  `gcc` or `clang` (Linux/macOS) or MSVC (Windows) is installed. If it is
  installed but not found, set the `CXX` environment variable or the
  `CMAKE_CXX_COMPILER` cache entry to the full path of the compiler (or its
  name if it is in the `PATH`).

- **`Unable to find the requested Boost libraries.`**

  CMake could not locate your Boost installation. Install Boost, or point CMake
  at it with the matching `*_ROOT` variable:

  ```sh
  cmake .. -DBoost_ROOT="/my/custom/path/to/boost"
  ```

  The same pattern works for the other dependencies (`Eigen3_ROOT`,
  `netCDF_ROOT`, `netCDFCxx_ROOT`, …); see
  [Customize the configuration](Customize-the-Configuration#location-of-external-libraries).

- **A required package (Eigen3, netCDF, …) is not found.**

  Install the missing dependency (the [installation guide](Installing-SMS++)
  and the INSTALL scripts do this for you), or override its `*_ROOT` path as
  above.

- **No MILP solver is available / a Block cannot be solved.**

  `MILPSolver` needs at least one back-end among HiGHS, SCIP, CPLEX and Gurobi.
  Install one (HiGHS and SCIP are open source) and, if needed, point CMake at it
  with `HiGHS_ROOT` / `SCIP_ROOT` / `CPLEX_ROOT` / `GUROBI_ROOT`.

## Build errors

- **A module fails because the core library (or another module) is not found.**

  When building modules individually, enable the User Package Registry so they
  find each other without installing:

  ```sh
  cmake .. -DCMAKE_EXPORT_PACKAGE_REGISTRY=ON
  ```

  In the umbrella project this is already on by default. See
  [Customize the configuration](Customize-the-Configuration#using-the-user-package-registry).

- **A submodule directory is empty / a `BUILD_*` flag seems ignored.**

  The umbrella builds a module only if its submodule is initialized. Fetch them
  with:

  ```sh
  git submodule update --init --recursive
  ```

  (turning a `BUILD_*` flag `ON` also triggers this automatically).

## Windows / vcpkg

- **vcpkg packages are not picked up.**

  Pass the vcpkg toolchain file at configure time:

  ```sh
  cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
  ```

  Dependencies are resolved from the `vcpkg.json` manifest in *manifest mode*.
  See the [installation guide](Installing-SMS++#windows).

## Still stuck?

Check the *Getting help* section of the relevant module's `README`, and search
or open an issue on the
[project tracker](https://gitlab.com/smspp/smspp-project/-/issues).
