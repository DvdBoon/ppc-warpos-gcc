# ppc-warpos-gcc

WarpOS (AmigaOS 3.x / PowerPC) fixes for the `ppc-morphos` gcc 9.2.0 toolchain.

## warpos-gthr-fixes.patch

Four defects in `libgcc/config/rs6000/gthr-morphos.c` and `.h` — which despite
their names are the **WarpOS** gcc-threads implementation, not the MorphOS one.
Keep the MorphOS originals beside them under some suffix before editing; a
comparison run against a name that does not exist greps two empty files and
reports "nothing missing", which is worse than no comparison at all.

Apply from the top of a patched gcc-9.2.0 tree:

    patch -p1 < warpos-gthr-fixes.patch

The patch header carries the reasoning, the file and line references behind
each diagnosis, and the hardware results. In short:

1. `__gthread_mutex_timedlock`, `__gthread_recursive_mutex_timedlock` and
   `__gthread_cond_wait_recursive` were declared and never defined.
2. `__gthread_mutex_trylock` did not increment the counter that
   `__gthread_mutex_unlock` always decrements.
3. The timed functions treated libstdc++'s absolute deadline as a relative
   interval. `__gthread_cond_timedwait` had the same defect.
4. `__gthread_entry` ran the thread-specific destructor loop without checking
   that `keystore` had been created.

**Completeness, checked against both the MorphOS original and gcc9's own use.**
Of the 11 `__GTHREAD*` macros in the original, 0 are absent from the WarpOS
header, which adds one, `__GTHREAD_TIMEDLOCK_SLICE`. Of its 38 `__gthread_*`
names, 3 are absent — `__gthread_mutex_init_function`,
`__gthread_recursive_mutex_init_function` and `__gthread_cond_init_function` —
and that is a difference in form, not a gap. The MorphOS header makes the macro
*name* a function (`:94`, `:99`, `:135`, defined at `:221`, `:274`, `:331`),
while the WarpOS header uses a function-like macro (`:54`, `:56`, `:59`)
forwarding to the existing `__gthread_mutex_init`,
`__gthread_recursive_mutex_init` and `__gthread_cond_init`. Every gcc9 call site
passes an argument, so either form satisfies it — `std_mutex.h:72`,
`concurrence.h:132`/`:187`/`:265`, `std/mutex:83`,
`condition_variable.cc:39`, `mt_allocator.cc:606`/`:800`,
`ext/rope:472`/`:620` — and `libgcc/gthr.h:53-57` states the contract as a
callable taking a `__gthread_mutex_t *`.

A sweep of all of libgcc will also report `__gthread_active*`, `__gthread_key`
and `__gthread_trigger` as missing. They come from `gthr-posix.h`,
`gthr-single.h` and `emutls.c`, with 0 references in libstdc++'s `include/` or
`src/`; `__gthread_active_p` is present at `gthr-morphos.h:243`.

**The WarpOS `.c` is a third the size of the MorphOS one and implements more.**
664 code lines against 1660, with comments identical at 142. The original
carries an embedded self-test behind `#if TESTME` at line 2046 running to the
file's end at 2230 (`dprintf`, `func`, `destructor`, `func2`, `oncefunc`,
`int main(void)`); a debug layer calling `dprintf` 39 times against 0; and a
forwarding layer — its header defines 30 `__gthread_*` functions and calls
`__gthr_morphos_*` on 63 lines, with its `.c` defining exactly those 30 bodies
and no `__gthread_*` at all. The WarpOS `.c` defines **33** functions, all
`__gthread_*`, with no separate layer.

One practical note for anyone comparing them: the two files use different
layouts, `void name (` on one line against the return type on the previous
line, so a single function-counting regex reads one of them as zero.

## warpos-libgloss-pathconf.patch

Against newlib 3.2.0. Adds `libgloss/warpos/pathconf.c` and lists it in that
directory's `Makefile.in`:

    patch -p1 < warpos-libgloss-pathconf.patch

