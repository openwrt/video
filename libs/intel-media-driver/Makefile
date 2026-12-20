include $(TOPDIR)/rules.mk

PKG_NAME:=intel-media-driver
PKG_VERSION:=26.4.4
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/intel/media-driver/tar.gz/intel-media-$(PKG_VERSION)?
PKG_HASH:=f72b39f325046c811d257fa9cdf239f0f91bfdce357586bd6aa7759b685067d3
PKG_BUILD_DIR:=$(BUILD_DIR)/media-driver-intel-media-$(PKG_VERSION)

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=MIT BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE.md

CMAKE_BINARY_SUBDIR:=build

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/intel-media-driver
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Video
  TITLE:=Intel Media Driver for VA-API (iHD)
  URL:=https://github.com/intel/media-driver
  DEPENDS:=@x86_64 +libva +libigdgmm +libstdcpp
endef

define Package/intel-media-driver/description
  The Intel Media Driver for VAAPI (iHD) gives VA-API hardware video
  decoding, encoding and processing on Intel GPUs from Broadwell on. It
  includes Intel's prebuilt shader kernels.
endef

CMAKE_OPTIONS += \
	-DENABLE_NONFREE_KERNELS=ON \
	-DBUILD_CMRTLIB=OFF \
	-DMEDIA_BUILD_FATAL_WARNINGS=OFF \
	-DMEDIA_RUN_TEST_SUITE=OFF \
	-DLIBVA_DRIVERS_PATH=/usr/lib/dri

define Package/intel-media-driver/install
	$(INSTALL_DIR) $(1)/usr/lib/dri
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/lib/dri/iHD_drv_video.so $(1)/usr/lib/dri/
endef

$(eval $(call BuildPackage,intel-media-driver))
