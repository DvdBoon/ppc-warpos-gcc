# ppc-warpos-gcc

WarpOS (AmigaOS 3.x / PowerPC) fixes for the `ppc-morphos` gcc 9.2.0 toolchain.

## warpos-gthr-fixes.patch

Four defects in `libgcc/config/rs6000/gthr-morphos.c` and `.h` — which despite
their names are the **WarpOS** gcc-threads implementation, not the MorphOS one
(the MorphOS originals sit beside them as `.corig` / `.horig`).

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

## Building the libraries relocatable

The AmigaOS hunk format cannot express a 16-bit relocation half, so every
library has to be built with `-mrelocatable`; `ADDR16_HA` / `ADDR16_LO` must
come out at zero. Three flags carried the weight — each of these was the
difference between a build that works and one that doesn't.

**libgcc** needs the generated headers (`tconfig.h`, `tm.h`, `auto-host.h`,
`gcov-iov.h`, `libgcc.mvars`) from a configured gcc build directory:

    libgcc/configure --host=ppc-morphos --disable-shared \
      CC=ppc-morphos-gcc \
      CFLAGS='--specs=warpup -O2 -mrelocatable' \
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
      CFLAGS='-O2 -mrelocatable' CXXFLAGS='-O2 -mrelocatable' \
      CPPFLAGS='--specs=warpup' LDFLAGS='--specs=warpup'

Configure regenerates `bits/gthr-default.h` from
`libgcc/config/rs6000/gthr-morphos.h`, so the patch above is picked up here
automatically.

**newlib** needs `--enable-newlib-io-long-long`. Without it `vfprintf.c`
defines `_NO_LONGLONG`, which makes `QUADINT` equal `LONGINT`, so every
`%lld` fetches 32 bits and prints the wrong value while the computation
itself is correct:

    newlib/configure --host=ppc-morphos \
      --enable-newlib-mb --enable-newlib-io-c99-formats \
      --enable-newlib-io-long-long \
      --disable-shared --disable-multilib --enable-newlib-long-time_t \
      CC=ppc-morphos-gcc \
      CFLAGS='--specs=warpup -O2 -mrelocatable -DMALLOC_PROVIDED' \
      LDFLAGS='--specs=warpup' CPPFLAGS='--specs=warpup'

**libgloss** sources `#include "config.h"`, which is not in the newlib source
tree — it is generated into the build directory, so a fresh build directory
fails until it is copied in.

## Stripping

Debug info here is stabs, not DWARF: each libgcc member carried a `.stab` and
a 98305-byte `.stabstr`. `strip --strip-debug` followed by `ranlib` took
`libgccwos.a` from 12943298 bytes to 212290. Executables never contain stabs,
because the linker script does not collect those sections; their only
strippable content is the `HUNK_SYMBOL` blocks, which `ld -s` removes.

## What this repository does not contain

Producing an AmigaOS hunk executable from gcc output needs changes to
**binutils** as well — a `powerpc-amigaos` target in BFD and ld that writes
hunk directly, with no `elf2exe2` or `elf2exe3` step. Those live separately
and are not part of this repository.
