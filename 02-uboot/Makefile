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
all: image

################################################################################

.PHONY: image
image: boot.img

# Create a 32 MiB raw disk image, labeled "MSDOS", with a single FAT-32
# partition containing everything a RPi4 needs to boot.
boot.img: boot.flag
	dd bs=$$((1 << 25)) count=1 if=/dev/zero of=$@.tmp
	mformat -i $@.tmp -v msdos
	mcopy -v -i $@.tmp -s boot/* ::/
	mdir -i $@.tmp -/ -a -b
	mv -v $@.tmp $@

# Populate the 'boot' directory with various firmware files, the u-boot binary,
# and the config file.
boot.flag: firmware.flag build.flag config.txt
	install -v -D -m0644 -t $(basename $@) firmware/boot/start4.elf
	install -v -D -m0644 -t $(basename $@) firmware/boot/fixup4.dat
	install -v -D -m0644 -t $(basename $@) firmware/boot/bcm2711-rpi-4-b.dtb
	install -v -D -m0644 -t $(basename $@)/overlays firmware/boot/overlays/disable-bt.dtbo
	install -v -D -m0644 -t $(basename $@) build/u-boot.bin
	install -v -D -m0644 -t $(basename $@) config.txt
	touch $@

config.txt:
	{ true \
	&& echo unable_uart=1 \
	&& echo kernel=u-boot.bin \
	&& arm_64bit=1 \
	&& dtoverlay=disable-bt \
	; } >$@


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
	rm -rf $(basename $@)
	git clone \
		--verbose --single-branch --depth=1 --branch=master \
		https://github.com/raspberrypi/firmware.git
	test -d $(basename $@)
	touch $@

################################################################################

u-boot.flag:
	rm -rf $(basename $@)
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
		boot.flag \
		boot.img \
		build \
		build.flag \
		config.flag \
		config.txt \
		;

# If 'clean' is in '$(MAKECMDGOALS)', then let 'clean' be a '.NOTPARALLEL'
# order-only prerequisite of 'all'.
ifneq (,$(filter clean,$(MAKECMDGOALS)))
.NOTPARALLEL: clean
all: | clean
endif