newlib ships `pathconf()` only under `libc/sys/linux` and `libc/sys/sysvi386`,
so this target had none and libstdc++'s `std::filesystem` left it undefined at
link time — the reference comes from libstdc++'s own `fs_ops.o`, not from user
code. Two limits are answered, each from something citable: `_PC_PATH_MAX`
returns `PATH_MAX`, and `_PC_NAME_MAX` returns 107 after
`char fib_FileName[108]` in `dos/dos.h`. Everything else in the range
`sys/unistd.h` defines returns -1 with `errno` untouched, which is how POSIX
says to report an indeterminate limit; an unrecognised name or a NULL path
gives -1 with `EINVAL`.

Two numbers worth knowing, both measured rather than assumed. `PATH_MAX` here
is **1024**, not the 4096 in `limits.h` — that header reaches
`sys/syslimits.h` first, which defines 1024, and a warpup compile expands the
macro to 1024. And the `NAME_MAX` macro expands to 255 while this `pathconf`
reports 107; that disagreement is deliberate, 255 being a generic value and
107 what `Examine()` can structurally return.

## warpos-sdk-ioctl-externc.patch

Against the installed WarpOS SDK rather than a source tree: this header exists
only as `/gg/ppc-warpos/netinclude/sys/ioctl.h` (Frank Wille, 2003), with no
copy in the newlib sources.

    patch -p1 -d /gg/ppc-warpos/netinclude < warpos-sdk-ioctl-externc.patch

It wraps the single declaration at line 19 in `extern "C"`, leaving the two
`#include`s and the `_KERNEL` test alone. `libglosswos.a` does define `ioctl`
(member `ioctl.o`, built from `newlib/warpos/libglosswos/Makefile:69`), but
being C it exports the plain name, while any C++ caller of the unguarded
declaration asks for `_Z5ioctlimz`.

Measured on one probe source compiled both ways: a C++ caller emits
`U _Z5ioctlimz` before the patch and `U ioctl` after; a C caller emits
`U ioctl` either way. With it applied, libstdc++ rebuilds without
`-D_GLIBCXX_NO_IOCTL` (`make exit 0`, 0 errors, `HA=0 LO=0`), `basic_file.o`
carries `U ioctl`, and a `std::ifstream` program links where it previously
failed.

What `ioctl` then does: `libgloss/warpos/ioctl.c:32-39` routes a socket request
to `IoctlSocket` (SocketBase LVO `0x72`,
`netinclude/powerpup/ppcinline/bsdsocket.h:109`), and `:41-44` sets `EINVAL`
and returns -1 for anything else. That -1 is what sends `showmanyc` on to its
`fstat` branch for regular files — `_GLIBCXX_HAVE_POLL` is undefined here
(`bits/c++config.h:1035`) and `_GLIBCXX_HAVE_S_ISREG` is 1 (`:1189`).

## warpos-startup-end-source.patch

`/gg/ppc-warpos/lib/end.o` ships as a binary dated 2000-03-28 with no source
anywhere in the tree. This adds one, `startup/end.S`.

Its whole content is four runs of zeros — `.init` 8 bytes, `.fini` 8, `.ctors`
4, `.dtors` 4, with `.text`, `.data` and `.bss` empty and no relocations — and
those close the four lists `startupwos.c:94-107` opens with `__initlist`,
`__exitlist`, `__ctrslist` and `__dtrslist`. The replacement reproduces it
section for section: same sizes, same contents, 0 relocations. The point is
provenance — the object can now be rebuilt with the rest of the toolchain
instead of being a binary nobody can regenerate.

Built through `--specs=warpup` it also carries the relocatable flag the stock
object lacks, ELF `Flags 0x10000` against `0x0`. That changes nothing for a
link done with the hunk `ld`: all eight test programs come out byte-identical
with either object, and the flag-merge error the stock one provokes occurs 0
times in every hunk-link trace. It matters only on the `ppc-morphos-ld` path.

## warpos-startup-eh-register.patch

Against the `Newlib_WarpOS` startup. Makes C++ exceptions work.

