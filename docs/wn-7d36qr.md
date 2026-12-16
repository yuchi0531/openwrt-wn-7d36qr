# I-O DATA WN-7D36QR OpenWrt 移植ドキュメント

対象ツリー: `/mnt/hdd/wn7d36qr-openwrt` (branch `gl-be3600`, base commit `e46ea77`)

## 1. 概要

- 機種: I-O DATA WN-7D36QR (Wi-Fi 7 2+2)
- ハードウェア: IPQ5332 / AP-MI04.1-C2 (4x Cortex-A53)、512 MiB RAM、128 MiB SPI-NAND (GigaDevice GD5F1GM7REYIG, 2 KiB page / 128 KiB block)
- Wi-Fi: 2.4 GHz = IPQ5332 内蔵 (ath12k AHB, board-id `0x42`)、5 GHz = QCN6432 (user PD 2, ath12k hybrid bus, board-id `0x53`)
- Ethernet: 2.5G WAN x1 = RTL8221B (MDIO 6, PPE port 2, `eth0`)、1G LAN x2 = RTL8366SD (MDIO 29, PPE port 1 経由の 2500base-x fixed-link, `eth1`)
- コンソール: UART 3.3V / 115200n8 (`ttyMSM0`, `serial@78af000`)
- ベース: `fivefold3/openwrt-gl-be3600` branch `gl-be3600` (`perceival/openwrt-flint3` の `flint3-be9300` 由来)、target `qualcommbe/ipq53xx`、kernel 6.18.39 `aarch64_cortex-a53`
- NAND ECC は 8/512 を使用 (ベンダー DT は 4/512 だが、同一チップは RD15 でも 8/512 必須で、mainline の snand ID table も `NAND_ECCREQ(8, 512)` を宣言している)

## 2. 実装済み変更とファイル

### DTS / ハードウェア記述

`target/linux/qualcommbe/dts/ipq5332-iodata-wn-7d36qr.dts`

- compatible: `iodata,wn-7d36qr`, `qcom,ipq5332-ap-mi04.1-c2`, `qcom,ipq5332`
- `chosen`: `stdout-path = "serial0:115200n8"`、`bootargs-append = " console=ttyMSM0,115200n8 root=/dev/ubiblock0_1 clk_ignore_unused vmalloc=1G"`
- NAND: `qcom,smem-part`、ECC 8/512、`0:art` を `read-only` にし、fixed-layout nvmem cell を定義
  - `macaddr_art_0`: ART `0x0` (base MAC)、`macaddr_art_6`: ART `0x6`
  - eth0 (PPE port 2) = ART `0x0`、eth1 (PPE port 1) = ART `0x6`、wifi0 = ART `0x0` + 2、wifi1 = ART `0x0` + 3
- MDIO: RTL8221B `ethernet-phy@6` (reset GPIO 51, active low)、RTL8366SD `rtl8366sd@29` (`realtek,rtl8366sd`, reset GPIO 22, active low)。RTL8366SD は clause-22 PHY ではないため `ethernet-phy-*` compatible を付けず mdio_device として登録する
- PPE: `port@2` (WAN, 2500base-x, PHY の out-of-band link status) を `port@1` (LAN, 2500base-x fixed-link 2500M) より先に記述し、netdev を `eth0=WAN` / `eth1=LAN` に固定。RTL8221B は SerDes が 2500base-x (レートマッチング) で動作するため、初期 mode も 2500base-x にする (sgmii 開始だと初回リンクアップ時の interface 切替で phylink が link down のまま復帰しない)
- Wi-Fi:
  - `wifi0` (IPQ5332 2.4G): `qcom,board-id = <0x42>`、`qcom,tgt-mem-mode = <2>`、`qcom,legacy-userpd-bootinfo`、`qcom,bdf-address-offset = <0x1400000>`、firmware `ath12k/IPQ5332/hw1.0/q6_fw1.mdt` + `iu_fw.mdt`
  - `wifi1` (QCN6432 5G): `qcom,board-id = <0x53>`、`qcom,tgt-mem-mode = <2>`、`qcom,legacy-userpd-bootinfo`、`qcom,bdf-address-offset = <0>`、firmware `ath12k/QCN6432/hw1.0/q6_fw2.mdt` + `iu_fw.mdt`
  - 両 radio に `qcom,rproc = <&q6v5_wcss>`、MSI/SMP2P IRQ、MAC nvmem cell を設定
