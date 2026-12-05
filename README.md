# ppc-warpos-gcc

WarpOS (AmigaOS 3.x / PowerPC) patches for the `ppc-morphos` gcc 9.2.0
toolchain.

## What it is for

**`binutils/` — the hunk linker, plus one gas fix.** The gcc side alone does
not produce an AmigaOS executable. These ten patches add a `powerpc-amigaos`
target to BFD and ld, so GNU ld writes a hunk executable carrying its own
load-time relocations directly from gcc's ELF32 PowerPC objects — no
`elf2exe2`, no `elf2exe3`.

They are against **binutils 2.46.0**, specifically commit `a50544a9` of bebbo's
amiga binutils-gdb, because that tree already carries the Amiga hunk backend
(`bfd/amigaos.c`, `bfd/amigaoslink.c`) these patches extend. The MorphOS SDK's
own binutils is 2.33.1 and has no hunk backend, so the series does not apply
there.

What they do, in order: add the target and route ELF inputs through the amiga
backend; fail the link on a relocation the hunk format cannot express; apply
PPC branch relocations as `H_PC26`; stop the backend claiming `SEC_MERGE`
support it cannot honour; align the `.init`/`.fini`/`.ctors`/`.dtors` lists;
keep `.sdata.DW.ref.*` in the code hunk with `.eh_frame`; zero `.eh_frame`
relocations naming a comdat member the ELF reader discarded as a duplicate;
treat a weak undefined symbol as zero; and mark the start and end of the
collected `.eh_frame` so the table can be registered at run time.

The tenth is in gas rather than ld: it makes the amiga baserel fix data opt-in
per target, so a target whose `tc_fix_data` is a struct — powerpc among nine —
compiles.

One thing to know when reading that code: LoadSeg places each hunk
independently, so a PC-relative reference only survives if both ends sit in the
same hunk.

**`warpos-gthr-rename.patch` — gthr-morphos.\* becomes gthr-warpos.\*.** The two
files have always been the **WarpOS** implementation, not the MorphOS one; they
define `__gthread_*` directly while the MorphOS originals go through a
`__gthr_morphos_*` indirection layer. Only the name was inherited, and a search
for "morphos" across both files found exactly one occurrence — the `#include` on
line 8. Apply this one first; its header gives the three `mv` commands a unified
diff cannot express.

**`warpos-gthr-fixes.patch` — four defects in gcc-threads.** In
`libgcc/config/rs6000/gthr-warpos.c` and `.h`:

1. `__gthread_mutex_timedlock`, `__gthread_recursive_mutex_timedlock` and
   `__gthread_cond_wait_recursive` are declared and never defined.
2. `__gthread_mutex_trylock` does not increment the counter that
   `__gthread_mutex_unlock` always decrements.
3. The timed functions treat libstdc++'s absolute deadline as a relative
   interval, `__gthread_cond_timedwait` included.
4. `__gthread_entry` runs the thread-specific destructor loop without checking
   that `keystore` exists.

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
    make all-binutils    # bfd, gas, ar, ranlib, nm-new, objdump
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

### The gthr patches

From the top of a patched gcc-9.2.0 tree, rename first, then fix:

    cd libgcc/config/rs6000
    mv gthr-morphos.c gthr-warpos.c
    mv gthr-morphos.h gthr-warpos.h
    mv t-gthr-morphos t-gthr-warpos
    cd -
    patch -p1 < warpos-gthr-rename.patch
    patch -p1 < warpos-gthr-fixes.patch

Verified on the pristine tree from `gcc9.tar.gz`: the rename patch touches 6
files, the fixes patch 2, and all seven resulting files come out
**byte-identical** to the working tree they were generated from, with no
`.orig` or `.rej` left behind.

Keep the MorphOS originals beside them under some suffix before editing —
here `gthr-morphos.c.mos-backup` and `gthr-morphos.h.mos-backup`. A comparison
run against a name that does not exist greps two empty files and reports
"nothing missing", which is worse than no comparison at all.

**After any rename, delete the build directory's `gthr-default.h`.** libgcc's
rule is `gthr-default.h: $(srcdir)/$(thread_header)` with `-$(LN_S) $< $@`, and
the leading `-` makes make ignore a failure — a symlink from an earlier build is
left pointing at a file that no longer exists and the build fails further down
for reasons that look unrelated. Delete the stale `gthr-<old>.o` and `.dep` too.

libstdc++'s configure regenerates `bits/gthr-default.h` from
`libgcc/config/rs6000/gthr-warpos.h`, so a libstdc++ build picks the patches up
automatically.

The `--enable-threads=morphos` case label is left alone on purpose: it is a
configure-time choice baked into the installed compiler, so renaming it would
force a gcc reconfigure and a full libgcc and libstdc++ rebuild for no
functional gain.

## Known issues

**The `libb32` multilib cannot be built relocatable.** gas rejects baserel32
together with `-mrelocatable`.

**Use `-std=gnu++17`, not `-std=c++17`.** The strict form defines
`__STRICT_ANSI__`, which takes newlib's `__POSIX_VISIBLE` to 0 and removes every
declaration guarded by it — `fileno()` among them, and it has no macro fallback
(`newlib/include/stdio.h:341`, guarded at `:337`; the macro at `:738` is behind
`#if 0`). `open`, `write`, `close`, `fstat` and `ioctl` stay visible, so the
breakage appears one function at a time rather than as an obvious wall. The
`gnu++` variants are unaffected.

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
flag in `CFLAGS` it cannot be discarded by a configure script — libstdc++'s
assigns over `CXXFLAGS` — and `-mno-relocatable` still opts out.
`warpup-spec-mrelocatable.patch` carries it; one hunk covers every version
directory, since the copies differ only in the version string:

    patch -p0 -d /gg/lib/gcc-lib/ppc-morphos/9.2.0 < warpup-spec-mrelocatable.patch

**The SDK's `sys/ioctl.h` needs an `extern "C"` guard**, or no C++ program
touching a `filebuf` links. That header is not in this repo: the fixed copy is
`netinclude/sys/ioctl.h` in DvdBoon/Newlib_WarpOS, commit `5839081`, and it is
the one installed here.