libgcc unwinds only through frame tables that were handed to
`__register_frame_info`, and nothing in a WarpOS link did that. The `warpup`
spec supplies `startupwos.o` and `end.o` and no `crtbegin`/`crtend`; the
`crtstuff` objects built for this target put `__EH_FRAME_BEGIN__` in `.rodata`
and have no `.eh_frame` section of their own, so the address they would
register is not the table. Before this patch a throw/catch program printed
nothing and exited 1 — `_Unwind_Find_FDE` returns NULL the moment
`any_objects_registered` is 0, phase 1 then reports `_URC_END_OF_STACK`, and
`__cxa_throw` falls through to `std::terminate`, whose `abort()` on this
target is `li r3,1; bl _exit`.

It needs patch 0010 in `binutils/`, which defines `__EH_FRAME_BEGIN__` at the
start of the collected `.eh_frame` and writes the zero length word the scan
stops on. The registration goes before the constructor walk the startup
already runs.

**Both** symbols it reaches for are weak — `__register_frame_info` and
`__EH_FRAME_BEGIN__` — and the call tests both pointers, so this object links
anywhere. In a C program the registry is never pulled in: measured,
`unwind-dw2-fde.o` appears 0 times in a C link's map and 8 times in a C++ one,
with `__register_frame_info` and `_Unwind_Find_FDE` both in that one member.
Under a linker whose script does not define `__EH_FRAME_BEGIN__` — the
installed `ppc-morphos-ld`, whose built-in script contains `EH_FRAME_BEGIN` 0
times — it resolves to 0 and the call is skipped instead of failing the link
with `undefined reference`. Under the hunk `ld` the map shows it at the start
of the collected `.eh_frame`, and the throw test passes all five stages.

That does not make the startup usable with the installed `ppc-morphos-ld`,
which fails for an unrelated and pre-existing reason once the libraries are
built relocatable: `readelf -h` gives `0x10000, relocatable` for
`libcwos.a(lib_a-exit.o)` and the rebuilt startup, `0x0` for `end.o` and the
stock 2020 startup, and that linker rejects the mixture both ways round.

Hardware result: a program that throws an `int`, throws by type with a
`std::string` destroyed while unwinding, throws through three nested frames
holding destructors, catches `std::out_of_range` thrown inside libstdc++, and
rethrows, passes all five paths with every destructor run.

## Building the libraries relocatable

The AmigaOS hunk format cannot express a 16-bit relocation half, so every
library has to be built with `-mrelocatable`; `ADDR16_HA` / `ADDR16_LO` must
come out at zero. For reference, the stock libraries are nowhere near it:
`libstdc++.a` 5939/6319, `libcwos.a` 1299/1418, `libglosswos.a` 352/671,
`libgccwos.a` 178/264.

**Put `-mrelocatable` in the spec, not in `CFLAGS`/`CXXFLAGS`.** The `warpup`
spec ships an empty `*self_spec:` section (line 133 in both the 9.2.0 and
9.3.0 copies); fill it with

    %{!mrelocatable:%{!mno-relocatable:-mrelocatable}}

and every compile through `--specs=warpup` is relocatable by default.
`*self_spec:` is applied to the driver's own command line (`gcc/gcc.c:1609`
registers the slot, `:5077` and `:5084` apply it), so unlike a flag in
`CFLAGS` it cannot be discarded by a configure script, and the `%{mrelocatable}`
already in the `*asm:` spec at line 2 fires too — checked with `-###`, the `as`
line carries `-mrelocatable` with the spec filled and not without.

Measured on real sources with no flag on the command line: `needgcc.c`,
`tmoc.c`, `throwtest.cpp`, `fsthrow.cpp`, `fbtest2.cpp` and `startupwos.c` all
compile **byte-identically** to the same sources built with an explicit
`-mrelocatable`, at `HA=0 LO=0` with a `.got2` section, and
`-mno-relocatable` still opts out (back to `HA=2 LO=2`, no `.got2`).

The recipes below therefore no longer pass the flag. Three other options did
carry the weight — each was the difference between a build that works and one
that doesn't.

