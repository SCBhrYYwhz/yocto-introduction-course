yocto-introduction-course/hello-shared/notes.md
==

toolchain used:
https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz

build command: `make -B`

runtime loader choice: `LDFLAGS += -Wl,-rpath='$${ORIGIN}'` to avoid
`LD_LIBRARY_PATH` and/or `LD_PRELOAD`

problems solved:
* I avoided complicated `include` tricks in the `Makefile` by doing the stupid
  thing; i.e., immediate-assign `PATH` as soon as we know where the toolchain
  will be.
* Rather than lean on an external script to generate the `build.log`, I generate
  it with yet another `make` rule.
