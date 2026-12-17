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

.PHONY: all
all: $(TOOLCHAIN_DIR).flag

%.flag: %.tar.xz
	tar -xf $<
	test -d $*
	touch $@

$(TOOLCHAIN_TAR):
	curl -fsSLo $@ $(TOOLCHAIN_URL)
