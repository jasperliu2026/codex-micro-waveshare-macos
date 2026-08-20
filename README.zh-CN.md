# Codex Micro for Waveshare ESP32-S3-Touch-AMOLED-1.75C（Windows / macOS）

[English](README.md) | **简体中文**

把 **Waveshare ESP32-S3-Touch-AMOLED-1.75C**（1.75 英寸 466×466 AMOLED 触摸屏开发板）
变成 ChatGPT Codex Micro 的无线控制台和用量仪表盘，支持 Windows 和 macOS。本项目是
[codex-micro-stopwatch](https://github.com/digitsisyph/codex-micro-stopwatch)
（M5Stack StopWatch C152）的第三方社区移植。

> 非官方移植,与 OpenAI / Work Louder / M5Stack / Waveshare 均无官方关系。

![466 x 466 原生仪表盘预览](artifacts/dashboard-preview-v2-round.png)

## 功能

- 6 个智能体圆点：实时状态（空闲/思考/完成/等待输入/错误），点击聚焦
- 中心圆盘 = **发送**，并显示 Codex 用量百分比与重置倒计时
- macOS：**PWR 短按一次开始语音，再按一次结束**，屏幕中央同步显示或隐藏 `LISTENING`
- macOS：**BOOT 短按** = 创建分支（`ACT09`），长按发送 `Command+Z` 撤销最近一次输入
- Windows：BOOT 保留按住对讲（`ACT10`），PWR 短按为语音聊天（`ACT09`）
- 四向滑动 = Codex Micro 模拟摇杆（上下左右）
- 电池、充电/Dock 状态、连接健康（CODEX LIVE / BLE ONLY / OFFLINE）
- 智能体完成时显示提示；Waveshare 1.75C 没有振动马达
- 桌面待机息屏；PWR 长按可关机

## 重要限制

- A1–A6 原生只能跟随 **Codex 对话**。普通 ChatGPT Chat、Work 以及项目中的非
  Codex 对话不会出现在 Codex Micro 的按键分配列表里。
- 蓝牙只传输控制信号和状态，不传输麦克风音频。macOS 语音输入使用 Mac 当前选择
  的麦克风，例如 AirPods 或 USB 麦克风。
- 仓库内附带的是 Windows 用量 companion。macOS 的控制和智能体状态不依赖它，
  但本仓库暂不包含 macOS 用量 companion。
- Waveshare 1.75C 没有振动马达，因此不能提供震动反馈。

## 硬件需求

- Waveshare ESP32-S3-Touch-AMOLED-1.75C
- Windows 10/11 或 macOS（支持蓝牙低功耗 BLE）
- ChatGPT 桌面端（支持 Codex Micro）并已登录
- USB-C 数据线（首次烧录和充电需要；日常控制可使用蓝牙）

## 推荐安装方式:让 Codex 来做

这是首选安装路径。把这个仓库的文件夹在 Codex 桌面端中打开,粘贴下面的提示词
——Codex 会读取 [README.md](README.md) 和 [AGENTS.md](AGENTS.md),自动完成
构建、烧录、验证。

### 1. 在本地打开仓库

下载 ZIP 或 clone 本仓库，然后在 Codex 桌面端中打开该文件夹。仓库放在将要
配对手表的 Windows 或 Mac 电脑上。

### 2. 连接手表

用数据线连接 Waveshare 1.75C。如果还插着其他开发板，不要猜测 Windows 的 COM
口或 macOS 的 `/dev/cu.*` 设备；烧录前必须重新确认准确串口。

### 3. 把这段粘贴给 Codex

```text
Install this project on my physical Waveshare ESP32-S3-Touch-AMOLED-1.75C.

Read AGENTS.md and README.md completely before acting. Work through the setup
autonomously, but follow these safety rules:

1. Start with read-only checks. Confirm the operating system, the Waveshare
   1.75C target, available build tools, and the exact newly connected port.
2. Explain any missing dependency before installing it. Never ask me for an
   OpenAI API key, login cookie, access token, or other credential.
3. Build `m5stack-stopwatch-macos` on macOS or `m5stack-stopwatch` on Windows
   (`-c platformio.win.ini` when applicable) before attempting an upload.
4. Immediately before flashing, report the exact COM or `/dev/cu.*` port and
   ask me to confirm that one destructive device action.
5. After flashing, verify the CODEX_MICRO_STOPWATCH_READY marker with
   `python scripts/serial_probe_win.py <the exact port> --seconds 30
   --expect CODEX_MICRO_STOPWATCH_READY`, then guide me through Bluetooth
   pairing ("Codex Micro").
6. If controls do nothing after pairing, forget the device and pair again so
   the host refreshes the HID report layout.
7. Configure the controls for the selected operating system and verify PWR,
   short/long BOOT, center Send, the four swipes, and Agent keys separately.
8. Quota sync is optional. If I approve, run
   `companion-win/setup_win_companion.ps1` in my own PowerShell and keep any
   generated paths, tokens, and logs out of Git.
9. Verify Agent colors, completion chime, and any enabled quota/reset update.
   Report anything not physically observed as unverified.
```

仓库里的 [AGENTS.md](AGENTS.md) 给了 Codex 持久化的安装与隐私边界,提示词可以
保持简短。Claude Code 等其他本地编码代理也可以照此执行。

### 4. 完成电脑上的可见步骤

Codex 会处理终端工作，但以下步骤仍需你手动确认：

1. 批准安装缺失的构建工具。
2. 烧录前确认准确的 COM 口或 `/dev/cu.*` 串口。
3. 在系统蓝牙设置中配对 **Codex Micro**。
4. Windows 如需用量同步，在**你自己的 PowerShell** 里运行
   `companion-win\setup_win_companion.ps1`(需要你的 Codex 登录态)。
5. 在 **ChatGPT 桌面端 > 设置 > Codex Micro** 里配置按键。

## 手动构建与烧录

推荐使用上面的 Codex 辅助流程。也可以手动用
[PlatformIO Core](https://docs.platformio.org/en/latest/core/index.html) 构建:

```sh
pio run -e m5stack-stopwatch
pio run -e m5stack-stopwatch -t upload --upload-port COM5
```

macOS 使用独立构建环境；把 `<准确串口>` 换成烧录前刚确认的设备：

```sh
pio run -e m5stack-stopwatch-macos
pio run -e m5stack-stopwatch-macos -t upload --upload-port <准确串口>
```

或使用一键烧录脚本(自动查找 esptool,无需 PlatformIO):

```powershell
powershell -ExecutionPolicy Bypass -File flash_codex.ps1 -Port COM5
```

启动成功会输出:

```text
CODEX_MICRO_STOPWATCH_READY
```

用同一串口验证该标记:

```sh
python scripts/serial_probe_win.py COM5 --seconds 30 --expect CODEX_MICRO_STOPWATCH_READY
# macOS 示例：
python scripts/serial_probe_win.py /dev/cu.usbmodemXXXX --seconds 30 --expect CODEX_MICRO_STOPWATCH_READY
```

## 按键说明

| 表上操作 | macOS 版本 | Windows 版本 |
| --- | --- | --- |
| 短按一次 PWR | 按住语音键 `ACT10`，显示 `LISTENING` | 点击语音聊天键 `ACT09` |
| 再短按一次 PWR | 松开 `ACT10`，隐藏 `LISTENING` | 再点击一次 `ACT09` |
| 短按 BOOT | 点击创建分支 `ACT09` | — |
| 按住 BOOT | 撤销最近一次输入（`Command+Z`） | 按住对讲 `ACT10` |
| 点中心圆盘 | 发送 `ACT12` | 发送 `ACT12` |
| 上/右/下/左滑动 | 自定义模拟摇杆方向 | 自定义模拟摇杆方向 |
| 长按 PWR | 关机 | 关机 |

### macOS 语音说错后的撤销流程

1. 短按一次 PWR，在屏幕显示 `LISTENING` 时说话。
2. 再短按一次 PWR，等待识别文字出现在输入框。
3. 如果整段语音都需要重说，保持 ChatGPT 输入框处于选中状态，按住 BOOT 约 1 秒
   后松开；设备会发送 `Command+Z`。
4. 再按 PWR 重新说一遍。

`Command+Z` 会发送给 Mac 当前正在使用的应用，所以不要在其他应用处于前台时长按
BOOT。首次刷入带键盘快捷键通道的固件后，需要在 macOS 蓝牙设置中忽略旧的
`Codex Micro`，再重新配对一次。

## 用量 companion 与隐私

Codex Micro HID 接口不含账户限额。Windows companion(`companion-win/`)读取本机
Codex 的 `auth.json` access token(`CODEX_HOME` 或 `~/.codex`),直接调用用量接口,
只把手表明确绑定的这两个数字经 BLE 写入手表:

- 剩余百分比;
- 重置倒计时;

它不会向手表发送 API key、access token、账户标识、提示词、任务文本或音频。
本地路径、令牌和日志绝不提交。移植细节见 [docs/PORTING_WAVESHARE.md](docs/PORTING_WAVESHARE.md)。

## 与上游 C152 的差异

| 项目 | 上游 C152 | 本移植(Waveshare 1.75C) |
| --- | --- | --- |
| 侧键 | 左右物理键 | BOOT/PWR 根据系统执行不同动作 |
| 触摸 | 465×465 全分辨率 | CST9217 0~232 镜像坐标,固件镜像+缩放 |
| 电源 | M5PM1 | AXP2101(GPIO14/15 I2C) |
| 音频 | M5PM1 驱动 | ES8311 播放完成提示音；听写使用电脑麦克风 |
| 蓝牙主机 | macOS（HOGP） | macOS 加密 HOGP / Windows hidbthle |
| 配额同步 | Swift companion | 仓库内附 Windows Python（bleak）companion |

## 常见问题

### 点一下智能体窗口弹好几次 / 智能体一直闪烁

CST9217 一次物理点击可能产生多个 press/release 周期。固件在每次提交后做
**600ms 同位置锁定**:同一点的重复周期被吞掉,点其他位置(另一个智能体、中心
发送)立即放行。

### 中心圆盘没反应

中心 = 发送键。若刚点过智能体,600ms 同位置锁定可能吞掉中心点击(防 ghost),
稍等片刻再点即可。

### 蓝牙一直断连

- 把 Intel 蓝牙驱动升级到 24.x
- 删除设备重新配对一次
- 确认没有第二个 "Codex Micro" 设备占用

### 配对后有反应,手表重连后失灵

Windows 重连时不一定重新订阅 HID 通知。删除配对重新配一次即可——固件已强制
本地 CCCD,新配对一定能恢复输入。

### macOS 长按 BOOT 没有撤销

- 先等待语音识别文字完整出现在输入框。
- 确保 ChatGPT 输入框仍处于选中状态。
- 按住 BOOT 约 1 秒再松开。
- 如果刚升级到支持撤销的固件，请忽略蓝牙中的 `Codex Micro` 并重新配对，让 macOS
  重新读取键盘报告。

## License / 致谢

MIT License。移植自 [digitsisyph/codex-micro-stopwatch](https://github.com/digitsisyph/codex-micro-stopwatch)
与 [imliubo/codex-micro-4-core2](https://github.com/imliubo/codex-micro-4-core2),
署名见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。Space Mono 字体遵循
SIL Open Font License 1.1。
