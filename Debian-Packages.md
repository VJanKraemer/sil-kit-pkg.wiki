This section will guide you through the process of creating the SIL Kit deb packages. Suitable for both Ubuntu Linux distributions.

# TLDR, I just want to build it

To build it we just utilize the Python script `silkit_linux_packaging.py` in the `scripts` directory.

`python3 ./sil-kit-pkg/scripts/silkit_linux_packaging.py --build-cfg ./build_cfg.json -v`

We use the following json file to configure the build
```json
{

  "SilKitInfo": {
    "url": "https://github.com/vectorgrp/sil-kit",
    "ref": "",
    "recursive": true,
    "is_local": false
    },
  "package_repo_path": "./sil-kit-pkg",
  "version": {
     "major": 5,
     "minor": 0,
     "patch": 6,
     "suffix": ""
   },
   "pkgformat": "deb",
   "work_dir": "./_work/",
   "keep_temp": true,
   "output_dir": "./_o/",
   "platform": "Ubuntu-24.04",
   "debuild": {
  }
}
```

Don' worry about the details. We will go through the config in detail later.
Just make sure you have the `sil-kit-pkg` checked out in your current working
directory. After a while, the build artifacts should appear in the `_o` directory.
Building might take a while under Ubuntu 24.04 since Lintian (the debian package linter) goes through all build artifacts and unfortunately right now flags a lot of them. The artifacts will be generated nonetheless.

# Building the package deep dive

## The config

### SilKitInfo
This is the metadata the script needs to fetch the SIL Kit source code.
It has the following properties:

```json
## The URL to a git repo or a local directory with the SIL Kit source code
url: string
## The ref to checkout if a git repo is used
ref: string
## Whether the ThirdParty dependencies should be checked out as well via recursive clone
recursive: boolean
## Whether the source code is provided via a local directory
is_local: boolean
```

### package_repo_path
This provides the local path to the `sil-kit-pkg` repo

### version
The version of the package to be build. Adheres to the `SEMVER` scheme (major, minor, patch). An
additional suffix can be added. Release candidates should have a suffix
starting with `~`, since then it will be placed before the final released
package in a version comparison.

### pkgformat
Can be either `rpm` or  `deb`. For Ubuntu builds, always choose `deb`

### work_dir
A string to tell the script where to build the package.

### keep_temp
Boolean. the work dir will be kept after the build if this is true.

### output_dir
The directory where all finished packages and metadata files will be placed.

### platform
The platform for which to build the packages. This will affect the compiler chosen and compiler flags used. For Ubuntu you can set this to either
* Ubuntu-22.04
* Ubuntu-24.04

### debuild
Additional `debuild (Ubuntus package builder)` flags to pass on

## The debian directory (Debian package build structure)

### changelog
The changelog for the package. Usually this is just copied from the original
sil-kit changelog for the corresponding version. But if changes to the
sil-kit-pkg repo result in a new version of the package (with the same SEMVER
version) to be build, a new changelog entry needs to be added as well. This
entry will have the semver version as the previous package but the Ubuntu
version needs to be changed. For more info on the Ubuntu version number you can
check here:
https://ubuntu.com/project/docs/how-ubuntu-is-made/concepts/version-strings/

A handy tool to create a new changelog entry is `dch`: https://manpages.debian.org/jessie/devscripts/dch.1.en.html

### control
This file has the metadata of all (sub) packages that are build. In SIL Kit we build 3 packages.

* libsilkit5
    * The main library component of SIL Kit
    * The suffix 5 due to it being the 5th major version of SIL Kit
    * This allows us to handle packages with different ABI/APIs
        * e.g. libsilkit5 will automatically replace libsilkit4 due to changes in ABI/API
        * This is noted in the `Conflicts` and `Replaces` Section of the file
    * Will always the the SOVERSIONED binary of libsilkit
* libsilkit-dev
    * The developer version of libsilkit
    * includes the NOSOVERSION symlink of libsilkit
    * includes the public header files
* silkit-utils
    * includes the helper programs:
        * sil-kit-registry
        * sil-kit-system-controller
        * sil-kit-monitor

### copyright
The License of the package.

### rules
Describes the build rules for SIL Kit. This will just configure a regular Linux RelWithDebInfo build. But map those steps to the debhelper/debuild steps. It can automatically test the build and handle systemd files. We install a systemd file for the sil-kit-registry, but will disable auto start on it.

### *.install files
We have one file for each sub package (e.g. silkit-utils.install). Those files are a list of all files to be installed for this package. Glob rules can be used e.g. `/usr/include/*`.

### source/format
This file describes the patch format for patches that might be applied to the source code before building the package. We use the standard `quilt` format. But since we do not have any patches to be applied, this file is not needed right now!

### upstream/metadata
This file contains metadata about the upstream repo and where to submit bugs.

### watch
Not used right now, but can be used to handle automatic source code download before building a package. For more info see:
https://www.debian.org/doc/manuals/maint-guide/dother.en.html#watch

## More infos:
For more infos check the following links:

* Debian Package Guides:
    * https://www.debian.org/doc/debian-policy
    * https://www.debian.org/doc/manuals/maint-guide/
    * https://lintian.debian.org/tags/ (lintian error guides)
    * https://manpages.debian.org/bullseye/dpkg-dev/deb-changelog.5.en.html (Debian changelog format)
* Ubuntu Guides:
    * https://ubuntu.com/developers/docs/explanation/packaging/
    * https://ubuntu.com/project/docs/how-ubuntu-is-made/concepts/version-strings/


