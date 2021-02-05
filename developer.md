# SMS++ Project Developer's Guide

## Gitflow

The development of the [SMS++ library] and of all its modules follows the [gitflow] branching model. This means that the `develop` branch contains the latest development changes, while the `master` branch contains the latest stable release.

[SMS++ library]: https://gitlab.com/smspp/smspp
[gitflow]: https://nvie.com/posts/a-successful-git-branching-model/

## Versioning

The [SMS++ library] and of all its modules adhere to [Semantic Versioning].
This means that, given a version number MAJOR.MINOR.PATCH, you should increment the:

- MAJOR version when you make incompatible API changes,
- MINOR version when you add functionality in a backwards compatible manner, and
- PATCH version when you make backwards compatible bug fixes.

## Changelog

The `CHANGELOG.md` follows [these guidelines]. Developers should update it regularly during the development, this speeds up the release process.

[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
[these guidelines]: https://keepachangelog.com/en/1.0.0/

## How to do a release (mantainers only)

**When the decision to do a new release has been taken**, follow these steps.

1. Create a new release branch from `develop`.

   ```sh
   git flow release start 'x.y.z'
   ```

   where `x.y.z` is the new version. We assume that you are using the [gitflow extensions].

2. Commit the last minute bugfixes in the release branch. Do **NOT** commit other stuff here, only bugfixes.

3. Bump up the version number in the source files that have it. These include:

   - `CMakeLists.txt`
   - `conanfile.py`

4. Update the changelog:

   - Add the new features and fixes in a new section:

   ```md
   ## [<new_version>] - yyyy-mm-dd
   ````

   - Move everything from the `[Unreleased]` section to the new one. If you kept the former updated during the development, it should contain all the new stuff already.

   - Update the links!

5. Finish the release branch. This also pushes the branches and the new tag:

   ```sh
   git flow release finish 'x.y.z' -m "Release version x.y.z" -p
   ```

6. Issue a GitLab release:

   - Go in the **Tags** page of the project, usually:

     ```md
     https://gitlab.com/smspp/<project-name>/-/tags
     ```

   - Edit the release notes of the new tag. You can copypaste the new stuff from the CHANGELOG.

   - The new release should now be available at:

     ```md
     https://gitlab.com/smspp/<project-name>/-/releases
     ```

7. Update the submodule reference in the umbrella project, or ask a maintainer from that project to do that for you.

[gitflow extensions]: https://github.com/nvie/gitflow