- `q6v5_wcss`: `boot-args = <1 5 3 1 0x2f 2 0>` (WBE.1.4 の raw boot-args。stock WBE.1.3 は長さ 4 の `<1 4 3 1 0x2f 2>` だった)
- GL-BE3600 / WLAN.WBE.1.4 互換の Wi-Fi reserved-memory layout を採用
  - `q6_region` `0x4a900000` 41 MiB (IPQ5332 と QCN6432 で共有)
  - `m3_dump` `0x4d200000` 1 MiB、`q6_etr` `0x4d300000` 1 MiB、`q6_caldb` `0x4d400000` 5 MiB
  - `q6_qcn6432_data` `0x4d900000` 0x1500000 (21 MiB)
  - `m3_dump_qcn6432` `0x4ee00000` 1 MiB、`q6_qcn6432_etr` `0x4ef00000` 1 MiB、`q6_qcn6432_caldb` `0x4f000000` 5 MiB
  - `mlo_mem` `0x4fa00000` 18 MiB、`ramoops` `0x4f600000` 1 MiB
  - stock WN の `0x4ca00000` / `0x4ce00000` レイアウトでは QCN6432 userPD2 が `RESPOND_MEM_REQ` 後に停止したため、GL/WBE.1.4 の配置へ変更した
- LED (`gpio-leds`): `green:wlan2g` GPIO36、`green:wlan5g` GPIO30、`green:internet` GPIO43、`green:router` GPIO37、`green:status1` GPIO34、`green:status2` GPIO24
- ボタン (`gpio-keys-polled`): WPS GPIO35 (`KEY_WPS_BUTTON`)、reset GPIO45 (`KEY_RESTART`)。router/ap/wb mode キー (GPIO39/31/32) は起動時に押下扱いになり failsafe へ入るため意図的に省略
- USB は無効 (ポート未実装 / 筐体カットアウトなし)

### イメージ定義

`target/linux/qualcommbe/image/ipq53xx.mk` (`Device/iodata_wn-7d36qr`)

- `Device/FitImageLzma` + `Device/UbiFit`、`DEVICE_DTS_CONFIG := config@mi04.1-c2` (stock U-Boot 2016.01 の `bootipq` が要求する FIT config)
- `SUPPORTED_DEVICES += iodata,wn-7d36qr qcom,ipq5332-ap-mi04.1-c2`
- `BLOCKSIZE := 128k`、`PAGESIZE := 2048`、`KERNEL_INSTALL := 1`、`KERNEL_SIZE := 6096k`、`IMAGE_SIZE := 52992k`、`NAND_SIZE := 128m`
- `DEVICE_PACKAGES := kmod-ath12k ath12k-firmware-ipq5332 ipq-wifi-iodata_wn-7d36qr kmod-qrtr-smd kmod-phy-realtek kmod-rtl8366sd`

### base-files

- `etc/board.d/01_leds`: wlan2g=`phy0radio`、wlan5g=`phy1radio` (ath12k は `phyNtpt` トリガを登録しないため利用可能な `phyNradio` を使用)、internet=`eth0` netdev (`tx rx link_10 link_100 link_1000 link_2500`)、router default on。status1/status2 は DTS のみで trigger 未設定
- `etc/board.d/02_network`: `lan=eth1`、`wan=eth0`、country `JP` (ART `0x88` は未書き込みの `0xff` のため固定)、label MAC は ART `0x0` (eth0)
- `etc/board.d/03_set_oem_name`: `/tmp/sysinfo/oem_name` に `wn-7d36qr`
- `etc/hotplug.d/firmware/12-ath12k-caldata`: `0:art` から caldata を抽出
  - 2.4 GHz (`ath12k/IPQ5332/hw1.0/cal-ahb-c000000.wifi.bin`): offset `0x1000`、length `0xf800`
  - 5 GHz (`ath12k/QCN6432/hw1.0/cal-ahb-soc@0:wifi-qcn6432.bin`): offset `0x12800`、length `0x18800`
  - 両方とも実機の vendor caldata (`IPQ5332/caldata.bin` / `qcn6432/caldata_1.b0053`) と bdwlan サイズに一致する exact 長
- `etc/hotplug.d/ieee80211/31-gl-be3600-rproc-coredump`: WN も対象に追加。`q6wcss` の coredump を `inline` から `enabled` に変更し、ファームウェアクラッシュ時に 5 分間 Wi-Fi が止まるのを防ぐ
- `lib/upgrade/platform.sh`:
  - `platform_do_upgrade`: `CI_UBIPART="rootfs"`、stock の legacy `ubi_rootfs` / `wifi_fw` UBI volume を削除して `nand_do_upgrade`
  - `platform_check_image`: FIT (`d00dfeed`) を拒否し、`nand_do_platform_check "iodata_wn-7d36qr"`

