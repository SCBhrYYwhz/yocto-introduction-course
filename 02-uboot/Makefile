# yocto-introduction-course/02-uboot/Makefile

################################################################################

ifeq (,$(UBOOT_REF))
UBOOT_REF := v2026.10
endif
export UBOOT_REF
$(info UBOOT_REF: $(UBOOT_REF))

################################################################################

.PHONY: all
all: rpi_arm64_defconfig

################################################################################

# 64-bit raspberrypi, as documented in doc/board/broadcom/raspberrypi.rst
rpi_arm64_defconfig: u-boot.flag
	$(MAKE) -C u-boot O=../build $@

################################################################################

u-boot.flag:
	git clone --verbose --branch=$(UBOOT_REF) https://github.com/u-boot/u-boot.git
	test -d $(basename $@)
	touch $@

################################################################################

.PHONY: clean
clean:
	rm -rf \
		build \
		u-boot \
		u-boot.flag \
		;
