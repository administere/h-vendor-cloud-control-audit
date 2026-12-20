# 某厂商 H 手机：预装遥测/云控/运营商组件只读观察（脱敏公开版）

> **脱敏说明**：本记录来自对一台自用设备的独立、只读观察。为保护隐私，厂商名统一记为「厂商 A」，设备型号、序列号、账号/标识、本地 IP、推送令牌、具体包名与精确版本号已做替换或省略。文中包名/进程名为占位符，**保留原记录在本机**，可在负责任披露或必要核验时提供。技术结论与替换前的原始记录一致。
>
> **定性**：未发现隐藏的、未声明的后门。观察到的是预装高权限组件在遥测、云端推送/更新、运营商业务三方面的能力面。**未验证**其上传载荷内容，不能据此断言存在窃取或恶意行为。
>
> **局限**：通过 `hdc shell`（`uid=2000 shell`）只读采集，受 SELinux 限制，`/cust`、`/system`、`/data/app`、`/proc/<pid>/maps` 与受保护系统服务不可读；未抓包、未反编译。

## 1. 采集条件

- 设备：某厂商旗舰机型（型号已脱敏），aarch64，操作系统：H
- 时间：2026 年 12 月
- 工具：SDK 自带 `hdc`（工具路径已略）
- 方式：只读命令（`bm dump`、`ps`、`/proc/net/*`、`hilog -x`、`hidumper -ls/--net`、`param get`）

## 2. 结论摘要

| 能力面 | 代表组件（包名/进程名为占位符） | 观察到的能力 |
|---|---|---|
| 遥测 | `analyticsd`（遥测服务进程）、`com.vendorA.analyticsservice`、`com.vendorA.dfxview`、`dfx` 守护进程 | 系统级事件库、多应用事件采集、DFX 采集 |
| 云控 | `pushd`（推送守护进程）、`com.vendorA.updater`、`com.vendorA.findservice` | 推送常连、系统更新（含 `UPDATE_SYSTEM`/`REBOOT`）、查找设备 |
| 运营商 | `com.vendorA.AutoRegService`、`com.vendorA.simtoolkits`、`com.vendorA.telephonydataability` | 自注册短信收发、SIM Toolkit 指令、随卡配置（OpKey） |

按场景：
- **普通个人场景**：这类预装组件属于该系统的常规配置，未发现异常后门。
- **高威胁/敏感场景**：设备默认不私密；预装组件权限大、不可审计、不可删，不应依赖其保护敏感数据。

## 3. 遥测相关观察

- `analyticsd`（遥测服务进程）：开机约 12 小时内，`hidumper --net` 显示其 UID **上行约 63.9 MB / 下行约 25.5 MB**；日志显示其为约 20 个系统应用维护 `HAE***.db` 事件数据库（sceneboard、语音助手、健康、地图、应用市场、搜索等），并处理 `$SCREEN_OFF` 等场景事件。
- `com.vendorA.analyticsservice`：系统预装，权限含 `ACCESS_ANALYTICS`、`GET_TELEPHONY_STATE`、`LOCATION`、`APPROXIMATELY_LOCATION`、`ACCESS_BLUETOOTH`、`GET_WIFI_PEERS_MAC`、`GET_BLUETOOTH_PEERS_MAC`、`INTERNET`；含 Analytics / Awareness / DataRepository 及 Push 扩展。
- `com.vendorA.dfxview`：系统预装，权限含 `ACCESS_DFX_LOG_DIR`、`READ/WRITE_DFX_SYSTEM`、`READ_DFX_SYSEVENT`、`ACCESS_UDID`、`GET_INSTALLED_BUNDLE_LIST`、`MANAGE_SETTINGS`；含 Push 接收扩展。
- `dfx` 守护进程：本地采集 DFX/sysEvent、崩溃日志；自身网络流量为 0（由其它服务上报）。
- 另有 `com.vendorA.research`、`com.vendorA.helpfeedback`、`com.vendorA.advisor` 等。
- `hidumper -ls` 可见 `HiviewService`、`HiviewFaultLogger`、`HiviewSysEventService`、`DataCollectManagerService`、`RiskAnalysisManagerService`、`DeviceUsageStatistics` 等系统服务（对 shell 不可 dump）。

## 4. 云控 / 远程通道

- `pushd`（推送守护进程）：长期 ESTABLISHED 到 `:5223`、`:443` 及 IPv6 `:443`（推送服务）；下行约 5.7 MB / 上行约 3.0 MB。
- 带 `push` 扩展（type=17）的系统组件：`com.vendorA.dfxview`（PushReceive）、`com.vendorA.updater`（PushReceive）、`com.vendorA.analyticsservice`（PushExt）。
- `com.vendorA.updater`（系统更新）：权限含 `UPDATE_SYSTEM`、`REBOOT`、`RECEIVE_UPDATE_MESSAGE`、`RECOVER_BUNDLE`、`POWER_MANAGER`、`MANAGE_FINDSERVICE`、`START_SYSTEM_DIALOG`、`SET_UNREMOVABLE_NOTIFICATION`。
- `com.vendorA.findservice` / 查找设备服务。
- 其他：`com.vendorA.pushservice`、`com.vendorA.adsservice`（→ 广告服务）、账号与 ID 服务等。