### RTL8366SD ドライバ

`package/kernel/rtl8366sd/` (`Makefile`, `src/Makefile`, `src/rtl8366sd.c`)

- 最小の非 DSA MDIO ドライバ (`AUTOLOAD` 42)。`realtek,rtl8366sd`
- MDIO 29 経由の Realtek indirect SMI (reg `0x1f=0x0e`, `0x17=addr`, `0x15=cmd`, `0x18=data`, `0x19=read data`)
- GPIO22 reset (assert low 100ms → release high 100ms)
- chip detect: `0x13c2=0x0249` で unlock し `0x1300/0x1301` を読む。実機は `0x6642` / version `0x0020` → chipType 4 (`0x6853`/`0x1181` は chipType 5)
- chipType 4 初期化: 1545 byte の 8051 microcode table を `0xe000..0xe608` へ書き込み (vendor の meter loop は意図的に省略)
- port16 HSGMII を 2500M full duplex / link up / nway off に固定 (PPE port1 の 2500base-x fixed-link と対向)
- VLAN1 flat untagged forwarding (全有効 port、PVID=1、egress untagged、ingress/egress VLAN filter)
- LAN PHY0/1/2 の admin enable (OCP 経由で BMCR bit11 clear / bit9 set。OCP PHY ID `0x001cc943`)
- LED CFG0 (`0x1b0e`) の bit0 を設定
- 外部 LAN PHY のリンク状態 (OCP `0xa434` の link/duplex/speed) を読み取り、PPE CPU ポート (`eth1`、fixed-link 2500base-x) の `ethtool_ops.get_link_ksettings` をラップして実リンク速度を返す。LuCI で `eth1` が内部 2.5G ではなく接続中の LAN ポート速度 (例: 1Gbps) と表示される。PHY0/1/2 の状態は sysfs `port_status` で確認できる

### ath12k パッチ・ファームウェア・board data

- `package/kernel/mac80211/patches/ath12k/332-ath12k-allow-dt-qmi-target-mem-mode.patch`: DT の `qcom,tgt-mem-mode=<2>` を `ath12k_qmi_init_service()` で読み、QMI host_cap の `mem_cfg_mode` (TLV 0x1C) に渡す。`ab->target_mem_mode` は profile lookup 用にそのまま
- `files/lib/firmware/ath12k/{IPQ5332,QCN6432}/hw1.0/`: GL-BE3600 ツリー由来の **WBE.1.4** ファームウェア (`WLAN.WBE.1.4-01734-QCAHKSWPL_SILICONZ-1`) を同梱。mainline ath12k の patch 310 (legacy userPD bootinfo) / 320 (QCN6432 hybrid bus) の ABI に必要。stock WN の WBE.1.3 では rootPD が `err_smem_ver.2.1` で失敗した
- `package/firmware/ipq-wifi/`: `ALLWIFIBOARDS` に `iodata_wn-7d36qr` を追加し `board-iodata_wn-7d36qr.ipq5332` をインストール。WN stock の 2.4G `bdwlan` 群から生成した board-2.bin (board-id `0x12,0x13,0x16,0x1b,0x41,0x42,0x43,0xff` を収録)
- `files/lib/firmware/ath12k/QCN6432/hw1.0/board-2.bin`: WN stock の QCN6432 `bdwlan` 群から生成した board-2.bin (board-id `0x50..0x54,0x60,0x61,0x70,0x90,0x91,0xb0,0xb1,0xff` を収録、`0x53` を含む)
- board-id は 2.4G `0x42` / 5G `0x53` を使用。`0x53` は実機で動作確認済みで、stock U-Boot env の `cnss2.bdf_pci0=0x054` は不要

### ビルド設定

`configs/wn7d36qr.config`

```
# OpenWrt for I-O DATA WN-7D36QR (IPQ5332 / AP-MI04.1-C2)
#   cp configs/wn7d36qr.config .config && make defconfig && make -j$(nproc)
CONFIG_TARGET_qualcommbe=y
CONFIG_TARGET_qualcommbe_ipq53xx=y
CONFIG_TARGET_qualcommbe_ipq53xx_DEVICE_iodata_wn-7d36qr=y
CONFIG_TARGET_ROOTFS_INITRAMFS=y
CONFIG_PACKAGE_luci=y
```

