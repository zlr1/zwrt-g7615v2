# ZXHN G7615V2 电信版 ZWRT 刷机实录（2026-12-17 实机成功 / r12 定版 / r13 FTTR 测试待刷）

> 本文档整理自一台**中国电信版 ZTE ZXHN G7615V2**（FTTR 主网关）从 TTL 解锁到 ZWRT 正式系统点亮的全过程，含十二轮编译排障与 r13 FTTR 测试固件与一次 OOM 事故恢复。
> 适用于同型号（ZX279133 平台、`133s` 硬件安全启动）设备的刷机参考。
> 上游项目：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)（ImmortalWrt 25.12 + Linux 7.3）｜官方刷机文档（联通版）：[ttl-flash-g7615v2.md](https://github.com/fxfall/ZWRT/blob/next/docs/ttl-flash-g7615v2.md)

## 0. 结果概览

| 项目 | 状态 |
| --- | --- |
| 机型 | ZTE ZXHN G7615V2（中国电信 FTTR 主网关，ZX279133 @A53x2、512MB RAM、256MB SPI-NAND、10G XG-PON + MT7916 Wi-Fi 6） |
| 首刷固件 | ZWRT 25.12-SNAPSHOT `r0-ba90ad2`（第 3 轮，2026-12-17） |
| 定版固件 | ZWRT 25.12-SNAPSHOT `r0-7ed52d7`（第 12 轮，2026-12-18，含 iStore/UPnP/WOL/DDNS/DiskMan），见第 8 节 |
| FTTR 测试固件 | ZWRT 25.12-SNAPSHOT `r0-f3f64be`（第 13 轮，2026-12-19，**未刷**，等下行光纤到位），见第 8.4 节 |
| 刷机方式 | 3.3V USB-TTL + TFTP 五步流程，全程零变砖 |
| 刷后能力 | 10G XG-PON 光猫 + 2.5G LAN（RTL8221B）+ 3× 千兆口 + Wi-Fi 6 双频（NPU/WOE 无线卸载）+ NPU 硬件转发 + PassWall（Xray/Sing-box/Hysteria2）+ PON 管理 LuCI 全家桶 |
| 原厂备份 | 9 个分区镜像共约 103MB，已另存电脑（救砖与回退原厂唯一凭据） |

### 刷机成功截图

**ZWRT 正式系统概览**（首刷固件 `r0-ba90ad2` 从闪存持久化启动，NTP 已同步，LuCI 中文界面）：

![ZWRT booted - system overview](images/zwrt-booted-overview.png)

**ZTE PON 光口管理页**（XG-PON 控制面、SFF-8472 光功率遥测、OMCI/PLOAM 帧统计、VLAN 硬件卸载——ZWRT 特色功能完整工作）：

![ZWRT PON management](images/zwrt-pon-status.png)

## 1. 准备工作

| 物料 | 说明 |
| --- | --- |
| 3.3V USB-TTL | CH340/CP2102 均可，**仅接 TX/RX/GND 三线，严禁接 VCC**，115200 8N1 |
| 网线 + 电脑 | 电脑静态 IP（本例 `192.168.1.2`，文档惯用 `192.168.1.100` 均可），接路由器 LAN2~LAN4 千兆口 |
| Tftpd64 | TFTP 根目录放 `initramfs.itb` 与 `squashfs-sysupgrade.bin`，防火墙放行 UDP 69 |
| 固件 | 本仓库 [Releases](https://github.com/zlr1/zwrt-g7615v2/releases) 下载两个文件（建议直接取 r12 定版），与 `sha256sums` 校对 |
| 备份目标目录 | 电脑上预先建好，如 `D:\Desktop\Tftpd\backup` |

## 2. 电信版与联通版文档的差异（重要）

本机实测 U-Boot 为 `V3.0.0P1N7 (2024-01-05)`，比官方文档的 P1N13 略旧，但 `help bootm` 完整、无串口口令锁，五步流程直接适用。分区表差异如下（**一切以 `mtd list` 实测为准**）：

| 差异点 | 本机（电信版实测） | 联通版文档 |
| --- | --- | --- |
| dbus 分区 | 有，`6m@0x1100000` | 无（preplugin 同偏移） |
| framework | `16m@0x7700000` / framework1 `16m@0x8700000` | 无此二分区 |
| plugin_data | `104m@0x9700000` | `104m@0x9700000` |

核心刷写起点 `kernel1 @ 0x01700000` 两者一致，五步流程不变。

## 3. 五步刷机流程（实测命令）

### 第 1 步：打断 U-Boot 并留档

上电瞬间狂敲回车（bootdelay=1 秒），进入 `=>` 提示符后留档：

```
printenv
help bootm
mtd list
```

判读要点：`bootm` 支持完整 FIT 语法（`addr#conf`）即可继续；若串口无法中断或有口令，停止刷机。

### 第 2 步：TFTP 纯内存引导 initramfs（零写入）

```
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.2        # 电脑实际 IP
setenv initrd_high 0x8f800000
ping 192.168.1.2
tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615v2-initramfs.itb
```

看到 `Bytes transferred = 42314568` 后引导（**建议手敲，粘贴易混入脏字符**）：

```
bootm 0x88000000#config-1
```

> 实测遇到的坑：粘贴 `bootm` 报 `Unknown command 'bootm'`，根因是行首混入串口缓冲脏字符（`help bootm` 里明明有这条命令）。手敲即解。

### 第 3 步：内存版系统内完整备份（唯一窗口，必做）

SSH 登录 `root@192.168.1.1`（首次无密码，建议先 `passwd` 设密码）：

```
cat /proc/mtd
mkdir -p /tmp/factory_backup
# 只读原厂区
for n in 0 1 2 3 4 5 6; do dd if=/dev/mtd${n} of=/tmp/factory_backup/mtd${n}.bin bs=131072 2>/dev/null; done
# 原厂 kernel1 尾部 32MB（回退原厂的关键拼图，mtd6 只装得下前 16MB）
dd if=/dev/mtd7 of=/tmp/factory_backup/kernel1_tail.bin bs=131072 skip=0 count=256
# framework + framework1 32MB
dd if=/dev/mtd7 of=/tmp/factory_backup/framework.bin bs=131072 skip=640 count=256
```

电脑端拉回（PowerShell）：

```
scp -O root@192.168.1.1:/tmp/factory_backup/*.bin D:\Desktop\Tftpd\backup\
```

> 实测遇到的坑 1：Windows scp 对路由器报 `unrecognized option: O`——是把命令敲在了路由器 SSH 窗口（路由器 busybox scp 不支持 -O）。**传输命令永远在电脑 PowerShell 窗口跑**。
> 实测遇到的坑 2：重启后 SSH 报 `REMOTE HOST IDENTIFICATION HAS CHANGED`——initramfs 每次重启重新生成主机密钥，属正常现象。`ssh-keygen -R 192.168.1.1` 清掉旧记录后重连。

### 第 4 步：刷入 sysupgrade.bin

固件传输（scp 走 SSH，与 TFTP/IP 设置无关）：

```
# 电脑 PowerShell
scp -O D:\Desktop\Tftpd\zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
```

路由器核对字节数（**必须一字不差**）：

```
ls -l /tmp/zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin
# r3 首刷版：54026514；r12 定版：58532114（每次以 Releases 的 sha256sums 为准）
```

冲线（mtd7 首刷需 ubiformat，重刷同布局可跳过）：

```
ubidetach -m 7 2>/dev/null || true
ubiformat /dev/mtd7 -y
sysupgrade -n /tmp/zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin
```

> **实测事故复盘（OOM 链式反应）**：备份 103MB 还占着 /tmp 时 scp 推固件，推到 39%（21MB）被断开——initramfs 全系统跑在 RAM，`103MB 备份 + 51.5MB 固件 + 系统运行区` 挤爆内存，dropbear 被杀。随后设备重启，且此前 `ubiformat` 已执行、sysupgrade 未执行，导致原厂 zxboot 校验 kernel1 CRC 失败（尾部被擦）自动落到 U-Boot 提示符——此为安全待援状态，从第 2 步重走即可。
> **正确姿势**：备份先拉回电脑并删掉路由器端副本（`rm /tmp/factory_backup/*.bin`），腾空 RAM 再传固件；传输完成核对精确字节数再 sysupgrade。

### 第 5 步：固化 U-Boot 环境变量

sysupgrade 完成自动重启，**第一秒狂敲回车**进 U-Boot，逐条执行（电信版布局）：

```
setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),2m@0x500000(parameter tags),2m@0x700000(wlan),8m@0x900000(usercfg),6m@0x1100000(dbus),16m@0x1700000(kernel),216m@0x2700000(ubi),1m@0xff00000(bbt_reserved)'
setenv initrd_high 0x8f800000
setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
saveenv
reset
```

> 实测提示：`saveenv` 后立即 `mtd list` 会报 `"spi-nand0" partitions still in use, can't delete them`——这是**运行时分区表尚未重载的正常提示**，`reset` 重启后即按新 mtdparts 解析。
> `reset` 后预期：U-Boot 1 秒倒计时 → `mtd read kernel` → `bootm` → Linux 启动日志 → LuCI `http://192.168.1.1`。

## 4. 刷后硬件自检结果（本机实测）

```
dmesg | grep -iE 'mdio|phy|nppt|pcie|mt7915|mt_wifi|woe|pon|i2c'
ip link show
zte-ponctl status
```

| 检查项 | 实测结果 | 判定 |
| --- | --- | --- |
| 2.5G LAN1 | `RTL8221B-VB-CG 2.5Gbps PHY attached`（SerDes mode=2 armed） | ✅ Realtek 批次，DTS 默认配置直接支持 |
| 千兆 LAN2~4 | SMAC1/2/3 注册、br-lan 转发 | ✅ |
| Wi-Fi MT7916 | 双 band AP 建立 + **WOE 0-CPU offload armed**（band0/1 各 9MiB WOE DDR） | ✅ 无线流量卸载到 NPU，不占 CPU |
| PON | xgpon 栈（ABI v2）注册、SN `ZTEGD679F5D7` 读出、SerDes 10gbase-r 就绪 | ✅ 插纤后走 O1→O5 注册 |
| MAC | lan 口 3c:6f:9b:\*（真实出厂 MAC） | ✅ parameter tags 校准数据在位 |
| eeprom | `mt7915e: eeprom load fail, use default bin` | ⚠️ 观察项：Wi-Fi 射频校准暂用默认 bin，功能正常；如信号异常可向上游反馈 |

## 4.5 存储空间分配实测（plugin_ubifs 闲置卷说明）

> 2026-12-18 复核补充。已上报上游：[fxfall/ZWRT#313](https://github.com/fxfall/ZWRT/issues/313)

首刷（`sysupgrade -n`）后 `ubinfo -a` / `df -h` 实测：

```
ubi0 总量 209.2MiB（1728 LEBs × 124KiB），可用 LEB = 0（全部分配）
Volume 0  plugin_ubifs   95.4MiB   未挂载、fstab/init.d 无引用（对应原厂 plugin_data 区域的预留卷）
Volume 1  rootfs         44.3MiB   squashfs 只读根（df /rom 44.5M，100% 占用属正常）
Volume 2  rootfs_data    64.1MiB   UBIFS 挂载 /overlay（df 显示 57.5M，可用约 54.3M）
```

- 结论：**不是故障**。镜像声明的卷布局把约 95MiB 留给 `plugin_ubifs` 预留卷，真正可写的 overlay（rootfs_data）可用约 54MiB。
- 影响：装 iStore 常用插件够用；大体积插件（Docker 类）放不下。
- 扩容：理论可用 mtd-utils 的 `ubirsvol` 在线扩大 rootfs_data（本机未实操，是否自带该命令以固件为准），或等上游答复 #313 后按其建议调整。

## 5. 分区红线（违反必砖）

- 前 23 MiB（`u-boot` / `others` / `parameter tags` / `wlan` / `usercfg` / `dbus-preplugin`）与尾部 `bbt_reserved` **严禁擦写**。
- 本机 `133s` 硬件安全启动已熔断：**严禁刷写任何第三方 U-Boot**（含一代 G7615 引导），上电即死砖，只能拆 NAND 用编程器回写本机备份。
- 切勿与一代 `G7615`（ZX279132）或 `F7005MV3` 的分区偏移混用。

## 6. 回退原厂方法

用第 3 步备份的镜像写回对应偏移（kernel1 = mtd6 前 16MB + `kernel1_tail.bin` 拼回 0x01700000~0x04700000），恢复原厂 mtdparts 与 `bootcmd=zxboot` 后 `saveenv`。详细参照官方文档「原厂回退」一节；备份文件是唯一凭据，务必多处归档。

## 7. 附：本仓库编译排障史（12 轮）

| 轮次 | 现象 | 根因与修复 |
| --- | --- | --- |
| 1（49978255677） | `package/feeds/packages/rust [host]` 失败，`ci-artifacts.rust-lang.org` 404 | PassWall 默认勾选 shadowsocks-rust → 引入 Rust 工具链 → 上游预编译 LLVM 工件被清理。**修复：config 显式排除 SS-Rust**（SS 协议仍由 Xray/Sing-box 承载） |
| 2（50035454847） | `Install build dependencies` 3 分钟即败，apt exit 100 | GitHub runner 预置微软 apt 源间歇 403。**修复：工作流先删该源再 update，带一次重试** |
| 3（50065358266） | ✅ **成功**，发布 `zwrt-20261217-ba90ad2`（本次刷机所用固件），但固件内无 iStore | 见轮次 4~9 |
| 4~8（50090674962 起五轮） | `luci-app-store` 在 defconfig 后被静默裁掉，日志零报错 | **五级排查定位真凶**：luci-app-store 依赖完整版 tar → tar 默认开 XZ 支持 → kconfig 把条件提升（hoist）为 `depends on !(PACKAGE_TAR_XZ) \|\| PACKAGE_xz-utils` → 不选 xz-utils 恒假锁死。**修复：config 加 `CONFIG_PACKAGE_xz-utils=y`**。同轮摸清 defconfig 消费 `tmp/` 缓存元数据（vendor 进主树的包必须 `rm -rf tmp` 强制重扫）与多模式 grep 取或会掩盖单选项丢失（断言改为逐项校验） |
| 9（50117884205） | `hysteria` 编译 `go: downloading github.com/pkg/errors` 后 Error 1 | CI 到 Go 模块代理网络抖动。**修复：工作流 env 注入 `GOPROXY=proxy.golang.org,goproxy.cn,direct` 三源回退** |
| 10（50232657697） | `hysteria` 编译失败：报 `sing@v0.3.2/common/*` 等 4 个模块的内部子包缺失/被构建约束排除 | **Go 模块缓存坏死**：run 9 在模块下载中途网络失败，保存了半残的 `dl/go-mod-cache`，恢复后带毒。上游同版本模块经核实完整。**修复：恢复缓存后强制 `rm -rf dl/go-mod-cache`**（GOPROXY 三源可重下，代价约 3~6 分钟） |
| 11（50242598086） | 主动取消 | 与 run 10 携带同一毒缓存、必然复现，取消省时 |
| 12（50249617394） | ✅ **成功**，发布 `zwrt-20261218-7ed52d7-r12`，15/15 步全过（含曾失败的 hysteria 环节） | 带毒缓存清除修复生效：`Purge Go module cache` 步骤跑完后 hysteria 2.7.0 一次编译通过，佐证 run 10 的根因判断（模块缓存而非上游代码） |
| 13（50471327370） | ✅ 成功，发布 `zwrt-20261219-f3f64be-r13`（FTTR V2 SerDes 测试固件，**未刷**） | 上游基线 +9 提交（含 `5ad1d65` mini-OLT 接线）；三补丁移植 PR #275，apply 闸口与 manifest 断言全过 |

## 8. 第 12 轮成品固件（r12）信息

> 2026-12-18 08:58 UTC 发布，Actions run [50249617394](https://github.com/zlr1/zwrt-g7615v2/actions/runs/50249617394) 全绿。

| 项目 | 值 |
| --- | --- |
| 版本 | ZWRT 25.12-SNAPSHOT `r0-7ed52d7` |
| Release | [zwrt-20261218-7ed52d7-r12](https://github.com/zlr1/zwrt-g7615v2/releases/tag/zwrt-20261218-7ed52d7-r12) |
| 源码基线 | `fxfall/ZWRT@next`（`7ed52d7`） |
| sysupgrade.bin | 58,532,114 字节，sha256 `248bebf16887f1fd5e1ee31d455a015a3dbf3c316752019ed2b71bebf9ea8e92` |
| initramfs.itb | 45,985,804 字节，sha256 `deeed0ec853dd1585374271ed0f4483bd378aa6e52af02df1942162eb0d1f46a` |
| rootfs.cpio.gz | 65,517,742 字节，sha256 `84be68855a6864f9d173c617cdae83dc079f9a78a2d8ec081ce0fa02a8663202` |

### 8.1 manifest 核验（12 项全中）

| 包 | 版本 |
| --- | --- |
| luci-app-store | 0.2.1-r1 |
| luci-app-passwall | 26.12.13-r1 |
| hysteria | 2.7.0-r1 |
| xray-core | 26.11.9-r1 |
| sing-box | 1.12.25-r1 |
| luci-app-fwupdate | 26.351.62842~7ed52d7 |
| luci-app-upnp | 26.351.13863~58445ea |
| luci-app-wol | 26.351.13863~58445ea |
| luci-app-ddns | 26.351.13863~58445ea |
| ddns-scripts-cloudflare | 2.8.4-r9 |
| luci-app-diskman | 0.2.13-r2 |
| chinadns-ng / ipt2socks / microsocks / dns2socks | 2025.08.09-r1 / 1.1.4-r2 / 1.0.5-r2 / 2.1-r2（PassWall 依赖链完整） |

### 8.2 从 r3（`r0-ba90ad2`）升级到 r12

设备已按第 5 步固化 U-Boot 环境变量、分区布局一致，**无需再 `ubiformat`**，两种方式任选：

- **LuCI 在线升级（推荐，保留配置）**：系统 → 固件升级（fwupdate 已内置并指向本仓库 Releases），选 `*-squashfs-sysupgrade.bin`，勾选保留配置。
- **命令行**：

```
scp -O zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1 'sysupgrade /tmp/zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin'
```

> 不带 `-n` 即保留 /overlay 配置；若跨大版本异常（LuCI 白屏、插件错乱），再执行 `sysupgrade -n` 全新刷写（配置清空，需重配）。
> 升级前仍建议保留第 3 步的原厂 9 分区备份——它救的是砖，不是配置。

### 8.3 实机升级记录（2026-12-18，r3 → r12 已完成）

| 环节 | 实测 |
| --- | --- |
| 前置状态 | `r0-ba90ad2`，uptime 3h24m，/tmp 空闲 202MB，overlay 仅用 188KB |
| 传输 | SFTP 上传 `sysupgrade.bin` 至 `/tmp`，58,532,114 字节，耗时约 50s |
| 校验 | 设备端 `sha256sum` = `248bebf1…8e92`，与 Releases 一致；`sysupgrade -T` 完整性通过 |
| 刷写 | `sysupgrade`（不带 `-n`，保留配置），约 2 分钟含重启，SSH 中断属正常 |
| 结果 | 重启后 `r0-7ed52d7`，uptime 归零；overlay 保留（约 200KB） |

升级后核验（全部通过）：

- 11 个目标包 `apk list -I` 实测版本与 manifest 完全一致（含 hysteria 2.7.0、PassWall 26.12.13、iStore 0.2.1）。
- LuCI 概览显示 `ZWRT 25.12-SNAPSHOT r0-7ed52d7 / LuCI openwrt-25.12 branch`、内核 `7.3.9`、型号 `ZTE ZXHN G7615V2`。
- 菜单齐全：PassWall、动态 DNS、网络唤醒、UPnP IGD、iStore、磁盘管理、固件更新、PON 光口接入。
- iStore（V0.2.1-R1）与 PassWall 页面（节点列表/订阅/组件更新/规则管理）均可正常打开。
- 顺带修正：`fwupdate.main.repo` 出厂默认指向 `cnjn/immortalwrt`，已改为 `zlr1/zwrt-g7615v2`，此后「固件更新」直连本仓库 Releases。

观察项：

- 当前无 PON/WAN 上行，DNS 不可用，NTP 无法同步，设备本地时间会滞后——接通行链路后自动校正，非故障。
- Wi-Fi 仍为默认开放 SSID（`ZWRT-2G` / `ZWRT-5G`，无加密），需自行设置密码。
- `mt7915e: eeprom load fail` 日志仍在，但 `zte-wlan-caldata` 已从 mtd3 的 JFFS2 caldata 提取 4K EEPROM 并 seed 双频 MAC，射频校准正常。

### 8.4 r13：FTTR mini-OLT 测试固件（已编译发布，暂未刷）

> 2026-12-19 编译发布。作为 [fxfall/ZWRT#323](https://github.com/fxfall/ZWRT/issues/323) 的 G7615V2 真机测试固件，
> 在上游 `next@f3f64be` 之上叠加了三件套补丁（移植自上游已关闭的 [PR #275](https://github.com/fxfall/ZWRT/pull/275)）。

| 项目 | 值 |
| --- | --- |
| Release | [zwrt-20261219-f3f64be-r13](https://github.com/zlr1/zwrt-g7615v2/releases/tag/zwrt-20261219-f3f64be-r13) |
| 源码基线 | `fxfall/ZWRT@next`（`f3f64be`，已含 `5ad1d65` mini-OLT DTS 接线与 #304 AV5 修复） |
| 测试补丁 | ① DTS `zte,pon-serdes-profile-v2`；② 内核 433 补丁 V2 GPON SerDes 15 字覆盖表（`0x06004c=0x62002200` 等，DT 门控仅本机型生效，内部 hunk 头 1392→1422 同步）；③ `zte-fttrd` native 分支 `trdis=0x2` + `delcfg=0x2fab5983` |
| sysupgrade.bin | 58,798,354 字节，sha256 `79d3f11d…4bbb` |
| initramfs.itb | 46,231,316 字节（TFTPD 首刷/救砖用） |
| FTTR 包 | `zte-fttrd 1.0.0-r12` / `zte-meshd 3.0.0-r18` / `luci-app-zte-fttr` / `luci-app-zte-mesh` / `kmod-zte-zx279201`（manifest 全部在列）；日常插件 11 项与 r12 一致无缺 |

编译日志已确认三补丁全部 `applied`（步骤 6 绿），`V2 SerDes override active for this build`。
注意：该覆盖正常使用与 r12 无差别——V2 表仅在 mini-OLT 运行时生效。

**计划**：待 FTTR 下行光纤到位后刷入（`sysupgrade` 不带 `-n`，U 盘 extroot 与配置自动保留；若拔 U 盘刷 `-n` 则回到 50M overlay 需重配），随后按 #323 的 E1/E3 实验清单接普通光猫或 ZTE 从猫采集数据回帖。

### 8.5 r16：上游吸收 V2 + ZMesh 全栈回归（2026-12-26 编译）

- 基线：`fxfall/ZWRT@next` 最新（自 r13 `f3f64be` 起 +258 提交）
- V2 SerDes 三件套删除：上游 #496/#598 等已合入 #275 全部内容（DT 属性 / V2 寄存器表 / trdis+delcfg），私补丁保留必冲突
- ZMesh 全栈恢复：`zmeshd-ir / zmeshd / zmesh-ctl / zmesh-agent / luci-app-zmesh`（+ 中文包）+ 新增 `zmesh-backhaul`（802.11s 回传接口助手）
- 本地新增：`patches/local/` 电信版面板灯位修正（#414 / PR #583 DTS 部分电源/无线互换；上游因 #86 批次兼容未合并）
- 期待点：上游 `42c34b3`「tpds 解密多分片加密 CMDU」——r15 时 G1612 报文被拒（"Not a valid M1"）的方言墙
- 刷机计划：r13（r0-f3f64be，现行）→ r16 保留配置升级；刷后重点复核 zmeshd 对 G1612 的纳管与 extroot

## 9. 刷后配置建议

- 立即改 root 密码（LuCI → 系统 → 管理权），尤其设备暴露公网侧或启用 PassWall 时。
- 插纤后在 LuCI「PON 光口接入」页点「重新注册」，走 O1→O5 流程入网；WAN（PPPoE/DHCP）可绑定任意 VLAN 的 `pon.` 接口，NPU 硬件加速自动生效。
- FTTR 子单元（mini-OLT 从光口）上游暂未适配，刷机后不工作，设备以「10G 光猫 + Wi-Fi 6 路由器」形态服役。
- 日常升级：LuCI → 系统 → 固件升级（fwupdate，对接本仓库 Releases），或下载 sysupgrade.bin 手动升级；当前定版为 r12（`r0-7ed52d7`）。