**libgcc** needs the generated headers (`tconfig.h`, `tm.h`, `auto-host.h`,
`gcov-iov.h`, `libgcc.mvars`) from a configured gcc build directory:

    libgcc/configure --host=ppc-morphos --disable-shared \
      CC=ppc-morphos-gcc \
      CFLAGS='--specs=warpup -O2' \
      LDFLAGS='--specs=warpup' CPPFLAGS='--specs=warpup'
    make gcc_objdir=/path/to/gcc-build/gcc

Copy that directory's `include/` into the build dir as well, since
`GCC_CFLAGS` in `libgcc.mvars` asks for `-isystem ./include`. The `libb32`
multilib cannot be built this way: gas rejects baserel32 together with
`-mrelocatable`.

**libstdc++** needs `--with-newlib`, or configure stops at
`checking for shl_load ... Link tests are not allowed after
GCC_NO_EXECUTABLES`:

    libstdc++-v3/configure --host=ppc-morphos --with-newlib \
      --disable-multilib --disable-shared --enable-threads=posix \
      --enable-version-specific-runtime-libs --disable-libstdcxx-pch \
      --with-target-subdir=ppc-morphos \
      CC='ppc-morphos-gcc --specs=warpup' CXX='ppc-morphos-g++ --specs=warpup' \
      CFLAGS='-O2' CXXFLAGS='-O2' \
      CPPFLAGS='--specs=warpup' LDFLAGS='--specs=warpup'

Configure regenerates `bits/gthr-default.h` from
`libgcc/config/rs6000/gthr-morphos.h`, so the patch above is picked up here
automatically.

Nothing extra is needed in `CXXFLAGS`, but the SDK's `sys/ioctl.h` has to be
fixed first — see `warpos-sdk-ioctl-externc.patch` above. Without it the build
links no C++ program that touches a `filebuf`:
`libstdc++-v3/config/io/basic_file_stdio.cc:364` has `showmanyc` call `ioctl`,
declared at `netinclude/sys/ioctl.h:19` with no `extern "C"` guard, so in a C++
translation unit the call mangles to `_Z5ioctlimz` while
`libglosswos.a:ioctl.o`, compiled as C, exports plain `ioctl`. The link dies on
``undefined reference to `Z5ioctlimz'``.

`-D_GLIBCXX_NO_IOCTL` silences that by compiling the call out, and mingw does
define it — but for a reason that does not hold here. Its `os_defines.h` says
"On native windows targets there is no ioctl function". WarpOS has one,
`libglosswos.a:ioctl.o`, so compiling the call out costs `in_avail()` on pipes
and sockets, which is all that code path is for. Fix the header instead.

**Open: this libstdc++ generates a thinner `c++config.h` than the SDK ships.**
The stock installed header carries 171 `_GLIBCXX_*` defines; a build from these
recipes produces 135, missing 43 — `_GLIBCXX_HAS_GTHREADS`, every long-double
math macro (`ACOSL` … `TANL`), `ISNAN`, `ISINF`, `FINITE`, `FINITEF`,
`SINCOS*`, `STRTOLD`, `USE_C99`, `RES_LIMITS`, `DLFCN_H`, `SYS_IPC_H`,
`SYS_SEM_H` — and adding 7 the stock one lacks. The stock answers look like the
right ones: 33 of those 34 functions are defined in `libcwos.a`,
`libglosswos.a`, `libm.a` or `libgccwos.a` (only `sincosl` is absent), and a
program calling `acosl`, `sinl`, `sqrtl`, `strtold`, `isnan`, `isinf` and
`finite` compiles leaving exactly those as undefined references for the
archives to satisfy.

Two things are established about why. `configure.ac:36-56` runs
`GCC_NO_EXECUTABLES` for any non-darwin cross build, which sets
`gcc_no_link=yes` (`configure:4140-4144`), so `GCC_TRY_COMPILE_OR_LINK`
(`config/no-executables.m4:64-69`) takes its **compile** branch — which is why
a probe can answer yes for a function no archive defines, as happens for
`symlink`, `fchmod` and `fchmodat`. And `configure.ac:248` states the design:
`# Only do link tests if native. Else, hardcode.`, with
`GLIBCXX_CHECK_MATH_SUPPORT` inside the `if $GLIBCXX_IS_NATIVE` branch. What is
**not** established is why the morphos case does not supply those answers.
`crossconfig.m4:213` does list `GLIBCXX_CHECK_MATH_SUPPORT`, and the generated
`*-morphos*)` case at `configure:66444` does contain its expansion — 186
distinct `checking for` strings across 17284 lines — yet exactly **1** of those
186 appears in the build log, and `checking for sin in -lm` appears 0 times
there against 24 occurrences in `configure`. Four explanations have been tried
and disproved: the flag placement and `linkage.m4:359` discarding `CXXFLAGS`
(both give a byte-identical header), the `with_gnu_ld` guard before
`checking for ld version` (`config.log` records `with_gnu_ld='yes'`), and the
old-autoconf style of that block (`echo $ECHO_N` at line 66468 against
`$as_echo_n` at 16034 — but `ECHO_N`/`ECHO_C` are assigned at
`configure:508-518`).

