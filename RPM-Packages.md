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
   "pkgformat": "rpm",
   "work_dir": "./_work/",
   "keep_temp": true,
   "output_dir": "./_o/",
   "platform": "epel9",
   "debuild": {
  }
}
```

Don' worry about the details. We will go through the config in detail later.
Just make sure you have the `sil-kit-pkg` checked out in your current working
directory. After a while, the build artifacts should appear in the `_o` directory.

# Building the package deep dive

## The config

For more info on the general configuration of the package build, checkout the config section for the
[[Debian packages|Debian-Packages#The-config]]. For RPM most of the configuration is the same.

### pkgformat
Here you have to configure it with `rpm` to build RPM packages.

### platform
The only valid/supported platform to produce RPM packages is

* epel9

Which is the Extra Packages for Enterprise Linux variant. For more info you can check the [EPEL website](https://docs.fedoraproject.org/en-US/epel/)

## The rpm directory

Unlike Debian, which splits it's build information and metadata into several files, RPM just uses
one file. The `spec` file.

## The SPEC file

### Versioning
The first thing we define inside the spec file is the current version of SIL Kit to use later.
The suffix value is for release candidates e.g. `5.0.7~rc1`. There is a comparison hierarchy for suffixes in Versions.
Suffixes that begin with a `~` will be sorted earlier than non-tilde versions:

`5.0.7~rc1 < 5.0.7`

Post release bugfixes should be appended via the usual `.` separator, e.g. `5.0.7.hotfix1`

The version suffix should be defined without the leading `~`. The correct version will be assembled out of the individual parts later.

### Metadata
The next section is the usual metadata. We have the usual suspects like `Name` and `Version` and a whole lot of `(Build)Requires`. These should be self explanatory. Just make sure to distinct between build dependencies (aka `BuildRequires`) and runtime dependencies (aka `Requires`).

The sources describe all the files out of which the packages is build. We need 2 sources here. The first is the tarball of the SIL Kit source code and the second is our `sil-kit-registry.service` file to handle registry autostart/start/stops via systemd. The tarball needs to be provided beforehand. The `.service` file is found in the `rpm` folder of `sil-kit-pkg`.

The release field specifies the distro and release version of the package. We just simply use the `%autorelease` macro which populates this field automatically for us. For more information check the [Fedora packaging guideline](https://fedora-infra.github.io/rpmautospec-docs/autorelease.html#the-contents-of-the-release-field)

The `Obsoletes` and `Conflicts` fields describe packages which cannot be installed at the same time as our package. `Obsoletes` will automatically replace the obsolete package.

A good overview of the dependencies syntax can be found on [rpm.org](https://rpm.org/docs/6.1.x/manual/dependencies.html).

### packages
Different packages like our `devel` und `utils` packages are declared via the `%package` macro. They can be annotated with the same metadata as the main parent package.

### Building the package

#### %setup
Used to prepare the tarball we specified as our `Source0`. The -q flag limits verbosity. See the [packaging guide](https://rpm-packaging-guide.github.io/#setup)

#### %build
Used to build the package. First we define the toolchain and the buildsystem. Afterwards we just do a regular cmake build via the `%cmake` macro. More info on build macros can be found here:

* [Fedora RPM macros](https://docs.fedoraproject.org/en-US/packaging-guidelines/RPMMacros/)
* [CMake macros](https://docs.fedoraproject.org/en-US/packaging-guidelines/CMake/)
* [Build macros](https://src.fedoraproject.org/rpms/redhat-rpm-config//blob/rawhide/f/buildflags.md)

#### %install
Used to install the package content. We use the `%cmake_install` macro to just use the cmake install functionality.
The `.service` files can be installed via the regular shell commands found in any Linux. In general regular `sh` syntax works in every step in the spec file.

#### %check
We just use the `%ctest` macro to execute our regular set of tests.

#### %files
The `%files` macro is used to specify which files from the `%install` step are put into which (sub)package. E.g. we install all `SOVERSIONED` libSilKit.so files into the main `libsilkit5` package. Usual glob rules apply here. The unversioned files will go to into the `devel` package along the public header and cmake files. Man files, service files and the utils binaries (e.g. sil-kit-registry) go into the `utils` package.

### The changelog
We use a manual changelog that is set within the SPEC file. Every entry needs these things:

* Date of the release
* The maintainer of the release
* The version of the release
* Changelog entries

You can learn more about the changelog format on the [Fedora Changelog doc](https://docs.fedoraproject.org/en-US/packaging-guidelines/manual-changelog/)



