---
title: PhoneRemoteTool 开发与排障复盘
aliases: [PhoneRemoteTool, 远程控制工具, 双端互控, PhoneRemote 开发笔记]
tags: [搞机日常, Android, 远程控制, scrcpy, 局域网传输, 调试复盘, Kotlin]
reviewed: 2026-12-20
---

PhoneRemoteTool 基于 [scrcpy-android-cn](https://github.com/) v3.5.7（Apache-2.0）改造，面向无屏 Android 设备的远程运维场景：主控端扫码后完成投屏与操作，受控端在存在 root 权限时自动进入受控状态，并提供通知转发、双向热点配对与局域网文件传输。实现分为两部分：**远程控制能力**（双角色外壳、root helper、扫码配对、Tailscale 回程路由、通知转发、热点配对）与**局域网文件传输**（统一弹窗、扫码收发、后台下载）。

本文重点记录其中需要专门设计的机制与排障过程，给出关键思路与最小代码示意。真机组合：受控端 OnePlus PGZ110（已 root），主控端 Moto（非 root）。

## 界面示意

![[PhoneRemoteTool - 主控端设备列表.png]]

*主控端设备列表：设备卡片显示连接状态与地址渠道，顶部提供角色切换、设置与添加设备入口。*

![[PhoneRemoteTool - 受控端主界面.png]]

*受控端主界面：顶部为状态、扫码加入热点、热点开关与文件传输图标，中部为本机地址与配对二维码。*

## 第一部分：远程控制工具

### 1. 双角色外壳与 root 自动识别

主控端与受控端共用一套 Compose 外壳，由 `RoleStore` 与角色门控决定初始页面。冷启动时在 IO 线程调用 `ControlledManager.isRootAvailable()`（执行 `su -c id` 检查 `uid=0`）：已 root 直接进入受控端界面，未 root 进入主控端设备列表，`RoleDetectingScreen` 负责判定期间的过渡，`RoleStore.roleForRootState()` 固化规则。界面内的「切换角色」只对本次运行有效，冷启动仍按 root 状态重新判定，避免未 root 的设备停留在受控端后无法建立连接。

### 2. 难点：受控端 ADB 身份的写入时序

受控端需要在无线 ADB 上信任主控端的公钥。系统每次 `adbd` 重启时会按内存中缓存的密钥列表重写 `/data/misc/adb/adb_keys`；因此「先写入公钥、再重启 adbd」的常见顺序会清掉刚写入的公钥，现象是主控端连接后一直停在 `unauthorized`。正确顺序是先重启 `adbd`（同时把端口切到自定义 15555，避开默认 5555），等 `adbd` 就绪后再追加公钥：

```bash
setprop service.adb.tcp.port 15555
setprop persist.adb.tcp.port 15555
stop adbd && start adbd          # 先重启，框架会重写 adb_keys
# 适当等待 adbd 就绪后再执行：
grep -qF '<bundled-key>' /data/misc/adb/adb_keys 2>/dev/null \
  || printf '%s\n' '<bundled-key>' >> /data/misc/adb/adb_keys
chown system:shell /data/misc/adb/adb_keys
chmod 640 /data/misc/adb/adb_keys
restorecon /data/misc/adb/adb_keys 2>/dev/null || true
```

几个边界条件：写入以换行结尾，`grep -qF` 保证幂等；`chown`、`chmod 640`、`restorecon` 缺一不可，否则 `adbd` 因 SELinux 或权限拒绝读取；公钥打包在 `assets/adb` 中，由 `AdbIdentity` 注入，两端不需要用户手工配对密钥。解锁手势宏 `UnlockMacro` 同样走 root 通道，用 `adb shell input motionevent` 重放记录的图案路径，供悬浮面板的「解锁」磁贴调用。

### 3. 扫码配对：协议统一与深链复用

受控端渲染的二维码内容固定为 `scrcpy://connect?host=<ip>&port=15555`，存在多个本机 IP 时二维码随下拉所选地址更新。二维码生成复用个人库 OpenLibsExtensions 的 `:zxing` 模块，因此将 `compileSdk` 提升至 37，并补充 `CAMERA` 权限与 `hasFeature` 声明。主控端用 CameraX + ZXing 解码，结果直接交给既有深链处理函数 `handleDeepLink()`，不另建连接逻辑；确认后由 `DeviceRepository.rememberPairedEndpoint()` 按端点去重保存，设备列表出现卡片，点击即可直连。

### 4. 难点：Tailscale 地址访问失败与回程路由

**现象**：主控端连接受控端的 Tailscale 地址 `100.78.24.94:15555` 超时，同一设备走局域网地址正常。

**根因**：Tailscale 的 Android VPN 采用按应用分流的模式，只有用户在 VPN 设置中勾选的应用 UID（10303/10309）的流量进入 `tun1`。`adbd` 的 uid 为 2000，不在名单内。主控端的 SYN 经 Tailscale 隧道到达受控端后，`adbd` 产生 SYN-ACK，但该回复按主路由表从 `wlan0` 发出，源地址为局域网地址，与主控端期待的 Tailscale 地址不匹配；主控端忽略该报文，握手停在 `SYN_RECV`。

**解法**：在受控端为 Tailscale 的 CGNAT 网段添加策略路由，强制去往 `100.64.0.0/10` 的流量查 Tailscale 接口对应的路由表。这样 `adbd` 的回包也会从 `tun1` 返回：

```kotlin
// ControlledManager：找出承载 Tailscale 地址（100.64.0.0/10）的接口
fun tailscaleInterfaces(): List<String> = NetworkInterface.getNetworkInterfaces().toList()
    .filter { iface ->
        iface.isUp && iface.inetAddresses.toList().filterIsInstance<Inet4Address>().any { a ->
            val o = a.address
            (o[0].toInt() and 0xFF) == 100 && (o[1].toInt() and 0xFF) in 64..127
        }
    }.map { it.name }

private fun applyTailscaleRoute(iface: String): ShellResult? {
    if (iface == tailscaleRuleInterface) return null
    val result = runRoot(
        "ip rule show 2>/dev/null | grep -q 'to 100.64.0.0/10 lookup $iface' || " +
            "ip rule add to 100.64.0.0/10 lookup $iface pref 11900"
    )
    if (result.ok) tailscaleRuleInterface = iface
    return result
}
```

**工程细节**：

- 规则只影响 `100.64.0.0/10`，不改变默认路由；`pref 11900` 排在系统默认规则之前，且用 `grep -q` 保证重复执行无副作用。
- Tailscale 可能在应用启动后才连上，因此规则不只在开启无线 ADB 时添加，`snapshotUpdates()` 每次轮询也会检查并补回；接口消失时清空缓存标记。
- 验证方式：删除规则后启动应用会自动补回；主控端通过 `100.78.24.94` 成功投屏，MediaCodec 解出首帧并经截图确认。

**结论**：按应用分流的 VPN 不代表 VPN 地址对系统守护进程可达；服务端要在 VPN 地址上被访问，必须在服务端一侧补回程路由，调整客户端超时或重试无法解决。

### 5. 难点：双向热点直连

两台手机没有共同 Wi-Fi 时，需要任一方开热点、另一方加入。

**方向 A：主控端开热点，受控端扫码加入。** Android 的 `LocalOnlyHotspot` 会对请求的 SSID 做随机化（实际为 `AndroidShare_xxxx`），因此不能用预设名称生成二维码，必须读取回调返回值：

```kotlin
val started = suspendCancellableCoroutine<WifiManager.LocalOnlyHotspotReservation> { c ->
    wifi.startLocalOnlyHotspotWithConfiguration(config, executor, object : LocalOnlyHotspotCallback() {
        override fun onStarted(res: WifiManager.LocalOnlyHotspotReservation) { c.resume(res) }
    })
}
val actual = started.softApConfiguration
val ssid = actual.ssid?.takeIf { it.isNotEmpty() }
val passphrase = actual.passphrase?.takeIf { it.isNotEmpty() }
```

用 `ssid` 与 `passphrase` 生成 Wi-Fi 二维码，受控端扫码后以 root 执行 `cmd wifi connect-network` 加入。

**方向 B：受控端开热点，主控端加入并连接其 15555 端口。** 受控端以 root 执行 `cmd wifi start-softap <ssid> wpa2 <passphrase>` 启动 softAP；主控端通过 `WifiNetworkSpecifier` 请求连接。注意本地热点没有外网能力，`NetworkRequest` 必须移除 `NET_CAPABILITY_INTERNET`：

```kotlin
val specifier = WifiNetworkSpecifier.Builder()
    .setSsid(AP_SSID).setWpa2Passphrase(AP_PASSPHRASE).build()
val request = NetworkRequest.Builder()
    .addTransportType(NetworkCapabilities.TRANSPORT_WIFI)
    .removeCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) // 本地热点无外网
    .setNetworkSpecifier(specifier).build()
```

加入后，应用进程默认流量仍走原网络，不能把整个进程绑定到该热点网络（会破坏其他连接）；因此采用本地回环代理：监听 `127.0.0.1` 的临时端口，每个入站连接经 `network.socketFactory.createSocket(gateway, 15555)` 发往受控端并双向转发，再把回环端口作为等效连接地址返回。

```kotlin
val server = ServerSocket(0, 8, InetAddress.getByName("127.0.0.1"))
val client = server.accept()
val upstream = network.socketFactory.createSocket(gateway, ADB_PORT)
Thread { relay(client, upstream) }.start()
Thread { relay(upstream, client) }.start()
```

**状态验证**：受控端热点方向在 Tailscale 关闭时连通并投屏成功；Tailscale 开启时端口探测失败（遗留问题）；主控端热点方向仅完成热点启动与二维码生成验证。热点配对前执行 VPN 检测（`NetworkCapabilities.TRANSPORT_VPN`），命中时提示关闭或排除本应用，可跳转系统 VPN 设置。

### 6. 难点：通知转发桥（adbd + localabstract）

通知从受控端转发到主控端，复用现有 ADB 连接即可，不需要再开网络端口：受控端的通知监听服务启动一个名为 `phoneremote_notify` 的抽象 Unix socket，主控端通过 ADB 的 `localabstract:` 通道连接，双方以逐行 JSON 通信。

```kotlin
const val SOCKET_NAME = "phoneremote_notify"

// 受控端：通知监听服务内
val server = LocalServerSocket(SOCKET_NAME)
while (running) { val client = server.accept(); /* 读取 filter 行，写入 posted/removed/icon 行 */ }

// 主控端：经已有 ADB 连接打开该通道
val stream = connection.openStream("localabstract:$SOCKET_NAME")
```

协议消息类型（`NotificationBridge`）：

```json
{"type":"filter","packages":["com.tencent.mm"]}
{"type":"posted","key":"...","packageName":"...","appName":"...","title":"...","text":"...","postTime":0,"ongoing":false}
{"type":"removed","key":"..."}
{"type":"icons","packages":["..."]}
{"type":"icon","packageName":"...","png":"<base64>"}
{"type":"icons_done"}
```

实现要点：每个连接保存自己的 `filter` 包集合，`publishPosted` 只向包含该包名的客户端广播；字段长度设上限（标题 512、正文 2000、包名 2000 个）防止异常数据撑爆读缓冲；图标按包名返回 64px PNG，由主控端解码展示，桥不可用时隐藏整列。首次连接时系统可能尚未绑定监听服务，主控端在连接后执行 `cmd notification allow_listener <component>` 并重试 6 次 × 500ms。实测 OnePlus（Android 15）还需要为受控端授予 `POST_NOTIFICATIONS`，本应用自身通知才能显示。后续将订阅逻辑抽取为 `NotificationForwardingClient`，使会话页与设备列表共用同一桥客户端，并支持不投屏的「仅连接（通知转发）」模式。

### 7. 界面与设备管理的几个约束

- 状态圆点语义固定：红 = 未运行，黄 = 正在检查，绿 = 监听中；多个 IP 收进下拉，二维码随所选地址更新。
- 同一设备可能同时具有局域网、热点、Tailscale 多个地址：以 Android ID 作为设备指纹，增加 `alternateEndpoints`，同设备多渠道合并为一张卡片，连接时自动探测可达渠道。
- 弹窗统一走 `AppAlertDialog`（接近全屏、标题居中）；受控端启用 root、热点开关、角色切换、主控端移除设备均有二次确认。
- 深色主题下受控端文字不可见的根因是文字颜色默认取黑色而背景为深色；用 `Surface` 包裹内容后恢复正常。
- 配置自动备份：`scrcpy_remote.xml` 从 cloud-backup / device-transfer / legacy backup 的排除项移出，继续排除 `adb`、`shortcut_trust`、`precision_pad`，配置提交后调用 `BackupManager.dataChanged()`。

### 8. 验证方法

每项改动以「JVM 单测 + androidTest 编译 + `assembleLocalRelease` + 双机安装 + 真机截图 / `uiautomator dump`」验证；涉及连接、路由和权限的改动必须真机复现原始失败场景。单测覆盖 `LanTransferTest`、`CameraPipPolicyTest`、`DeviceListSmokeTest`、`DeviceRemovalTest`、`ConnectionHistoryUiTest` 等用例。

## 第二部分：局域网文件传输

双方互为服务端与客户端：任一端选择本机文件生成二维码，另一端在本应用内扫码或从相册选择二维码图片接收，也可用相机扫码在浏览器打开下载页。文件保存至 `Download/PhoneRemote`。

![[PhoneRemoteTool - 统一文件传输弹窗.png]]

*统一弹窗：两端使用同一入口，仅提供「分享本机文件」与「扫码接收文件」两项。*

### 1. 协议与模块划分

服务端基于 `ServerSocket` 实现最短可用的 HTTP/1.1 子集，每次请求一个连接。所有路径以会话令牌开头，令牌不匹配直接 403：

| 请求 | 行为 |
|:--|:--|
| `GET /<token>/` | 返回内嵌文件列表的 HTML 下载页（也被无令牌的 `GET /` 兼容） |
| `GET /<token>/list` | 返回 JSON：`[{"name":...,"directory":false,"size":...}]` |
| `GET /<token>/file?name=<encoded>` | 下载文件，支持 `Range: bytes=<n>-` |
| `POST /<token>/upload?name=<encoded>` | 接收回传文件到内存缓存 |
| 其他 | 404；`/favicon.ico` 显式 404 |

```kotlin
val segments = path.trim('/').split('/')
if (segments.isEmpty() || segments[0] != token) { sendError(output, 403, "Forbidden"); return }
when {
    method == "GET" && segments.getOrNull(1).isNullOrEmpty() -> sendHtml(output, 200, indexHtml())
    method == "GET" && segments.getOrNull(1) == "list" -> serveList(output)
    method == "GET" && segments.getOrNull(1) == "file" -> serveDownload(output, query["name"].orEmpty(), range)
    method == "POST" && segments.getOrNull(1) == "upload" -> serveUpload(input, output, query["name"].orEmpty(), contentLength)
    else -> sendError(output, 404, "Not found")
}
```

安全边界：令牌为 128 bit 随机数的 base36 表示，在弹窗每次开启分享时生成，端口由 `ServerSocket(0)` 随机分配；服务端只暴露用户通过 SAF 显式选中的文件 URI 与显式上传的文件；文件名经 `sanitizeLanFileName` 限制为不含 `/`、`\`、`.`、`..` 的单段名称，阻断路径穿越。

| 组件 | 职责 |
|:--|:--|
| `hotspot/LanFileServer` | 分享端 HTTP 服务与受限文件暴露 |
| `hotspot/LanTransferClient` | URL 解析校验、列表、下载、上传、可达性探测、端口修复 |
| `hotspot/NetworkSelection` | 多候选地址选择 |
| `hotspot/LanTransferService` | 分享端前台服务（WakeLock/WifiLock） |
| `hotspot/LanDownloadService` | 接收端下载前台服务（`dataSync`）与进度通知 |
| `ui/LanTransferDialog` | 两端共用弹窗与流程控制 |
| `ui/LanSendQr` / `ui/QrScannerScreen` | 二维码生成 / 相机与相册扫码 |

### 结论速览

| 现象 | 关键证据 | 根因 | 修复 |
|:--|:--|:--|:--|
| 浏览器打开分享链接提示 Not Found | 根路径 302 重定向至返回 JSON 的 `/<token>/list` | 服务端未提供浏览器可渲染的页面 | 根路径与 `/<token>/` 返回 HTML 下载页 |
| 扫码接收报 `failed to connect to /x (port 0)` | 同刻受控端 `ss` 显示监听 33655；代码日志 `port=33655`，异常却为 0 | 先无参创建 Socket 再 `connect(InetSocketAddress)`，目标端口在创建阶段丢失 | 直接以 host、port 创建 Socket / 调用 `socketFactory.createSocket(host, port)` |
| 文件列表可见但下载返回 `HTTP/1.1 404 Error` | 客户端请求 `?path=`，服务端只读 `?name=` | 参数名不一致 | `download()` 改用 `/file?name=` |
| 二维码端口错读或丢失 | 截图二维码 zxing 解码结果与服务端真实端口一致；服务端 HTTP 200 | 相机小帧解长 URL 时丢数字；缺端口被静默解析为 0 | 1280×720 + 中心裁剪重试；严格校验；单删位端口探测修复；不合格继续扫描 |
| 构建报 `Cannot snapshot ... not a regular file` | OneDrive 目录下 build 产物变为不可读占位文件 | OneDrive 同步与增量缓存冲突 | 全局关闭增量编译与 build cache |
| 切后台下载中断、完成后无查看入口 | — | 下载运行于界面协程；完成按钮仍为「重新扫码」 | 前台服务 + 进度通知；完成后按钮改为「打开所在目录」 |
| 局域网与 Tailscale 地址并存时扫码随机失败 | 二维码含多个候选地址，固定取第一条 | 双机可能同处局域网，也可能仅 Tailscale 互通 | 多行候选地址 + 按 /24 子网优先、否则 Tailscale 的确定性选择 |

### 2. 难点：`port 0` 异常——错误信息与内核状态不一致

现象是连接固定报 `failed to connect to /192.168.10.127 (port 0)`，而同一时刻：

- 客户端日志记录 `connect failed for host=192.168.10.127 port=33655`
- 异常文本却是 `failed to connect to /192.168.10.127 (port 0) ... ECONNREFUSED`
- 受控端 `ss` 显示 `LISTEN 0 8 *:33655 users:(("m.scrcpy.remote", ...))`
- 主控端 shell 执行 `nc 192.168.10.127 33655` 可以拿到 HTTP 响应

代码传入 33655，内核收到 0。问题出在 Socket 的创建方式：无参创建后再 `connect(InetSocketAddress)` 时，目标地址在工厂创建分支中未被保留，最终连接落到 port 0。改为在创建时直接传入目标：

```kotlin
// 修复前：先无参创建，再 connect(InetSocketAddress(host, port))
// 修复后
private fun openSocket(): Socket {
    if (network != null) return network.socketFactory.createSocket(host, port) as Socket
    return Socket(host, port)
}
```

这条记录的价值在于排查方法：异常文本不一定等于实际入参，必须同时核对应用入参、系统异常、内核监听状态与独立连通性测试；仅凭异常里的 `port 0` 去排查 Wi-Fi 隔离、VPN 或热点地址，方向从一开始就偏了。

### 3. 难点：二维码读取的容错链路

配对二维码内容短，文件分享 URL 长且包含随机端口，默认 640×480 的分析帧解码时更容易丢一位数字，产生「看起来合法」的错端口，最终全部表现为「无法访问文件服务」。用 zxing 对界面截图直接解码，结果与受控端监听端口完全一致，确认生成端正确、问题在读取端。修复分三层：

**第一层：提高解码输入质量。** `ImageAnalysis` 请求 1280×720，先解整帧，失败再解中心 2/3 裁剪区域（提取二维码所在区域并降低画面干扰）：

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .setTargetResolution(Size(1280, 720))
    .build()

val result = decodeFrame(data, width, height, width, height, 0, 0)
    ?: decodeFrame(data, width, height, width * 2 / 3, height * 2 / 3, width / 6, height / 6)
```

**第二层：严格校验。** `parseScanned` 要求 scheme 为 `http`、主机为合法 IPv4、端口在 1025–65535（服务端始终使用随机高位端口）、会话码至少 8 位；不合法直接丢弃并继续扫描，不再把缺端口静默解析成 0。

**第三层：可验证的单删位修复。** 扫到的端口若无人应答，只枚举「删除端口某一位」得到的候选端口并逐一做 TCP 探测；只有恰好一个候选端口开放时才采纳：

```kotlin
fun repairDroppedPortDigit(client: LanTransferClient, timeoutMs: Int = 300): LanTransferClient? {
    val text = client.port.toString()
    if (text.length < 2) return null
    for (index in text.indices) {
        val candidate = text.removeRange(index, index + 1).toIntOrNull() ?: continue
        if (candidate !in 1025..65535) continue
        val repaired = client.withPort(candidate)
        if (reachable(repaired, timeoutMs)) return repaired
    }
    return null
}
```

扫码界面的 `accept` 回调因此设计为三态：返回 `true` 原样接受、返回修正后的 URL、返回 `null` 继续扫描。连接阶段同样处理：选定候选后若连接失败，换下一条候选；`parseScanned` 与 `connectTo` 都再次校验端口范围，保证不会带着无效端口发起连接。

相册扫码复用同一校验链路：`OpenDocument(image/*)` 取图，`BitmapFactory` 降采样到 1600px 内，转亮度字节数组后交给 zxing `MultiFormatReader` 解码，之后走相同的 `accept` 与连接流程。

### 4. 难点：后台下载与进度状态

下载原实现运行在弹窗的界面协程中，切后台会被系统回收。改为前台服务 `LanDownloadService`：`dataSync` 类型，持有 WakeLock 与 WifiLock，进度每 300ms 节流刷新通知；弹窗通过 `LanDownloadState` 观察状态，不直接参与传输。失败时删除残缺文件，Android 13+ 先请求 `POST_NOTIFICATIONS` 让进度通知可见：

```kotlin
startForeground(NOTIFICATION_ID, buildNotification(name, 0, expectedSize, null),
    ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)

job = scope.launch {
    val file = File(DownloadFolder.folder(), name)
    try {
        file.outputStream().use { sink ->
            LanTransferClient(host, port, token).download(name, sink) { sent ->
                val now = System.currentTimeMillis()
                if (now - lastProgressAt >= 300) {
                    lastProgressAt = now
                    LanDownloadState.onProgress(name, sent)
                    updateNotification(name, sent, expected, file)
                }
            }
        }
        LanDownloadState.onSuccess(name, file, file.length())
        updateNotification(name, file.length(), file.length(), file, doneFlag = true)
    } catch (e: Exception) {
        if (e is CancellationException) throw e
        file.delete()
        LanDownloadState.onError(name, e.message ?: e.javaClass.simpleName)
    } finally { stopSelf() }
}
```

外部公共目录写入需要 `MANAGE_EXTERNAL_STORAGE`（`AllFilesAccess`）授权，下载前检查并引导用户开启。

### 5. 难点：打开下载目录——SAF 目录授权

完成态按钮由「重新扫码」改为「打开所在目录」。直接对外部存储 Provider 的目录 URI 发起 VIEW 会被 DocumentsUI 拒绝（实测报 `UID ... does not have permission to content://com.android.externalstorage.documents/...`，`MANAGE_EXTERNAL_STORAGE` 不满足该校验）。因此以 SAF 目录授权解决：

1. 首次点击经 `ACTION_OPEN_DOCUMENT_TREE` 打开目录选择器，初始位置指向 `Download/PhoneRemote`；
2. 返回后校验 tree 文档 ID 必须等于 `primary:Download/PhoneRemote`，再 `takePersistableUriPermission` 持久化读授权并保存 tree URI；
3. 之后用 `DocumentsContract.buildDocumentUriUsingTree` 构造目录文档 URI 发起 VIEW；授权被系统回收时清除记录，重新走选择器；
4. 目录 MIME 同时被其他应用（音乐播放器等）声明，按 `PackageManager.queryIntentActivities` 优先显式指定 `com.android.documentsui`，避免弹出应用选择框。

```kotlin
fun remember(context: Context, treeUri: Uri): Boolean {
    val taken = runCatching {
        context.contentResolver.takePersistableUriPermission(treeUri, Intent.FLAG_GRANT_READ_URI_PERMISSION)
        true
    }.getOrDefault(false)
    if (taken) prefs(context).edit().putString(KEY_TREE_URI, treeUri.toString()).apply()
    return taken
}

fun viewIntent(context: Context): Intent? {
    val tree = savedTreeUri(context) ?: return null
    val doc = DocumentsContract.buildDocumentUriUsingTree(tree, DocumentsContract.getTreeDocumentId(tree))
    val intent = Intent(Intent.ACTION_VIEW)
        .setDataAndType(doc, DocumentsContract.Document.MIME_TYPE_DIR)
        .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    context.packageManager.queryIntentActivities(intent, 0)
        .firstOrNull { it.activityInfo.packageName.endsWith("documentsui") }
        ?.let { intent.setPackage(it.activityInfo.packageName) }
    return intent
}
```

通知栏点击在已授权时打开目录，未授权时回退为打开应用主界面，由弹窗引导完成首次授权。

![[PhoneRemoteTool - 分享二维码.png]]

*分享状态：选择文件后生成二维码并显示当前分享的文件名，对方用本应用扫码即可接收，用相机扫码则在浏览器打开下载页。*

![[PhoneRemoteTool - 扫码接收文件列表.png]]

*扫码识别二维码后连接分享端，列出可下载文件。*

![[PhoneRemoteTool - 下载完成.png]]

*下载完成后，底部按钮由「重新扫码」变为「打开所在目录」。*

![[PhoneRemoteTool - 打开所在目录.png]]

*完成目录授权后，系统文件管理器直接定位到 Download/PhoneRemote，目录内可见已下载文件。*

### 6. 难点：多候选地址与网络选择

双机可能同处一个 Wi-Fi，也可能只通过 Tailscale 互通。二维码因此携带多行候选 URL（每行一条，局域网地址在前，Tailscale 地址在后），`NetworkSelection.pick()` 不做逐一超时试探，而是先按当前网络做确定性筛选：

```kotlin
fun pick(candidates: List<Candidate>, localAddresses: List<String> = emptyList()): Candidate? {
    if (candidates.isEmpty()) return null
    val localSubnets = localAddresses.mapNotNull { subnet24(it) }.toSet()
    // 1) 与本机某个 IPv4 地址同 /24，选择局域网地址
    candidates.firstOrNull { c -> subnet24(c.host)?.let { it in localSubnets } == true }?.let { return it }
    // 2) 否则取对端的 Tailscale 地址（100.64.0.0/10）
    candidates.firstOrNull { isTailscaleAddress(it.host) }?.let { return it }
    // 3) 都不命中时取第一条可用候选
    return candidates.first()
}
```

连接阶段若当前候选失败，再依次尝试其余候选，避免只在某一种网络形态下可用。

### 7. 构建环境：OneDrive 同步与增量缓存

```
Cannot snapshot ...\app\build\tmp\kotlin-classes\debug\...\Foo.class: not a regular file
```

项目位于 OneDrive 目录，Gradle / Kotlin 增量缓存的小文件会被同步占位文件替换，导致任务输入快照失败；同时 `-q` 模式隐藏构建失败信息，后续 `adb install` 安装的仍是旧包，形成「多次安装仍是旧版本」的现象。处理方式以用户级配置为准，避免项目级 `gradle.properties` 覆盖：

```properties
# ~/.gradle/gradle.properties
org.gradle.unsafe.incremental=false
kotlin.incremental=false
kotlin.incremental.useClasspathSnapshot=false
org.gradle.caching=false
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=768m -Dfile.encoding=UTF-8 -XX:ActiveProcessorCount=6
org.gradle.workers.max=6
```

项目级只保留 `android.nonTransitiveRClass=true` 与 `android.suppressUnsupportedCompileSdk=37`。清理 `app/build/kotlin`、`app/build/tmp/kotlin-classes`、`app/build/test-results` 后重建；安装后以 `dumpsys package com.scrcpy.remote | grep lastUpdateTime` 与 APK 生成时间比对，确认安装的是新包。

### 可复用的排查手段

1. 用 zxing 对截图二维码直接解码，先区分问题在生成端还是读取端；
2. 将应用入参、异常文本、`ss` / `/proc/net/tcp` 状态、独立 `nc` 连通性按时间对齐后判断，不单独相信异常文案；
3. 先补充扫码解码结果与连接入参日志再修改代码，临时日志在验证后移除；
4. 以单元测试固定边界：畸形 URL、缺端口、非高位端口、单删位修复、SAF 目录 ID 校验；
5. 构建产物与设备安装时间双向核对，识别静默构建失败。

### 设计取舍

- 局域网直连 + HTTP，不引入中继服务器；分享端启动临时服务，二维码携带地址与令牌；未安装应用的一端可通过浏览器直接下载。
- 统一弹窗不区分角色，任一设备均可作为发送方或接收方。
- 端口 `ServerSocket(0)` 随机、令牌每次随机，避免固定端口冲突与长期暴露。
- 单连接短请求，无长连接状态；上传缓存放内存，避免残留文件。

### 后续改进方向

- 大文件进度通知按百分比变化节流；同名文件覆盖策略增加序号后缀；多文件并发需将 `LanDownloadState` 改为队列。
- 热点配对在 Tailscale 开启时的端口探测失败仍待排查。

*时效：2026-12-20（北京时间），基于 PhoneRemoteTool 的实际开发与真机验证记录（受控端为已 root 的 OnePlus PGZ110，主控端为 Moto）。*
