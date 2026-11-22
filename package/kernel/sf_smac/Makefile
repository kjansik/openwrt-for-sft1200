include $(TOPDIR)/rules.mk

PKG_NAME:=sf_smac
PKG_RELEASE:=2
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/package.mk

define KernelPackage/sf_smac
  SUBMENU:=Wireless Drivers
  TITLE:=SIFLOWER sf19a28 wireless driver
  DEPENDS:=@TARGET_siflower_sf19a2890 +kmod-cfg80211 +@DRIVER_11N_SUPPORT +@DRIVER_11AC_SUPPORT
  FILES:= \
	$(PKG_BUILD_DIR)/rf/sf16a18_rf.ko \
	$(PKG_BUILD_DIR)/startcore/startcore.ko \
	$(PKG_BUILD_DIR)/fmac/sf16a18_fmac.ko
  AUTOLOAD:=$(call AutoProbe,startcore sf16a18_rf sf16a18_fmac)
endef

define KernelPackage/sf_smac/config
	if PACKAGE_kmod-sf_smac
		config PACKAGE_SFSMAC_DBGINFO_ALLOCS
			bool "enable dbginfo alloc memory"
			default "y"

		config PACKAGE_SFSMAC_LB_LA_ENABLE
			bool "enable LA function for low band"
			default "n"

		config PACKAGE_SFSMAC_HB_LA_ENABLE
			bool "enable LA function for high band"
			depends on !PACKAGE_SFSMAC_LB_LA_ENABLE
			default "n"

		config PACKAGE_SFUMAC_WIFI_TEST_SCRIPTS
			bool "enable test shell scripts"
			default "n"

		config SF16A18_COOLING_TEMP
			bool "enable openwrt themal control"
			default "n"

		config PACKAGE_SFUMAC_WIFI_ATE_TOOLS
			bool "enable wifi ate tool"
			default "y"

		config PACKAGE_SFUMAC_LB_EXT_PA_SUPPORT
			bool "enable support lb ext pa detect"
			default "y"

		config PACKAGE_SFUMAC_HB_EXT_PA_SUPPORT
			bool "enable support hb ext pa detect"
			default "y"

		config SFFMAC_ENABLE_TOKEN
			bool "enable token for fmac"
			default "y"

		config SFFMAC_ENABLE_RX_MEM_POOL
			bool "enable rx memery pool for fmac"
			default "n"
	endif
endef

EXTRA_KCONFIG = \
	CONFIG_SF16A18_WIFI_MAC_HOST_OFFLOAD=m	\
	CONFIG_SF16A18_WIFI_RF=m \
	CONFIG_SF16A18_WIFI_FULL_MAC=m

SF_ARCH=a28fullmask
SF_UMAC_TYPE=fmac

define KernelPackage/sf_smac/description
 Kernel module to sf16a18 smac && rf.
endef

# This build ships 5 GHz VHT80. The ch_switch guard in siwifi_main.c makes an
# AP and a STA on one 5 GHz radio safe at that width, so the parameter is on by
# default. MODPARAMS ends up in the autoload file the package installs
# (/etc/modules.d/0-sf_smac), which means kmodloader passes it on every boot,
# for a fresh flash and for a sysupgrade alike; /etc/modules.conf stays the
# place to override it (options sf16a18_fmac vht_5g=0 turns the old HT40
# behaviour back on).
MODPARAMS.sf16a18_fmac:=vht_5g=1

NOSTDINC_FLAGS := \
	$(KERNEL_NOSTDINC_FLAGS) \
	-I$(PKG_BUILD_DIR) \
	-I$(STAGING_DIR)/usr/include/mac80211-backport/uapi \
	-I$(STAGING_DIR)/usr/include/mac80211-backport \
	-I$(STAGING_DIR)/usr/include/mac80211/uapi \
	-I$(STAGING_DIR)/usr/include/mac80211 \
	-include backport/autoconf.h \
	-include backport/backport.h

ifndef CONFIG_PACKAGE_SFSMAC_DBGINFO_ALLOCS
EXTRA_KCONFIG += CONFIG_DBG_DUMP=n
endif

ifdef CONFIG_PACKAGE_SFSMAC_LB_LA_ENABLE
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_LA_ENABLE
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_LB_LA_ENABLE
endif

ifdef CONFIG_PACKAGE_SFSMAC_HB_LA_ENABLE
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_LA_ENABLE
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_HB_LA_ENABLE
endif

ifdef CONFIG_PACKAGE_SFUMAC_LB_EXT_PA_SUPPORT
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_LB_EXT_PA_ENABLE
endif

ifdef CONFIG_PACKAGE_SFUMAC_HB_EXT_PA_SUPPORT
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_HB_EXT_PA_ENABLE
endif

ifdef CONFIG_SFFMAC_ENABLE_TOKEN
EXTRA_KCONFIG += CONFIG_SFFMAC_ENABLE_TOKEN=y
NOSTDINC_FLAGS += -DCONFIG_SFFMAC_ENABLE_TOKEN
endif