## 3. ビルド方法

```
cd /mnt/hdd/wn7d36qr-openwrt
cp configs/wn7d36qr.config .config
make defconfig
make -j$(nproc)
```

成果物 (`bin/targets/qualcommbe/ipq53xx/`):

| ファイル | 用途 |
|---|---|
| `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-initramfs-uImage.itb` | U-Boot TFTP で RAM 起動する initramfs (今回の書き込み経路) |
| `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-sysupgrade.bin` | `sysupgrade` 用 (tar 形式、実機書き込みに使用) |
| `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-factory.ubi` | ビルドはされるが単独フラッシュ・検証は未実施 |
| `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-uImage.itb` | NAND 用 kernel FIT (UbiFit) |
| `.manifest`, `profiles.json`, `sha256sums`, `config.buildinfo`, `packages/` | メタデータ・パッケージ |

## 4. 書き込み・アップグレード

実機で検証した経路は **U-Boot TFTP で initramfs を RAM 起動 → OpenWrt 上で `sysupgrade -n`**。

1. UART コンソール (3.3V, 115200n8) で autoboot を中断し、TFTP で initramfs をロードする。
   stock U-Boot の TFTP 環境は `ipaddr=192.168.10.10`、`serverip=192.168.10.1`、netmask `255.255.255.0`。

   ```
   setenv ipaddr 192.168.10.10
   setenv serverip 192.168.10.1
   tftpboot 0x47000000 openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-initramfs-uImage.itb
   bootm 0x47000000
   ```

   - ロードアドレスは **`0x47000000`** を使う。`0x44000000` は 14 MB の FIT と展開後カーネル末尾 (`0x440e1808`) が重なるため不可。
   - stock `bootipq` は FIT を `0x50000000` にロードし、TFTP script のロードアドレスは `0x42000000`。
2. RAM 起動した OpenWrt に sysupgrade イメージを転送し (`/tmp` 等)、

   ```
   sysupgrade -n /tmp/openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-sysupgrade.bin
   ```

   `-n` は設定を消去する。sysupgrade は `rootfs` MTD (OpenWrt の smem-part 登録順で現在 `mtd20`) に UBI の `kernel` / `rootfs` / `rootfs_data` volume を書き、`CI_UBIPART="rootfs"` で stock の legacy `ubi_rootfs` / `wifi_fw` volume を削除する。再起動後は stock U-Boot の `bootipq` が FIT の `config@mi04.1-c2` を選び、DTS の `chosen bootargs-append` にある `root=/dev/ubiblock0_1` で起動する。
3. `factory.ubi` はビルドされるが、単独での書き込み・検証はしていない。`platform_check_image` は FIT/factory イメージを sysupgrade 用として拒否する。

注意点:

- **`0:ART` は絶対に write/erase しない**。書き込み前後で md5 (`9c5ed9476c8105aa340e5f2fb2a469ef`) を確認する。
- stock U-Boot の `bootargs` / `bootcmd` には `cnss2.*` (例: `cnss2.bdf_pci0=0x054`) が残っているが、mainline カーネルは無視する。変更不要。
- stock→OpenWrt の直接アップグレードは未検証 (RAM initramfs 経由の経路のみ)。復旧・リストアには全 NAND ダンプおよび stock firmware v2.4.1 を使用できる。

### リカバリ

- UART で autoboot を中断し、上記の TFTP initramfs を `0x47000000` にロードして `bootm 0x47000000`。そこから再度 `sysupgrade` する。
- 復旧には事前の全 NAND ダンプ (stock firmware v2.4.1 のイメージを含む) を使用する。stock v2.4.1 の `flash.scr` は `0:SBL1`〜`0:APPSBL`、`rootfs`、`wifi_fw` を書き、`_1` スロット、`0:ART`、`0:LICENSE`、`fact_config`、`idmkey` は書き込まない。

## 5. テスト・検証手順

シリアルコンソール:

```
picocom -b 115200 /dev/ttyUSB0
```

Wi-Fi (初期状態では両 radio とも disabled):

```
iw dev
iw phy
uci set wireless.default_radio0.disabled=0
uci set wireless.default_radio1.disabled=0
uci commit wireless
wifi up
iw dev
logread | tail -40
```

