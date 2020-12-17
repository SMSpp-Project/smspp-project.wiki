# How to use SMS++ with Conan

[Conan](https://conan.io/) is a C/C++ package manager. With it we can automatically build a library and all its dependencies with a single command.

A Conan recipe is a `conanfile.py` file that describes a package and how to build it.

A profile is a particular combination of settings (e.g. OS, architecture, compiler, compiler version, ...). You can have several profiles in your machine and use them to build different packages from the same recipe.

A recipe can be shipped by itself and contain instructions on how to fetch the code from an external repository, like the ones we provide for SMS++ requirements [here](https://gitlab.com/smspp/conan).

Or it can be provided alongside its package, like we do with our SMS++ libraries.

We also have an external Conan repository [here](https://bintray.com/smspp/conan). By uploading recipes and binary packages there, we make them available to other Conan users.

## Configure Conan

### Add the SMS++ repository

The remote repository is used to fetch recipes and pre-compiled packages.

```sh
conan remote add <REMOTE> https://api.bintray.com/conan/smspp/conan
```

Where `<REMOTE>` is a name of your choice, e.g. `smspp`.

### Sign-in to the repository

This is needed to upload packages.

```sh
conan user -p <APIKEY> -r <REMOTE> <USERNAME>
```

`<USERNAME>` is your Bintray username, `<APIKEY>` must be generated in your Bintray profile.

## Build a package

This builds a binary package from a recipe using a profile (the default one if not specified). Before building a package, Conan gets all its dependencies, either by fetching binary packages or by building them.

Run this in the directory where the recipe is:

```sh
conan create . <user>/<channel>
```

At the moment we are using `smspp` as user and `testing` as channel.

Now the package is available in your local Conan cache.

### CPLEX

With CPLEX you can only export an existing installation in your local cache to be consumed by other Conan packages.
We can distribute the recipe but not the package, obviously.
See how to use it in the
[recipe repository](https://gitlab.com/smspp/conan/conan-cplex).

## Upload a recipe and/or a package

By uploading a recipe to a remote repository you make it available to other Conan users. By uploading a package, a user that needs a binary
package with a matching profile can fetch it and avoid building it.

Run this to upload a recipe:

```sh
conan upload -r=<REMOTE> <package-reference>
```

The reference is the one you see when you build the package, and it usually is `<name>/<version>@<user>/<channel>`. For example:

```sh
conan upload -r=smspp clp/1.17.6@smspp/testing
```

This uploads the recipe and all the packages:

```sh
conan upload -r=<REMOTE> <package-reference> --all
```

## Test a package

Each package should contain a `test_package` directory containing a simple program that uses the package. This program is automatically built and run when building a package, so to know that everything is working.

To test a package, run this from the recipe directory:

```sh
conan test test_package <package-reference>
```
