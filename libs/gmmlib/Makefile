include $(TOPDIR)/rules.mk

PKG_NAME:=gmmlib
PKG_VERSION:=22.11.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/intel/$(PKG_NAME)/tar.gz/intel-$(PKG_NAME)-$(PKG_VERSION)?
PKG_HASH:=9b06d4c6c9b34d634da4cb6a049c783e5e523055373a40b04a967ed9a4cc7957
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-intel-$(PKG_NAME)-$(PKG_VERSION)

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE.md

CMAKE_BINARY_SUBDIR:=build
CMAKE_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/libigdgmm
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Video
  TITLE:=Intel Graphics Memory Management Library
  URL:=https://github.com/intel/gmmlib
  DEPENDS:=@x86_64 +libstdcpp
endef

define Package/libigdgmm/description
  gmmlib is the Intel Graphics Memory Management library, which computes
  the surface layouts of Intel GPUs for the Intel Media Driver.
endef

CMAKE_OPTIONS += \
	-DRUN_TEST_SUITE=OFF

define Build/InstallDev
	$(call Build/InstallDev/cmake,$(1))
	$(SED) 's,/usr/include,$$$${prefix}/include,g;s,/usr/lib,$$$${prefix}/lib,g' \
		$(1)/usr/lib/pkgconfig/igdgmm.pc
endef

define Package/libigdgmm/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libigdgmm.so.* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libigdgmm))