## 5. 运营商相关观察

### 5.1 `com.vendorA.AutoRegService`（最接近“运营商自注册/云控”表征）
- 系统预装（`isSystemApp=true`，`os_integration`）。
- 可监听事件：`ct_auto_reg_sms_receive_completed`（**ct 指向某运营商“自注册”**）、`SIM_STATE_CHANGED`、`SIM.DEFAULT_MAIN_SUBSCRIPTION_CHANGED`、`BOOT_COMPLETED`、`POWER_CONNECTED`、`POWER_DISCONNECTED`、OOBE 完成事件。
- 权限：`RECEIVE_SMS`（理由：`receive_the_self_registration_result`）、`SEND_MESSAGES`（理由：`send_registration_SMS_message`），另有 `GET_TELEPHONY_STATE`、`MANAGE_SECURE_SETTINGS`、`GET_WIFI_LOCAL_MAC`、`GET_BLUETOOTH_LOCAL_MAC`、`LOCATION` 等。
- 扩展：一个 service + 两个 staticSubscriber（`customerSubscriber` / `staticSubscriber` 配置）。
- 实测日志：某次被拉起后读取 SIM 槽位信息（eSIM 获取失败 err 801）随后退出。
- 判读：具备在插卡/开机/切卡等事件下自动收发注册短信的能力；具体号码与内容未验证。

### 5.2 其他
- `com.vendorA.simtoolkits`：SIM Toolkit（STK），监听 `STK_COMMAND` / `STK_ALPHA_IDENTIFIER` / `STK_SESSION_END` / `STK_CARD_STATE_CHANGED`；权限含 `SET_TELEPHONY_STATE`、`SYSTEM_FLOAT_WINDOW`、`INPUT_MONITORING`、`CALLED_BELOW_LOCK_SCREEN`、`START_ABILITIES_FROM_BACKGROUND`、`UPDATE_CONFIGURATION`、`KEEP_BACKGROUND_RUNNING`。
- `com.vendorA.telephonydataability`：提供 `OpKeyAbility` / `OpkeyVersionAbility` / `PdpProfileAbility`(APN) / `SimAbility` / `SmsMmsAbility`，即 H 系统随卡框架（按 SIM 的 mccmnc/IMSI/SPN/GID/ICCID 匹配运营商配置）。
- `com.vendorA.telephonyenhanced`：`PushServiceAbility` + OOBE 融合通话隐私页；权限仅 `GET_BUNDLE_INFO`，风险较低。
- `com.vendorA.simcardmanagement`：SIM/eSIM 管理；含定时上报类扩展（Reporter WorkScheduler）、`SET_TELEPHONY_STATE` 等。
- `/cust` 只读分区挂载了 `/cust/global/etc/carrier`；启动日志有运营商定制挂载成功/缺省目录不存在记录（shell 无权读取内容）。
- 第三方运营商 App：**非系统预装**、来自应用市场、normal 权限、可卸载（本记录中记为“运营商 A/B 客户端”）。
- 相关高权限组件（非运营商）：`com.vendorA.spamshield` 可读/发短信、读通话记录、拦截通话、下载模型、上报安全事件、卸载应用等。

## 6. 能否删除 / 缓解

- 上述系统组件全部 `isSystemApp=true`、`os_integration`、`isRemovable` 未设置 → **不可卸载**。
- 该设备 `bm` 无 `disable`/`enable`；`hdc shell` 为 `uid=2000(shell)`，无 `UNINSTALL_BUNDLE`；`/system` 只读。网传 `pm uninstall/disable-user`（Android 时期）不适用；`bm disable` 仅 root 版可用；改 `install_list.json` 需 root+重挂载。
- “设备管理员（Device Admin/MDM）”**不能**删除系统应用，反而增加锁屏/清数据/企业管控能力（可禁止卸载）。
- 可做的：
  1. 卸载可卸载的第三方运营商 App；
  2. 设置中关闭用户体验改进计划、诊断数据、分析共享、个性化广告等开关；
  3. 系统组件只能靠 root/工程版/改固件（零售机通常不可行）。

## 7. 未验证与后续

- 遥测数据是否含可关联标识（UDID/IMSI/位置等）：未抓包，未下结论。
- `AutoRegService` 的短信目标号码、内容、触发条件：需反编译 `*.hap` 或在可控环境验证。
- 云控通道实际下发内容：需抓包/受控测试。
- 建议路径：先向厂商安全响应渠道做负责任披露，再发布脱敏、可复现、带局限说明的观察记录；不公开二进制/固件/反编译代码。
