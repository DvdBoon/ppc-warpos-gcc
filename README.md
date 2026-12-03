# ppc-warpos-gcc

WarpOS (AmigaOS 3.x / PowerPC) patches for the `ppc-morphos` gcc 9.2.0
toolchain.

## What it is for

**`binutils/` — the hunk linker.** The gcc side alone does not produce an
AmigaOS executable. These ten patches add a `powerpc-amigaos` target to BFD and
ld, so GNU ld writes a hunk executable carrying its own load-time relocations
directly from gcc's ELF32 PowerPC objects — no `elf2exe2`, no `elf2exe3`.

They are against **binutils 2.46.0**, specifically commit `a50544a9` of bebbo's
amiga binutils-gdb, because that tree already carries the Amiga hunk backend
(`bfd/amigaos.c`, `bfd/amigaoslink.c`) these patches extend. The MorphOS SDK's
own binutils is 2.33.1 and has no hunk backend, so the series does not apply
there.

What they do, in order: add the target and route ELF inputs through the amiga
backend; enable the backend's debug output; make an inexpressible relocation
fail the link instead of silently writing a bad file; apply PPC branch
relocations as `H_PC26`; stop the backend claiming `SEC_MERGE` support, which
had been dropping every string literal from the output; align the
`.init`/`.fini`/`.ctors`/`.dtors` lists; keep `.sdata.DW.ref.*` in the code hunk
with `.eh_frame`; zero `.eh_frame` relocations naming a comdat member the ELF
reader discarded as a duplicate, which is what ELF itself does; treat a weak
undefined symbol as zero rather than failing the link, as the a.out applier in
the same file always has; and mark the start and end of the collected
`.eh_frame` so the table can be registered at run time.  The tenth is in gas
rather than ld: the same tree stores a baserel flag into every target's
`tc_fix_data`, which only compiles where that field is scalar -- it is a struct
for powerpc and eight other targets -- so gas could not be built at all.

One thing to know when reading that code: LoadSeg places each hunk
independently, so a PC-relative reference only survives if both ends sit in the
same hunk.

**`warpos-gthr-fixes.patch` — four defects in gcc-threads.** In
`libgcc/config/rs6000/gthr-morphos.c` and `.h`, which despite their names are
the **WarpOS** implementation, not the MorphOS one:

1. `__gthread_mutex_timedlock`, `__gthread_recursive_mutex_timedlock` and
   `__gthread_cond_wait_recursive` were declared and never defined.
2. `__gthread_mutex_trylock` did not increment the counter that
   `__gthread_mutex_unlock` always decrements.
3. The timed functions treated libstdc++'s absolute deadline as a relative
   interval. `__gthread_cond_timedwait` had the same defect.
4. `__gthread_entry` ran the thread-specific destructor loop without checking
   that `keystore` had been created.

The patch header carries the diagnosis, the file and line references and the
hardware results.

