# 更新日志

## v1.6.0 — 2026-12-16

### 新增

- 网关对非本机访问加令牌校验，HTTP 走 `X-GW-Token` 头或 `?token=`，设备 WS 握手校验 `?token=`
- `/api/status` 增加 `token_required` 字段，控制台可直接看出鉴权是否启用
- 令牌首次启动自动生成到 `~/.config/esp32-voice/gw_token`（长度 32，权限 0600），也可用环境变量 `VOICE_GW_TOKEN` 覆盖

### 修复

- 扫描周边 WiFi 恒 30 秒超时无结果 → `esp_wifi_scan_start(&sc, true)` 阻塞模式在扫描被中断时永不返回，`WIFI_EVENT_SCAN_DONE` 在该状态下不投递，`xEventGroupWaitBits` 自带超时也不触发 → 改为非阻塞启动，每 200ms 轮询 `esp_wifi_scan_get_ap_num`，最多 60 次（12 秒）

### 变更

- 定位用的 `scan: …` 前缀 WARN 日志改为正式日志，避免日志被调试输出淹没
- 网关上仍监听 `0.0.0.0:8890`，但回环地址免令牌，其它来源一律先验令牌

### 安装包

- `esp32-s3-voice-terminal-v1.6.0.bin`，2,298,080 字节
- SHA-256 `e74161311eb3df6d4a14d062fad652cd452f8758f9eb84a7181cfa66ae689f1b`
- 单文件合并固件（bootloader + 分区表 + 应用），esptool `0x0` 烧录
- 出厂凭据置空，`strings` 检查 SSID / 旧网段 IP / 热点名计数为 0

### 说明

- 升级后设备 NVS 里若存的是不带令牌的旧网关地址，会连不上；用 `ap.set` 热点或 USB 控制台重新下发地址与令牌
- 扫描过程会短暂断开 STA（单射频硬限制），扫完自动重连
- 本项目不提供 Windows 客户端，控制台是浏览器页面，任何系统都能打开