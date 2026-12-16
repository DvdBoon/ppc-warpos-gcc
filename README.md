# ppc-warpos-gcc

WarpOS (AmigaOS 3.x / PowerPC) patches for the `ppc-morphos` gcc 9.2.0
toolchain.

## What it is for

**`binutils/` — the hunk linker, plus two gas fixes.** The gcc side alone does
not produce an AmigaOS executable. These eleven patches add a `powerpc-amigaos`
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

The last two are in gas rather than ld. The tenth makes the amiga baserel fix
data opt-in per target, so a target whose `tc_fix_data` is a struct — powerpc
among ten — compiles. Counted from `gas/config/*.h` in that tree: **20** headers define
`TC_FIX_TYPE`, three as a scalar (`tc-arm.h:113` `int`, `tc-m68k.h:116` `char`,
`tc-sparc.h:141` `valueT`), seven as a pointer, and **ten as a struct by
value** — aarch64, ppc, alpha, spu, ia64, csky and riscv spell `struct` out,
while `tc-xtensa.h:356` and `tc-tic6x.h:150` name typedefs of structs and
`tc-ns32k.h:90` defines an anonymous one inline. Patch `0010`'s commit message
carries the same census; it previously said "nine ... and the rest pointers",
which was off by one. After the patch, `TC_FIX_DATA_BASEREL` has exactly two
sites in the tree — `tc-m68k.h` defines it and `write.c:186` tests it — so no
target other than m68k opts in.

**The eleventh restores `.align` to log2.** bebbo's `c109b0dd` changed
`gas/read.c`'s pseudo-op table from upstream's `{"align", s_align_ptwo, 0}` to
`{"align", s_align_bytes, 0}`, making the operand a byte count for every target
in the tree. gcc emits the ELF convention, so a compile dies on the `.align 3`
it writes for `.rodata.cst8` — `Error: alignment not a power of 2`, which 3
indeed is not when read as bytes. Worse than the visible error, every value that
*does* assemble comes out silently under-aligned. Measured as the resulting
section alignment from identical input, before the patch:

    .align   this gas    stock ppc-morphos as 2.33.1
      2          2                 4
      3        FAIL                8
      4          4                16
      8          8               256

gcc's `.align 2` for `.text` means 4-byte alignment and was getting 2, on a
target whose instructions must sit on 4. After the patch all four agree with the
stock assembler. Reverted globally rather than per target because this tree is
configured `--target=powerpc-amigaos` only, so no m68k assembler is built from it
and whatever the byte semantics were wanted for there is unaffected. `.balign`
keeps byte semantics and `.p2align` keeps log2; neither is touched.

One thing to know when reading that code: LoadSeg places each hunk
independently, so a PC-relative reference only survives if both ends sit in the
same hunk.

**`warpos-gthr.patch` — the WarpOS gcc-threads layer, renamed and fixed.** This
replaces the MorphOS gcc-threads files with the WarpOS ones and fixes four
defects in them. It is cut against the **MorphOS original**, so it applies to a
tree built from published sources alone — `gcc-9.2.0.tar.xz` plus
`gcc-9-morphos.diff`, both from the MorphOS SDK source archive.

The WarpOS files are a different implementation, not a thinner one: they define
`__gthread_*` directly, where the MorphOS originals go through a
`__gthr_morphos_*` indirection layer and also carry a `dprintf` debug layer and
an embedded `#if TESTME` self-test. Code lines 664 against 1660. The two share
so little that the patch does not try to diff them line by line: it empties the
MorphOS files and writes the WarpOS ones whole, which is why it is larger than
the files it produces.

The patch also carries **`gthr-amigaos-asserts.h`**, which `gthr-warpos.c:78`
includes and `gcc-9-morphos.diff` does not provide — without it the build fails
on a missing header.

**These four are fixed by this patch, not open against it.** They are what the
upstream WarpOS files did wrong; the shipped `gthr-warpos.c` and `.h` carry the
repairs, and all four were verified on real hardware on 29 November 2026.

1. `__gthread_mutex_timedlock`, `__gthread_recursive_mutex_timedlock` and
   `__gthread_cond_wait_recursive` were declared and never defined, so a C++
   program using `std::timed_mutex` or `std::recursive_timed_mutex` failed to
   link. Now defined, at `gthr-warpos.c:518` and below.
2. `__gthread_mutex_trylock` did not increment the counter that
   `__gthread_mutex_unlock` always decrements. `acquired` is a `uint8_t`, so one
   trylock+unlock left it at 255 and the mutex became permanently unlockable.
   Now increments, at `:417`.
3. The timed functions treated libstdc++'s absolute deadline as a relative
   interval, `__gthread_cond_timedwait` included. Now go through a
   `__gthread_wait_usec()` helper that subtracts `gettimeofday` from the
   deadline; a related drift, where the poll loop subtracted its intended sleep
   rather than the time actually spent, is fixed with it.
4. `__gthread_entry` ran the thread-specific destructor loop without checking
   that `keystore` exists — address 0 whenever the program created no TLS key,
   measured as a Data Storage exception with DAR 0000002C. Now guarded, at
   `:641`.

Nothing is known open against the gthr layer. The patch header carries the full
diagnosis, the file and line references and the hardware results.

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

The resulting `ld-new` reports, from two different invocations:

    ld-new --help   supported targets: amiga a.out-amiga elf32-powerpc
                                       elf32-little elf32-big srec ...
    ld-new -V       Supported emulations:
                     amiga

`-V` prints the emulations only; the target list is in `--help`.

### Installing them under their own prefix

