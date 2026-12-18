include $(TOPDIR)/rules.mk

PKG_NAME:=libglvnd
PKG_VERSION:=1.7.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL_FILE:=$(PKG_NAME)-v$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://gitlab.freedesktop.org/glvnd/libglvnd/-/archive/v$(PKG_VERSION)
PKG_HASH:=35e2829c5ade9191a27b11eb152c61ea7886fbb7b6ea76e46a88dd9dcc32b34a

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=README.md

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

TAR_OPTIONS+= --strip-components 1
TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

define Package/libglvnd
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Video
  TITLE:=GL Vendor-Neutral Dispatch library
  URL:=https://gitlab.freedesktop.org/glvnd/libglvnd
  DEPENDS:=+libpthread
endef

define Package/libglvnd/description
  libglvnd provides libEGL, libGLESv1_CM, libGLESv2 and libOpenGL, and
  dispatches their calls to the EGL vendor libraries listed in
  /usr/share/glvnd/egl_vendor.d, so that the drivers of several vendors
  can be installed side by side.
endef

MESON_ARGS += \
	-Dx11=disabled \
	-Dglx=disabled \
	-Degl=true \
	-Dgles1=true \
	-Dgles2=true \
	-Dhgl=false \
	-Dheaders=true

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/lib*.so* $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/*.pc $(1)/usr/lib/pkgconfig
endef

define Package/libglvnd/install
	$(INSTALL_DIR) $(1)/usr/lib $(1)/usr/share/glvnd/egl_vendor.d
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/lib*.so.* $(1)/usr/lib
endef

$(eval $(call BuildPackage,libglvnd))
