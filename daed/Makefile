
# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2023 ImmortalWrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=daed
PKG_VERSION:=2.1.1
PKG_RELEASE:=1

DAED_VERSION:=v2.1.1
WING_VERSION:=b089b568649f03f909477adb6c7db25535a58782
CORE_VERSION:=v2.1.3
CORE_COMMIT:=0d85246c7aec30ca02bf82fcae213587f162de5c

DAED_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
PKG_BUILD_DIR:=$(DAED_BUILD_DIR)/wing

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=b3043aa7ce07c774c65e546112aa2c7a1c12edb5
PKG_SOURCE_URL:=https://github.com/daeuniverse/daed.git
PKG_SOURCE_SUBMODULES:=skip
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=AGPL-3.0-only MIT
PKG_LICENSE_FILES:=LICENSE wing/LICENSE
PKG_MAINTAINER:=DAED OpenWrt package
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

PKG_BUILD_DEPENDS:=golang1.27/host

GO_PKG:=github.com/daeuniverse/dae-wing
GO_PKG_TAGS:=embedallowed,trace

GO_PKG_LDFLAGS:= \
	-s -w -buildid= \
	-linkmode external -extldflags '-static -Wl,-s' \
	-X '$(GO_PKG)/db.AppDescription=$(PKG_NAME) is a integration solution of dae, API and UI.'

GO_PKG_LDFLAGS_X:= \
	$(GO_PKG)/db.AppName=$(PKG_NAME) \
	$(GO_PKG)/db.AppVersion=$(DAED_VERSION)_$(WING_VERSION)_$(CORE_VERSION)

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/daed/Default
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  URL:=https://github.com/daeuniverse/daed
endef

define Package/daed
  $(call Package/daed/Default)
  TITLE:=A Modern Dashboard For dae
  DEPENDS:=$(GO_ARCH_DEPENDS) \
    +ca-bundle +kmod-sched-core +kmod-sched-bpf \
    +kmod-veth +v2ray-geoip +v2ray-geosite \
    +@KERNEL_XDP_SOCKETS \
    +DAED_USE_VMLINUX_BTF:vmlinux-btf
endef

define Package/daed/config
	choice
		prompt "BTF source for CO-RE"
		default DAED_USE_KERNEL_BTF
		depends on PACKAGE_daed

	config DAED_USE_KERNEL_BTF
		bool "Use kernel BTF (integrated)"
		depends on KERNEL_DEBUG_INFO_BTF

	config DAED_USE_VMLINUX_BTF
		bool "Use vmlinux-btf package"
	endchoice
endef

define Package/daed/description
  daed is a backend of dae, provides a method to bundle arbitrary
  frontend, dae and geodata into one binary.
endef

define Package/daed/conffiles
/etc/daed/wing.db
/etc/config/daed
endef

NODE_VERSION:=v24.12.0
NODE_DIST:=node-$(NODE_VERSION)-linux-x64

define Build/Prepare
	set -e; \
	rm -rf "$(DAED_BUILD_DIR)"; \
	mkdir -p "$(DAED_BUILD_DIR)"; \
	$(TAR) --strip-components=1 \
		-C "$(DAED_BUILD_DIR)" \
		-xzf "$(DL_DIR)/$(PKG_SOURCE)"; \
	test -f "$(DAED_BUILD_DIR)/.gitmodules"; \
	grep -q 'path = wing' "$(DAED_BUILD_DIR)/.gitmodules"; \
	rm -rf "$(PKG_BUILD_DIR)"; \
	git clone https://github.com/daeuniverse/dae-wing \
		"$(PKG_BUILD_DIR)"; \
	git -C "$(PKG_BUILD_DIR)" checkout --detach "$(WING_VERSION)"; \
	test "$$(git -C "$(PKG_BUILD_DIR)" rev-parse HEAD)" = "$(WING_VERSION)"; \
	git -C "$(PKG_BUILD_DIR)" submodule update --init --recursive; \
	git -C "$(PKG_BUILD_DIR)/dae-core" fetch origin \
		refs/tags/$(CORE_VERSION):refs/tags/$(CORE_VERSION); \
	git -C "$(PKG_BUILD_DIR)/dae-core" checkout --detach "$(CORE_COMMIT)"; \
	test "$$(git -C "$(PKG_BUILD_DIR)/dae-core" rev-parse HEAD)" = "$(CORE_COMMIT)"; \
	git -C "$(PKG_BUILD_DIR)/dae-core" submodule update --init --recursive; \
	cd "$(DAED_BUILD_DIR)"; \
	test -f package.json; \
	test -f pnpm-lock.yaml; \
	pnpm install --frozen-lockfile; \
	pnpm build --filter daed; \
	test -d apps/web/dist; \
	mkdir -p "$(PKG_BUILD_DIR)/webrender/web"; \
	cp -rf apps/web/dist/. "$(PKG_BUILD_DIR)/webrender/web/"; \
	find "$(PKG_BUILD_DIR)/webrender/web" \
		-name "*.map" -type f -delete; \
	find "$(PKG_BUILD_DIR)/webrender/web" \
		-type f -size +4k \
		! -name "*.gz" ! -name "*.woff" ! -name "*.woff2" \
		-exec sh -c '\
			for file do \
				gzip -9 -k "$$file"; \
				if [ "$$(stat -c %s "$$file")" -lt "$$(stat -c %s "$$file.gz")" ]; then \
					rm "$$file.gz"; \
				else \
					rm "$$file"; \
				fi; \
			done' sh {} +;
endef

define Build/Compile
	set -e; \
	cd "$(PKG_BUILD_DIR)"; \
	export PATH="$(STAGING_DIR_HOSTPKG)/lib/go-$(GO_HOST_VERSION)/bin:$$PATH"; \
	export GOEXPERIMENT="$$(cd dae-core && $(MAKE) -s print-goexperiment)"; \
	test -n "$$GOEXPERIMENT"; \
	test -n "$$(command -v clang)"; \
	test -n "$$(command -v llvm-strip)"; \
	CLANG="$$(command -v clang)" \
	STRIP="$$(command -v llvm-strip)" \
	$(MAKE) deps; \
	$(call GoPackage/Build/Compile)
endef

define Package/daed/install
	$(call GoPackage/Package/Install/Bin,$(PKG_INSTALL_DIR))
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/dae-wing $(1)/usr/bin/daed

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/daed.config $(1)/etc/config/daed

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/daed.init $(1)/etc/init.d/daed
endef

$(eval $(call GoBinPackage,daed))
$(eval $(call BuildPackage,daed))
