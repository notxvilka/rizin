WinDbg
======

The WinDbg support for Rizin allows you to attach to a VM running Windows
using a named socket file (more IOs will be supported in the future) to
debug a Windows box using the KD interface over a serial port.

Bear in mind that WinDbg support is still a work in progress, and this is
just an initial implementation that will get better in time.

It is also possible to use the remote GDB interface to connect to and
debug Windows kernels without depending on Windows capabilities.

Enable WinDbg support on Windows Vista and higher like this:

    bcdedit /debug on
    bcdedit /dbgsettings serial debugport:1 baudrate:115200

Or, for Windows XP:
    Open `boot.ini` and add `/debug /debugport=COM1 /baudrate:115200`:

    [boot loader]
    timeout=30
    default=multi(0)disk(0)rdisk(0)partition(1)\WINDOWS
    [operating systems]
    multi(0)disk(0)rdisk(0)partition(1)\WINDOWS="Debugging with Cable" /fastdetect /debug /debugport=COM1 /baudrate=57600


Configure the VirtualBox machine like this:

    Preferences -> Serial Ports -> Port 1

    [V] Enable Serial Port
    Port Number: [_COM1_______[v]]
    Port Mode:   [_Host_Pipe__[v]]
                 [v] Create Pipe
    Port/File Path: [_/tmp/winkd.pipe____]

Or just spawn the VM with QEMU like this:

    $ qemu-system-x86_64 -chardev socket,id=serial0,\
           path=/tmp/winkd.pipe,nowait,server \
           -serial chardev:serial0 -hda Windows7-VM.vdi


Rizin will use the `winkd` IO plugin to connect to a socket file created by
VirtualBox or QEMU. Also, we should specify the `winkd` debugger plugin
and `x86-32`. (32- and 64-bit debugging is supported).

    $ rizin -a x86 -b 32 -D winkd winkd:///tmp/winkd.pipe

On Windows, you should run the following line:

    $ rizin -D winkd winkd://\\.\pipe\com_1

At this point, we will get stuck here:

    [0x828997b8]> pd 20
           ;-- eip:
           0x828997b8    cc           int3
           0x828997b9    c20400       ret 4
           0x828997bc    cc           int3
           0x828997bd    90           nop
           0x828997be    c3           ret
           0x828997bf    90           nop

In order to skip that trap, we will need to change `eip` and run `dc` twice:

    dr eip=eip+1
    dc
    dr eip=eip+1
    dc

Now, the Windows VM will be interactive again. We will need to kill Rizin
and attach again to get back control of the kernel.

In addition, the `dp` command can be used to list all processes, and `dpa`
or `dp=` can be used to attach to a process. This will display the base
address of the process in the physical memory layout.
