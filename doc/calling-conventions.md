Calling Convention Profiles
===========================

Rizin uses calling conventions to help in identifying function formal arguments
and return types. It is also used as a guide for basic function prototypes.

Profile grammar
===============

Since the profiles are based on the SDB database, creating one is as simple as
creating a group of `key=value` pairs in a text file and then parsing it into
an SDB data file.

Attribute list
==============

Note that you will substitute `x` for the calling convention name you will use.

`default.cc=x`: Used to set the default calling convention for all functions
in an `RzAnalysis` instance for which this key is set. The string of this
calling convention, `"x"`, will be returned for every call of
`RZ_API const char *rz_analysis_cc_default(RzAnalysis *analysis)`.

`x=cc`: Used to initialize a calling convention (think of it as there is a
calling convention called `x`).

`cc.x.name=x`: This one is a bit awkward; it is used internally to improve
memory usage by reducing memory consumption. You don't need to worry about
it, except that the calling convention profile will probably break if this
one doesn't exist.

`cc.x.arg1=reg`, `cc.x.arg2=reg`: Used to set the *i*th argument of this
calling convention to a register name. Feel free to use whatever register
name you want, as long as it is supported by the target architecture. Ex:
`cc.optlink.arg1=eax` on the x86 architecture.

`cc.x.argn=stack`: Means that all the arguments (or the rest of them, in case
there was an `argi` for any counting number *i*) will be stored on the stack
from left to right. Ex: `cc.cdecl.argn=stack`.

`cc.x.argn=stack_rev`: Same as `cc.x.argn=stack`, except that it means
arguments are passed from right to left. Ex: `cc.stdcall.argn=stack_rev`.

`cc.x.ret=reg`: Used to set where the return value is stored for the given
calling convention.

File Path
=========

In order to integrate the calling convention profile you created with the
Rizin source, a few conventions should be followed:

- Store the unparsed SDB file in `path-to-rizin-source/librz/analysis/d`.
- If you want the SDB to be loaded for a specific architecture, the file name
  should follow this convention: `cc-arch-bits`. For example, to create a
  profile that loads automatically for the x86 architecture with 16 bits,
  call the file `cc-x86-16`.
- In the file `path-to-rizin-source/librz/analysis/d/meson.build`, add an
  entry for `cc-arch-bits` with the desired architecture and bits, and you
  should be ready to go.