**It appears to cost nothing at run time.** The installed header defines
`_GLIBCXX_USE_C99`, `HAS_GTHREADS`, `HAVE_SINL`, `HAVE_ISNAN` and
`HAVE_STRTOLD` while the library was built without them, so a program
exercising what each gates is the test. It compiles with 0 errors and links
with 0 undefined references, and on hardware prints

    to_string=12345 stoi=678 stod=3.5 stoll=9876543210
    mutex ok
    long double r=1.436532
    isinf/isnan ok
    strtold=2.2500
    all blocks passed = 31

`1.436532` is the exact value of `sin(0.5)+sqrt(0.5)+0.5²`. So the C99 string
conversions, `std::mutex` through the standard interface, the long-double
`<cmath>` overloads, classification and `strtold` all work. Not covered, and so
not claimed: `std::thread` creation, `std::future`, `std::call_once`, and
long-double precision beyond what double represents — the expression above is
computed accurately in double, so it shows the calls work rather than that they
carry full mantissas.

**newlib** needs `--enable-newlib-io-long-long`. Without it `vfprintf.c`
defines `_NO_LONGLONG`, which makes `QUADINT` equal `LONGINT`, so every
`%lld` fetches 32 bits and prints the wrong value while the computation
itself is correct:

    newlib/configure --host=ppc-morphos \
      --enable-newlib-mb --enable-newlib-io-c99-formats \
      --enable-newlib-io-long-long \
      --disable-shared --disable-multilib --enable-newlib-long-time_t \
      CC=ppc-morphos-gcc \
      CFLAGS='--specs=warpup -O2 -DMALLOC_PROVIDED' \
      LDFLAGS='--specs=warpup' CPPFLAGS='--specs=warpup'

**libgloss** sources `#include "config.h"`, which is not in the newlib source
tree — it is generated into the build directory, so a fresh build directory
fails until it is copied in. The symptom is a run of

    libgloss/warpos/<file>.c:7:10: fatal error: config.h:
                                   No such file or directory

on every source that includes it — 28 of 103 files here — while the rest
compile fine, so the archive is built and looks plausible while being a
quarter short. Copy `config.h` from a libgloss build directory that worked,
or let its `configure` generate one, before compiling anything.

## Compile C++ programs with -std=gnu++17, not -std=c++17

The strict form defines `__STRICT_ANSI__`, which takes newlib's
`__POSIX_VISIBLE` to 0 and removes every declaration guarded by it. `fileno()`
is one: `newlib/include/stdio.h:341` sits under `#if __POSIX_VISIBLE` at
`:337`, and the macro form at `:738` is disabled by
`#if 0 /* __POSIX_VISIBLE - FIXME: must initialize stdio first, use fn */`, so
that declaration is the only one there is. Measured on one probe calling
`fileno`:

    (no flag)     __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=gnu++14  __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=gnu++17  __STRICT_ANSI__=0  __POSIX_VISIBLE=200809  compiles
    -std=c++17    __STRICT_ANSI__=1  __POSIX_VISIBLE=0       error: 'fileno'
                                                             was not declared
                                                             in this scope

