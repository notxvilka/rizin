# Clone the Rizin project and keep it updated

When you download Rizin for the first time, you can use:
```
$ git clone https://github.com/rizinorg/rizin
```

After that, use `git pull` to update the Rizin codebase.

# Build

Rizin uses [`meson`](https://mesonbuild.com/) to build. Since not all systems have
a version of `meson` that is recent enough, we suggest installing it directly
from `pip` with `pip install meson`. If necessary, also install `ninja` with
`pip install ninja`.

If you are building Rizin to create a package for a distribution,
see [doc/PACKAGERS.md][].

## Note about debugging

Unless you are interested in debugging Rizin, it is a good idea to pass the
`--buildtype=release` flag to `meson` for increased performance and to prevent
the buggy `mspdbsrv.exe` process from blocking or breaking the build process
when generating `PDB` files on Windows. See the first table in the
[Running Meson Documentation](https://mesonbuild.com/Running-Meson.html#configuring-the-build-directory) for other build types.

## *NIX systems

### Build system-wide, in `/usr/local`

This is the default configuration, which allows you to install your built
version of Rizin while keeping the version shipped by your distribution in
`/usr` (if present).

```
$ meson --buildtype=release build
$ ninja -C build                # or `meson compile -C build`
$ sudo ninja -C build install   # or `sudo meson install -C build`
```

NOTE: When `--prefix=/usr` is not used, `meson` sets `RPATH` to ensure that
libraries can be found on the system without having to deal with
`LD_LIBRARY_PATH` or `ld` settings. This is done to ensure a simple
out-of-the-box installation process. However, if you do not want this
behavior and you know what you are doing, you can use `-Dlocal=disabled` to
avoid using `RPATH`.

### Build system-wide, in `/usr`

If your system does not already provide Rizin in `/usr/bin`, and you want to
package Rizin for your preferred distribution or simply prefer to have Rizin
with all other system binaries, you can install it system-wide in `/usr`.

```
$ meson --buildtype=release --prefix=/usr build
$ ninja -C build
$ sudo ninja -C build install
```

This type of installation is not recommended if your system already provides
Rizin as a package or if you do not want to interfere with software provided
by your distribution.


### Build user-wide, in `~/.local`

You are not required to install Rizin system-wide; you can make it
available only for your current user. This does not require `sudo` access
(and is a good option if you don't fully trust our build scripts).

```
$ meson --buildtype=release --prefix=~/.local build
$ ninja -C build
$ ninja -C build install
```

The `install` step will install Rizin in `~/.local/bin`, so make sure to add
it to your `PATH` variable (e.g., `export PATH=$PATH:~/.local/bin`).

NOTE: `meson` sets `RPATH` to ensure that libraries can be found on the
system without having to deal with `LD_LIBRARY_PATH` or `ld` settings. This
is done to ensure a simple out-of-the-box installation process. However, if
you do not want this behavior and you know what you are doing, you can still
use `-Dlocal=disabled` to avoid using `RPATH`.

## Windows

The build steps on Windows are the same as on *NIX systems; however, you
will have to run the following commands from the Visual Studio Developer
shell (e.g., search for "x64 Native Tools Command Prompt for VS 2019").
To install Meson on Windows, follow the instructions
[here](https://mesonbuild.com/Getting-meson.html). If you are using PowerShell,
replace `%CD%` with `$((Get-Item .).FullName)`.

```
$ meson --buildtype=release --prefix=%CD%\rizin-install build
$ ninja -C build
$ ninja -C build install
```

You can run Rizin from `.\rizin-install\bin`. If you don't specify any
`--prefix`, `meson` will install Rizin directly in `C:\`.

## Build with ASAN/UBSAN

Use `-Db_sanitize=address,undefined` during the setup phase.

```
$ meson --buildtype=release -Db_sanitize=address,undefined build
```

*Note*: Due to [a bug](https://github.com/google/sanitizers/issues/1716) in ASAN,
binaries built with ASAN may crash or loop endlessly, reporting only
`AddressSanitizer:DEADLYSIGNAL`.
This also affects the Rizin build, because we run an ASAN-compiled binary (`sdb`)
during the build process.
If this binary enters an endless loop of `AddressSanitizer:DEADLYSIGNAL`,
the build will hang and consume all available memory.

To fix this, you need to lower the size of the random offset applied
to VMA base addresses with:

```sh
sudo sysctl vm.mmap_rnd_bits=28
```

## Build fully-static binaries

It may be useful to run Rizin from a single file, which can be copied to
other systems if necessary. On *NIX systems, this adds the `-static` flag
to the linker, while on Windows, it uses `/MT`.

```
$ meson --buildtype=release --default-library=static -Dstatic_runtime=true build
```

## Build and generate coverage report

Use `-Db_coverage=true` during the setup phase.

```
$ meson -Db_coverage=true --buildtype=debug build
```

Run the command for which you need coverage.

```sh
# For example the ARM asm tests
rz-test test/db/asm/arm*
```

Generate an HTML coverage report with `gcovr`.

```bash
# Install `gcovr` via `pip` or another method.
pip install gcovr
mkdir cov_report
cd cov_report
# Generate a coverage report for each directory and file
gcovr -r .. --html-nested coverage.html
```

Open `coverage.html` in your browser and explore.

## Cross-compilation for Android

You can cross-compile Rizin from your main machine to target an Android
device. First download and install the Android NDK from
[https://developer.android.com/ndk](https://developer.android.com/ndk).

You can then use `meson` to cross-compile; however, you must provide a
configuration file that specifies all the necessary information for `meson`
to cross-compile correctly.

You can find an
[example](https://github.com/rizinorg/rizin/blob/dev/.github/meson-android-aarch64.ini)
of such a file in our codebase, but you should adjust it to match your system.

To simplify the deployment and usage of the Rizin tools on your Android
device, we suggest compiling statically and using the *blob* feature. This
will produce a single executable and link all other tools to it, similar to
how BusyBox works.

```
$ meson --buildtype release --default-library static --prefix=/tmp/android-dir -Dblob=true build -Dstatic_runtime=true --cross-file ./cross-compile-conf.ini
$ ninja -C build
$ ninja -C build install
```

At this point, you can find everything under `/tmp/android-dir` and you can copy
the files to your Android device.

## Compile 32-bit Rizin on 64-bit machine

Whenever you want to build Rizin for a different system or architecture than
the one you are using for the build, you are effectively cross-compiling and
must provide a full configuration file to tell `meson` the target machine.

Even when compiling a 32-bit version of Rizin on a 64-bit machine, you
should use a configuration file like the following:

```
[binaries]
c = '/usr/bin/gcc'
cpp = '/usr/bin/g++'
ar = '/usr/bin/gcc-ar'
strip = '/usr/bin/strip'
pkgconfig = '/usr/bin/i686-redhat-linux-gnu-pkg-config'
llvm-config = '/usr/bin/llvm-config-32'

[built-in options]
c_args = ['-m32']
c_link_args = ['-m32']
cpp_args = ['-m32']
cpp_link_args = ['-m32']

[host_machine]
system = 'linux'
cpu_family = 'x86'
cpu = 'i686'
endian = 'little'
```

Alternatively, if your distribution provides specific compiler tools for the
i686 architecture, you can use a configuration similar to this one:

```
[binaries]
c = '/usr/bin/i686-linux-gnu-gcc'
cpp = '/usr/bin/i686-linux-gnu-g++'
ar = '/usr/bin/i686-linux-gnu-gcc-ar'
strip = '/usr/bin/i686-linux-gnu-strip'
pkgconfig = '/usr/bin/i686-linux-gnu-pkg-config'

[host_machine]
system = 'linux'
cpu_family = 'x86'
cpu = 'i686'
endian = 'little'
```

Of course, you may need to adjust some settings depending on your system,
and you should double-check that you have installed all the necessary 32-bit
libraries and tools. Once you have checked everything, you can set up the
build directory with:

```
$ meson build --cross-file ./rizin-i386.ini
```

# Uninstall

If Rizin was installed using `meson`, you can run the following command from
the same build directory where you previously installed it:

```
$ sudo ninja -C uninstall # `sudo` may not be required, depending on how you configured the `build` directory with `meson` the first time
```

Furthermore, if you installed Rizin using a distribution package, use the
corresponding package manager's method to uninstall it.

# Update

Firstly, use `git pull` to update the Rizin codebase to the latest version.

To rebuild Rizin after updating your source code, you can use:
```
$ ninja -C build # or `meson compile -C build`
$ sudo ninja -C build install # or `sudo meson install -C build`. `sudo` may not be required, depending on how you configured the `build` directory with `meson` the first time
```

If you are a developer, it may not be necessary to run the `install` step
(the second step from above) every time you build Rizin. You can use `rizin`
directly from `./build/binrz/rizin/rizin`.

If you encounter issues while rebuilding Rizin, try removing the existing
build directory (e.g., `rm -r ./build`) and cleaning the subproject files
downloaded by `meson` (e.g., `git clean -dxff subprojects/`). Note that
changing a `meson.build` file does *not* guarantee a full rebuild.

[doc/PACKAGERS.md]: https://github.com/rizinorg/rizin/blob/dev/doc/PACKAGERS.md
