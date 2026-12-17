include $(TOPDIR)/rules.mk

PKG_NAME:=opencl-headers
PKG_VERSION:=2026.05.29
PKG_RELEASE:=1

PKG_SOURCE:=OpenCL-Headers-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/KhronosGroup/OpenCL-Headers/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=d9e6c48357de5002da11ce45de600e0c3ffe6ab4f628a3b9fe2b38603161658a

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

CMAKE_BINARY_SUBDIR:=build
CMAKE_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

TAR_OPTIONS+= --strip-components 1
TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

CMAKE_OPTIONS += \
	-DBUILD_TESTING=OFF

define Package/opencl-headers
  SECTION:=devel
  CATEGORY:=Development
  TITLE:=OpenCL Headers
  URL:=https://github.com/KhronosGroup/OpenCL-Headers
  BUILDONLY:=1
endef

define Package/opencl-headers/description
  Khronos OpenCL C API header files.
endef

define Package/opencl-headers/install
	true
endef

$(eval $(call BuildPackage,opencl-headers))