**Not here.** newlib, libgloss and the C library builds live in
[DvdBoon/Newlib_WarpOS](https://github.com/DvdBoon/Newlib_WarpOS), which has
`Makefile.libgloss` and `Makefile.libc` plus every build and install script.

## How to build it

### The hunk linker

    git am binutils/*.patch

    <srcdir>/configure --target=powerpc-amigaos \
      --disable-werror --disable-nls --enable-plugins
    make all-binutils    # gas, ar, ranlib, nm-new, objdump
    make -C bfd
    make -C ld           # produces ld/ld-new

The patches must go on in sequence — `git apply` of all ten at once fails,
since later ones touch lines earlier ones changed.

The resulting `ld-new` reports:

    supported targets: amiga a.out-amiga elf32-powerpc elf32-little elf32-big ...
    supported emulations: amiga

Verified end to end: a fresh clone, `git am` of the series onto stock
`a50544a9`, then the sequence above, produces an `ld-new` that links a WarpOS
hello-world byte-identical to the executable tested on real hardware.

### ar and ranlib — needed for mixed 68k/PPC archives

`make all-binutils` also produces `ar`, `ranlib`, `nm-new` and `objdump` linked
against this `bfd`, and for some work they are not optional. They need no patch
of their own; they simply have to come from this tree rather than from the
MorphOS SDK.

The case that forced it: a library whose 68k parts must stay 68k code (an
input.device handler, Run68K callees) has 68k hunk objects alongside
`elf32-powerpc` ones. `ld-new` links such a mixture when the hunk objects are
compiled `-fno-leading-underscore`, so their symbols match what the PPC side
references. But the SDK's `ppc-morphos-ar` has no Amiga BFD backend: it stores
the hunk members happily and then indexes none of their symbols, so `ld` never
opens them and every symbol they define comes out undefined. Measured on
libSDL: 425 armap entries with the SDK's `ar` against 428 with this one, the
three missing entries being exactly the 68k symbols. With this `ar` and
`ranlib`, `objdump -f` on the archive reports 3 "file format amiga" members
plus 57 `elf32-powerpc`, and a client links it with a plain `-l` switch.

### The gthr patch

From the top of a patched gcc-9.2.0 tree:

    patch -p1 < warpos-gthr-fixes.patch

Keep the MorphOS originals beside them under some suffix before editing: a
comparison run against a name that does not exist greps two empty files and
reports "nothing missing", which is worse than no comparison at all.

libstdc++'s configure regenerates `bits/gthr-default.h` from
`libgcc/config/rs6000/gthr-morphos.h`, so a libstdc++ build picks the patch up
automatically.

## Known issues

**`make all-binutils` used to stop in gas; patch 0010 fixes that.** Before it,
three compile errors against this tree's `fix_new_exp` signature:

    gas/write.c:186: incompatible types when assigning to type
                     'struct _ppc_fix_extra' from type 'int'
    gas/config/tc-ppc.c:4093: too few arguments to function 'fix_new_exp'
    gas/config/tc-ppc.c:4105: too few arguments to function 'fix_new_exp'

With 0010 applied, `make all-binutils` completes and `gas/as-new` assembles a
trivial PowerPC input to an ELF object. Only that much is tested: nothing in
this toolchain assembles anything in normal use, because objects come from
`ppc-morphos-gcc`, which uses the SDK's own assembler.

**The `libb32` multilib cannot be built relocatable.** gas rejects baserel32
together with `-mrelocatable`.

**Use `-std=gnu++17`, not `-std=c++17`.** The strict form defines
`__STRICT_ANSI__`, which takes newlib's `__POSIX_VISIBLE` to 0 and removes every
declaration guarded by it — `fileno()` among them, and it has no macro fallback
(`newlib/include/stdio.h:341`, guarded at `:337`; the macro at `:738` is behind
`#if 0`). `open`, `write`, `close`, `fstat` and `ioctl` stay visible, so the
breakage appears one function at a time rather than as an obvious wall. The
`gnu++` variants are unaffected.

**libstdc++'s `c++config.h` comes out 43 macros thin, cause unestablished.** A
build from these patches defines 135 `_GLIBCXX_*` against the stock header's
171, missing `_GLIBCXX_HAS_GTHREADS`, the long-double math macros, `ISNAN`,
`ISINF`, `FINITE`, `SINCOS*`, `STRTOLD` and `USE_C99` among others. The stock
answers are the correct ones for this target. No run-time effect has shown up:
a program exercising what each missing macro gates builds and runs, covering the
C99 string conversions, `std::mutex`, the long-double `<cmath>` overloads,
classification and `strtold`. `std::thread`, `std::future` and `std::call_once`
are untested.

**Debug info here is stabs, not DWARF**, so strip archives with
`strip --strip-debug` followed by `ranlib`. Executables carry no stabs — the
linker script does not collect those sections — so for them use `ld -s`, which
drops the `HUNK_SYMBOL` blocks.

## Two things a fresh install needs, both already done here

**Fill the `warpup` spec's `*self_spec:`.** The hunk format cannot express a
16-bit relocation half, so everything has to be built with `-mrelocatable` and
`ADDR16_HA`/`ADDR16_LO` must come out at zero. The spec ships that section
empty; both the 9.2.0 and 9.3.0 copies here now carry, at `:133-134`,

    *self_spec:
    %{!mrelocatable:%{!mno-relocatable:-mrelocatable}}

so every compile through `--specs=warpup` is relocatable by default. Unlike a
flag in `CFLAGS` it cannot be discarded by a configure script, and
`-mno-relocatable` still opts out. `warpup-spec-mrelocatable.patch` carries it;
one hunk covers every version directory, since the copies differ only in the
version string:

    patch -p0 -d /gg/lib/gcc-lib/ppc-morphos/9.2.0 < warpup-spec-mrelocatable.patch

**Fix the SDK's `sys/ioctl.h`.** `libstdc++-v3/config/io/basic_file_stdio.cc:364`
has `showmanyc` call `ioctl`, which the SDK declared with no `extern "C"` guard,
so a C++ translation unit mangled it to `_Z5ioctlimz` while
`libglosswos.a:ioctl.o`, compiled as C, exports the plain name — no C++ program
touching a `filebuf` would link. The fixed header is `netinclude/sys/ioctl.h` in
DvdBoon/Newlib_WarpOS, commit `5839081`, and it is the one installed here.
`-D_GLIBCXX_NO_IOCTL` would silence the problem by compiling the call out, but
WarpOS has `ioctl`, so that costs `in_avail()` on pipes and sockets.
