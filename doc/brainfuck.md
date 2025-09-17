Brainfuck Support for Rizin
===========================

Plugins for Brainfuck:
  - `asm.bf` - Brainfuck assembler and disassembler
  - `debug.bf` - Debugger using `bfvm`
  - `analysis.bf` - Code analysis for Brainfuck
  - `bp.bf` - Breakpoint support (experimental)

To debug a Brainfuck program:

    rizin -D bf bfdbg:///tmp/bf

    > dc    # continue
    > x@scr # show screen buffer contents

The debugger creates virtual sections for code, data, screen, and input.

TODO
----
- Add support for comments; ignore invalid instructions as nops.
- Enhance I/O and debugger plugins to generate sections and set architecture
  options.

Hello World
===========

```
>+++++++++[<++++++++>-]<.>+++++++[<++++>-]<+.+++++++..+++.[-]
>++++++++[<++++>-] <.>+++++++++++[<++++++++>-]<-.--------.+++
.------.--------.[-]>++++++++[<++++>- ]<+.[-]++++++++++.
```

```
$ cat << EOF
>+++++++++[<++++++++>-]<.>+++++++[<++++>-]<+.+++++++..+++.[-]>++++++++[<++++>-] <.>+++++++++++[<++++++++>-]<-.--------.+++.------.--------.[-]>++++++++[<++++>- ]<+.[-]++++++++++.
EOF
```
