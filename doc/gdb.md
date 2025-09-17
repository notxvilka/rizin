Connecting Rizin with GDB
=========================

Running `gdbserver`
-------------------

    $ gdbserver :2345 /bin/ls
    (gdb) target remote localhost:2345

Connecting from Rizin
---------------------

    $ rizin -D gdb gdb://127.0.0.1:2345


Supported implementations
=========================
Rizin has support for connecting to remote GDB instances:

                x86-32   x86-64   arm    arm64   sh
    Wine-GDB      x        x       -      -      -
    QEMU          x        x       ?      x      -
    `gdbserver`   x        x       ?      ?      ?

    x = supported
    ? = untested
    - = not supported

Supported Commands
------------------

- read/write memory

  Writing or reading memory is implemented through the `m`/`M` packets.

- read registers

  Reading registers is currently implemented through the `<g>` packet of the
  GDB protocol. It returns the entire register profile at once.

- write registers

  There are two ways of writing registers. The first one is through the `P`
  packet. It works like this: `P<register_index>=<register_value>`
  The second one is the `G` packet, which writes the entire register profile
  at once. The implementation first tries to use the newer `P` packet, and
  if it receives a `$00#` packet (which indicates 'not implemented'), it
  tries to write through the `G` packet.

- stepping (but this is still the soft-step mode, and for an unknown reason,
  it still does not call the `gdb_write_register` function)

Supported Packets:

- `g`: Reads the entire register profile at once
- `G`: Writes the entire register profile at once
- `m`: Reads memory
- `M`: Writes memory
- `vCont,v`: Continues execution of the binary
- `P`: Writes one register

TODO
----

- Implement `gdbserver` to allow other apps to use the Rizin debugger.
- Fix the use of the GDB internal stepping version.
- Fix soft-step, so that it finally recovers correctly (it just has to reset
  `eip`/`rip`).
- Add breakpoints (should be an easy addition of the function, because it's
  already implemented in the GDB library).

