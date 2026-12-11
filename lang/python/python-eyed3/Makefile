#
# Copyright (C) 2019-2021 CZ.NIC, z. s. p. o. (https://www.nic.cz/)
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=python-eyed3
PKG_VERSION:=0.9.10
PKG_RELEASE:=1

PYPI_NAME:=eyed3
#PYTHON3_PKG_WHEEL_NAME:=eyed3
PKG_HASH:=829e92f22789259ebf91421374ae61033a03b8b2c4534d6d1b1d056059067dd1

PKG_MAINTAINER:=Tim Dodge <tim@dodge.me.uk>
PKG_LICENSE:=GPL3
PKG_LICENSE_FILES:=LICENSE

include $(TOPDIR)/feeds/packages/lang/python/pypi.mk
include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/python/python3-package.mk

define Package/python3-eyed3
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=Python tool for working with audio files
  URL:=https://eyed3.readthedocs.io/
  DEPENDS:= \
	+python3 \
	+python3-filetype \
	+python3-deprecation \
	+python3-yaml
endef

define Package/python3-eyed3/description
  Python tool for working with audio files
endef

$(eval $(call Py3Package,python3-eyed3))
$(eval $(call BuildPackage,python3-eyed3))
$(eval $(call BuildPackage,python3-eyed3-src))
