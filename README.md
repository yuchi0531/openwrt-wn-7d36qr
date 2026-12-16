# I-O DATA WN-7D36QR 向け OpenWrt

I-O DATA **WN-7D36QR** (IPQ5332 / AP-MI04.1-C2 ベースの Wi-Fi 7 ルーター) 向けの
OpenWrt コミュニティ移植です。ビルド可能なツリー一式を含みます。

- ベース: [fivefold3/openwrt-gl-be3600](https://github.com/fivefold3/openwrt-gl-be3600)
  (`gl-be3600` ブランチ、target `qualcommbe/ipq53xx`、kernel 6.18.39 `aarch64_cortex-a53`)
- さらに上流のベース: [perceival/openwrt-flint3](https://github.com/perceival/openwrt-flint3)
  (`flint3-be9300` at `b12c854`)
- 詳細な実装メモ・検証手順・パーティション表: [docs/wn-7d36qr.md](docs/wn-7d36qr.md)

> [!WARNING]
> **非公式のコミュニティ移植です。I-O DATA、GL.iNet、OpenWrt プロジェクトとは
> 提携・承認・サポート関係はありません。** 現状のまま提供され、保証はありません。
> ファームウェア書き込みは文鎮化や保証喪失のリスクがあります。
> **書き込み前に NAND 全体 (特に `0:ART`) を必ずバックアップしてください。**
> `0:ART` は無線キャリブレーションと MAC アドレスを含む個体固有領域で、復元できません。

## 対応状況

| 項目 | 状態 |
|---|---|
| Wi-Fi 2.4 GHz (IPQ5332 内蔵, ath12k AHB) | AP 動作確認済み。board-id `0x42`、country `JP`。caldata は ART `0x1000` |
| Wi-Fi 5 GHz (QCN6432, ath12k hybrid bus) | AP 動作確認済み。board-id `0x53`、country `JP`。WBE.1.4 ファームウェアを使用、caldata は ART `0x12800` |
| LAN 1G x2 (RTL8366SD, `eth1`) | `kmod-rtl8366sd` で初期化。1 ポートで通信確認済み、もう 1 ポートは個別未検証 |
| WAN 2.5G (RTL8221B, `eth0`) | ドライバプローブは確認済み。2.5G のリンク・速度は未検証 (2.5G 環境なし) |
| NAND 起動 / sysupgrade / TFTP 復旧 | 確認済み。stock U-Boot `bootipq` (`config@mi04.1-c2`)、`sysupgrade -n`、TFTP initramfs 復旧 |
| UART / MAC / ART | 確認済み。UART 3.3V 115200n8、MAC は ART `0x0`/`0x6`、ART は無変更で md5 一致 |
| LED / ボタン | LED 6 個と reset/WPS を DTS/board.d に定義。ボタンの物理押下は未検証 |
| country | `JP` 固定 (ART `0x88` は未書き込みの `0xff`) |
| USB | 対象外 (ポート未実装、筐体カットアウトなし) |
| factory.ubi | ビルドはされるが、単独フラッシュ・検証は未実施 |
| stock firmware からの直接アップグレード | 未検証 (TFTP initramfs 経由の経路のみ確認) |

## ハードウェア

| ブロック | 詳細 |
|---|---|
| SoC | Qualcomm IPQ5332 (IPQ5312 として認識)、4x Cortex-A53、ボード AP-MI04.1-C2 |
| RAM | 512 MiB DDR4 |
| フラッシュ | 128 MiB SPI-NAND、GigaDevice GD5F1GM7REYIG (2 KiB page / 128 KiB block、ECC 8/512) |
| Wi-Fi 2.4 GHz | IPQ5332 内蔵 2x2 (ath12k AHB、board-id `0x42`) |
| Wi-Fi 5 GHz | QCN6432 2x2 (user PD 2 の hybrid bus、ath12k、board-id `0x53`) |
| Ethernet | WAN: RTL8221B 2.5GBASE-T (MDIO 6, PPE port 2) / LAN: RTL8366SD 1G x2 (MDIO 29, PPE port 1 経由、port16 は 2500M) |
| UART | 3.3V、115200n8 (`ttyMSM0`) |
| USB | USB コネクタなし (実装されていない) |
| LED | wlan2g / wlan5g / internet / router / status1 / status2 |
| ボタン | reset / WPS のみ (router/ap/wb モードキーは起動時 failsafe 回避のため省略) |

## ビルド

```
cp configs/wn7d36qr.config .config
make defconfig
make -j$(nproc)
```

成果物は `bin/targets/qualcommbe/ipq53xx/` に出力されます:

- `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-initramfs-uImage.itb` — U-Boot TFTP で RAM 起動する initramfs
- `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-sysupgrade.bin` — `sysupgrade` 用
- `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-factory.ubi` — ビルドのみ (未書き込み・未検証)
- `openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-uImage.itb` — NAND 用 kernel FIT

## イメージ / 書き込み / 復旧

実機で検証済みの経路は **U-Boot TFTP で initramfs を RAM 起動 → OpenWrt 上で
`sysupgrade -n`** です。

1. UART コンソール (3.3V, 115200n8) で autoboot を中断し、TFTP で initramfs をロードします。
   stock U-Boot の TFTP 環境は `ipaddr=192.168.10.10`、`serverip=192.168.10.1`、netmask `255.255.255.0` です。

   ```
   setenv ipaddr 192.168.10.10
   setenv serverip 192.168.10.1
   tftpboot 0x47000000 openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-initramfs-uImage.itb
   bootm 0x47000000
   ```

   - ロードアドレスは **`0x47000000`** を使用します。`0x44000000` は 14 MB の FIT が
     展開後カーネル末尾 (`0x440e1808`) と重なるため使用できません。
   - stock `bootipq` は FIT を `0x50000000` にロードします。
2. RAM 起動した OpenWrt で sysupgrade イメージを `/tmp` に置き、実行します。

   ```
   sysupgrade -n /tmp/openwrt-qualcommbe-ipq53xx-iodata_wn-7d36qr-squashfs-sysupgrade.bin
   ```

   `-n` は設定を消去します。sysupgrade は `rootfs` MTD (OpenWrt では現在 `mtd20`) に
   UBI の `kernel` / `rootfs` / `rootfs_data` を書き込みます。再起動後は stock U-Boot の
   `bootipq` が FIT の `config@mi04.1-c2` を選び、DTS の `root=/dev/ubiblock0_1` で起動します。
3. **復旧**: UART で autoboot を中断し、同じ TFTP initramfs を `0x47000000` にロードして
   `bootm 0x47000000` します。事前の全 NAND ダンプおよび stock firmware v2.4.1 でも復元できます。

**`0:ART` は絶対に write / erase しないでください。** 書き込み前後で
`md5sum /dev/mtd18ro` が `9c5ed9476c8105aa340e5f2fb2a469ef` であることを確認します。
stock U-Boot の `bootargs` / `bootcmd` に含まれる `cnss2.*` (例: `cnss2.bdf_pci0=0x054`) は
mainline カーネルが無視するため、変更は不要です。詳細は
[docs/wn-7d36qr.md](docs/wn-7d36qr.md) を参照してください。

## 初期状態 / 注意

- LAN (`eth1` / `br-lan`) は `192.168.1.1` で DHCP サーバーを提供します。LuCI と SSH はこのアドレスから利用できます。
- WAN (`eth0`) は DHCP クライアントで待ち受けます。
- Wi-Fi は両 radio とも初期状態で disabled です。有効化するには:

  ```
  uci set wireless.default_radio0.disabled=0
  uci set wireless.default_radio1.disabled=0
  uci commit wireless
  wifi up
  ```

- country は `JP` に固定です (`02_network`)。ART `0x88` が未書き込み (`0xff`) のためです。
- stock U-Boot env の `cnss2.*` bootargs は mainline では使用されません。
  `bootcmd` に残る `cnss2.bdf_pci0=0x054` も不要で、DTS の board-id (`0x42` / `0x53`) が使われます。

## 既知の制限

- WAN の 2.5G 速度・リンクは未検証 (2.5G NIC / ケーブルなし)
- LAN 2 ポートのうち 1 ポートのみ確認済み。もう 1 ポートは個別未検証
- 物理ボタン押下は未検証
- `factory.ubi` は単独フラッシュ・検証未実施
- stock firmware からの直接アップグレードは未検証 (RAM initramfs 経由のみ)
- USB はポート未実装・筐体カットアウトなしのため対象外
- 1 台の実機でのみ検証

## クレジット / ライセンス

- ベースツリー: [fivefold3/openwrt-gl-be3600](https://github.com/fivefold3/openwrt-gl-be3600)
  (`gl-be3600` ブランチ)。そのベースは
  [perceival/openwrt-flint3](https://github.com/perceival/openwrt-flint3) (`flint3-be9300`)。
- ターゲットは OpenWrt のコミュニティ IPQ53xx サブターゲット実装 (`qualcommbe/ipq53xx`,
  kernel 6.18.39 aarch64) を利用しています。
- WLAN.WBE.1.4 無線ファームウェアは GL-BE3600 ツリー / GL stock firmware 由来です。
  2.4G / 5G の `board-2.bin` は WN-7D36QR stock firmware の `bdwlan` から生成しています。
  これらの Qualcomm / ベンダー製バイナリは stock firmware に含まれるまま再配布しており、
  独自のライセンスを主張しません。
- OpenWrt は GPL-2.0 です (`COPYING` / `LICENSES/` を参照)。本ツリーで追加した DTS、パッチ、
  スクリプト類も、拡張元ファイルと同じ条件に従います。
- 本ポートは非公式であり、I-O DATA、GL.iNet、Qualcomm、OpenWrt プロジェクトによる
  保証・サポート・承認はありません。
