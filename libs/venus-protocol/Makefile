include $(TOPDIR)/rules.mk

PKG_NAME:=venus-protocol
PKG_VERSION:=1.1.3
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://gitlab.freedesktop.org/virgl/venus-protocol.git
PKG_SOURCE_VERSION:=ca19b6358d7cc491bc3e4de76f04c6700876a8fa
PKG_MIRROR_HASH:=e2f2dc747413103d97e8dbbaa5cb9530f88d5e1743ba4366d7141dc497b11d07

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=meson.build

PKG_INSTALL:=1
PKG_BUILD_DEPENDS:=python3/host python-mako/host

MESON_USE_STAGING_PYTHON:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/python/python3-host.mk
include $(INCLUDE_DIR)/meson.mk

MESON_VARS += PYTHONPATH="$(HOST_PYTHON3PATH)"
MESON_ARGS += -Dwerror=false

define Package/venus-protocol
  SECTION:=devel
  CATEGORY:=Development
  TITLE:=Venus Vulkan protocol headers
  URL:=https://gitlab.freedesktop.org/virgl/venus-protocol
  BUILDONLY:=1
endef

define Package/venus-protocol/description
  Generated headers of the Venus protocol, which carries Vulkan calls over
  virtio-gpu between a guest driver and the host renderer.
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/venus-protocol $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/venus-protocol.pc $(1)/usr/lib/pkgconfig/
endef

define Package/venus-protocol/install
	true
endef

$(eval $(call BuildPackage,venus-protocol))
