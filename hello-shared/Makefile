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

.PHONY: all
all: hello

build.log: tempfile=$(shell mktemp -t build.log.XXXXXX)
build.log: $(MAKEFILE_LIST)
	{ true \
	&& printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE" \
	&& "$${CROSS_COMPILE}gcc" --version \
	&& $(MAKE) clean \
	&& $(MAKE) \
	; printf 'Build exit status: %d\n' "$$?" \
	; } 2>&1 | tee $(tempfile)
	mv $(tempfile) $@

################################################################################

hello: LDLIBS=-lmessage
hello: LDFLAGS=-L. -Wl,-rpath='$${ORIGIN}'
hello: main.c libmessage.so
	$(LINK.c) $< $(LOADLIBES) $(LDLIBS) $(OUTPUT_OPTION)

################################################################################

libmessage.so: LDLIBS=
libmessage.so: LDFLAGS=-shared
libmessage.so: message.o
	$(LINK.c) $< $(LOADLIBES) $(LDLIBS) $(OUTPUT_OPTION)

################################################################################

%.mk: %.flag
	{ true \
	; echo 'export PATH = $(PATH):$(abspath $*/bin)' \
	; echo 'CC = $(CROSS_COMPILE)cc' \
	; echo 'LD = $(CROSS_COMPILE)ld' \
	; } >$@

%.flag: %.tar.xz
	tar -xf $<
	test -d $*
	touch $@

$(TOOLCHAIN_TAR):
	curl -fsSLo $(@:%.tar.xz=%.sha256) $(TOOLCHAIN_URL:%.tar.xz=%.sha256)
	curl -fsSLo $@ $(TOOLCHAIN_URL)
	sha256sum --check $(@:%.tar.xz=%.sha256)

################################################################################

.PHONY: clean
clean:
	rm -rf $(TOOLCHAIN_DIR)
	find \
		. \
		-mindepth 1 \
		-maxdepth 1 \
		! -type d \
		\( -false \
		-o -name '*.flag' \
		-o -name '*.log' \
		-o -name '*.mk' \
		-o -name '*.o' \
		-o -name '*.sha256' \
		-o -name '*.so' \
		-o -name '*.tar.xz' \
		-o -name '*~' \
		-o -name 'hello' \
		\) \
		-exec rm -vf {} +

################################################################################

# If 'clean' is in '$(MAKECMDGOALS)', then it must be the _only_ make command
# goal. If 'clean' is NOT in '$(MAKECMDGOALS)', then include the
# '$(TOOLCHAIN_DIR).mk' fragment.
#
# Do this because 'clean' deletes the fragment and the 'include' implicitly
# generates it.
ifneq (,$(filter clean,$(MAKECMDGOALS)))
ifneq (clean,$(MAKECMDGOALS))
$(error clean must be the only command goal)
endif
else
include $(TOOLCHAIN_DIR).mk
endif
