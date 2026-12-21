# yocto-introduction-course/02-uboot/Makefile

################################################################################

ifeq (,$(UBOOT_TAR_URL))
UBOOT_TAR_URL := https://git.u-boot-project.org/u-boot/u-boot/-/releases/v2026.10/downloads/u-boot-2026.10.tar.bz2
endif
export UBOOT_TAR_URL
$(info UBOOT_TAR_URL: $(UBOOT_TAR_URL))

UBOOT_TAR := $(notdir $(UBOOT_TAR_URL))

################################################################################

.PHONY: all
all: $(UBOOT_TAR)

$(UBOOT_TAR):
	curl -fsSLo $@ $(UBOOT_TAR_URL)
