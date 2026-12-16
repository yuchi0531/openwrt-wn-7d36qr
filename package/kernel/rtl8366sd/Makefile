# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=rtl8366sd
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0
PKG_MAINTAINER:=OpenWrt WN-7D36QR port

include $(INCLUDE_DIR)/package.mk

define KernelPackage/rtl8366sd
  SUBMENU:=Other modules
  TITLE:=Realtek RTL8366SD switch MDIO driver
  FILES:=$(PKG_BUILD_DIR)/rtl8366sd.ko
  AUTOLOAD:=$(call AutoLoad,42,rtl8366sd)
endef

define KernelPackage/rtl8366sd/description
  Minimal non-DSA MDIO driver for the Realtek RTL8366SD switch family:
  reset, chip detection, chipType4 init, HSGMII 2.5G port16 fixed link,
  flat VLAN1 forwarding, PHY admin enable, OCP access helpers and
  external LAN link speed reporting through the PPE CPU port ethtool ops.
endef

define Build/Compile
	$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" modules
endef

$(eval $(call KernelPackage,rtl8366sd))