- 期待値: `phy0-ap0` (2.4G) / `phy1-ap0` (5G) が `type AP` になり、hostapd ログに `AP-ENABLED` が出る (2.4G ch1 20MHz、5G ch36 80MHz のデフォルト設定)。
- `iw reg get` で country `JP` (02_network の `ucidef_set_country "JP"`)。

有線 LAN (1Gbps ポートに PC を接続し、PC から):

```
ping 192.168.1.1
```

NAND / UBI / ART 確認:

```
cat /proc/mtd
ubinfo -a
md5sum /dev/mtd18ro
```

- 期待値: `0:art` (mtd18) の md5 が `9c5ed9476c8105aa340e5f2fb2a469ef`。OpenWrt の UBI は `rootfs` (mtd20) に attach され、`kernel` / `rootfs` / `rootfs_data` の 3 volume が見える。

LED:

```
ls /sys/class/leds
for l in /sys/class/leds/*; do echo "$l $(cat $l/trigger)"; done
```

- 期待値: `green:wlan2g`, `green:wlan5g`, `green:internet`, `green:router`, `green:status1`, `green:status2`。wlan2g/wlan5g は `phy0radio`/`phy1radio`、internet は `eth0` netdev trigger、router は default on、status1/status2 は trigger 未設定。

dmesg 確認:

```
dmesg | grep -iE 'rtl8366sd|RTL8221B|qcom_ppe|ath12k|qmi'
```

- RTL8366SD: `chip id 0x6642 version 0x0020`、`chipType4 8051 microcode loaded`、`port16 HSGMII 2.5G force-link configured`、`VLAN1 flat untagged forwarding configured`、`OCP PHY ID 0x001cc943`、`PHY0/1/2 admin enabled BMCR=0x1340`、`LED CFG0 before=0x7776` → `after=0x7777`、`RTL8366SD switch init done (chipType 4)`
- WAN PHY: `PHY [90000.mdio-1:06] driver [RTL8221B-VB-CG 2.5Gbps PHY]`
- PPE: `eth1: configuring for fixed/2500base-x link mode` → `Link is Up - 2.5Gbps/Full`、`eth0: configuring for phy/2500base-x link mode` → `Link is Up - 1Gbps/Full`
- ath12k: `board_id 0x42` (IPQ5332) と `board_id 0x53` (QCN6432)、`QMI target memory mode 2 from device tree`、`fw_build_id ... WLAN.WBE.1.4-01734-QCAHKSWPL_SILICONZ-1`、両方 `qmi firmware ready`

MAC と ART の対応:

```
cat /sys/class/net/eth0/address
cat /sys/class/net/eth1/address
```

- 期待値: `eth0` = ART `0x0` の MAC、`eth1` = ART `0x6` の MAC。

## 6. 検証結果と既知の制限

確認済み:

- U-Boot TFTP initramfs RAM 起動 (`tftpboot 0x47000000` → `bootm 0x47000000`) と、そこからの `sysupgrade -n` による NAND 書き込み・再起動
- stock U-Boot `bootipq` による OpenWrt FIT (`config@mi04.1-c2`) の起動
- 2.4 GHz / 5 GHz Wi-Fi AP (board-id `0x42` / `0x53`、`phy0-ap0` / `phy1-ap0` AP-ENABLED)
- 1Gbps LAN ポートでの通信 (`eth1` = PPE port 1 fixed-link 2500base-x + RTL8366SD 経由、LAN から 192.168.1.1 へ到達)
- RTL8366SD の検出・chipType4 初期化・port16 2.5G 固定・VLAN1 設定・LAN PHY enable
- WAN の RTL8221B プローブ (driver `RTL8221B-VB-CG 2.5Gbps PHY`)
- ART が無変更で md5 が一致すること (`md5sum /dev/mtd18ro`)
- TFTP initramfs 経由の復旧経路

既知の制限・未検証:

- WAN の 2.5G 速度・リンクは未検証 (2.5G NIC / ケーブルが手元にない)
- LAN ジャック 2 個のうち 1 個のみ確認、もう 1 個は個別未検証 (RTL8366SD の UTP port0/1 はいずれも VLAN1 に属する)
- 物理ボタン押下は未検証 (`gpio_button_hotplug` はロード済み、DTS に reset/WPS あり)
- USB はポート未実装・筐体カットアウトなしのため対象外
- `factory.ubi` は単独フラッシュ・検証未実施
- stock firmware からの直接アップグレード (stock→OpenWrt) は未検証 (RAM initramfs 経由のみ)
- `iw reg get` の country 設定は 02_network で `JP` 固定 (ART `0x88` は `0xff`)

