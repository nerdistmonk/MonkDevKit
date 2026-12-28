# GCC and GDB (prebuilt)

`gcc-16.2.0-linux-x86_64.tar.7z` and `gdb-18.1-linux-x86_64.tar.7z` are built toolchains for 64-bit Linux, built on Ubuntu 24.04. Building them takes a long time; unpacking them takes seconds.

- GCC 16.2.0 from `gcc-16.2.0.tar.7z` (GCC-Lite): C and C++, sanitizers, `-fanalyzer`, LTO. x86_64 only, no multilib, no m68k.
- GDB 18.1 from `gdb-18.1.tar.7z`.
- 39 MB and 4.8 MB packed, 252 MB and 22 MB unpacked (stripped).

## Use

1. Host packages: `p7zip-full binutils libc6-dev libgmp10 libmpfr6 libmpc3 libisl23 zlib1g libexpat1 liblzma5 libncursesw6 libtinfo6 libpython3.12t64`.
2. Unpack: `for f in gcc-16.2.0 gdb-18.1; do 7z x $f-linux-x86_64.tar.7z -so | tar -x -C /opt; done`
3. Set up the shell:
   ```sh
   export PATH=/opt/gcc-16.2.0/bin:/opt/gdb-18.1/bin:$PATH
   export LD_LIBRARY_PATH=/opt/gcc-16.2.0/lib64
   ```
   `LD_LIBRARY_PATH` makes programs use this GCC's `libasan`, `libubsan` and `libstdc++`.
4. With CMake, pass `CC=gcc CXX=g++` so it does not pick the system `cc`.

## How they were made

- GCC: configured and built as in `gcc-formula.md`, with `--prefix=/opt/gcc-16.2.0`.
- GDB: `CC=gcc-14 CXX=g++-14 ../gdb-18.1/configure --prefix=/opt/gdb-18.1 --disable-binutils --disable-ld --disable-gold --disable-gas --disable-sim --disable-gprof --disable-gprofng --disable-nls && make -j2 && make install`. Extra build packages: `texinfo libexpat1-dev libncurses-dev libreadline-dev liblzma-dev python3-dev`.
- Strip (on a copy): `strip --strip-unneeded` on ELF files, `strip --strip-debug` on `.a` archives.
- Pack: `tar -cf - --owner=0 --group=0 --sort=name <dir> | 7z a -si -mx=9 <dir>-linux-x86_64.tar.7z`, then `7z t` it.

## Verify

Unpacked to a different path, with the original install moved away: ASan caught a heap overflow in a C++23 program, an `-flto -fanalyzer` build ran, and GDB stopped in `main`.

```
7a1f7a325ef5e7b2e6492a9375ab4038a2a69329275991448c8c9f0d6334ae77  gcc-16.2.0-linux-x86_64.tar.7z
27f4f2dfe5588987bc761a601536b734a2a4ffb6842f48e135c2a7f9443854fe  gdb-18.1-linux-x86_64.tar.7z
```

## Licence

GCC and GDB are free software under the GNU GPL version 3 or later; the GCC Runtime Library Exception covers the target libraries. The corresponding source is `gcc-16.2.0.tar.7z` and `gdb-18.1.tar.7z` in this repo, unmodified.
