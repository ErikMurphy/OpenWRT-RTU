include $(TOPDIR)/rules.mk

PKG_NAME:=sdb
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=git@github.com:ErikMurphy/Student-Database.git
PKG_SOURCE_DATE:=2026-12-14-1
PKG_SOURCE_VERSION:=253e24a982b0584836482d9aff5313f15432540c
PKG_MIRROR_HASH:= skip

PKG_MAINTAINER:= Erik Murphy <erikmurphy45@gmail.com>

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
SECTION:=RTU
CATEGORY:=RTU
DEPENDS:=
TITLE:=Simple student database
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))