## 7. リカバリ・バックアップ

| パーティション | オフセット | サイズ | mtd (stock / OpenWrt) | 内容・扱い |
|---|---|---|---|---|
| `0:SBL1` | `0x00000000` | `0x00180000` | mtd0 | 一次ブートローダ。書き換えず全 NAND ダンプでバックアップ |
| `0:SBL1_1` | `0x00180000` | `0x00180000` | mtd1 | SBL1 予備スロット |
| `0:MIBIB` | `0x00300000` | `0x00100000` | mtd2 | パーティションテーブル。バックアップ必須、`mibib_reload` 等で破壊しない |
| `0:BOOTCONFIG` | `0x00400000` | `0x00080000` | mtd3 | A/B ブート設定 |
| `0:BOOTCONFIG1` | `0x00480000` | `0x00080000` | mtd4 | A/B ブート設定 1 |
| `0:QSEE` | `0x00500000` | `0x00380000` | mtd5 | TrustZone |
| `0:QSEE_1` | `0x00880000` | `0x00380000` | mtd6 | QSEE 予備 |
| `0:DEVCFG_1` | `0x00c00000` | `0x00080000` | mtd7 | Devcfg 予備 |
| `0:DEVCFG` | `0x00c80000` | `0x00080000` | mtd8 | Devcfg |
| `0:TME` | `0x00d00000` | `0x00080000` | mtd9 | TME |
| `0:TME_1` | `0x00d80000` | `0x00080000` | mtd10 | TME 予備 |
| `0:CDT_1` | `0x00e00000` | `0x00080000` | mtd11 | CDT 予備 |
| `0:CDT` | `0x00e80000` | `0x00080000` | mtd12 | CDT (DDR/CDT) |
| `0:APPSBLENV` | `0x00f00000` | `0x00080000` | mtd13 | U-Boot 環境変数 (TFTP env、cnss2 bootargs を含む) |
| `0:APPSBL_1` | `0x00f80000` | `0x00180000` | mtd14 | U-Boot 予備スロット |
| `0:APPSBL` | `0x01100000` | `0x00180000` | mtd15 | stock U-Boot 2016.01。書き換えない |
| `0:ETHPHYFW` | `0x01280000` | `0x00100000` | mtd16 | Ethernet PHY firmware (実機は空) |
| `0:TRAINING` | `0x01380000` | `0x00080000` | mtd17 | NAND training |
| `0:ART` | `0x01400000` | `0x00200000` | mtd18 | **read-only / 絶対に write・erase しない**。MAC (`0x0`, `0x6`)、2.4G caldata `0x1000` len `0xf800`、5G caldata `0x12800` len `0x18800`。md5 `9c5ed9476c8105aa340e5f2fb2a469ef` |
| `0:LICENSE` | `0x01600000` | `0x00040000` | mtd19 | ライセンス領域 |
| `rootfs_1` | `0x01640000` | `0x03420000` | stock mtd20 / OpenWrt mtd21 | stock の予備 rootfs (fallback)。OpenWrt では未使用 |
| `rootfs` | `0x04a60000` | `0x033c0000` | stock mtd21 / OpenWrt mtd20 | OpenWrt の UBI 領域 (`kernel` / `rootfs` / `rootfs_data`)。sysupgrade の書き込み先 |
| `fact_config` | `0x07e20000` | `0x00040000` | mtd22 | 工場設定 (個体情報) |
| `idmkey` | `0x07e60000` | `0x00020000` | mtd23 | 個体キー |

補足:

- stock kernel は UBI volume を `wifi_fw` / `kernel` / `ubi_rootfs` / `rootfs_data` として mtd24〜27 に見せる。OpenWrt では `rootfs` (mtd20) に UBI を attach し、`kernel` / `rootfs` / `rootfs_data` の 3 volume を使う。sysupgrade 時に stock の `ubi_rootfs` / `wifi_fw` は削除される。
- パーティション名は stock DTS が大文字 (`0:ART` 等)、mainline のログでは小文字 (`0:art` 等) で表示される。
- バックアップは全 NAND ダンプ (少なくとも `0:ART`、`0:MIBIB`、ブートローダ一式、`rootfs` / `rootfs_1`、工場設定) を取得し、復旧には stock firmware v2.4.1 とダンプを併用する。MIBIB の再書き込みや `0:ART` への書き込みは行わない。
