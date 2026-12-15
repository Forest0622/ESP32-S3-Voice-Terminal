# ESP32-S3 语音终端

**端云协同本地 AI 语音交互终端** — ESP32-S3 负责音频采集、扬声器播放与 LVGL 界面显示，macOS 网关完成 Whisper 语音识别、Ollama 大模型推理与 TTS 语音合成；按住 `KEY0` 说话、松开即走完端到端语音闭环。

[![Release](https://img.shields.io/github/v/release/Forest0622/ESP32-S3-Voice-Terminal?style=flat-square&color=0969da)](https://github.com/Forest0622/ESP32-S3-Voice-Terminal/releases)
![Gateway](https://img.shields.io/badge/gateway-macOS%20%2B%20Python%203.12-555555?style=flat-square)
![Firmware](https://img.shields.io/badge/firmware-ESP--IDF%205.5-e7352c?style=flat-square)
![Board](https://img.shields.io/badge/board-ATK--DNESP32S3%20V1.3-f05138?style=flat-square)

[系统架构](#系统架构) · [能力清单](#能力清单) · [快速开始](#快速开始) · [语音与双链路设计](#语音与双链路设计) · [通信协议与引脚](#通信协议与引脚) · [深度技术与联调笔记](#深度技术与联调笔记) · [已知限制](#已知限制) · [目录结构](#目录结构)

---

> [!NOTE]
> **目标硬件**：正点原子 **ATK-DNESP32S3 V1.3**（ESP32-S3 N16R8：16MB Flash + 8MB Octal PSRAM，2.4" 320×240 ST7789V2，ES8388 Codec）。

## 系统架构

```text
┌──────────── ESP32-S3 ────────────┐        ┌────────────── Mac 网关 ──────────────┐
│ ST7789 320×240 + LVGL 9          │        │ FastAPI + WebSocket                  │
│ XL9555 按键 KEY0–KEY3            │◄──────►│ /say   文本直推                      │
│ ES8388 Codec + I2S0 收发         │   WS   │ /ask   Ollama 流式推理               │
│ （音频出口走 esp_codec_dev）     │  +USB  │ /tts   纯语音广播（调试）            │
│ WiFi STA + WebSocket 自动重连    │        │ faster-whisper  本地 ASR             │
│ USB Serial/JTAG 备用控制链路     │        │ macOS say       本地 TTS             │
└──────────────────────────────────┘        └──────────────────────────────────────┘
```

端侧专注实时 I/O 与界面渲染，网关承担全部 AI 推理。主链路采用 WebSocket（UTF-8 JSON 文本帧传输控制指令，二进制帧传输裸 PCM 音频），辅以 USB 串口控制链路保障跨网段配网与维护。

## 能力清单

| 模块 | 实现状态 |
| --- | --- |
| 板级初始化（XL9555 → SPI2 → ST7789 → 背光） | ✅ 完成 |
| LVGL 9 界面（顶栏状态 + 对话区 + 底栏） | ✅ 完成 |
| 中文显示（自生成 GB2312 点阵字体 `font_cjk16.c`，4bpp 16px） | ✅ 完成 |
| WiFi STA 连接、NVS 凭据持久化与断线重连 | ✅ 完成 |
| WebSocket 连接、行帧重组与自动重连 | ✅ 完成 |
| 物理按键（KEY0 说话 / KEY1 打断 / KEY2 清屏 / KEY3 测试消息） | ✅ 完成 |
| 录音上行与 ASR + Ollama + TTS 全链路闭环回播 | ✅ 完成 |
| 浏览器控制台（设备状态、配网、模型、音量、音色、人设、日志） | ✅ 完成 |
| USB 备用控制链路与出厂零配置配网 | ✅ 完成 |
| macOS `launchd` 守护托管网关 | ✅ 完成 |
| AEC 回声消除、流式识别、唤醒词 | ⏳ 未实现 |

## 快速开始

### 1. 编译与烧录固件

```bash
cd ESP32-S3-Voice-Terminal
export IDF_PYTHON_ENV_PATH=<IDF Python 环境路径>
. <ESP-IDF 路径>/export.sh

idf.py menuconfig          # Voice Terminal → 配置 WiFi SSID / 密码 / 网关地址
idf.py build
idf.py -p /dev/cu.usbmodem21301 flash monitor
```

`menuconfig` 核心配置项（串口设备号以实际枚举为准，重新插拔后可能变化）：

| 配置项 | 示例值 |
| --- | --- |
| `VOICE_WIFI_SSID` | 2.4GHz WiFi 名称 |
| `VOICE_WIFI_PASSWORD` | WiFi 密码（开放网络留空） |
| `VOICE_SERVER_URL` | `ws://192.168.1.100:8890/ws`（电脑局域网 IP） |

### 2. 启动网关服务

```bash
cd gateway
python3.12 -m venv .venv          # ctranslate2 暂未提供 Python 3.14 wheel
./.venv/bin/pip install -r requirements.txt faster-whisper
./.venv/bin/uvicorn gateway:app --host 0.0.0.0 --port 8890
```

首次启动会自动下载 Whisper 模型（`small` 约 460MB，缓存于 `~/.cache/huggingface`）。

### 3. `launchd` 后台托管（推荐）

手动 `nohup` 启动的进程在系统重启后会失效，推荐使用项目自带脚本托管至 macOS `launchd`：

```bash
./gw-ctl.sh start      # 加载并启动
./gw-ctl.sh status     # 查看 launchd / 端口 / 设备三段状态
./gw-ctl.sh restart    # 重启网关
./gw-ctl.sh stop       # 彻底停止（烧录固件前必须执行）
./gw-ctl.sh logs       # 查看实时日志
```

> [!WARNING]
> **烧录固件前务必执行 `./gw-ctl.sh stop`**：`launchd` 的 `KeepAlive` 会自动拉起网关，网关内的 `serial_link` 会持续占用 USB 串口导致 `idf.py flash` 失败。`stop` 通过 `launchctl bootout` 彻底卸载并阻止自动重启。

默认推理模型为 `qwen2.5:7b-instruct-q4_K_M`（M1 Pro 热态 0.58 秒 / 8 token，首帧 0.29 秒），可通过环境变量覆盖：`OLLAMA_MODEL=<模型名> ./gw-ctl.sh restart`（`gw-ctl.sh` 的 `ProgramArguments` 固化在 plist 中，修改持久化启动参数需编辑 plist 或先 `stop` 后手动启动）。

> [!CAUTION]
> **不建议使用推理思考类模型**：实测 `qwen3:4b` 与 `deepseek-r1:8b` 在该 Ollama 版本下 `think:false` 与 `/no_think` 均无效，思考链会直接作为正文输出（首句变为「嗯，用户让我……」），首字延迟超过 18 秒。

<details>
<summary><strong>展开查看 launchd plist 配置详情与实测数据</strong></summary>

配置文件路径：`~/Library/LaunchAgents/com.xiaoyi.esp32voice.gateway.plist`

| 键 | 值 | 作用 |
| --- | --- | --- |
| `RunAtLoad` | `true` | 用户登录后自动启动 |
| `KeepAlive.SuccessfulExit` | `false` | 异常崩溃或被强杀时自动拉起，正常退出不拉起 |
| `ThrottleInterval` | `10` | 最小重启间隔（秒），防止崩溃循环占满 CPU |
| `StandardOutPath` | `~/Library/Logs/esp32-voice-gateway.log` | 统一日志输出路径 |

实测结果：执行 `kill -9` 强杀后 18 秒内自动拉起，设备 WebSocket 自动重连并恢复 `online`。

</details>

### 4. 打开 Web 控制台

浏览器访问 `http://127.0.0.1:8890/`（单文件 HTML，零前端依赖；固定使用本机地址可避免 Mac 切换网络后网卡 IP 变化导致页面失效）。

| 面板功能 | 说明 |
| --- | --- |
| **设备状态** | 展示在线数、USB 通道状态、IP、当前 SSID、RSSI、固件版本与运行时长（由设备 `hello` 上报） |
| **WiFi 切换** | 扫描周边热点（同 SSID 多 AP 自动合并保留最强信号），选定后填密码切换；凭据写入设备 NVS，新网络 20 秒内连接失败自动回滚旧凭据 |
| **模型切换** | 列出本机 Ollama 已安装模型，校验存在后一键切换 |
| **对话与试听** | 文本对话走 Ollama + TTS 播报并显示生成耗时与音频时长；试听模式直推任意文本 TTS，跳过 ASR / LLM |
| **音量 / 语速 / 音色** | 音量直写 ES8388 模拟输出寄存器（`0~33`）；语速控制 `say -r`；音色支持 macOS 中文音色（婷婷 / 美佳 / 善怡），下一次播报生效 |
| **人设与历史** | 支持在线编辑 system prompt；按键对话与控制台对话统一归档并记录耗时 |
| **网关日志** | 内存 400 行环形缓冲，页面实时刷新 |

*注：WiFi 凭据优先读取设备 NVS，缺失时回退至 `menuconfig` 编译期默认值，换网无需重新烧录；切网期间 WebSocket 会短暂断开，重连后控制台 2 秒内自动刷新新 IP。*

## 访问控制（v1.6.0 新增）

网关必须监听 `0.0.0.0`，设备才能在局域网里连上 WS。但这意味着同网段的任何机器都能访问它——`/api/wifi` 能改设备 WiFi，`/api/logs`、`/api/history` 能读日志与对话，`/ask`、`/api/text` 会直接消耗本机 Ollama。

规则：

| 来源 | 要求 |
|---|---|
| 回环地址 `127.0.0.1` / `::1` | 免令牌，控制台照旧用 `http://127.0.0.1:8890/` |
| 其它地址访问 HTTP 接口 | 必须带 `X-GW-Token: <令牌>` 或 `?token=<令牌>`，否则 `401` |
| 其它地址连 `WS /ws` | URL 必须带 `?token=<令牌>`，否则握手直接 `403` |

令牌首次启动自动生成，写在 `~/.config/esp32-voice/gw_token`（权限 `0600`，32 字符）。也可用环境变量 `VOICE_GW_TOKEN` 覆盖。

```bash
# 从别的机器访问（不推荐日常用，仅排障）
TOKEN=$(cat ~/.config/esp32-voice/gw_token)
curl -H "X-GW-Token: $TOKEN" http://<mac-ip>:8890/api/status
```

设备侧不用改协议：网关下发 `wifi.set` / `server.set` 时会把令牌拼进 WS 地址（`/api/status` 里的 `server_url` 就是完整地址）。**升级到 v1.6.0 后，如果设备 NVS 里存的还是不带令牌的旧地址，它会连不上**，表现是网关日志报 `拒绝设备连接 … 令牌缺失或不匹配`。处置：在本机控制台点一次「切换 WiFi」（会连带下发带令牌的地址），或调 `POST /api/server` 重新下发。

## 语音与双链路设计

### 录音上行链路

按住 `KEY0` → ES8388 ADC 上电 → I2S0 每 0.1 秒采样 1600 点 → WebSocket 二进制帧上行 → 网关按 `listen.start` / `listen.stop` 落盘为 WAV。

| 环节 | 实现细节 |
| --- | --- |
| **ES8388 驱动** | `main/es8388.c`，I2C 7 位地址 `0x10`，32 条初始化序列取自 `esp_codec_dev 1.6.2` |
| **I2S0 采集** | `main/audio.c`，16kHz / 16bit / stereo，`MCLK=3 BCLK=46 LRCK=9 DIN=14` |
| **通道选择** | 仅取左声道（实测左右近似反相，`L-R` 能量大于 `L+R`，求平均会抵消语音） |
| **DC 滤波** | 一阶高通滤波 `HP_ALPHA = 0.96`，截止频率约 100Hz |
| **增益与限幅** | MIC PGA `0xBB`（+33dB 拉满）+ 软件 `PCM_GAIN` 5（+14dB）+ 限幅保护 |
| **上行帧与落盘** | 1600 采样 = 3200 字节 / 0.1 秒（约 256 kbps）；落盘为 `gateway/recordings/rec_YYYYmmdd_HHMMSS.wav`（16kHz / 16bit / 单声道） |

### ASR 识别、LLM 推理与 TTS 回播

松开 `KEY0` → 网关落盘 WAV → `faster-whisper` 识别 → Ollama 流式回复（设备屏幕同步刷字）→ macOS `say` 合成 16kHz 单声道 → 每帧 1600 字节二进制下发 → 设备 I2S0 TX 播放。

| 环节 | 实现方案 | 实测表现 |
| --- | --- | --- |
| **ASR** | `faster-whisper` `small`（CPU int8） | 5.8 秒音频 0.95 秒出结果，已知文本逐字准确 |
| **简繁与 VAD** | `language="zh"` + `initial_prompt` 强制简体；关闭 VAD | 不传 prompt 会输出繁体；开启 VAD 会吞掉 2.8 秒弱电平语音 |
| **LLM** | Ollama `qwen2.5:7b-instruct-q4_K_M` | system prompt 限制 60 字、简体、口语化 |
| **TTS** | macOS `say -o x.wav --data-format=LEI16@16000` | 输出 1ch / 16kHz / Int16，与端侧格式完全匹配 |
| **音频下发与播放** | 1600 字节/帧（800 采样 = 0.05 秒，小于端侧 `RX_MAX` 2048）；I2S0 TX 单声道复制为 L/R 交织写入 | 与录音 RX 共用同一控制器时钟 |

**实测基准**：
- **录音质量（4.8 秒说话）**：录音时长 4.80 秒（实按 4.81 秒）；说话段 RMS `4000–8500`（`-18 ~ -12 dBFS`）；整段 RMS `3119`（`-20.4 dBFS`）；近削波样本 `132 / 76800`（0.17%）；启动自测稳态 RMS `600–900`。
- **端到端闭环**：5.69 秒语音输入 → 识别逐字准确 → 回复 24 字 → 下发 187,480 字节 / 5.86 秒语音播放。

### WiFi + USB 双控制链路

| 通道 | 承载业务 | 前提条件 |
| --- | --- | --- |
| **WiFi（WebSocket）** | 主链路：对话文本、录音上行、TTS 音频下行 | Mac 与设备处于同一局域网段 |
| **USB 串口** | 备用控制链路：配网、热点扫描、音量、文字播报、状态上报 | 仅需连接数据线，不受网段限制 |

当 Mac 切换至手机热点而设备仍保存旧 WiFi 时，通过 USB 链路即可直接完成重新配网：
1. 插入数据线并打开 `http://127.0.0.1:8890/`；
2. 确认「设备状态」中 USB 显示 `已连接 /dev/cu.usbmodem*`；
3. 在「WiFi 切换」扫描或输入目标网络密码并提交；
4. 设备连入新网络后自动恢复 WebSocket 主链路与音频能力。

- 固件 `usb_link.c` 装载 `usb_serial_jtag` 驱动（console 走 UART0，释放 USB 口），按行解析 `@@` 前缀 JSON 并复用到 `ws_handle_json()`；
- 网关 `serial_link.py` 通配发现 `/dev/cu.usbmodem*`（兼容重新枚举后端口号变化，如 `21401` → `21301`），上行并入 `handle_upstream()`，下行由 `broadcast()` 同步写入串口；
- PCM 音频不走 USB（避免串口二进制分包开销），WiFi 恢复后自动可用。

## 通信协议与引脚

### WebSocket / 串口协议

协议定义位于 `main/protocol.h`（UTF-8 JSON 文本帧 + 二进制裸 PCM 帧）：

- **上行文本**：`hello`（含 `fw` / `chip` / `ip` / `rssi` / `ssid` / `uptime`）、`key`、`listen.start`、`listen.stop`、`abort`、`text`、`wifi.list`、`wifi.result`
- **上行二进制**：录音 PCM（16bit 单声道裸数据，仅在 `listen.start` 与 `listen.stop` 之间传输）
- **下行文本**：`say`（`final=false` 表示流式覆盖最后一条）、`state`、`clear`、`wifi.scan`、`wifi.set`（`ssid` + `password`）、`volume.set`（`value` `0~33`）
- **下行二进制**：TTS PCM（16bit 单声道裸数据，设备端拼帧后送入 I2S TX 播放）

### 硬件引脚定义

来源：《DNESP32S3 硬件参考手册》表 1.2.2.1，已与 V1.3 实板 `board.h` 交叉核对一致：

| 功能模块 | GPIO 引脚 |
| --- | --- |
| **LCD**（MOSI / SCLK / MISO / CS / DC） | `11` / `12` / `13` / `21` / `40` |
| **I2C0**（SDA / SCL，挂接 XL9555 + ES8388） | `41` / `42` |
| **板载 LED** | `1` |
| **I2S0**（MCLK / BCLK / LRCK / DOUT / DIN） | `3` / `46` / `9` / `10` / `14` |

> [!IMPORTANT]
> **禁用引脚**：`GPIO33–37`（Octal PSRAM）、`GPIO0`（BOOT）、`GPIO19/20`（USB）、`GPIO43/44`（UART0）。

## 深度技术与联调笔记

以下章节完整保留了硬件联调、WiFi 扫描实测、出厂零配置恢复及 19 条底层排障要点，修改核心驱动或协议前建议先核对。

<details>
<summary><strong>WiFi 扫描机制与「短暂断开」实测对比</strong></summary>

`WIFI_EVENT_STA_DISCONNECTED` 中无条件调用 `esp_wifi_connect()` 会形成「断开 → 重连」死循环，导致 STA 停留在 connecting 状态，`esp_wifi_scan_start` 持续返回 `ESP_ERR_WIFI_STATE`（12294）。当前实现步骤：

1. 扫描前将 `s_scanning` 置为 `true`，禁止自动重连；
2. 调用 `esp_wifi_disconnect()` 并等待 500ms 使状态机落停；
3. 显式设置 `scan_time.active.min=200 / max=400`；
4. 阻塞执行 `esp_wifi_scan_start(&sc, true)` 扫描全信道，失败最多重试 3 次；
5. 各出口复位闸门并调用 `esp_wifi_connect()` 恢复连接；
6. `wifi_mgr_set_credentials` 入口强制 `s_scanning = false`。

实测可扫描到 7~10 个 AP，耗时 4.3~4.8 秒；扫描期间 WiFi 短暂断开，完成后自动重连。

**为何必须短暂断开（单射频物理限制实测）**

ESP32 为单射频单天线，2.4GHz 共 13 个信道，切换信道扫描期间无法维持当前 AP 通信：

| 方案 | 连接状态 | 扫描结果 | 耗时 |
| --- | --- | --- | --- |
| 保持 connected 直接 `esp_wifi_scan_start` | 全程在线，WebSocket 不断 | 0 个 AP（含当前连接网络） | 2.4 秒 |
| 保持 connected 且加大 `scan_time` 至 400~800ms | 全程在线 | 0 个，驱动忽略该参数返回 | 2.6 秒 |
| 先 `disconnect` + 200ms 再扫描 | 断开 4~5 秒 | 7~10 个 AP，结果有效 | 4.3~4.8 秒 |

结论：connected 状态下 `esp_wifi_scan_start` 返回 `ESP_OK` 但结果为空（射频被占用未发送 probe request）。ESP-IDF 文档的 "scan while connected" 仅表示不断连，不保证扫描有效。若扫描按钮不可用，可直接手填 SSID 与密码。

</details>

<details>
<summary><strong>扫描恒 30 秒超时（v1.6.0 修好）</strong></summary>

1.5.1 那套在 1.5.5 上失效了：`/api/wifi/scan` 稳定 30 秒超时，串口只打出「收到 wifi.scan，开始扫描」就再无输出。两层原因：

1. **阻塞模式永不返回**：`esp_wifi_scan_start(&sc, true)` 在扫描被中断时不会返回，调用线程直接卡死。已连接态、出厂零配置态都复现。
2. **`SCAN_DONE` 事件不投递**：改成非阻塞 `esp_wifi_scan_start(&sc, false)` 后立即返回 `ESP_OK`，但 `WIFI_EVENT_SCAN_DONE` 事件根本不来；更反常的是 `xEventGroupWaitBits` 自带的 12 秒超时也不触发——实测 38 秒无任何输出。

最终做法：非阻塞启动 + **200ms 轮询 `esp_wifi_scan_get_ap_num`**，最多 60 次（12 秒），拿到大于 0 的数量就取记录。完全绕开事件组。

| 路径 | 结果 |
|---|---|
| 串口直发 `wifi.scan` | 1.7 秒返回 8 个 AP |
| HTTP `/api/wifi/scan` | 1.89 秒返回 7 个 AP |

</details>

<details>
<summary><strong>网络恢复顺序与出厂零配置恢复（USB 零网配网）</strong></summary>

**常规网络恢复顺序**
1. Mac 换网导致 IP 变更时，控制台固定访问 `http://127.0.0.1:8890/`；
2. 设备 NVS 凭据优先于编译期默认值，若 NVS 指向已关闭热点，RSSI 将持续为 0；
3. 若控制台切网未生效，执行 `idf.py erase-flash` 清空 NVS 使固件回退到 `CONFIG_VOICE_WIFI_SSID`；
4. 擦除后必须重新烧录固件。

**出厂零配置恢复**

当固件已烧录、NVS 为空且编译期凭据也为空时，仅凭一根 USB 线即可完成全部初始化。早期实现中 `wifi_mgr_start` 遇空 SSID 提前 `return`，导致 STA 栈未启动、扫描报 `ESP_ERR_INVALID_STATE`、`wifi.set` 无处落地。修复方案：

| 模块 | 修复改动 |
| --- | --- |
| `wifi_mgr_start` | 空 SSID 时不再提前 return，先启动 STA 栈，仅跳过 `apply_sta` |
| `on_wifi_event` | 增加 `has_ssid` 判断，空 SSID 不反复触发 `esp_wifi_connect` |
| 网关地址 | 新增 NVS key `srv`，`wifi.set` 可携带 `server` 字段一并下发 |
| `ws_client_start` | 改为读取 `wifi_mgr_server()`，空 URI 时明确跳过 |
| 网关 `api_wifi` | 配网请求自动附带 `ws://<lan_ip>:8890/ws` |
| 网关 `_lan_ip` | 通过 `ipconfig getifaddr en0` 获取局域网 IP，排除 `198.18.x.x`（Clash / VPN 的 TUN 网段） |

操作流程：插入数据线 → 打开 `http://127.0.0.1:8890/` → 确认 USB 已连接（`IP=0.0.0.0`、`SSID` 为空）→ 扫描周边（实测未联网亦可扫出 9 个 AP）或手填 SSID/密码切换 → 网关地址随配网下发 → 设备自动联网并恢复 WebSocket 与音频。

实测结果：USB 下发后 3.7 秒拿到 IP，WebSocket 自动连通，播报 4.26 秒、扫描 10 个 AP、音量 30 全部正常。

</details>

<details>
<summary><strong>19 条核心联调实现要点（ES8388 / I2S 录音 / 协议与网关）</strong></summary>

**ES8388 与音频输出链路**

1. `esp_codec_dev` 的 `audio_codec_i2c_cfg_t.addr` 内部执行 `(addr >> 1)`，需传 8 位地址 `0x20`；自有 `es8388_write_reg()` 走新版 API，需传 7 位地址 `0x10`，两套约定不可混用。
2. `DACCONTROL3 = 0x04` 为静音，必须在 `DACPOWER = 0x3C` 之后补写 `0x00`；否则 I2S 写入正常、串口有播放日志、DAC 已上电但扬声器全程无声。
3. `es8388_open()` 会将 `LOUT2/ROUT2`（`0x30/0x31`）写为 `0`（-30dB），需在 open 后用 `es8388_write_reg()` 将 `0x2E~0x31` 全部写 `30`（0dB）。
4. `esp_codec_dev_set_out_vol()` 仅修改数字音量（`DACCONTROL4/5`），不触及模拟输出寄存器。
5. `esp_codec_dev_write_reg()` 对 ES8388 为空操作（`codec_if->set_reg` 未实现，返回 `NOT_SUPPORT`，写入被静默丢弃）。
6. 功放 MD8002A 的 `SHUTDOWN` 由 XL9555 控制，实测为 **P02、低电平使能**（`s_exio_out = 0xFFFB`），并非原理图易误判的 P11。
7. 新旧 I2C 驱动严禁混用：IDF ≥ 5.3 且未启用 `CODEC_I2C_BACKWARD_COMPATIBLE` 时，`esp_codec_dev` 走新版 `i2c_master`；若 `board.c` 仍用旧版 `i2c_driver_install` 占用同一端口，启动会在 `check_i2c_driver_conflict` 处 `abort()`。
8. `es8388_open()` 会将 `ADCCONTROL3` 写为 `0x02`（`DSR=1`，跨声道差分）。本板载 MIC 左右同源，差分会抵消语音，需在初始化末尾补写 `es8388_write_reg(0x0B, 0x00)` 恢复单端输入。

**录音输入链路**

9. ES8388 输出左右双 slot，I2S 配置为 `I2S_SLOT_MODE_MONO` 时 `i2s_channel_read` 仍按 4 字节/帧返回，但驱动按 2 字节/帧计算导致样本数翻倍、时长虚报 2 倍，必须使用 `STEREO` 模式读取。
10. 板载 MIC 为差分双输入，左右两路取自差分对两端，`(L+R)/2` 会抵消语音只剩 DC 阶跃，应只取左声道或取 `L-R`。
11. 上电存在明显 DC 阶跃（实测 `17150`），未加高通时起始约 1 秒样本顶满 `32768`，已通过一阶高通滤波消除。
12. `i2s_channel_disable` 会停掉 MCLK，导致 ES8388 状态机重启易失败；当前保持 I2S 全程开启，录音仅切换 `ADCPOWER`。
13. 板载 MIC 灵敏度偏低，PGA 拉满 +33dB 后仍需软件增益才可达到 `-20dBFS`。
14. 软件增益设为 `8` 时说话段出现多处 `32768` 削波导致识别率下降，调整为 `5` 后峰值正常。

**协议与网关**

15. `esp_websocket_client` 的 `op_code` 携带 FIN 位（二进制帧 `0x82`、文本帧 `0x81`），必须使用 `(op_code & 0x0F) == 0x02` 判定；直接比对 `0x02` 会丢弃全部下行音频帧，表现为文字正常但扬声器无声。
16. `audio_init()` 内使能了 RX 却未同步 `s_enabled`，导致 `audio_read_pcm()` 每帧返回 `-1`（录音 0 字节），且 `audio_selftest()` 二次 enable 失败提前返回不打印 `自测#N`；已修复为 init 内置位并使 `audio_enable()` 幂等。
17. `faster-whisper` 直接传入 WAV 路径会因 PyAV 13+ 移除 `av.open(..., metadata_errors="ignore")` 参数而崩溃；已改为 `wave` + `numpy` 直接读取 `float32` 数组送入模型，绕过 `av`。
18. Whisper 默认倾向输出繁体中文，必须传入 `initial_prompt="以下是普通话的句子，请使用简体中文输出。"`，否则会连带引导 Ollama 输出繁体。
19. `vad_filter=True` 会吞掉弱电平语音（实测 4.8 秒录音被裁掉 2.8 秒），按键触发的短录音应保持关闭 VAD。

</details>

## 已知限制

- **中文字库范围**：LVGL 内置 `SourceHanSansSC_16_CJK` 仅含 174 个码点（不含汉字），工程自带 `font_cjk16.c` 由 `lv_font_conv` 基于 macOS `Arial Unicode.ttf` 生成，覆盖 GB2312 全部 6763 汉字与 ASCII、中文标点（`0x2000–0x206F` / `0x3000–0x303F` / `0xFF00–0xFFEF`），共 7212 字符（占固件约 670KB）；GB2312 之外的生僻字与部分繁体将显示为空白。
- **麦克风底噪**：板载 MIC 灵敏度偏低，需满 PGA 叠加软件增益，安静环境下底噪约 `-32dBFS`。
- **模型精度与耗时权衡**：Whisper `small` 对低电平语音存在识别损失，可通过 `WHISPER_MODEL=medium` 换取更高精度（耗时约翻倍）。
- **TTS 平台绑定**：网关当前依赖 macOS `say`，迁移至 Linux / Windows 需替换为 Piper 或 `edge-tts`。
- **未实现 AEC**：录音与播放共用 I2S0，播报期间说话会被 MIC 拾取。
- **高通收敛窗口**：录音起始 0.5 秒内高通滤波器仍在收敛并伴随轻微饱和，ASR 建议从 0.3 秒后截取。
- **未逐项验证项**：ES8388 的 `0x35` / `0x37` / `0x39` 寄存器（关闭内部 DLL，仅对低采样率生效）未逐项验证；屏幕方向与颜色顺序继承自已验证的 `board.c`，未重新实测。

## 目录结构

```text
ESP32-S3-Voice-Terminal/
├── CMakeLists.txt
├── VERSION                   # 版本号
├── partitions.csv            # 16MB 分区表：app 6MB + spiffs 1MB
├── sdkconfig.defaults        # 默认构建配置
├── gw-ctl.sh                 # macOS launchd 网关托管脚本
├── main/
│   ├── CMakeLists.txt
│   ├── idf_component.yml     # ESP-IDF 组件依赖
│   ├── Kconfig.projbuild     # WiFi / 网关配置项
│   ├── app_main.c            # 启动入口、任务调度、按键轮询、录音自测
│   ├── board.c/.h            # XL9555 + SPI2 + ST7789 + LED
│   ├── wifi_mgr.c/.h         # STA 连接、NVS 凭据与扫描重连
│   ├── ws_client.c/.h        # WebSocket 客户端 + 下行 JSON 分发 + 二进制上行
│   ├── usb_link.c/.h         # USB Serial/JTAG 备用控制链路
│   ├── ui.c/.h               # LVGL 9 界面与线程锁
│   ├── es8388.c/.h           # ES8388 寄存器驱动（I2C 0x10）
│   ├── audio.c/.h            # I2S0 录音播放、高通滤波与增益
│   ├── protocol.h            # 端云协议定义
│   └── font_cjk16.c          # GB2312 点阵字体（生成产物）
└── gateway/
    ├── gateway.py            # FastAPI WebSocket + /say + /ask + /tts + 录音落盘
    ├── serial_link.py        # USB 串口自动发现与控制转发
    ├── console.html          # 单文件 Web 控制台
    ├── talk.py               # 命令行测试脚本
    ├── requirements.txt      # Python 依赖
    └── recordings/           # 上行录音 wav（运行生成）
```