The build tree names them `nm-new`, `strip-new`, `cxxfilt` and `ld/ld-new`,
which is awkward to refer to and easy to confuse with the MorphOS SDK's
`ppc-morphos-*` set. Install them with a prefix of their own:

    make -C binutils install-exec-local "program_transform_name=s,^,ppc-warpos-,"
    make -C ld       install-binPROGRAMS "transform=s/^ld-new/ld/;s,^,ppc-warpos-,"

Two traps, both measured. **`install-binPROGRAMS` alone silently omits `nm`,
`strip` and `c++filt`** — those are built as `nm-new`/`strip-new`/`cxxfilt` and
renamed by a separate rule, `binutils/Makefile`'s `install-exec-local`, which
`install-binPROGRAMS` is a prerequisite of. And **ld ignores
`program_transform_name`**: its `Makefile` sets
`transform = s/^ld-new$$/$(installed_linker)/;s&^&<prefix>-&` with the prefix
hardcoded into `transform` itself, so that variable is the one to override.

Each installed binary is byte-identical to the build-tree one, so this is a
rename and not a second build.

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
the installed libSDL.a, re-measured 5 Dec 2026: **438** armap entries after the
SDK's `ranlib` against **441** after this one, the three missing entries being
exactly `InputHandler`, `GetMessages68k` and `Wait68k`. (An earlier revision of
this file said 425 against 428; that was an older build of the archive, and the
difference has always been the same three symbols.) With this `ar` and `ranlib`,
`objdump -f` on the archive reports 3 "file format amiga" members plus **59**
`elf32-powerpc`, 62 in total, and a client links it with a plain `-l` switch.

### The gthr patch

Prepare the base exactly as the MorphOS SDK does, then apply:

    tar xf gcc-9.2.0.tar.xz
    cd gcc-9.2.0
    patch -p1 < ../gcc-9-morphos.diff
    patch -p1 -E < ../warpos-gthr.patch

Both inputs for the base ship in the MorphOS SDK source archive
(`sdk-source-*.tar.xz`, directory `gcc9/`). After that first patch the two files
the second one replaces are:

    libgcc/config/rs6000/gthr-morphos.c   62007 b
        sha256 ff5d833bb219bed2971bce1df9a58412412536522c583e14760701d60b8e2de4
    libgcc/config/rs6000/gthr-morphos.h   10848 b
        sha256 c0a596f1ea24a249172d9eab88d23f298d26c4d5779aba2d7596171956ee9644

**`-E` is required.** A unified diff cannot express a rename, so the three
MorphOS files are emptied and the WarpOS ones created; `-E` makes `patch` remove
the emptied files instead of leaving them at zero bytes.

Verified by applying it to a clean copy of that base: `patch` exit 0, no fuzz,
no `.orig` or `.rej`, the three MorphOS files gone, and all four produced files
**byte-identical** to the tree they were generated from —

    gthr-warpos.c            25157 b  80aac425a630cec7…320d02
    gthr-warpos.h             8158 b  d4c87899d418991d…f4a07
    t-gthr-warpos               47 b  7317ea246f534d66…3192ab
    gthr-amigaos-asserts.h     730 b  07a27a9e8f6a4df1…837456

Keep the MorphOS originals beside them under some suffix before editing. A
comparison run against a name that does not exist greps two empty files and
reports "nothing missing", which is worse than no comparison at all.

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

**Debug info here is stabs, not DWARF**, so archives are worth stripping with
`--strip-debug` followed by `ranlib`. **Use this tree's `strip` and `ranlib`, not
the MorphOS SDK's, and check the index afterwards.** On an archive with hunk
members the SDK's pair does not fail — it **exits 0 and drops those members from
the symbol index**, and the SDK's `ranlib` does it with no message at all.
Measured on the installed libSDL.a: 441 index entries before, **438** after
`ppc-morphos-strip --strip-debug`, the three lost being the 68k symbols; same
result from `ppc-morphos-ranlib`. The member count still reads 62 either way, so
**member count proves nothing** — compare the index. The damage is index-only:
the hunk member itself comes out byte-identical, so re-running this tree's
`ranlib` repairs an archive already spoiled that way.

Executables carry no stabs — the linker script does not collect those sections —
so for them use `ld -s`, which drops the `HUNK_SYMBOL` blocks.

## Two things a fresh install needs, both already done here

**Fill the `warpup` spec's `*self_spec:`.** The hunk format cannot express a
16-bit relocation half, so everything has to be built with `-mrelocatable` and
`ADDR16_HA`/`ADDR16_LO` must come out at zero. The spec ships that section
empty; the installed 9.2.0 copy now carries, at `:133-134`,

    *self_spec:
    %{!mrelocatable:%{!mno-relocatable:-mrelocatable}}

so every compile through `--specs=warpup` is relocatable by default. Unlike a
flag in `CFLAGS` it cannot be discarded by a configure script — libstdc++'s
`linkage.m4:359` assigns over `CXXFLAGS` — and `-mno-relocatable` still opts
out. `warpup-spec-mrelocatable.patch` carries it; the single hunk fits any
version directory, since such copies differ only in the version string on
line 71:

    patch -p0 -d /gg/lib/gcc-lib/ppc-morphos/9.2.0 < warpup-spec-mrelocatable.patch

**The SDK's `sys/ioctl.h` needs an `extern "C"` guard**, or no C++ program
touching a `filebuf` links. That header is not in this repo: the fixed copy is
`netinclude/sys/ioctl.h` in DvdBoon/Newlib_WarpOS, commit `5839081`, and it is
the one installed here.
