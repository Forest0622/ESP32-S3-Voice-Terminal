# ESP32-S3 语音终端

ESP32-S3 承担音频采集、播放与界面显示，语音识别、大模型推理与语音合成都由 macOS 侧网关完成。按住 KEY0 说话，松开后走完「录音上行 → Whisper 识别 → Ollama 回复 → TTS 下发播放」全链路。

硬件为 **正点原子 ATK-DNESP32S3 V1.3**（ESP32-S3 N16R8：16MB Flash + 8MB Octal PSRAM，2.4" 320×240 ST7789V2，ES8388 Codec）。

![gateway](https://img.shields.io/badge/gateway-macOS%20%2B%20Python%203.12-lightgrey)
![firmware](https://img.shields.io/badge/firmware-ESP--IDF%205.5-red)
![board](https://img.shields.io/badge/board-ATK--DNESP32S3%20V1.3-orange)

## 架构

```
┌──────────── ESP32-S3 ────────────┐        ┌──────── Mac ────────────────┐
│ ST7789 320×240 + LVGL 9          │        │ FastAPI + WebSocket         │
│ XL9555 按键 KEY0-KEY3            │◄──────►│ /say  文本直推              │
│ ES8388 Codec + I2S0 收发         │  WS    │ /ask  Ollama 流式           │
│ （音频出口走 esp_codec_dev）      │        │ /tts  纯语音广播（调试）     │
│ WiFi STA                         │        │ faster-whisper  ASR         │
│ WebSocket 客户端（自动重连）      │        │ macOS say      TTS          │
└──────────────────────────────────┘        └─────────────────────────────┘
```

端侧只做 I/O 与显示，网关负责全部推理。协议为 WebSocket：JSON 文本帧承载控制指令，二进制帧承载 PCM。

## 能力

| 模块 | 状态 |
| --- | --- |
| 板级初始化（XL9555 → SPI2 → ST7789 → 背光） | 完成 |
| LVGL 9 界面：顶栏状态 + 对话区 + 底栏 | 完成 |
| 中文显示 | 自生成 GB2312 点阵字体 `font_cjk16.c`，4bpp 16px |
| WiFi STA 连接与重连 | 完成 |
| WebSocket 连接、行帧重组、断线自动重连 | 完成 |
| KEY0 说话 / KEY1 打断 / KEY2 清屏 / KEY3 测试消息 | 完成 |
| 录音上行 | 完成 |
| ASR + Ollama + TTS 闭环、音频下行回播 | 完成 |
| 浏览器控制台（状态、配网、模型、音量、人设、日志） | 完成 |
| USB 控制链路（换网后仍可配网） | 完成 |
| launchd 托管网关 | 完成 |
| AEC 回声消除、流式识别、唤醒词 | 未实现 |

## 快速开始

### 1. 编译烧录固件

```bash
cd ESP32-S3-Voice-Terminal
export IDF_PYTHON_ENV_PATH=<IDF Python 环境路径>
. <ESP-IDF 路径>/export.sh

idf.py menuconfig          # Voice Terminal → 填 WiFi SSID / 密码 / 网关地址
idf.py build
idf.py -p /dev/cu.usbmodem21301 flash monitor
```

`menuconfig` 中的三项配置：

| 配置 | 示例 |
| --- | --- |
| `VOICE_WIFI_SSID` | 2.4GHz WiFi 名称 |
| `VOICE_WIFI_PASSWORD` | 密码（开放网络留空） |
| `VOICE_SERVER_URL` | `ws://192.168.1.100:8890/ws`（电脑局域网 IP） |

串口设备号以实际枚举为准，ESP32-S3 重新插拔后可能变化。

### 2. 启动网关

```bash
cd gateway
python3.12 -m venv .venv          # ctranslate2 暂未提供 3.14 wheel
./.venv/bin/pip install -r requirements.txt faster-whisper
./.venv/bin/uvicorn gateway:app --host 0.0.0.0 --port 8890
```

首次启动自动下载 Whisper 模型（`small` 约 460MB，缓存至 `~/.cache/huggingface`）。

### 3. launchd 托管

手动 `nohup` 启动的进程在机器重启后丢失，8890 端口随之失效。`launchd` 托管解决该问题：

```bash
./gw-ctl.sh start      # 加载并启动
./gw-ctl.sh status     # launchd / 端口 / 设备三段状态
./gw-ctl.sh restart
./gw-ctl.sh stop       # 真正停止（烧录前必须执行）
./gw-ctl.sh logs
```

配置文件：`~/Library/LaunchAgents/com.xiaoyi.esp32voice.gateway.plist`

| 键 | 值 | 作用 |
| --- | --- | --- |
| `RunAtLoad` | `true` | 登录即启动 |
| `KeepAlive.SuccessfulExit` | `false` | 崩溃或被终止时自动拉起，正常退出不拉起 |
| `ThrottleInterval` | `10` | 拉起间隔，避免崩溃循环占用 CPU |
| `StandardOutPath` | `~/Library/Logs/esp32-voice-gateway.log` | 统一日志路径 |

烧录固件前必须执行 `./gw-ctl.sh stop`：`KeepAlive` 会把网关重新拉起，而网关的 `serial_link` 占用 USB 串口，导致烧录失败。`stop` 使用 `launchctl bootout`，同时取消自动重启。

实测：`kill -9` 终止进程后 18 秒内自动拉起，设备 WebSocket 重连并恢复 `online`。

默认模型 `qwen2.5:7b-instruct-q4_K_M`（M1 Pro 热态 0.58 秒 / 8 token，首帧 0.29 秒），可用环境变量覆盖：

```bash
OLLAMA_MODEL=<模型名> ./gw-ctl.sh restart
```

`gw-ctl.sh` 的 `ProgramArguments` 写死在 plist 中，修改启动参数需编辑 plist，或先 `stop` 再手动启动。

推理模型不适用：`qwen3:4b` 与 `deepseek-r1:8b` 实测会把思考链作为正文输出（该 Ollama 版本下 `think:false` 与 `/no_think` 均无效），首句变为「嗯，用户让我……」，首字延迟超过 18 秒。

### 4. 控制台

浏览器打开 `http://127.0.0.1:8890/`。使用本机地址而非网卡 IP：Mac 切换网络后网卡 IP 变化，旧地址失效，`127.0.0.1` 始终有效。

单文件 HTML，不依赖前端库。

| 功能 | 说明 |
| --- | --- |
| 设备状态 | 在线数、USB 通道状态、IP、当前 SSID、RSSI、固件版本、设备运行时长（由设备 `hello` 上报） |
| WiFi 切换 | 扫描周边热点（同 SSID 多 AP 合并保留最强信号），选择后填密码切换 |
| 模型 | 列出本机 Ollama 已安装模型，一键切换，切换前校验模型存在 |
| 对话 | 文本直接走 Ollama + TTS，设备播报，显示生成耗时与语音时长 |
| 试听 | 下发任意文本的 TTS，不经过 ASR / LLM |
| 音量 / 语速 | 音量写 ES8388 模拟输出寄存器（0~33），语速改 `say -r` |
| 音色 | 切换 macOS 中文音色（婷婷 / 美佳 / 善怡），下一次播报生效 |
| 人设 | 在线编辑 system prompt，对下一次对话生效 |
| 对话记录 | 按键对话与控制台对话统一入历史，含耗时 |
| 网关日志 | 内存环形缓冲 400 行，页面实时刷新 |

WiFi 凭据写入设备 NVS：`wifi_mgr` 优先读 NVS，缺失时回退到 `menuconfig` 的编译期默认值，换网无需重新烧录。

配置切换失败会回滚：新配置 20 秒内连接失败时自动恢复旧凭据并重连，设备不会失联。

切换过程必然断连：更换网络会断开现有 WebSocket，设备重连后重新发送 `hello`，控制台轮询 2 秒内显示新 IP。

## 语音链路

### 录音上行

按住 KEY0 → ES8388 ADC 上电 → I2S0 每 0.1 秒读取 1600 个采样 → 经 WebSocket 二进制帧推送网关 → 网关按 `listen.start` / `listen.stop` 落盘为 wav。

| 模块 | 实现 |
| --- | --- |
| ES8388 驱动 | `main/es8388.c`，I2C 7 位地址 `0x10`，32 条初始化序列取自 esp_codec_dev 1.6.2 |
| I2S0 接收 | `main/audio.c`，16kHz / 16bit / stereo，MCLK=3 BCLK=46 LRCK=9 DIN=14 |
| 通道处理 | 只取左声道。实测左右近似反相（`L-R` 能量大于 `L+R`），求平均会抵消语音。 |
| DC 去除 | 一阶高通 `HP_ALPHA = 0.96`，截止约 100Hz |
| 增益 | MIC PGA `0xBB`（+33dB，已拉满）+ 软件 `PCM_GAIN` 5（+14dB）+ 限幅 |
| 上行帧 | 1600 采样 = 3200 字节 / 0.1 秒，约 256 kbps |
| 落盘 | `gateway/recordings/rec_YYYYmmdd_HHMMSS.wav`（16kHz / 16bit / 单声道） |

实测（说话 4.8 秒）：

| 指标 | 值 |
| --- | --- |
| 录音时长 | 4.80 秒（实际按住 4.81 秒） |
| 说话段 RMS | 4000–8500（-18 ~ -12 dBFS） |
| 整段 RMS | 3119（-20.4 dBFS） |
| 近削波样本 | 132 / 76800（0.17%） |
| 启动自测稳态 | RMS 600–900 |

### 识别、推理与合成

按住 KEY0 → 上行录音 → 松开 → 网关落盘 wav → faster-whisper 识别 → Ollama 流式回复（屏幕同步刷字）→ macOS `say` 合成 16kHz 单声道 → 每帧 1600 字节二进制下发 → 设备 I2S TX 播放。

| 环节 | 实现 | 实测 |
| --- | --- | --- |
| ASR | faster-whisper `small`，CPU int8 | 5.8 秒音频 0.95 秒出结果，已知文本逐字正确 |
| 识别语言 | `language="zh"` + `initial_prompt` 强制简体 | 不传 prompt 会输出繁体 |
| VAD | 关闭 | 开启会吞掉 2.8 秒弱电平语音 |
| LLM | Ollama `qwen2.5:7b-instruct-q4_K_M` | system prompt 限制 60 字、简体、口语化 |
| TTS | macOS `say -o x.wav --data-format=LEI16@16000` | 输出 1ch / 16kHz / Int16，与设备格式一致 |
| 下发帧 | 1600 字节 = 800 采样 = 0.05 秒 | 小于设备端 `RX_MAX` 2048 |
| 播放 | I2S0 TX，单声道复制为 L/R 交织写入 | 与录音 RX 共用同一控制器时钟 |

端到端实测：5.69 秒输入 → 识别逐字正确 → 回复 24 字 → 下发 187,480 字节 / 5.86 秒音频。

## 双控制链路

| 通道 | 承担 | 前提 |
| --- | --- | --- |
| WiFi（WebSocket） | 主链路：对话文本、录音上行、TTS 音频下行 | Mac 与设备处于同一网段 |
| USB 串口 | 备用控制链路：配网、扫描、音量、文字播报、状态上报 | 插入数据线即可，不受网段限制 |

Mac 连接手机热点、设备仍记录旧 WiFi 时，两者分处不同网段，WiFi 链路失效，USB 链路仍可用，这是「换网后仍可配网」的实现基础。

使用流程：

1. 插入数据线，浏览器打开 `http://127.0.0.1:8890/`
2. 「设备状态」的 USB 一行显示 `已连接 /dev/cu.usbmodem*` 即通
3. 「WiFi 切换」→ 扫描周边 → 选择网络 → 填密码 → 切换
4. 设备连入新网络后自动重连 WiFi 链路，音频功能恢复

实现要点：

- 固件 `usb_link.c` 装载 `usb_serial_jtag` driver（console 走 UART0，USB 口空闲），按行读取 `@@` 前缀的 JSON，交给 `ws_handle_json()`，与 WiFi 通道共用同一套指令分发
- 网关 `serial_link.py` 自动发现 `/dev/cu.usbmodem*`（ESP32-S3 重新枚举后端口号会变化，如 `21401` → `21301`，此处做通配匹配），读到的 JSON 进入 `handle_upstream()`，`broadcast()` 同步写一份到串口
- PCM 音频不走 USB：串口传输二进制需要额外分包协议，收益低于成本；WiFi 恢复后音频自动可用

## WiFi 扫描

`WIFI_EVENT_STA_DISCONNECTED` 中无条件调用 `esp_wifi_connect()` 会形成「断开 → 重连」循环，STA 始终停留在 connecting，`esp_wifi_scan_start` 每次返回 `ESP_ERR_WIFI_STATE`（12294）。当前实现：

1. 扫描前将 `s_scanning` 置 true，禁止自动重连
2. `esp_wifi_disconnect()` 后等待 500ms，使状态机落停
3. 显式设置 `scan_time.active.min=200 / max=400`
4. `esp_wifi_scan_start(&sc, true)` 阻塞扫描全信道，失败重试 3 次
5. 各出口清理闸门并 `esp_wifi_connect()` 恢复连接
6. `wifi_mgr_set_credentials` 开头强制 `s_scanning = false`

实测：扫到 7~10 个 AP，耗时 4.3~4.8 秒；扫描期间 WiFi 链路短暂断开，完成后自动连回。

### 扫描为何必须短暂断开

ESP32 为单射频单天线，同一时刻只能停留在一个信道。2.4GHz 共 13 个信道，扫描必须逐个切换，离开当前信道即无法接收该 AP 的信号，属于物理限制。

实测三种做法：

| 做法 | 连接状态 | 扫描结果 | 耗时 |
| --- | --- | --- | --- |
| 保持 connected 直接 `esp_wifi_scan_start` | 全程在线，WebSocket 不断 | 0 个 AP（包含自身连接的网络） | 2.4 秒 |
| 保持 connected 并加大 `scan_time` 到 400~800ms | 全程在线 | 0 个，驱动忽略该参数返回 | 2.6 秒 |
| 先 `disconnect` + 200ms 再扫描 | 断开 4~5 秒 | 7~10 个 AP，数据有效 | 4.3~4.8 秒 |

结论：`esp_wifi_scan_start` 在 connected 状态下返回 `ESP_OK` 但结果为空，原因是驱动未发送 probe request，射频被连接占用。ESP-IDF 文档中的 "scan while connected" 指连接不会因扫描断开，不代表能扫到结果。

扫描按钮不可用时可手填 SSID 与密码，不依赖扫描结果。

## 网络恢复顺序

1. Mac 换网后 IP 变化，控制台固定使用 `http://127.0.0.1:8890/`
2. 设备 NVS 凭据优先于编译期默认值，若记录的是已关闭热点，RSSI 会持续为 0
3. 控制台切换不生效时，用 `idf.py erase-flash` 清空 NVS，使固件回落到 `CONFIG_VOICE_WIFI_SSID`
4. 擦除后必须重新烧录固件

### 出厂零配置恢复

固件已烧录、NVS 为空、编译期凭据也为空时，设备没有任何 WiFi 配置，仍可通过一根 USB 线完成全部配置。

早期实现存在死锁：`wifi_mgr_start` 在 SSID 为空时提前 `return`，`esp_wifi_set_mode` / `esp_wifi_start` 未执行，扫描返回 `ESP_ERR_INVALID_STATE`，`wifi.set` 也无 STA 栈可落地，结果是无网络时无法配网。修复方式：

| 位置 | 改动 |
| --- | --- |
| `wifi_mgr_start` | SSID 为空时不再 return，先启动 STA 栈，仅跳过 `apply_sta` |
| `on_wifi_event` | 增加 `has_ssid` 判断，空 SSID 不反复调用 `esp_wifi_connect` |
| 网关地址 | 新增 NVS key `srv`，`wifi.set` 可携带 `server` 字段一同下发 |
| `ws_client_start` | 改用 `wifi_mgr_server()`，空 URI 时明确跳过 |
| 网关 `api_wifi` | 自动附带 `ws://<lan_ip>:8890/ws` |
| 网关 `_lan_ip` | 读取 `ipconfig getifaddr en0`，排除 `198.18.x.x`（Clash / VPN 的 TUN 段） |

操作步骤：

1. 插入数据线，浏览器打开 `http://127.0.0.1:8890/`
2. 「设备状态」显示 USB 已连接，`IP` 为 `0.0.0.0`、`SSID` 为空
3. 「WiFi 切换」扫描周边（未联网时同样可扫，实测 9 个 AP），或手填 SSID
4. 填密码后切换，网关地址随配网一同下发
5. 设备连入后 WebSocket 自动恢复，音频可用

实测（出厂零配置）：USB 下发后 3.7 秒获取 IP，WebSocket 自动连上，播报 4.26 秒、扫描 10 个 AP、音量 30 均正常。

## 协议

定义见 `main/protocol.h`。文本帧为 UTF-8 JSON，音频帧为二进制。

- 上行文本：`hello`（含 `fw` / `chip` / `ip` / `rssi` / `ssid` / `uptime`）、`key`、`listen.start`、`listen.stop`、`abort`、`text`、`wifi.list`、`wifi.result`
- 上行二进制：录音 PCM（16bit 单声道裸数据），仅在 `listen.start` 与 `listen.stop` 之间发送
- 下行文本：`say`（`final=false` 表示流式覆盖最后一条）、`state`、`clear`、`wifi.scan`、`wifi.set`（`ssid` + `password`）、`volume.set`（`value` 0~33）
- 下行二进制：TTS PCM（16bit 单声道裸数据），设备端拼帧后送入 I2S TX 播放

## 引脚

来源：《DNESP32S3 硬件参考手册》表 1.2.2.1，与本板 V1.3 `board.h` 交叉核对一致。

| 用途 | GPIO |
| --- | --- |
| LCD MOSI / SCLK / MISO / CS / DC | 11 / 12 / 13 / 21 / 40 |
| I2C0 SDA / SCL（XL9555 + ES8388） | 41 / 42 |
| 板载 LED | 1 |
| I2S MCLK / BCLK / LRCK / 数据出 / 数据入 | 3 / 46 / 9 / 10 / 14 |

禁用：GPIO33–37（Octal PSRAM）、0（BOOT）、19/20（USB）、43/44（UART0）。

## 实现要点

以下为联调中确认的行为，修改相关代码前可先核对。

**ES8388 与输出链路**

1. `esp_codec_dev` 的 `audio_codec_i2c_cfg_t.addr` 内部执行 `(addr >> 1)`，需传 8 位地址 `0x20`；自有 `es8388_write_reg()` 走新版 API，需传 7 位 `0x10`，两套约定不可混用。
2. `DACCONTROL3 = 0x04` 为静音，需在 `DACPOWER = 0x3C` 之后补写 `0x00`。缺失该步骤时 I2S 写入正常、串口有播放日志、DAC 电源已开，但扬声器全程无输出。
3. 驱动 `es8388_open()` 将 `LOUT2/ROUT2`（0x30/0x31）写为 `0`（-30dB），需在 open 后用 `es8388_write_reg()` 将 `0x2E~0x31` 全部写 `30`（0dB）。
4. `esp_codec_dev_set_out_vol()` 只修改数字音量（`DACCONTROL4/5`），不触及模拟输出寄存器。
5. `esp_codec_dev_write_reg()` 对 ES8388 为空操作：`codec_if->set_reg` 未实现，返回 `NOT_SUPPORT`，写入被静默丢弃。
6. 功放 MD8002A 的 `SHUTDOWN` 由 XL9555 控制，实际为 **P02、低电平使能**（`s_exio_out = 0xFFFB`），不是 P11。该处曾按原理图误判，导致寄存器全部正确、I2S 写入成功但扬声器持续关断。
7. 新旧 I2C 驱动不能混用：IDF ≥ 5.3 且未启用 `CODEC_I2C_BACKWARD_COMPATIBLE` 时，`esp_codec_dev` 走新版 `i2c_master` 总线；`board.c` 若仍使用旧版 `i2c_driver_install` 占用同一端口，启动阶段会在 `check_i2c_driver_conflict` 处 `abort()`。
8. `es8388_open()` 会将 `ADCCONTROL3` 写为 `0x02`（DSR=1，跨声道差分）。本板载 MIC 左右同源，差分会抵消语音，需在初始化末尾补 `es8388_write_reg(0x0B, 0x00)` 恢复单端输入。

**录音输入链路**

9. ES8388 输出左右两个 slot，I2S 配置为 `I2S_SLOT_MODE_MONO` 时 `i2s_channel_read` 仍按 4 字节/帧返回，但驱动按 2 字节/帧计算，导致样本数翻倍、时长虚报 2 倍，必须使用 STEREO 读取。
10. 板载 MIC 为差分双输入，左右两路取自差分对两端，`(L+R)/2` 会抵消语音，只保留 DC 阶跃；应只取左声道或使用 `L-R`。
11. 上电存在 DC 阶跃（实测 17150），未加高通时起始样本顶满 32768 并持续约 1 秒，已用一阶高通过滤。
12. `i2s_channel_disable` 会停止 MCLK，ES8388 状态机重启容易失败；当前 I2S 全程开启，录音只切换 `ADCPOWER`。
13. 板载 MIC 灵敏度偏低，PGA 拉满 +33dB 后仍需软件增益才能达到 -20dBFS。
14. 软件增益设为 8 时说话段出现多个 32768 峰值，削波反而降低识别率，降至 5 后峰值正常。

**协议与网关**

15. `esp_websocket_client` 的 `op_code` 携带 FIN 位：二进制帧为 `0x82`、文本帧为 `0x81`，判断需使用 `(op_code & 0x0F) == 0x02`。直接比较 `0x02` 会丢弃全部下行音频帧，表现为文字回复正常、扬声器无声。
16. `audio_init()` 内 enable 了 RX 但未同步 `s_enabled`，`audio_read_pcm()` 入口检查该标志后每帧返回 -1，录音全程 0 字节；同时 `audio_selftest()` 二次 enable 会失败并提前返回，串口不打印 `自测#N`，容易误判为芯片未工作。修复为 init 内置位并将 `audio_enable()` 改为幂等。
17. faster-whisper 传入 wav 路径会崩溃：内部调用 `av.open(..., metadata_errors="ignore")`，PyAV 13+ 已移除该参数。改为 `wave` + `numpy` 读取为 float32 数组直接送入模型，不经过 av。
18. Whisper 默认输出繁体，需传 `initial_prompt="以下是普通话的句子，请使用简体中文输出。"`，否则会连带 Ollama 输出繁体。
19. `vad_filter=True` 会吞掉弱电平语音：4.8 秒录音中 2.8 秒被判为静音。按键录制的短音频应关闭 VAD。

## 已知限制

- 内置 LVGL `SourceHanSansSC_16_CJK` 字体不含汉字（实测覆盖 174 个码点：ASCII、日文假名与标点），因此工程自带 `font_cjk16.c`：由 `lv_font_conv` 以 macOS `Arial Unicode.ttf` 生成，覆盖 GB2312 全部 6763 汉字及 ASCII、中文标点（`0x2000-0x206F` / `0x3000-0x303F` / `0xFF00-0xFFEF`），合计 7212 字符，占固件约 670KB。
- 字体仅覆盖 GB2312 与上述标点区段，GB2312 之外的汉字（生僻字、部分繁体）显示为空白。
- 板载 MIC 灵敏度偏低，需要 PGA 拉满叠加软件增益；安静环境底噪约 -32dBFS。
- Whisper `small` 对低电平录音仍有识别损失，可用 `WHISPER_MODEL=medium` 换更大模型（耗时约增加一倍）。
- 网关 TTS 依赖 macOS `say`，迁移到其他平台需替换为 Piper 或 edge-tts。
- 录音与播放共用 I2S0，说话时若扬声器仍在输出会被 MIC 拾取，当前未实现 AEC。
- 录音开头 0.5 秒内高通滤波器仍在收敛，存在轻微饱和，ASR 取用建议从 0.3 秒后开始。
- ES8388 的 `0x35` / `0x37` / `0x39` 寄存器用于关闭内部 DLL，仅对低采样率生效，未逐项验证。
- 屏幕方向与颜色顺序继承自已验证的 `board.c`，未重新实测。

## 目录

```
ESP32-S3-Voice-Terminal/
├── CMakeLists.txt
├── partitions.csv            # 16MB：app 6MB + spiffs 1MB
├── sdkconfig.defaults
├── main/
│   ├── app_main.c            # 启动、任务、按键轮询、录音自测
│   ├── board.c/.h            # XL9555 + SPI2 + ST7789 + LED
│   ├── wifi_mgr.c/.h         # STA 连接与重连
│   ├── ws_client.c/.h        # WebSocket + 下行 JSON 分发 + 二进制上行
│   ├── ui.c/.h               # LVGL 界面与线程锁
│   ├── es8388.c/.h           # ES8388 寄存器驱动（I2C 0x10）
│   ├── audio.c/.h            # I2S0 录音、高通、增益
│   ├── protocol.h            # 协议定义
│   ├── font_cjk16.c          # GB2312 点阵字体（生成产物）
│   └── Kconfig.projbuild     # WiFi / 网关配置项
└── gateway/
    ├── gateway.py            # WebSocket + /say + /ask + 录音落盘
    ├── talk.py               # 命令行测试
    ├── requirements.txt
    └── recordings/           # 上行录音 wav
```
