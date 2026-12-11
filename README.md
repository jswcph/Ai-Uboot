# Ai-Uboot

这是一个Ai智能体利用开源源码编译的盲刷uboot，无论你编译的是bin固件还是itb固件  本uboot自动识别 无需手动。

## 使用方法

- DHCP：有。failsafe 模块默认带 MTK_DHCPD，电脑网线直连自动获取地址，不用手动设静态 IP；还带 DNS，浏览器输 failsafe.lan 也能进。
- 默认地址：就是 192.168.1.1（配置里写死的，serverip 是 192.168.1.2）。
- 临时固件入口：有，http://192.168.1.1/initramfs.html，上传 initramfs 镜像内存启动，不写闪存——正好可以用来试固件。
- 更换 U-Boot 入口：有，http://192.168.1.1/uboot.html，刷 FIP 用的；另外还有 /bl2.html 刷 BL2。

进入 uboot 网页后直接上传固件即可：bin 固件自动匹配 bin-xxxm 大分区布局，itb 固件自动匹配 itb-xxxm 大分区布局，无需手动选择分区。布局名字里的数字就是 ubi 大分区大小（如 bin-114m / itb-114m、bin-112m / itb-112m、bin-111m / itb-111m）。

## 支持机型

| 机型 | 布局 |
|---|---|
| CMCC XR30 (NAND) | bin-114m / itb-114m |
| CMCC RAX3000M (NAND) | bin-114m / itb-114m |
| H3C NX30 Pro | bin-112m / itb-112m |
| Xiaomi AX3000T | bin-112m / itb-112m |
| Ruijie RG-X30E | bin-111m / itb-111m（双固件分区已合并大分区） |
| Ruijie RG-X30E Pro | bin-111m / itb-111m（双固件分区已合并大分区） |

## 说明

- 基于开源项目 Yuzhii0718/bl-mt798x-dhcpd 编译，FIP 全部 XZ 压缩，减小坏块风险。
- 刷 U-Boot 前请先备份原机 bl2/fip 分区；坏块多的机型建议先用 mtk_uartboot 内存试运行确认后再刷入。
