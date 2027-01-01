# ppc-warpos-gcc

Patches that turn gcc 9.2.0 and binutils 2.46 into a **`ppc-warpos`** cross
toolchain for WarpOS (AmigaOS 3.x on PowerPC).

The result is `ppc-warpos-gcc`, which compiles and links an AmigaOS hunk
executable directly from C or C++ source — **no spec file on the command line,
no `warpcollect`, no `elf2exe2`, no `elf2exe3`.** GNU ld writes the hunk, with
its load-time relocations, straight from gcc's ELF32 PowerPC objects.

Verified on real hardware: a test binary built with nothing but
`ppc-warpos-gcc -O2 -o prog prog.c` ran on an Amiga, printed correct `double`
and `long long` values, and returned its exit code to the shell.

newlib, libgloss and the C library live in
[DvdBoon/Newlib_WarpOS](https://github.com/DvdBoon/Newlib_WarpOS).

## What is here

| | |
|---|---|
| `binutils/0001`–`0015` | adds a `powerpc-amigaos` target to BFD and ld so GNU ld emits hunk executables, two gas fixes, the fix for alignment padding being mistaken for a fixed-VMA link, running constructors and destructors that have a priority, and keeping constructors through `ld -r` and `ld -Ur` |
| `warpos-gthr.patch` | replaces the MorphOS gcc-threads layer with the WarpOS one and fixes fourteen defects in it |
| `warpos-target.patch` | adds the `ppc-warpos` gcc target and the built-in specs that make the spec file unnecessary; also the order of static destructors |
| `warpos-libstdcxx.patch` | `std::filesystem`: `copy_file ()`, `copy ()` and `equivalent ()` ask AmigaDOS whether two names are the same file. Needs `libgloss/samefile.c` from Newlib_WarpOS |
| `warpup-spec-mrelocatable.patch` | for an existing `ppc-morphos` install only — fills the `warpup` spec's empty `*self_spec:` so compiles are `-mrelocatable` by default. Not needed once you build `ppc-warpos-gcc`. |
| `Makefile.targetlibs` | builds, checks and installs the target runtime libraries (`libgccwos.a`, `libstdc++.a`, `libsupc++.a`) from a configured tree — see [3. the target libraries](#3-the-target-libraries) |

## Build

### 1. binutils

Against **binutils 2.46.0**, commit `a50544a9` of bebbo's amiga binutils-gdb —
that tree already carries the Amiga hunk backend (`bfd/amigaos.c`,
`bfd/amigaoslink.c`) these patches extend. The MorphOS SDK's own binutils is
2.33.1 and has no hunk backend, so the series does not apply there.

    git am binutils/*.patch        # in sequence; later patches touch earlier lines

    <srcdir>/configure --target=powerpc-amigaos \
      --disable-werror --disable-nls --enable-plugins
    make all-binutils
    make -C ld

Install under a prefix of their own:

    make -C binutils install-exec-local "program_transform_name=s,^,ppc-warpos-,"
    make -C ld       install-binPROGRAMS "transform=s/^ld-new/ld/;s,^,ppc-warpos-,"

Two traps, both measured. `install-binPROGRAMS` alone silently omits `nm`,
`strip` and `c++filt` — they are built as `nm-new`/`strip-new`/`cxxfilt` and
renamed by `install-exec-local`. And **ld ignores `program_transform_name`**:
its `Makefile` hardcodes the prefix into `transform`, so that is the variable to
override.

`ar` and `ranlib` from this tree are not optional for archives that mix 68k hunk
objects with `elf32-powerpc` ones: the SDK's `ppc-morphos-ar` stores hunk members
but indexes none of their symbols, so ld never opens them.

### 2. gcc

Start from the MorphOS SDK source archive (`sdk-source-*.tar.xz`, directory
`gcc9/`), which ships both inputs:

    tar xf gcc-9.2.0.tar.xz
    cd gcc-9.2.0
    patch -p1    < ../gcc-9-morphos.diff
    patch -p1 -E < ../warpos-gthr.patch
    patch -p1 -E < ../warpos-target.patch
    patch -p1    < ../warpos-libstdcxx.patch

`-E` is required: a unified diff cannot express a rename, so these patches empty
the MorphOS files and create the WarpOS ones. The order matters — four files are
touched by both, and `warpos-target.patch` is cut against the tree with the gthr
patch already applied.

Then configure, with the patched binutils on `PATH`:

    ../gcc-9.2.0/configure --target=ppc-warpos \
      --prefix=/gg --with-sysroot=/gg \
      --libexecdir=/gg/lib --oldincludedir=/gg/include \
      --program-prefix=ppc-warpos- \
      --enable-languages=c,c++,lto --enable-threads=warpos \
      --disable-multilib --disable-shared --disable-bootstrap \
      --with-plugin-ld=no --enable-version-specific-runtime-libs \
      --with-pkgversion=GCC/WarpOS
    make all-gcc
    make install-gcc

gmp, mpfr and mpc come from the **host**: they are linked into `cc1`, which runs
on your PC. The `libgmp.a` shipped in the SDK's `gcc9/libs/` is 32-bit PowerPC —
for building gcc *on* MorphOS — and is not usable here.

### 3. the target libraries

`make all-gcc` builds the compiler only. `libgccwos.a`, `libstdc++.a` and
`libsupc++.a` are target runtime libraries built from the same tree, and
`Makefile.targetlibs` here drives them:

    make -f Makefile.targetlibs build GB=<your build directory>
    make -f Makefile.targetlibs stage
    make -f Makefile.targetlibs verify      # report against what is installed
    make -f Makefile.targetlibs install

Nothing is configured there — the top-level configure above already set these
subdirectories up, and the libstdc++-v3 subdir takes every one of its options
from it, including `CC`/`CXX` pointing at the in-tree `./gcc/xgcc`. Its
`CXXFLAGS` are plain `-g -O2`: **no `-mrelocatable` anywhere**, because
`DRIVER_SELF_SPECS` in the patched driver supplies it, which is why every object
still measures `ADDR16_HA` 0 / `ADDR16_LO` 0.

`stage` strips the stabs — `libstdc++.a` is 35117936 b in the tree and 4457308 b
after — re-indexes, and refuses unless the archive is relocatable (with a
non-zero `ADDR32` control, so a reloc scan that read nothing cannot pass as
clean), carries no `GCC/MorphOS` `.comment`, and still has the member and index
counts it had before stripping. `check-tree` reads the tree's own
`config.status`, so pointing `GB` at a MorphOS-era tree is refused rather than
quietly built from.

`install` deliberately does **not** depend on `verify`: a verify that compares
against the installed archive can only pass when the build already matches it,
which makes replacing a known-bad archive impossible without a bypass.

The build of 28 Dec 2026 has 152, 183 and 64 members, with 302, 6919 and 472
symbols in the index.

## Install

`--prefix=/gg` puts the driver in `/gg/bin` and the target tools where the driver
looks for them, `/gg/ppc-warpos/bin` under bare names (`ld`, `as`, `ar`, …).
Mirror the binutils install into both, as the MorphOS side does:

    /gg/ppc-warpos/bin/ld          what the driver execs
    /gg/bin/ppc-warpos-ld          what you type

`/gg` also needs the WarpOS headers and libraries:

    /gg/ppc-warpos/newlib/include        C and C++ headers
    /gg/ppc-warpos/os-includeppc         AmigaOS + powerpc/ headers
    /gg/ppc-warpos/include               SDL and friends
    /gg/ppc-warpos/netinclude
    /gg/ppc-warpos/gcc-include
    /gg/ppc-warpos/lib                   startupwos.o, end.o, wosstart68k.o,
                                         libgccwos.a, libstdc++.a, libsupc++.a
    /gg/ppc-warpos/newlib/lib            libcwos.a, libglosswos.a, libm.a, …

Do not copy `newlib/include/c++/ppc-morphos` if you have it: it is a stale
duplicate of the target C++ config, and the live one is in
`newlib/include/c++/bits`.

### Coming from a build of before 28 Dec 2026

- **Install the compiler, the three libraries above and
  `newlib/include/c++/bits/gthr-default.h` together.** `std::mutex` and
  `std::condition_variable` are now aligned to 4 bytes.
- **Rebuild C++ code that has one of those in a class together with a member
  smaller than 4 bytes**: the layout of that class changes. A `char` followed by
  a mutex put it at offset 1, now at 4.
- **Static objects are now destructed in the reverse order of their
  construction.** Code that was compiled earlier keeps the old order until it is
  compiled again.

## Use

    ppc-warpos-gcc -O2 -o prog prog.c
    ppc-warpos-g++ -O2 -o prog prog.cc

That is the whole command. The driver's built-in specs supply the include paths,
the library search path, `libgccwos.a`, the startup and end objects, and
`-mrelocatable`; `-mno-relocatable` opts out. `-woslibs` links the SDL and
multimedia libraries as well, and `--sysroot` moves every SDK path along.

Predefined: `__WARPOS__`, `__warpos__`, `__PPC__`, `WARPUP`, `NEWLIB`, and the
`AMIGA` / `_AMIGA` / `amigaos` / `__amigaos__` family.

`-mrelocatable` is not optional. The hunk format has no relocation type for a
16-bit half of an address, so a default PowerPC `lis`/`addi` pair cannot be
expressed and the link fails with `no equivalent for ELF reloc
R_PPC_ADDR16_HA`. `-mrelocatable` routes address loads through `.got2` instead.
Every library you link must be built the same way.

## Known issues

**Use `-std=gnu++17`, not `-std=c++17`.** The strict form defines
`__STRICT_ANSI__`, which takes newlib's `__POSIX_VISIBLE` to 0 and removes every
declaration behind it — `fileno()` among them, with no macro fallback. `open`,
`write`, `close`, `fstat` and `ioctl` stay visible, so the breakage appears one
function at a time.

**`-mbaserel32` and `-mresident32` are refused** — gas cannot assemble them
together with `-mrelocatable`. `-mclib=` only accepts `newlib`.

**`std::this_thread::yield()` does nothing**: libstdc++ leaves it empty here,
because `_GLIBCXX_USE_SCHED_YIELD` is not defined. To wait for another thread,
use a condition variable, or sleep.

**Debug info here is stabs, not DWARF**, so archives are worth stripping with
`--strip-debug` followed by `ranlib`. Use this tree's `strip` and `ranlib`: on an
archive with hunk members the SDK's pair exits 0 and silently drops those members
from the symbol index. The member count is unchanged either way, so compare the
index, not the count. The damage is index-only — re-running this tree's `ranlib`
repairs it.

Executables carry no stabs; for them use `ld -s`, which drops the `HUNK_SYMBOL`
blocks.

**The SDK's `sys/ioctl.h` needs an `extern "C"` guard** or no C++ program
touching a `filebuf` links. The fixed copy is `netinclude/sys/ioctl.h` in
DvdBoon/Newlib_WarpOS.

## Credits

The gcc 16 port of [AmigaPorts](https://github.com/AmigaPorts/gcc) (branch
`amiga16.2`), by Marlon Beijer, started from this one and went further. Several
of its corrections are used here; the headers of `warpos-gthr.patch` and
`warpos-target.patch` name them. The conflict on `SIGF_SINGLE` in the condition
variables is described in
[AmigaPorts/gcc pull request 371](https://github.com/AmigaPorts/gcc/pull/371).

## Reading the linker code

One thing to know when reading the linker code: LoadSeg places each hunk
independently, so a PC-relative reference only survives if both ends sit in the
same hunk.
