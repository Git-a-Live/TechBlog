---
title: Moto XT2533-4 玩机全流程
aliases: [Moto XT2533-4, 玩机笔记, 解锁BL, 刷机, Magisk, 国行钱包, ICBC]
tags: [搞机日常, Android, Motorola]
reviewed: 2026-11-29
---

Motorola XT2533-4 的完整流程包括解锁 Bootloader、刷入国际版固件、Magisk Root、国行钱包移植与工行检测规避。设备基线为 Android 16，国际版构建 `W1VTS36H.22-20-3-2-4`，国行固件 `PORTOV_CN_W1VT36H.1_51_8`。配套工具见 [MyMotoTool](https://github.com/Git-a-Live/MyMotoTool)。

## 结论摘要

| 目标 | 结果 | 关键点 |
|:--|:--|:--|
| 解锁 Bootloader | 已完成 | Motorola 官方解锁流程 |
| 刷入国际版固件 | 已完成 | RSA / fastbootd |
| Magisk Root | 已完成 | 手动 `boot_patch.sh`，必须写入 `PREINITDEVICE` |
| 国行钱包移植 | 已完成 | Wallet 放 `product/preinstall`，NfcAgent 必须为 `priv-app` 并获得 `SECURE_ELEMENT_PRIVILEGED_OPERATION` |
| 工行检测规避 | 已完成 | 卸载 Magisk 管理端 APK + 关闭 Zygisk，保留 root 守护进程与模块 |
| 钱包功能回归 | 正常 | 钱包模块为普通 systemless 挂载，不依赖 Zygisk |

## 设备与基线

| 项 | 值 |
|:--|:--|
| 机型 | Motorola XT2533-4 |
| 系统 | Android 16 |
| 国际版构建 | `W1VTS36H.22-20-3-2-4` |
| 国行构建 | `W1VT36M-W1-51-ST27.7`（固件包名 `W1VT36H.1-51-8`） |
| 国际版指纹 | `motorola/portov_g/portov:16/W1VTS36H.22-20-3-2-4/90334b-fd304:user/release-keys` |
| 国行产品指纹 | `motorola/portov_cn/msi:16/W1VT36M-W1-51-ST27.7/e96731:user/release-keys` |
| 分区布局 | 动态分区，`super` 承载 `system/product/vendor/system_ext` |
| 加密 | FBE，`KEEPVERITY=true`、`KEEPFORCEENCRYPT=true` |

## 解锁 Bootloader

### 解锁前提

1. 开发者选项中开启「OEM 解锁」与「USB 调试」；
2. 记录并备份重要数据，解锁会清空用户数据；
3. 准备可联网环境与 `adb`、`fastboot`；
4. 部分机型要求设备联网使用一段时间后，「OEM 解锁」开关才可用，社区反馈为 3–7 天，具体以设备实际状态为准；
5. 运营商定制机、部分美国版本可能不支持官方解锁，提交前先确认机型。

### 获取解锁数据

```bash
adb reboot bootloader
fastboot oem get_unlock_data
```

输出为多行，每行带有 `(bootloader)` 前缀。处理方式：

1. 去掉每行的 `(bootloader)` 前缀；
2. 去掉所有空格与换行；
3. 按原顺序拼接为一个连续字符串。

拼接结果即设备解锁数据，不是最终解锁码。

### 提交官方页面获取解锁码

Motorola 的解锁入口分为「说明页」与「提交页」，且域名经历过迁移：

| 用途 | 地址 |
|:--|:--|
| 说明页 | `https://en-us.support.motorola.com/app/standalone/bootloader/unlock-your-device-a` |
| 提交页 | `https://en-us.support.motorola.com/app/standalone/bootloader/unlock-your-device-b` |
| 旧域名（可能重定向） | `https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-b` |

操作步骤：

1. 打开提交页，登录或注册 Motorola 账号；
2. 将 2.2 拼接后的解锁数据粘贴到输入框；
3. 提交后，解锁码会发送到账号邮箱；
4. 解锁码与设备绑定，一机一码。

入口域名与页面结构可能随官方调整变化。若上表地址失效，以 Motorola 支持站内搜索 `bootloader unlock` 的结果为准。

### 执行解锁

Motorola 设备使用 `oem unlock` 子命令提交解锁码：

```bash
fastboot oem unlock <UNLOCK_KEY>
```

部分通用文档使用 `fastboot flashing unlock`，该命令在 Motorola 设备上不一定可用，优先使用 `fastboot oem unlock`。

按设备屏幕提示确认。完成后设备自动清除数据并重启。

### 解锁验证

```bash
fastboot getvar unlocked
```

返回 `unlocked: yes` 即完成。此后开机出现橙色警告状态，属于正常现象。

## 刷入国际版固件

### RSA / Rescue 工具

RSA 现名为 **Software Fix（Rescue and Smart Assistant，LMSA）**，官方下载入口：

| 入口 | 地址 |
|:--|:--|
| Motorola 说明页 | `https://en-us.support.motorola.com/app/softwarefix` |
| Motorola 下载页 | `https://en-us.support.motorola.com/app/answers/detail/a_id/167774` |
| Lenovo 下载页 | `https://support.lenovo.com/us/en/downloads/ds101291-rescue-and-smart-assistant-lmsa` |

版本与平台（2026-11 核对）：

- 版本：`v7.6.2.10`；
- 平台：Windows 10 / 11 64 位；
- 安装包约 145 MB；
- macOS 已不再支持。

操作步骤：

1. 安装并启动 Software Fix，设备类型选择 Phones；
2. 通过 USB 连接设备，按提示授权 USB 调试与设备访问；
3. 选择 Rescue，输入设备 IMEI，或让工具自动读取；
4. 工具匹配机型与区域后，从 Lenovo 服务器下载对应固件；
5. 保持 USB 连接，等待刷写完成；设备自动重启并清空数据。

注意事项：

- 工具按 IMEI 匹配固件，若显示的机型与设备不符，立即停止；
- 部分运营商定制机可能拒绝 Lenovo 固件，需使用对应运营商的修复工具；
- 下载入口若发生跳转，可在 Motorola / Lenovo 支持站内搜索 `Software Fix` 或文档号 `DS101291`。

### fastbootd 手动刷入

动态分区设备必须在 `fastbootd` 下刷写逻辑分区：

```bash
adb reboot bootloader
fastboot getvar current-slot      # 确认当前槽位
fastboot getvar unlocked          # 应为 yes
fastboot reboot fastboot
fastboot getvar is-userspace      # 应为 yes
```

按固件包内 `flashfile.xml` 的顺序刷写逻辑分区。常见形式：

```bash
fastboot flash system system.img
fastboot flash system_ext system_ext.img
fastboot flash product product.img
fastboot flash vendor vendor.img
fastboot flash odm odm.img
```

注意事项：

- 逻辑分区必须在 `fastbootd` 下刷写，普通 bootloader 会提示分区不存在；
- 部分固件只提供 `super.img_sparsechunk.*`，此时优先使用 RSA 工具，或先用 `simg2img` 合并再解包，不要盲目对 `super` 执行单分区刷写；
- 不要跨区域盲目降级，先确认 Anti-Rollback 版本；
- 不要混用不同 build 的 `system`、`product`、`vendor`，否则可能出现开机卡动画或基带异常；
- 刷写完成后执行 `fastboot reboot`，首次启动时间较长。

### 刷机前置检查

| 项 | 检查方式 | 要求 |
|:--|:--|:--|
| 电量 | 系统设置 | ≥ 50% |
| USB 连接 | `adb devices`、`fastboot devices` | 稳定识别，不使用 Hub |
| 平台工具 | `adb version` | 使用较新的 platform-tools |
| 当前槽位 | `fastboot getvar current-slot` | 记录，刷写时保持一致 |
| 固件匹配 | 固件包内 `flashfile.xml` | 机型、区域、build 与设备一致 |
| Anti-Rollback | 固件说明 | 不降级到更低 ARB 版本 |
| 数据备份 | 本地/云端 | 解锁与刷机均可能清空数据 |
| 账号 | Google / 厂商账号 | 记录，避免 FRP 锁定 |

### 常见失败与恢复

| 现象 | 可能原因 | 处理 |
|:--|:--|:--|
| `fastboot flash` 提示分区不存在 | 在普通 bootloader 下刷逻辑分区 | `fastboot reboot fastboot` 后重试 |
| `FAILED (remote: 'not allowed')` | Bootloader 未解锁或未授权 | 重新确认 `fastboot getvar unlocked` |
| 刷完卡开机动画 | `system`/`product`/`vendor` 版本不一致 | 用同一固件包完整重刷 |
| 基带丢失 / 无信号 | `modem` 或 `vendor` 不匹配 | 重刷对应分区，必要时 RSA 救援 |
| 黑屏但电脑能识别 | 引导链损坏 | 进入 fastboot 重刷 `boot`/`init_boot`，或 RSA 救援 |

### 刷机后检查

```bash
adb shell getprop ro.build.display.id
adb shell getprop ro.build.fingerprint
adb shell getprop gsm.version.baseband
```

确认 build 号、指纹与基带均与目标固件一致，再进行 Root 操作。

## Magisk Root

### 提取 init_boot

从固件包中取出 `init_boot.img`，推入设备临时目录：

```bash
adb push init_boot.img /data/local/tmp/magisk_patch/
```

同时准备 Magisk APK 内的以下文件：

```
assets/boot_patch.sh
assets/util_functions.sh
assets/stub.apk（如存在）
lib/arm64-v8a/libmagiskboot.so
lib/arm64-v8a/libmagiskinit.so
lib/arm64-v8a/libmagisk.so
lib/arm64-v8a/libbusybox.so
```

在设备上重命名为 `magiskboot`、`magiskinit`、`magisk`、`busybox`，并赋予可执行权限。

### PREINITDEVICE 与初始化

Android 16 + 动态分区设备若缺少 `PREINITDEVICE`，Magisk 会出现以下问题：

- 开机后反复提示「需要修复运行环境」；
- 模块不挂载；
- `/data/adb/modules` 中的模块看似启用但不生效。

先探测本机 preinit 分区：

```bash
cd /data/local/tmp/magisk_patch
./magisk --preinit-device
```

本机返回：

```
sde9
```

### 手动修补 init_boot

```bash
cd /data/local/tmp/magisk_patch
BOOTMODE=false \
MAGISKBIN=/data/local/tmp/magisk_patch \
KEEPVERITY=true \
KEEPFORCEENCRYPT=true \
PREINITDEVICE=sde9 \
sh boot_patch.sh init_boot.img
```

修补完成后检查配置：

```bash
./magiskboot cpio ramdisk.cpio "extract .backup/.magisk cfg"
cat cfg
```

应包含：

```
KEEPVERITY=true
KEEPFORCEENCRYPT=true
RECOVERYMODE=false
PREINITDEVICE=sde9
SHA1=...
```

### 刷入修补后的 init_boot

```bash
adb pull /data/local/tmp/magisk_patch/new-boot.img
adb reboot bootloader
fastboot reboot fastboot
fastboot flash init_boot new-boot.img
fastboot reboot
```

### Root 验证

```bash
adb shell /debug_ramdisk/magisk -v
```

返回 `31.1:MAGISK:R` 即 root 生效。

### 反复提示修复运行环境

原因：修补时未写入 `PREINITDEVICE`，Magisk 无法在 `/data` 挂载前完成初始化。

处理：

1. 重新执行 4.3，确保 `PREINITDEVICE=sde9`；
2. 重新刷入 `init_boot`；
3. 开机后 Magisk 不再弹出修复提示，模块可正常挂载。

### 卸载 Root 与恢复原厂引导

需要恢复 OTA 或彻底移除 root 时，按以下顺序操作：

1. 在 Magisk 中移除所有模块，或直接删除 `/data/adb/modules` 下对应目录；
2. 刷回与当前 build 一致的原厂 `init_boot.img`：

```bash
adb reboot bootloader
fastboot reboot fastboot
fastboot flash init_boot stock_init_boot.img
fastboot reboot
```

3. 卸载管理端：

```bash
adb uninstall com.topjohnwu.magisk
```

4. 验证：

```bash
adb shell /debug_ramdisk/magisk -v
```

应提示文件不存在。此时 Bootloader 仍为解锁状态，OTA 是否可安装还取决于厂商校验策略；部分机型即使恢复原厂引导，也会因解锁状态拒绝 OTA。

## 国行钱包移植

### 国行固件资产提取

1. 合并国行 `super.img_sparsechunk.*` 为 `super.raw`；
2. 使用 `lpunpack` 提取 `product_a.img`；
3. 使用 `extract.erofs` 解包 `product_a.img`。

关键资产：

| 资产 | 国行路径 | SHA-256（前 32 位） |
|:--|:--|:--|
| Wallet APK | `/product/preinstall/Wallet/Wallet.apk` | `f90457f5060f28ed8d86bae98b7c495e` |
| NfcAgent APK | `/product/priv-app/NfcAgent/NfcAgent.apk` | `9519e6fc97e0597526a2464b...` |
| NfcAgent 权限白名单 | `/product/etc/permissions/privapp-permissions-com.motorola.cn.nfcagent.xml` | `e6a689a7dd0cbf69931502e4...` |
| 钱包默认权限 | `/product/etc/default-permissions/default-permissions-com.motorola.cn.wallet-release.xml` | `eb4102cacad80b63dec5b76f87feaa28` |
| 钱包后台意图 | `/product/etc/motorola/bgintents/com.motorola.cn.wallet.bgintents.xml` | `82712e35b56c850c33f405628d2ab065` |
| 钱包省电策略 | `/product/etc/sysconfig/com.motorola.cn.wallet.powersave.xml` | `12e387c53a9eec55fb403363d260ae08` |
| 钱包 AFW 配置 | `/product/etc/sysconfig/wallet-afw-config.xml` | `35fd94439be6624aed26411bc02dec3f` |

NfcAgent 白名单内容：

```xml
<permissions>
    <privapp-permissions package="com.motorola.cn.nfcagent">
        <permission name="android.permission.WRITE_SECURE_SETTINGS"/>
        <permission name="android.permission.SECURE_ELEMENT_PRIVILEGED_OPERATION"/>
    </privapp-permissions>
</permissions>
```

### 组件与路径

| 组件 | 国行位置 | 是否必需 |
|:--|:--|:--|
| Wallet | `/product/preinstall/Wallet/Wallet.apk` | 是 |
| NfcAgent | `/product/priv-app/NfcAgent/NfcAgent.apk` | **是，关键** |
| NfcAgent 权限白名单 | `/product/etc/permissions/` | **是，关键** |
| 钱包 4 个配置 XML | `/product/etc/...` | 是 |
| NfcPrcWalletOverlayProduct | `/product/overlay/` | 是 |
| MotoSettingsPRCWalletOverlay | `/product/overlay/` | 否 |
| LSF 账号服务 | `/product/priv-app/LSF-User-Phone/` | 否 |
| NfcOverlay / NfcOverlaySt / NfcStOverlay | `/product/overlay/` | 否 |
| MotoSettingsPRC* 等设置 overlay | `/product/overlay/` | 否 |

### Magisk 模块结构

#### 模块一：NfcAgent 特权化

```
nfcagent_priv/
├── module.prop
└── system/
    └── product/
        ├── priv-app/
        │   └── NfcAgent/
        │       └── NfcAgent.apk
        └── etc/
            └── permissions/
                └── privapp-permissions-com.motorola.cn.nfcagent.xml
```

`module.prop`：

```
id=nfcagent_priv
name=Moto CN NfcAgent Privileged
version=1.0
versionCode=1
author=local
description=Install CN NfcAgent as priv-app with CN privapp permissions
```

#### 模块二：Wallet preinstall 布局

```
wallet_preinstall/
├── module.prop
└── system/
    └── product/
        ├── preinstall/
        │   └── Wallet/
        │       └── Wallet.apk
        └── etc/
            ├── default-permissions/
            │   └── default-permissions-com.motorola.cn.wallet-release.xml
            ├── motorola/
            │   └── bgintents/
            │       └── com.motorola.cn.wallet.bgintents.xml
            └── sysconfig/
                ├── com.motorola.cn.wallet.powersave.xml
                └── wallet-afw-config.xml
```

`module.prop`：

```
id=wallet_preinstall
name=Moto CN Wallet Preinstall Layout
version=1.0
versionCode=1
author=local
description=Match CN product/preinstall Wallet layout and configs
```

### 模块路径规则

Magisk 模块根目录必须使用：

```
system/product/...
```

不能使用：

```
product/...
```

实测 `product/overlay` 形式不会被挂载；`system/product/overlay` 形式可正常挂载到 `/product/overlay`。

### 安装顺序

1. 安装 `nfcagent_priv.zip`；
2. 安装 `wallet_preinstall.zip`；
3. 卸载用户态安装的同名应用，避免与系统挂载版本冲突：

```bash
adb uninstall com.motorola.cn.wallet
adb uninstall com.motorola.cn.nfcagent
```

4. 重启设备。

### 钱包移植验证

```bash
adb shell pm path com.motorola.cn.nfcagent
# package:/product/priv-app/NfcAgent/NfcAgent.apk

adb shell pm path com.motorola.cn.wallet
# package:/product/preinstall/Wallet/Wallet.apk

adb shell dumpsys package com.motorola.cn.nfcagent | grep SECURE_ELEMENT_PRIVILEGED_OPERATION
# granted=true

adb shell cmd overlay list | grep -i -E "NfcPrc|prc.wallet"
# [x] com.android.providers.settings.resources.overlay.NfcPrcWalletOverlayProduct
# --- com.motorola.android.settings.overlay.prc.wallet
```

钱包界面应正常显示卡片列表、卡片详情与充值入口。

### CPLC 读取与权限故障链

钱包报「硬件异常 / 仅支持中国区设备」时，日志对应：

```
MainActivity: ErrorView , code : -13
```

代码定位：

```java
public static final int NO_CPLC = -13;

String cplc = NFCManager.getInstance().getCplc();
if (cplc == null || cplc.isEmpty()) {
    errorView(-13);
}
```

`getCplc()` 内部执行：

```
00A4040008A000000151000000   // SELECT AID
80CA9F7F00                   // GET CPLC
```

执行失败返回：

```
Fail to get cplc executeResult ： -15
```

`-15 = ERROR_SECURITY_EXCEPTION`，来源是 NfcAgent 以用户应用运行时缺少：

```
android.permission.SECURE_ELEMENT_PRIVILEGED_OPERATION
```

处理：

1. 将 NfcAgent 放入 `/product/priv-app/NfcAgent`；
2. 加入对应 `privapp-permissions` 白名单；
3. 重启后权限变为 `granted=true`；
4. CPLC 读取成功，`-13` 消失。

### 已证伪的尝试

| 尝试 | 结果 | 结论 |
|:--|:--|:--|
| 伪造国行 `ro.build.fingerprint` | 钱包仍报 `-13` | 指纹不是判定条件 |
| 伪造 `ro.product.device/name/build.product` | `resetprop` 未写入，无效果 | 属性层不是关键 |
| 将 Wallet 放 `/product/app` | 仍报 `-13` | 系统应用标志不是关键 |
| 启用 MotoSettingsPRCWalletOverlay | shell 无权限，且内容与门禁无关 | 非必需 |
| 使用 NfcPrcWalletOverlay | CPLC 修复前无效果 | 单独使用无效 |

最终有效组合只有：

```
Wallet preinstall 布局 + NfcAgent priv-app + NfcAgent 权限白名单
```

### 配套开源工具

上述抽取、哈希校验与模块生成步骤已整理为本地工具：

```
https://github.com/Git-a-Live/MyMotoTool
```

工具定位：

- 不包含、不下载任何厂商 APK、overlay 或配置 XML；
- 由使用者提供从自有国行固件中提取的 `product.img`；
- 工具按清单抽取组件、校验 SHA-256，并生成 `nfcagent_priv.zip` 与 `wallet_preinstall.zip`；
- 可选 `--with-overlay` 生成 `wallet_overlay.zip`。

使用方式：

```bash
python porter.py build \
  --product-image product.img \
  --erofs extract.erofs \
  --build PORTOV_CN_W1VT36H.1_51_8 \
  --out out
```

验证脚本：

```bash
bash scripts/verify_device.sh
```

仓库使用 MIT 许可证，仅覆盖代码与文档；厂商固件与组件仍受原厂许可约束。银行风控规避、指纹伪造、分区直刷不在该工具范围内。

## 银行 APP 检测规避（ICBC 11.1.1.0.0）

### 检测面

静态与运行日志确认的检测点：

| 层 | 检测内容 |
|:--|:--|
| Java | `com.topjohnwu.magisk` 包名、`/data/data/com.topjohnwu.magisk`、`/sdcard/MagiskManager`、`/system/bin/su`、`/system/xbin/su`、Superuser/Xposed/frida/busybox |
| native `libEncrypt.so` | `check_magisk_mount`、`isMagiskExist`、`/proc/self/maps`、`/proc/self/cmdline` |
| native `libtongdun.so` | `/su` 等路径 |
| GMS | `com.google.android.gms.safetynet.service.START` |

### 无效方案

| 方案 | 结果 |
|:--|:--|
| 仅开启「遵守排除列表」并勾选 ICBC | 仍触发风控 |
| 卸载管理端 APK，但保持 Zygisk 开启 | 仍触发风控（注入痕迹） |
| Shamiko 1.2.5 | Magisk 31.1 HSUM 环境报 `Unsupported environment`，不生效 |
| 安装 Zygisk Next | 未采用；需额外替换内置 Zygisk，复杂度高 |

### 有效方案

最终组合：

1. **卸载 Magisk 管理端 APK**；
2. **关闭 Zygisk**；
3. 保留 `magiskd` 守护进程与已安装模块；
4. 重启。

操作：

```bash
adb uninstall com.topjohnwu.magisk
```

关闭 Zygisk：Magisk 设置 → Zygisk → 关闭 → 重启。

验证 root 仍在：

```bash
adb shell ps -A | grep magiskd
# root 1377 1 ... magiskd
```

验证模块仍挂载：

```bash
adb shell ls /product/priv-app/NfcAgent/NfcAgent.apk
adb shell ls /product/preinstall/Wallet/Wallet.apk
```

### 工行验证结果

- ICBC 正常进入首页并可登录；
- 日志中不再出现 `DECMsgDialog`、`getRootInfo`、`IsRootNew`、`System.exit`；
- 钱包功能无回归，卡片列表与详情正常。

### 代价与约束

| 项 | 状态 |
|:--|:--|
| Magisk GUI | 不可用 |
| Zygisk 模块 | 不可用 |
| 新应用申请 root | 不可用（v31.1 需管理端预先授权） |
| 已安装 systemless 模块 | 正常生效 |
| Magisk 配置 | 保留在 `/data/adb/magisk.db` |

约束：

1. 不得长期安装 `com.topjohnwu.magisk`，否则 ICBC 立即恢复风控；
2. 不得重新开启 Zygisk，否则注入痕迹恢复；
3. 需要管理模块时，只能临时安装管理端，操作完成后立即卸载。

临时管理流程：

```bash
adb install -r Magisk-v31.1.apk
# 修改模块、排除列表等
adb uninstall com.topjohnwu.magisk
```

### 适用范围与时效

- 结论基于 ICBC `11.1.1.0.0` 与 2026-11-29 的检测行为，银行更新后可能失效；
- ICBC 同时使用 Java 层、native 层与 GMS SafetyNet 检测，只覆盖实际触发风控的组合；
- root 隐藏属于持续对抗，不存在一劳永逸的配置；

## 验证清单

| 检查项 | 命令/位置 | 期望 |
|:--|:--|:--|
| Root 守护进程 | `ps -A \| grep magiskd` | 存在 |
| Magisk 版本 | `/debug_ramdisk/magisk -v` | `31.1:MAGISK:R` |
| NfcAgent 路径 | `pm path com.motorola.cn.nfcagent` | `/product/priv-app/NfcAgent/NfcAgent.apk` |
| NfcAgent 权限 | `dumpsys package ...` | `SECURE_ELEMENT_PRIVILEGED_OPERATION: granted=true` |
| Wallet 路径 | `pm path com.motorola.cn.wallet` | `/product/preinstall/Wallet/Wallet.apk` |
| 钱包 overlay | `cmd overlay list` | `NfcPrcWalletOverlayProduct` 为 `[x]` |
| 钱包功能 | 应用界面 | 卡片列表、详情、充值入口正常 |
| ICBC | 登录界面 | 可正常登录，无风控弹窗 |
| Magisk 管理端 | `pm list packages \| grep topjohnwu` | 无输出 |

## 风险与回滚

### 风险

1. Bootloader 保持解锁，设备通过硬件级完整性校验的能力下降；
2. 部分银行/支付应用可能采用与 ICBC 不同的检测组合，本方案不保证通用；
3. 修改 `product` 挂载依赖 Magisk，卸载 root 后钱包会恢复 `-13`；
4. OTA 可能因 root/解锁状态失败；
5. 卸载管理端后，模块异常时排查成本上升。

### 回滚

| 场景 | 操作 |
|:--|:--|
| 恢复 Magisk 管理 | `adb install -r Magisk-v31.1.apk` |
| 彻底移除 root | 刷回原厂 `init_boot.img`，卸载 Magisk |
| 移除钱包移植 | 删除 NfcAgent、Wallet 模块后重启 |
| 钱包异常 | 检查 NfcAgent 路径与权限白名单 |
| 银行恢复风控 | 确认管理端已卸载、Zygisk 已关闭 |

### OTA 与版本升级

1. OTA 前先刷回与当前 build 一致的原厂 `init_boot.img`，移除 Magisk 模块；
2. Bootloader 解锁状态可能导致 OTA 校验失败，部分机型需完全回锁才能更新；
3. OTA 完成后 `product` 分区可能被整体替换，钱包组件与配置会丢失，需要针对新 build 重新生成模块；
4. 新 build 的组件哈希会变化，需在 `manifest/supported_builds.json` 中新增条目，不能沿用旧清单；
5. 不要在模块挂载状态下直接安装 OTA，容易出现开机卡动画或模块与新系统不兼容。

## 附录

### 关键路径

```
/product/preinstall/Wallet/Wallet.apk
/product/priv-app/NfcAgent/NfcAgent.apk
/product/etc/permissions/privapp-permissions-com.motorola.cn.nfcagent.xml
/product/etc/default-permissions/default-permissions-com.motorola.cn.wallet-release.xml
/product/etc/motorola/bgintents/com.motorola.cn.wallet.bgintents.xml
/product/etc/sysconfig/com.motorola.cn.wallet.powersave.xml
/product/etc/sysconfig/wallet-afw-config.xml
/product/overlay/NfcPrcWalletOverlayProduct.apk
```

### 关键属性

```
ro.build.fingerprint=motorola/portov_g/portov:16/W1VTS36H.22-20-3-2-4/90334b-fd304:user/release-keys
ro.boot.verifiedbootstate=orange
ro.boot.flash.locked=0
```

### 关键错误码

| 错误码 | 含义 | 处理 |
|:--|:--|:--|
| `-10` | 非 PRC 设备 | 检查 `PhoneTypeManager.isPrcPhone()` |
| `-11` | 无 eSE reader | 检查 NfcAgent 与 NFC 服务 |
| `-12` | NFC 初始化状态异常 | 检查 NFC 开关与 HAL |
| `-13` | `NO_CPLC` | 修复 NfcAgent 特权权限 |
| `-15` | `ERROR_SECURITY_EXCEPTION` | 授予 `SECURE_ELEMENT_PRIVILEGED_OPERATION` |

### 相关链接

| 项目 | 地址 |
|:--|:--|
| 配套工具仓库 | `https://github.com/Git-a-Live/MyMotoTool` |
| Motorola Software Fix | `https://en-us.support.motorola.com/app/softwarefix` |
| Magisk 文档 | `https://topjohnwu.github.io/Magisk/` |
| Android Platform Tools | `https://developer.android.com/tools/releases/platform-tools` |
| erofs-utils | `https://git.kernel.org/pub/scm/linux/kernel/git/xiang/erofs-utils.git/` |

