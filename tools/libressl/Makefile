#
# Copyright (C) 2016-2017 LEDE project
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=libressl
PKG_VERSION:=4.2.3
PKG_HASH:=4063e659bc79573146d0faab01ad28762f5141acdc39df29247fc255aadf187c

PKG_CPE_ID:=cpe:/a:openbsd:libressl

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://mirror.ox.ac.uk/pub/OpenBSD/LibreSSL \
	https://ftp.jaist.ac.jp/pub/OpenBSD/LibreSSL \
	https://ftp.openbsd.org/pub/OpenBSD/LibreSSL

HOST_BUILD_PARALLEL:=1
HOST_CONFIGURE_CACHE:=1

include $(INCLUDE_DIR)/host-build.mk

HOSTCC := $(HOSTCC_NOCACHE)

HOST_CFLAGS += $(HOST_FPIC)

HOST_CONFIGURE_ARGS += \
	--enable-static \
	--disable-shared \
	--disable-asm \
	--with-pic \
	--disable-tests

define Host/Install
	$(call Host/Compile/Default,install)
	$(INSTALL_DATA) $(HOST_BUILD_DIR)/crypto/.libs/libcompat.a $(STAGING_DIR_HOST)/lib/
	sed -i "s|^dependency_libs='|dependency_libs='-lcompat |" $(STAGING_DIR_HOST)/lib/libcrypto.la
endef

define Host/Uninstall
	-$(call Host/Compile/Default,uninstall)
	rm -f $(STAGING_DIR_HOST)/lib/libcompat.a
endef

$(eval $(call HostBuild))
