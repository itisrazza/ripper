BUILDROOT_VERSION=2025.02.5
BUILDROOT_URL=https://buildroot.org/downloads/buildroot-$(BUILDROOT_VERSION).tar.gz

BUILD_TARGET ?= qemu-x86_64

buildroot_dir = buildroot-$(BUILDROOT_VERSION)
build_dir = build/$(BUILD_TARGET)

#
# buildroot configuration

buildroot-menuconfig: $(buildroot_dir) $(build_dir)
	make O=$(realpath $(build_dir)) -C $(buildroot_dir) menuconfig

#
# buildroot download

$(buildroot_dir): buildroot-$(BUILDROOT_VERSION).tar.gz
	tar -xf buildroot-$(BUILDROOT_VERSION).tar.gz
	touch "$@"

$(buildroot_dir).tar.gz:
	wget -O "$@" "$(BUILDROOT_URL)"
	touch "$@"

#
# fun things

$(build_dir):
	mkdir -p $@
	make O=$(shell realpath $(build_dir)) BR2_DEFCONFIG=../config/$(BUILD_TARGET).config -C $(buildroot_dir) defconfig

.PHONY: clean
clean:
	rm -rf $(buildroot_dir) $(buildroot_dir).tar.gz $(build_dir)