ifdef CONFIG_SFFMAC_ENABLE_RX_MEM_POOL
EXTRA_KCONFIG += CONFIG_SFFMAC_ENABLE_RX_MEM_POOL=y
NOSTDINC_FLAGS += -DCONFIG_SFFMAC_ENABLE_RX_MEM_POOL
endif

ifdef CONFIG_PACKAGE_SFUMAC_WIFI_ATE_TOOLS
EXTRA_KCONFIG += CONFIG_SF16A18_WIFI_ATE_TOOLS=y
NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_ATE_TOOLS
endif

ifdef CONFIG_PACKAGE_kmod-sf_hnat
NOSTDINC_FLAGS += -DCONFIG_SFAX8_HNAT_DRIVER
endif

NOSTDINC_FLAGS += -DCONFIG_SF16A18_WIFI_RF

ifeq ($(SF_ARCH), a28fullmask)
CONFIG_SF16A18_LMAC_USE_M_SFDSP=y
NOSTDINC_FLAGS += -DCONFIG_SF16A18_LMAC_USE_M_SFDSP
NOSTDINC_FLAGS += -DCONFIG_SFA28_FULLMASK
endif

#if driver is final release
#EXTRA_KCONFIG += CONFIG_SF16A18_RELEASE=y

ifdef CONFIG_MEMORY_OPTIMIZE
#use 32 tx queue count to balance the memory and the speed
#EXTRA_KCONFIG += CONFIG_SF16A18_TXQ_MAX_CNT=32
EXTRA_KCONFIG += CONFIG_WIFI_LITE_MEMORY=y
endif

ifdef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-A28-HWA
#CONFIG_DUAL_ANTENNA_CALIBRATE=y
endif
CONFIG_DUAL_ANTENNA_CALIBRATE=y
ifdef CONFIG_DUAL_ANTENNA_CALIBRATE
EXTRA_KCONFIG += CONFIG_DUAL_ANTENNA_CALIBRATE=y
endif
ifdef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-AC28CSD
CONFIG_DUAL_ANTENNA_CALIBRATE_CSD=y
else
CONFIG_UPDATE_GAIN_TABLE=y
endif
ifdef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-AC28S-CSD
CONFIG_DUAL_ANTENNA_CALIBRATE_CSD=y
else
CONFIG_UPDATE_GAIN_TABLE=y
endif
ifdef CONFIG_DUAL_ANTENNA_CALIBRATE_CSD
EXTRA_KCONFIG += CONFIG_DUAL_ANTENNA_CALIBRATE_CSD=y
endif
ifdef CONFIG_UPDATE_GAIN_TABLE
EXTRA_KCONFIG += CONFIG_UPDATE_GAIN_TABLE=y
NOSTDINC_FLAGS += -DCONFIG_UPDATE_GAIN_TABLE
endif
ifdef CONFIG_POWER_OPTIMIZE
#that must be sync with lmac binaries if defined,here defined 8 to save power
EXTRA_KCONFIG += CONFIG_SF16A18_COOLING_TEMP=y
endif
ifdef CONFIG_SF16A18_COOLING_TEMP
EXTRA_KCONFIG += CONFIG_SF16A18_COOLING_TEMP=y
NOSTDINC_FLAGS += -DCONFIG_SF16A18_COOLING_TEMP
endif
ifeq ($(CONFIG_NEW_LEDS),y)
EXTRA_KCONFIG += CONFIG_SF16A18_WIFI_LED=y
EXTRA_KCONFIG += CONFIG_SF19A28_WIFI_LED=y
endif
EXTRA_KCONFIG += CONFIG_SIWIFI_ACS_INTERNAL=y
#EXTRA_KCONFIG += CONFIG_SIWIFI_IGMP=y
#CONFIG_SIWIFI_TEMPERATURE_CONTROL=y
ifdef CONFIG_SIWIFI_TEMPERATURE_CONTROL
EXTRA_KCONFIG += CONFIG_SIWIFI_TEMPERATURE_CONTROL=y
endif

SFWIFI_COMPILE_TIME=$(shell date +%s)
NOSTDINC_FLAGS += -DCONFIG_COMPILE_TIME=$(SFWIFI_COMPILE_TIME)

NOSTDINC_FLAGS += \
	-I$(PKG_BUILD_DIR)

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
	$(CP) -r ./config $(PKG_BUILD_DIR)/
	$(CP) -r ./test $(PKG_BUILD_DIR)/
	$(CP) ./src/bb_src/ $(PKG_BUILD_DIR)/fmac/ -rf
endef

define Build/Compile
	+$(KERNEL_MAKE) $(PKG_JOBS) \
		M="$(PKG_BUILD_DIR)" \
		DRV_PATH="$(PKG_BUILD_DIR)" \
		NOSTDINC_FLAGS="$(NOSTDINC_FLAGS)" \
		$(EXTRA_KCONFIG) \
		modules
endef

