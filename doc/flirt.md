FLIRT
=====

At the time of writing, Rizin supports loading and finding FLIRT
patterns. These files can be generated with the FLIRT tools from IDA.
Rizin does not yet support creating those files. However, it supports
its own signature format, which can be used to generate and find
signatures.

This document will focus on FLIRT, not the native Rizin 'Zignatures'.

You need the FLIRT tools/IDA utilities. These tools are closed-source
and proprietary, so you should not distribute them. It is probably not
possible to redistribute the `.pat` or `.sig` files. It doesn't seem to
have watermarks. However, it's a bit unclear what license the generated
file should have. The files should be free of copyrighted material (the
original library bytes). That said, there's a paragraph in
[IDA F.L.I.R.T. Technology: In-Depth](https://www.hex-rays.com/products/ida/tech/flirt/in_depth.shtml)


Create the `.pat` file
---------------------

	cd flair/bin/linux
	./pelf -p64 /usr/lib/x86_64-linux-gnu/libc.a libc.pat

Create the `.sig` file (possible collisions):
--------------------------------------------

	./sigmake -n <libname> libc.pat libc.sig

There's little chance that `libc.sig` will be compatible across systems and
`libc` versions. If `libc.exc` exists, you need to resolve some function
conflicts. Prepend a `+` on the lines you're sure you want to keep (see
the end of `flair/sigmake.txt`). Then, redo the `sigmake` command. The
`.sig` file is now ready to be used with Rizin.

Using it with Rizin:
--------------------

    rizin -c 'zF libc.sig' staticbin

References:
-----------

* flair/sigmake.txt
* flair/pat.txt

