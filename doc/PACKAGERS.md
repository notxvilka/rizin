Packaging
=========

Thank you for taking the time to package Rizin!

There are some things to consider when packaging Rizin for your distribution.
We will look at each step below.

Releases vs Git content
--------------

If you package a Rizin release, you will find the tarball with all
dependencies used by Rizin on the
[Release page](https://github.com/rizinorg/rizin/releases), and you can then
proceed to the next step in this document.

If you want to package a particular `git` version, keep in mind that Rizin
uses Meson subprojects to track dependency versions. Subprojects are
usually downloaded during the `meson` setup step; however, if you can't
download additional code while building the package for your distribution,
you can pre-download everything with the following command:
```
$ git clone https://github.com/rizinorg/rizin
$ cd rizin
$ meson subprojects download
```
If you want to prepare a special tarball for use within your distribution,
see [`meson dist`](https://mesonbuild.com/Creating-releases.html).

See [BUILDING.md][] for more details.

Building
--------

Rizin uses the `meson` build system. Command line flags passed to meson can
change how Rizin is built.

First, we suggest you use the options `-Dpackager_version=<package-version>`
and `-Dpackager=<packager>` to help us track the version of Rizin that
users are using, as these options are used when you run `rizin -v`. This
way, when a user reports an issue and provides their `rizin -v` output, we
know how Rizin was built. Below, you can see an example of how Rizin uses
the additional information:
```
rizin 0.2.0-git @ linux-x86-64, package: 0.2.0-git (rizinorg)
commit: 84d2892e7210dc3ced88ae006ba5a9502f4847c8, build: 2021-01-29__09:35:03
```

Then, to define the base installation location for Rizin, use the `--prefix`
flag when invoking `meson`. For system installs, it is common to use
`/usr`. If in doubt, check your distribution's packaging guidelines.

If you do not use `/usr` as a prefix, you may want to use `-Dlocal=disabled` to
avoid `RPATH` in the installed binaries.

If you want to specify different directories for binaries, libraries, header
files, etc., you may want to look at `--bindir`, `--libdir`,
`--includedir`, or check `meson setup --help` for more options. For extra
control over the directories used by Rizin, see the options `rizin_sdb`,
etc., in [meson_options.txt][].

Rizin uses the Capstone disassembly engine and supports versions 3, 4, and 5.
For x86/x86_64 architecture, we use the Zydis decoder and disassembler.
By default, we use a custom version of Capstone based on v5 and statically link
it into the Rizin executables.  Some distributions might prefer that a system
version of Capstone be dynamically linked at runtime. To do this, use the
`-Duse_sys_capstone=enabled` command-line option when running `meson`.
Similarly, we statically link Zydis into the Rizin executables.
To dynamically link the system's Zydis at runtime, use the
`-Duse_sys_zydis=enabled` command-line option when running `meson`.

You can override the version of Capstone that Rizin will use by setting
`use_capstone_version` to one of `v4`, `v5`, `v6`, or `next`.

There are more bundled dependencies that can be swapped out for system versions.
At the time of writing, these are:
* `use_sys_magic`
* `use_sys_libzip`
* `use_sys_lzma`
* `use_sys_zlib`
* `use_sys_lz4`
* `use_sys_libzstd`
* `use_sys_xxhash`
* `use_sys_openssl`
* `use_sys_libmspack`
* `use_sys_pcre2`
* `use_sys_tree_sitter`
* `use_sys_softfloat`
* `use_sys_zydis`

See [meson_options.txt][] for a complete list of compile-time options.

Once you are happy with the flags you have passed to `meson` to configure
your build, you need to compile Rizin using `ninja`. You can do this with
`ninja -C build`.

See [BUILDING.md][] for more details.

Packaging
---------

The final step is to create a package from the build outputs. To do this, it
may be necessary to invoke `DESTDIR=$PKGDIR ninja -C build install`,
depending on the distribution you are targeting.

Recall that in the building step, we defined a `--prefix` to choose where the
software would be installed? If we just ran `ninja -C build install`, we
would install the software into that prefix (`/usr` in the example above).
That is not what we want when we are packaging software for distributions.
Defining `DESTDIR` allows us to choose a base location for the installation
that is not our system root. It could be something as simple as `rizin`,
which would mean that `ninja` would copy our files to `./rizin/usr/**`.

There are files we want to include in the package that are not installed
using `ninja`, so we need to add them by hand.

To do this, we can use `install` to create directories with the desired
attributes and copy the files.

For example:

```sh
install -dm644 "${destdir}/usr/share/doc/rizin"
cp -r doc/* "${destdir}/usr/share/doc/rizin"
```

will create a directory, `${destdir}/usr/share/doc/rizin`, set the
attributes to `644`, and copy the doc files into that new directory. See
https://wiki.archlinux.org/index.php/File_permissions_and_attributes for
more information about attributes and permissions.

Licenses
--------

Since Rizin uses SPDX, if your package needs license/copyright information,
you can use [REUSE Software](https://reuse.software/) to extract the license
and copyright of all files in the repository.

Examples
--------

Arch Linux [PKGBUILD](https://gitlab.archlinux.org/archlinux/packaging/packages/rizin/-/blob/main/PKGBUILD?ref_type=heads)

Compatibility
-------------

Try to create packages that do not conflict with existing `radare2` packages.
This may require removing some shared files from the Rizin package (such as
the `esil` man page).

Existing packages
-----------------

OSX: Execute `dist/osx/build_osx_package.sh` on a macOS system to create a
`.pkg` installer in the base directory, named `rizin-${VERSION}.pkg`.
Windows Installer: Execute the `dist/windows/build_windows_installer.ps1`
PowerShell script on a Windows system to create a `.exe` installer in
`dist/windows/Output`, named `rizin.exe`.


[BUILDING.md]: https://github.com/rizinorg/rizin/blob/dev/BUILDING.md
[meson_options.txt]: https://github.com/rizinorg/rizin/blob/dev/meson_options.txt