define KernelPackage/sf_smac/install
	$(INSTALL_DIR) $(1)/lib/firmware
	cp \
		$(PKG_BUILD_DIR)/config/siwifi_aetnensis.ini \
		$(PKG_BUILD_DIR)/config/siwifi_settings.ini \
		$(PKG_BUILD_DIR)/config/tx_adjust_gain_table.bin \
		$(PKG_BUILD_DIR)/config/$(SF_ARCH)/agcram.bin \
		$(PKG_BUILD_DIR)/config/$(SF_ARCH)/agcram_24g.bin \
		$(PKG_BUILD_DIR)/config/$(SF_ARCH)/ldpcram.bin \
		$(1)/lib/firmware

ifdef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-A28-HWA
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/1.10.003T/rf_pmem.bin $(1)/lib/firmware
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/1.10.003T/rf_default_reg.bin $(1)/lib/firmware
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf_rf_expa_config_hwa.ini $(1)/lib/firmware/sf_rf_expa_config.ini
else
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/rf_pmem.bin $(1)/lib/firmware
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/rf_default_reg.bin $(1)/lib/firmware
ifdef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-AC10
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf_rf_expa_config_ac10.ini $(1)/lib/firmware/sf_rf_expa_config.ini
else ifdef CONFIG_TARGET_siflower_sf19a2890_DEVICE_glinet_gl-sft1200
	# GL-SFT1200 stock firmware ships the "single" PA/LNA switch table
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf_rf_expa_config_single.ini $(1)/lib/firmware/sf_rf_expa_config.ini
else
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf_rf_expa_config.ini $(1)/lib/firmware/sf_rf_expa_config.ini
endif
endif

	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/dig_gaintable.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/dig_gaintable_expa.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/default_hb_txpower_table.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/default_lb_txpower_table.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/default_hb_txpower_table_expa.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/default_hb_txpower_table_expa_low_power.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/default_lb_txpower_table_expa.ini $(1)/lib/firmware
	cp  $(PKG_BUILD_DIR)/config/$(SF_ARCH)/rf_gain_table.ini $(1)/lib/firmware
	cp $(PKG_BUILD_DIR)/config/cali_table/default_txpower_calibrate_table.bin $(1)/lib/firmware

#ifndef CONFIG_TARGET_siflower_sf19a28_fullmask_SF19A28-REP
	cp $(PKG_BUILD_DIR)/config/cali_table/default_txpower_calibrate_expa_table.bin $(1)/lib/firmware
#endif

	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/rf_trx_path.ini $(1)/lib/firmware

ifdef CONFIG_SIWIFI_TEMPERATURE_CONTROL
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/temperature_control.ini $(1)/lib/firmware
endif
	cp $(PKG_BUILD_DIR)/config/cali_table/txp_offset_sleepmode_low.ini $(1)/lib/firmware
ifdef CONFIG_DUAL_ANTENNA_CALIBRATE
	cp $(PKG_BUILD_DIR)/config/cali_table/txp_offset_sleepmode_low_second.ini $(1)/lib/firmware
endif
	$(INSTALL_DIR) $(1)/usr/bin
	cp $(PKG_BUILD_DIR)/config/cali_table/txpower_calibrate_table.sh $(1)/usr/bin
	cp $(PKG_BUILD_DIR)/config/cali_table/txpower_calibrate_table.txt $(1)/usr/bin
	cp $(PKG_BUILD_DIR)/config/sfwifi-a28.sh $(1)/lib/sfwifi.sh
	$(INSTALL_DIR) $(1)/bin
	cp $(PKG_BUILD_DIR)/config/sfwifi $(1)/bin/
	cp $(PKG_BUILD_DIR)/config/rfcmd_err $(1)/bin/
	cp $(PKG_BUILD_DIR)/config/reload_wifi.sh $(1)/bin/
ifdef CONFIG_MEMORY_OPTIMIZE
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/memory-opt/sf1688_lb_fmac.bin $(1)/lib/firmware/
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/memory-opt/sf1688_hb_fmac.bin $(1)/lib/firmware/
else
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf1688_lb_fmac.bin $(1)/lib/firmware/
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/sf1688_hb_fmac.bin $(1)/lib/firmware/
endif


ifndef CONFIG_FLASH_OPTIMIZE
	$(INSTALL_DIR) $(1)/sbin
	cp $(PKG_BUILD_DIR)/config/rf_recali.sh $(1)/sbin/
	cp $(PKG_BUILD_DIR)/config/$(SF_ARCH)/rf_check/* $(1)/sbin/
	$(INSTALL_DIR) $(1)/bin
endif

ifdef CONFIG_PACKAGE_SFUMAC_WIFI_TEST_SCRIPTS
	cp -r $(PKG_BUILD_DIR)/test/. $(1)/bin/
	cp -r $(PKG_BUILD_DIR)/test/rf_test/. $(1)/bin/
endif

ifndef CONFIG_PACKAGE_siwifitools
	cp $(PKG_BUILD_DIR)/config/siwifi_umh_nothing.sh  $(1)/bin/siwifi_umh.sh
endif

endef

$(eval $(call KernelPackage,sf_smac))
