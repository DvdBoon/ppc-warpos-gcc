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
`.eh_frame` so the table can be registered at run time.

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
    make all-ld          # expected to fail in gas, see Known issues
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

**`make all-ld` stops in gas, and that is expected.** Three compile errors
against this tree's `fix_new_exp` signature:

    gas/write.c:186: incompatible types when assigning to type
                     'struct _ppc_fix_extra' from type 'int'
    gas/config/tc-ppc.c:4093: too few arguments to function 'fix_new_exp'
    gas/config/tc-ppc.c:4105: too few arguments to function 'fix_new_exp'

Not caused by these patches. The `ppc-*-amigaos*) fmt=elf` line patch 0001 adds
to `gas/configure.tgt` exists so the tree configures; it does not give a working
PowerPC assembler. The failure comes after the subdirectories are configured, so
`bfd` and `ld` build directly afterwards and both complete cleanly. Objects to
be linked come from `ppc-morphos-gcc`, so nothing here assembles anything.

**The `libb32` multilib cannot be built relocatable.** gas rejects baserel32
together with `-mrelocatable`.

**Use `-std=gnu++17`, not `-std=c++17`.** The strict form defines
`__STRICT_ANSI__`, which takes newlib's `__POSIX_VISIBLE` to 0 and removes every
declaration guarded by it. `fileno()` is one — `newlib/include/stdio.h:341` sits
under `#if __POSIX_VISIBLE` at `:337`, and the macro form at `:738` is disabled
by `#if 0`, so that declaration is the only one there is. Measured on one probe:

    (no flag)     __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=gnu++14  __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=gnu++17  __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=c++17    __STRICT_ANSI__=1  __POSIX_VISIBLE=0       error: 'fileno'
                                                             was not declared

`open`, `write`, `close`, `fstat` and `ioctl` do stay visible under
`-std=c++17`, so the breakage surfaces one function at a time rather than as an
obvious wall.

**`-mrelocatable` belongs in the spec, not in `CFLAGS`/`CXXFLAGS`.** The hunk
format cannot express a 16-bit relocation half, so everything has to be built
with it and `ADDR16_HA`/`ADDR16_LO` must come out at zero. The `warpup` spec
ships an empty `*self_spec:` section (line 133 in both the 9.2.0 and 9.3.0
copies); filling it with

    %{!mrelocatable:%{!mno-relocatable:-mrelocatable}}

makes every compile through `--specs=warpup` relocatable by default. Unlike a
flag in `CFLAGS` it cannot be discarded by a configure script, and
`-mno-relocatable` still opts out.

**libstdc++'s `c++config.h` comes out 43 macros thin, cause unestablished.** A
build from these patches produces 135 `_GLIBCXX_*` defines against the stock
header's 171, missing `_GLIBCXX_HAS_GTHREADS`, the long-double math macros,
`ISNAN`, `ISINF`, `FINITE`, `SINCOS*`, `STRTOLD`, `USE_C99` and others. The
stock answers look like the right ones: 33 of those 34 functions are defined in
the installed archives. It appears to cost nothing at run time — a program
exercising what each macro gates compiles with 0 errors, links with 0 undefined
references, and passes all 31 of its blocks on hardware, covering the C99 string
conversions, `std::mutex`, the long-double `<cmath>` overloads, classification
and `strtold`. Not covered: `std::thread` creation, `std::future`,
`std::call_once`.

**C++ programs that touch a `filebuf` need the SDK's `sys/ioctl.h` fixed
first.** `libstdc++-v3/config/io/basic_file_stdio.cc:364` has `showmanyc` call
`ioctl`, which the SDK declares with no `extern "C"` guard, so a C++ translation
unit mangles it to `_Z5ioctlimz` while `libglosswos.a:ioctl.o`, compiled as C,
exports the plain name. The fixed header is `netinclude/sys/ioctl.h` in
DvdBoon/Newlib_WarpOS, commit `5839081`. `-D_GLIBCXX_NO_IOCTL` silences it by
compiling the call out, but WarpOS does have `ioctl`, so that costs
`in_avail()` on pipes and sockets.

**Debug info here is stabs, not DWARF.** Each libgcc member carried a `.stab`
and a 98305-byte `.stabstr`; `strip --strip-debug` followed by `ranlib` took
`libgccwos.a` from 12943298 bytes to 212290. Executables never contain stabs
because the linker script does not collect those sections — their only
strippable content is the `HUNK_SYMBOL` blocks, which `ld -s` removes.
