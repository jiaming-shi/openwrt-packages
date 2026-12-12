# SPDX-License-Identifier: GPL-2.0-or-later
#
# Little Snitch for Linux - OpenWrt package (multi-arch)
#
# Repackages the upstream static musl binary into an apk package.
# The binary embeds eBPF objects and BTF metadata that must not be stripped.

include $(TOPDIR)/rules.mk

PKG_NAME:=littlesnitch
PKG_VERSION:=1.1.1
PKG_RELEASE:=1

PKG_MAINTAINER:=Jiaming Shi <jiaming.shih@gmail.com>
PKG_LICENSE:=Proprietary
PKG_LICENSE_FILES:=

ifeq ($(ARCH),x86_64)
  UPSTREAM_ARCH:=amd64
  PKG_HASH:=6469fe8dea6a61da2cb4ce51d4184670c13db811f7fe01e6492cf05390e5d095
else ifeq ($(ARCH),aarch64)
  UPSTREAM_ARCH:=arm64
  PKG_HASH:=1f1c1da0087a6c5c9315e6dcd8766dfe0b3cc5c028bc7272f809cef4a4bd3f6c
else ifeq ($(ARCH),powerpc64)
  UPSTREAM_ARCH:=ppc64le
  PKG_HASH:=b7f1d3cc6e6b02b32db9a98fe1bb6fa936f566ecec07f77c9f75c67e6212e0d1
else ifeq ($(ARCH),riscv64)
  UPSTREAM_ARCH:=riscv64
  PKG_HASH:=3f33c8b5174c728db0a2d17ee6d78078db893c16635b3ea89a0325737f2cc995
endif

PKG_SOURCE:=littlesnitch-$(PKG_VERSION)-$(UPSTREAM_ARCH)-linux-musl.tar.gz
PKG_SOURCE_URL:=https://obdev.at/downloads/littlesnitch-linux/

include $(INCLUDE_DIR)/package.mk

# Prevent the build system from stripping BTF / eBPF sections out of the binary.
RSTRIP:=:
STRIP:=:

define Package/littlesnitch
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Firewall
  TITLE:=Little Snitch for Linux (outbound eBPF firewall)
  URL:=https://obdev.at/products/littlesnitch-linux/index.html
  DEPENDS:=@(aarch64||x86_64||powerpc64||riscv64) +ca-bundle
endef

define Package/littlesnitch/description
 Little Snitch for Linux is an outbound application firewall based on eBPF.

 This package installs the official statically-linked musl binary from
 Objective Development. It embeds GPL-2.0 components (eBPF programs and
 web UI from https://github.com/obdev/littlesnitch-linux) plus proprietary
 control-plane code (rule compiler, connections model, web backend, etc.).

 Supported architectures: x86_64, aarch64, ppc64le, riscv64.
endef

define Package/littlesnitch/conffiles
/etc/littlesnitch/main.toml
/etc/littlesnitch/networks.toml
/etc/littlesnitch/web_ui.toml
/etc/littlesnitch/executables.toml
/etc/littlesnitch/software_update.toml
endef

# No source to configure or compile - upstream provides a static binary.
Build/Configure:=
Build/Compile:=

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(TAR) --no-same-owner -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR) --strip-components=2
endef

define Package/littlesnitch/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/usr/bin/littlesnitch $(1)/usr/sbin/

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/littlesnitch.init $(1)/etc/init.d/littlesnitch

	$(INSTALL_DIR) $(1)/etc/littlesnitch
	$(INSTALL_CONF) ./files/main.toml            $(1)/etc/littlesnitch/
	$(INSTALL_CONF) ./files/networks.toml        $(1)/etc/littlesnitch/
	$(INSTALL_CONF) ./files/web_ui.toml          $(1)/etc/littlesnitch/
	$(INSTALL_CONF) ./files/executables.toml     $(1)/etc/littlesnitch/
	$(INSTALL_CONF) ./files/software_update.toml $(1)/etc/littlesnitch/

	$(INSTALL_DIR) $(1)/etc/capabilities
	$(INSTALL_DATA) ./files/capabilities.json $(1)/etc/capabilities/littlesnitch.json
endef

$(eval $(call BuildPackage,littlesnitch))
