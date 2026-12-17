include $(TOPDIR)/rules.mk

PKG_NAME:=opencl-icd-loader
PKG_VERSION:=2026.05.29
PKG_RELEASE:=1

PKG_SOURCE:=OpenCL-ICD-Loader-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/KhronosGroup/OpenCL-ICD-Loader/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=48fd0c5181db7cd046f4f731d5955694892e10998d49d09ee0d997e7e04fd939

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=opencl-headers
CMAKE_BINARY_SUBDIR:=build
CMAKE_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

TAR_OPTIONS+= --strip-components 1
TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

CMAKE_OPTIONS += \
	-DBUILD_TESTING=OFF \
	-DENABLE_OPENCL_LAYERINFO=OFF \
	-DOPENCL_ICD_LOADER_HEADERS_DIR=$(STAGING_DIR)/usr/include

define Package/opencl-icd-loader
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Video
  TITLE:=OpenCL ICD Loader
  URL:=https://github.com/KhronosGroup/OpenCL-ICD-Loader
  DEPENDS:=+libpthread
endef

define Package/opencl-icd-loader/description
  The Khronos OpenCL ICD Loader. It provides libOpenCL and dispatches the
  OpenCL API to the drivers listed in /etc/OpenCL/vendors.
endef

define Package/opencl-icd-loader/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libOpenCL.so.* $(1)/usr/lib
endef

$(eval $(call BuildPackage,opencl-icd-loader))
