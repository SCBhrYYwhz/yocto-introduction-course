# yocto-introduction-course/hello-shared/Makefile

################################################################################

ifeq ($(TOOLCHAIN_URL),)
TOOLCHAIN_URL := https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz
endif
export TOOLCHAIN_URL
$(info TOOLCHAIN_URL: $(TOOLCHAIN_URL))
TOOLCHAIN_TAR := $(notdir $(TOOLCHAIN_URL))
TOOLCHAIN_DIR := $(patsubst %.tar.xz,%,$(TOOLCHAIN_TAR))

################################################################################

ifeq ($(CROSS_COMPILE),)
CROSS_COMPILE := aarch64-linux-
endif
export CROSS_COMPILE
$(info CROSS_COMPILE: $(CROSS_COMPILE))

################################################################################

MAKEFLAGS += --no-print-directory

################################################################################

export PATH := $(PATH):$(TOOLCHAIN_DIR)/bin

################################################################################

.PHONY: all
all: hello

################################################################################

build.log: $(MAKEFILE_LIST)
	true \
	; tempfile="$$(mktemp -t build.log.XXXXXX)" \
	; ( true \
		&& export CROSS_COMPILE=$(CROSS_COMPILE) \
		&& printf 'CROSS_COMPILE=%s\n' "$${CROSS_COMPILE}" \
		&& "$${CROSS_COMPILE}gcc" --version \
		&& $(MAKE) clean \
		&& $(MAKE) \
		; printf 'Build exit status: %d\n' "$$?" \
	; ) 2>&1 | tee "$${tempfile}" \
	; mv "$${tempfile}" $@

%.readelf.out: % $(TOOLCHAIN_DIR).flag
	$(CROSS_COMPILE)readelf --wide --all $< | tee $@

%.file.out: %
	file $< | tee $@

################################################################################

hello: CC = $(CROSS_COMPILE)cc
hello: LD = $(CROSS_COMPILE)ld
hello: LDLIBS = -lmessage
hello: LDFLAGS = -L. -Wl,-rpath='$${ORIGIN}'
hello: main.c libmessage.so $(TOOLCHAIN_DIR).flag
	$(LINK.c) $< $(LOADLIBES) $(LDLIBS) $(OUTPUT_OPTION)

################################################################################

libmessage.so: LDLIBS=
libmessage.so: LDFLAGS=-shared -Wl,-soname=libmessage.so
libmessage.so: message.o
	$(LINK.c) $< $(LOADLIBES) $(LDLIBS) $(OUTPUT_OPTION)

################################################################################

message.o: $(TOOLCHAIN_DIR).flag

################################################################################

%.flag: %.tar.xz
	tar -xf $<
	test -d $*
	touch $@

$(TOOLCHAIN_TAR):
	curl -fsSLo $(@:%.tar.xz=%.sha256) $(TOOLCHAIN_URL:%.tar.xz=%.sha256)
	curl -fsSLo $@ $(TOOLCHAIN_URL)
	sha256sum --check $(@:%.tar.xz=%.sha256)

################################################################################

.PHONY: check
check: hello.file.out hello.readelf.out libmessage.so.file.out libmessage.so.readelf.out
	grep -Fo 'ELF 64-bit LSB pie executable, ARM aarch64' hello.file.out
	grep -Fo 'interpreter /lib/ld-linux-aarch64.so.1' hello.file.out
	grep -Fo 'Library rpath: [$${ORIGIN}]' hello.readelf.out
	grep -Fo 'ELF 64-bit LSB shared object, ARM aarch64' libmessage.so.file.out
	grep -Fo 'Library soname: [libmessage.so]' libmessage.so.readelf.out

################################################################################

.PHONY: clean
clean:
	find \
		. \
		-mindepth 1 \
		-maxdepth 1 \
		! -type d \
		\( -false \
		-o -name '*.o' \
		-o -name '*.so' \
		-o -name '*~' \
		-o -name 'hello' \
		\) \
		-exec rm -vf {} +