`open`, `write`, `close`, `fstat` and `ioctl` do stay visible under
`-std=c++17` here, so the breakage is partial and surfaces one function at a
time rather than as an obvious wall.

## Stripping

Debug info here is stabs, not DWARF: each libgcc member carried a `.stab` and
a 98305-byte `.stabstr`. `strip --strip-debug` followed by `ranlib` took
`libgccwos.a` from 12943298 bytes to 212290. Executables never contain stabs,
because the linker script does not collect those sections; their only
strippable content is the `HUNK_SYMBOL` blocks, which `ld -s` removes.

## binutils/ — the hunk linker

The gcc side alone does not produce an AmigaOS executable. `binutils/` holds a
ten-patch series adding a `powerpc-amigaos` target to BFD and ld, so GNU ld
writes a hunk executable carrying its own load-time relocations directly from
gcc's ELF32 PowerPC objects — no `elf2exe2`, no `elf2exe3`.

The series is against **binutils 2.46.0**, specifically commit `a50544a9` of
bebbo's amiga binutils-gdb, because that tree already carries the Amiga hunk
backend (`bfd/amigaos.c`, `bfd/amigaoslink.c`) that these patches extend.
Note that the MorphOS SDK's own binutils is 2.33.1 and contains no hunk
backend at all, so the series does not apply there as it stands.

    git am binutils/*.patch

Applying all ten with `git apply` at once fails, since later patches touch
lines earlier ones changed; they have to go on in sequence.

### Building it

    <srcdir>/configure --target=powerpc-amigaos \
      --disable-werror --disable-nls --enable-plugins
    make all-ld          # expected to fail in gas, see below
    make -C bfd
    make -C ld           # produces ld/ld-new

`make all-ld` stops in gas with three compile errors, against this tree's
`fix_new_exp` signature:

    gas/write.c:186: incompatible types when assigning to type
                     'struct _ppc_fix_extra' from type 'int'
    gas/config/tc-ppc.c:4093: too few arguments to function 'fix_new_exp'
    gas/config/tc-ppc.c:4105: too few arguments to function 'fix_new_exp'

That failure is expected and not caused by these patches. The
`ppc-*-amigaos*) fmt=elf` line patch 0001 adds to `gas/configure.tgt` exists
so the tree configures; it does not give a working PowerPC assembler. It fails
after the subdirectories are configured, so `bfd` and `ld` can simply be built
directly afterwards and both complete cleanly. The objects to be linked come
from `ppc-morphos-gcc`, so nothing here assembles anything.

The resulting `ld-new` reports:

    supported targets: amiga a.out-amiga elf32-powerpc elf32-little elf32-big ...
    supported emulations: amiga

Verified end to end: a fresh clone of this repository, `git am` of the series
onto stock `a50544a9`, then the sequence above, produces an `ld-new` that links
a WarpOS hello-world byte-identical to the executable tested on real hardware.

What they do, in order: add the target and route ELF inputs through the amiga
backend; enable the backend's debug output; make an inexpressible relocation
fail the link instead of silently writing a bad file; apply PPC branch
relocations as `H_PC26`; stop the backend claiming `SEC_MERGE` support, which
had been dropping every string literal from the output; align the
`.init`/`.fini`/`.ctors`/`.dtors` lists; keep `.sdata.DW.ref.*` in the code
hunk with `.eh_frame`; zero `.eh_frame` relocations naming a comdat member
the ELF reader discarded as a duplicate, which is what ELF itself does with
them; treat a weak undefined symbol as zero rather than failing the link, as
the a.out applier in the same file always has; and mark the start and end of
the collected `.eh_frame` so the table can be registered at run time.

One cause is worth knowing when reading this code: LoadSeg places each hunk
independently, so a PC-relative reference only survives if both ends sit in
the same hunk.
