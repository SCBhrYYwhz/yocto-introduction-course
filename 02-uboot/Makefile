# yocto-introduction-course/02-uboot/Makefile

################################################################################

ifeq (,$(UBOOT_REF))
UBOOT_REF := v2026.10
endif
$(info UBOOT_REF: $(UBOOT_REF))

ifeq (,$(CONFIG))
CONFIG := rpi_arm64_defconfig
endif
$(info CONFIG: $(CONFIG))

################################################################################

.PHONY: all
all: build

################################################################################

.PHONY: build
build: build.flag

# Use a cross-toolchain supplied by the build machine. This 'CROSS_COMPILE'
# command prefix assumes the "Debian based" option mentioned in
# 'doc/build/gcc.rst'.
build.flag: export CROSS_COMPILE ?= aarch64-linux-gnu-
build.flag: config.flag
	$(MAKE) -C build
	touch $@

################################################################################

# doc/board/broadcom/raspberrypi.rst
#
#   * rpi_arm64_defconfig
#     - Raspberry Pi 3b
#     - Raspberry Pi 3b+
#     - Raspberry Pi 4b
#     - Raspberry Pi 400
#     - Raspberry Pi CM 3
#     - Raspberry Pi CM 3+
#     - Raspberry Pi CM 4
#     - Raspberry Pi zero 2 w
#

.PHONY: config
config: config.flag

config.flag: $(CONFIG)
	touch $@

# Let the u-boot output directory be './u-boot/../build'; i.e., './build'.
#
# Use 'symlinks' to relativize the 'build/source -> ../u-boot' symlink.
$(CONFIG): u-boot.flag
	$(MAKE) -C u-boot O=../build $@
	symlinks -cdrsv build
	ln -vsrf build/.config $@

################################################################################

firmware.flag:
	git clone \
		--verbose --single-branch --depth=1 --branch=master \
		https://github.com/raspberrypi/firmware.git
	test -d $(basename $@)
	touch $@

################################################################################

u-boot.flag:
	git clone \
		--verbose --single-branch --depth=1 --branch=$(UBOOT_REF) \
		https://github.com/u-boot/u-boot.git
	test -d $(basename $@)
	touch $@

################################################################################

.PHONY: clean
clean:
	rm -rf \
		$(CONFIG) \
		build \
		build.flag \
		config.flag \
		;
