# Ai-Uboot

这是一个Ai智能体利用开源源码编译的盲刷uboot（AutoLayout），无论你编译的是bin固件还是itb固件  本uboot自动识别 无需手动。

## 使用方法

- DHCP：有。failsafe 模块默认带 MTK_DHCPD，电脑网线直连自动获取地址，不用手动设静态 IP；还带 DNS，浏览器输 failsafe.lan 也能进。
- 默认地址：就是 192.168.1.1（配置里写死的，serverip 是 192.168.1.2）。
- 临时固件入口：有，http://192.168.1.1/initramfs.html，上传 initramfs 镜像内存启动，不写闪存——正好可以用来试固件。
- 更换 U-Boot 入口：有，http://192.168.1.1/uboot.html，刷 FIP 用的；另外还有 /bl2.html 刷 BL2。

进入 uboot 网页后直接上传固件即可：bin 固件自动匹配 bin-xxxm 大分区布局，itb 固件自动匹配 itb-xxxm 大分区布局，无需手动选择分区。布局名字里的数字就是 ubi 大分区大小（如 bin-114m / itb-114m）。尾部小分区已全部合并进 ubi，闪存最大化利用；前面的 factory/fip 等关键分区保持原样。

## 下载

到 Releases 页面下载对应机型文件：

- NAND 机型：`Ai-uboot-<机型>-dhcpd-AutoLayout.bin`（FIP）+ `Ai-uboot-<机型>-bl2.img`（BL2）
- eMMC / NOR 机型：`Ai-uboot-<机型>-dhcpd.bin` + BL2。**eMMC 机型无盲刷规则**：eMMC 是 GPT 分区、只有一种固件格式，没有 bin/itb 之分，不需要也不适用 AutoLayout；NOR 机型同理。

## 支持机型（73 个）

| 机型 | 存储 | 布局 |
|---|---|---|
| mt7981_abt_asr3000 | NAND | bin-110m / itb-110m |
| mt7981_aigo_s21 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_airpi_ap3000m | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_bt_r320 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_bt_rb300 | NAND | bin-114m / itb-114m |
| mt7981_cetron_ct3003 | NAND | bin-110m / itb-110m |
| mt7981_clt_r30b1 | NAND | bin-112m / itb-112m |
| mt7981_cmcc_a10 | NAND | bin-114m / itb-114m |
| mt7981_cmcc_a10-256m | NAND | bin-230m / itb-230m |
| mt7981_cmcc_rax3000m | NAND | bin-114m / itb-114m |
| mt7981_cmcc_rax3000m-emmc | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_cmcc_xr30 | NAND | bin-114m / itb-114m |
| mt7981_cmcc_xr30-emmc | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_comfast_cf-wr632ax | NAND | bin-114m / itb-114m |
| mt7981_cudy_tr3000-v1 | NAND | bin-112m / itb-112m |
| mt7981_glinet_gl-mt2500 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_glinet_gl-mt3000 | NAND | bin-246m / itb-246m |
| mt7981_h3c_magic-nx30-pro | NAND | bin-112m / itb-112m |
| mt7981_honor_fur-602 | NAND | bin-114m / itb-114m |
| mt7981_huasifei_wh3000r-nand | NAND | bin-226m / itb-226m |
| mt7981_imou_lc-hx3001 | NAND | bin-114m / itb-114m |
| mt7981_jcg_q30 | NAND | bin-110m / itb-110m |
| mt7981_konka_komi-a31 | NAND | bin-112m / itb-112m |
| mt7981_kst_wf3000a | NAND | bin-114m / itb-114m |
| mt7981_livinet_li320 | NAND | bin-114m / itb-114m |
| mt7981_livinet_zr-3020 | NAND | bin-98m / itb-98m |
| mt7981_netcore_n30-pro | NAND | bin-114m / itb-114m |
| mt7981_newland_nl-wr8103 | NAND | bin-114m / itb-114m |
| mt7981_newland_nl-wr9103 | NAND | bin-114m / itb-114m |
| mt7981_nokia_ea0326gmp | NAND | bin-110m / itb-110m |
| mt7981_openembed_som7981 | NAND | bin-248m / itb-248m |
| mt7981_oray_x1-pro | NAND | bin-112m / itb-112m |
| mt7981_philips_hy3000 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_qihoo_360t7 | NAND | bin-113m / itb-113m |
| mt7981_ruijie_rg-x30e | NAND | bin-111m / itb-111m |
| mt7981_ruijie_rg-x30e-pro | NAND | bin-111m / itb-111m |
| mt7981_smartpanle_zx7981pd | NAND | bin-112m / itb-112m |
| mt7981_sn_r1 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_sn_r1-longlife | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7981_teralink_tl3020 | NAND | bin-229m / itb-229m |
| mt7981_tplink_wma301v2 | NAND | bin-114m / itb-114m |
| mt7981_tplink_wma301v2-1 | NAND | bin-64m / itb-64m |
| mt7981_viettel_32x6 | NAND | bin-110m / itb-110m |
| mt7981_viettel_nr3053 | NAND | bin-114m / itb-114m |
| mt7981_xiaomi_ax3000t | NAND | bin-112m / itb-112m |
| mt7981_xiaomi_ax3000t-an8855 | NAND | bin-111m / itb-111m |
| mt7981_xiaomi_wr30u | NAND | bin-112m / itb-112m |
| mt7981_zbt_z8103ax-c | NAND | bin-114m / itb-114m |
| mt7981_zhao_7981r128 | NAND | bin-114m / itb-114m |
| mt7986_bpi_r3mini-emmc | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7986_clx_s20 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7986_glinet_gl-mt6000 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7986_ikuai_q6000 | NAND | bin-114m / itb-114m |
| mt7986_jdcloud_re-cp-03 | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7986_netcore_n60 | NAND | bin-114m / itb-114m |
| mt7986_netcore_n60-pro | NAND | bin-114m / itb-114m |
| mt7986_netis_nx62 | NAND | bin-114m / itb-114m |
| mt7986_redmi_ax6000 | NAND | bin-110m / itb-110m |
| mt7986_redmi_ax6000-512m | NAND | bin-490m / itb-490m |
| mt7986_ruijie_ew-6000gx-pro | NAND | bin-113m / itb-113m |
| mt7986_ruijie_rg-x60 | NAND | bin-113m / itb-113m |
| mt7986_ruijie_rg-x60-new | NAND | bin-113m / itb-113m |
| mt7986_ruijie_rg-x60-pro | NAND | bin-107m / itb-107m |
| mt7986_tplink_tl-xdr608x | NAND | bin-115m / itb-115m |
| mt7986_tplink_tl-xtr8488 | NAND | bin-120m / itb-120m |
| mt7986_zyxel_ex5700 | NAND | bin-474m / itb-474m |
| mt7987_airpi_e87n | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7987_airpi_h5000m | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7987_airpi_h5000mifi | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7987_mangopi_m87k | eMMC | 无盲刷规则（GPT 分区，单一固件格式） |
| mt7987_nradio_c2000max | NOR | 无盲刷规则（单一固件格式） |
| mt7987_tenda_be12-pro | NAND | bin-104m / itb-104m |
| mt7988_spim_nand_nmbm_128M | NAND | bin-114m / itb-114m |

## 说明

- 基于开源项目 Yuzhii0718/bl-mt798x-dhcpd 编译，FIP 全部 XZ 压缩，减小坏块风险。
- 刷 U-Boot 前请先备份原机 bl2/fip 分区；坏块多的机型（如 NX30 Pro）建议先用 mtk_uartboot 内存试运行确认后再刷入。
