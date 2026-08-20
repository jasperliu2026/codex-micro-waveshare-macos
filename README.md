# Codex Micro for Waveshare ESP32-S3-Touch-AMOLED-1.75C (Windows / macOS)

**English** | [简体中文](README.zh-CN.md)

Turn a **Waveshare ESP32-S3-Touch-AMOLED-1.75C** (466×466 AMOLED dev board)
into a wireless **Codex Micro**-compatible controller and Codex usage dashboard
on **Windows or macOS**. This is a community port of
[codex-micro-stopwatch](https://github.com/digitsisyph/codex-micro-stopwatch)
(M5Stack StopWatch C152) — the first Waveshare/Windows port of the project.

> Third-party, unofficial. Not affiliated with OpenAI, Work Louder, M5Stack,
> or Waveshare.

![Native 466 x 466 dashboard preview](artifacts/dashboard-preview-v2-round.png)

## Features

- Six touch Agent keys show Codex chat status (idle / thinking / complete /
  needs input / error) and switch to the selected Codex chat.
- Shows Codex allowance remaining and the reset countdown.
- Shows battery, charging/Dock state, and whether Codex, BLE, and quota sync
  are actually healthy.
- Turns a completed Agent green and plays a soft completion chime.
- **macOS:** press PWR once to hold Voice (`ACT10`) and show `LISTENING`; press
  it again to release Voice and hide the indicator.
- **macOS:** short-press BOOT to create a branch (`ACT09`); long-press BOOT
  sends `Command+Z` to undo the latest composer edit.
- **Windows:** hold BOOT for Push to talk (`ACT10`); short-press PWR for Voice
  Chat (`ACT09`).
- **Center dial** = Send (`ACT12`).
- Maps full-screen up / right / down / left swipes to the four configurable
  Codex Micro analog-stick directions.
- Suppresses repeated ghost touches from the CST9217 panel.
- Provides BLE-aware dimming/desk sleep and PWR long-press power-off.

The control surface uses the Codex Micro-compatible BLE HID channel. Quota data
travels separately from a local Windows companion over a project-owned BLE GATT
service. The watch never stores an OpenAI token.

## Important limitations

- The six Agent keys follow **Codex chats only**. ChatGPT Chat, Work, and
  non-Codex project conversations are not exposed by the native Codex Micro
  assignment picker.
- The watch sends controls and receives status over Bluetooth, but it does not
  send microphone audio over Bluetooth. macOS voice input uses the microphone
  currently selected on the Mac (for example, AirPods or a USB microphone).
- The included quota companion is for Windows. macOS controls and Agent status
  work without it, but this repository does not include a macOS quota companion.
- The Waveshare 1.75C has no vibration motor, so haptic feedback is unavailable.

## Requirements

- **Waveshare ESP32-S3-Touch-AMOLED-1.75C** (1.75" 466×466 AMOLED, CST9217
  touch on GPIO14/15, AXP2101 PMIC, ES8311 codec, PWR/BOOT side buttons).
- A Windows 10/11 PC or Mac with Bluetooth. On Windows, upgrading the Intel
  Bluetooth driver to 24.x is strongly recommended (older drivers drop connections).
- ChatGPT Desktop with Codex Micro support and an existing signed-in Codex
  session.
- A data-capable USB-C cable for the first flash. Normal use is wireless.

## Recommended installation: let Codex do it

This is the primary installation path. Open this repository's folder in the
Codex desktop app and paste the prompt below — Codex reads
[README.md](README.md) and [AGENTS.md](AGENTS.md), builds the firmware, flashes
it, and verifies the board.

### 1. Open the repository locally

Download this repository as a ZIP or clone it, then open its folder in the
Codex desktop app on the Windows PC or Mac that will pair with the watch.

### 2. Connect the watch

Connect the Waveshare 1.75C with a data-capable USB-C cable. Do not guess the
Windows COM port or macOS `/dev/cu.*` device if other boards are connected.

### 3. Paste this into Codex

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

The repository's [AGENTS.md](AGENTS.md) gives Codex durable installation and
privacy boundaries, so the prompt can stay readable. Claude Code and other
local coding agents can follow the same instructions.

### 4. Finish the visible operating-system steps

Codex will handle the terminal work, but you may still need to:

1. Approve installation of a missing build tool.
2. Confirm the exact COM or `/dev/cu.*` port immediately before flashing.
3. Pair **Codex Micro** in the operating system's Bluetooth settings.
4. On Windows, run `companion-win\setup_win_companion.ps1` in your own
   PowerShell if you want quota sync (it needs your Codex login).
5. Configure the actions in **ChatGPT Desktop > Settings > Codex Micro**.

## Manual build and flash

The Codex-assisted flow is recommended. You can also build manually with
[PlatformIO Core](https://docs.platformio.org/en/latest/core/index.html):

```sh
pio run -e m5stack-stopwatch
pio run -e m5stack-stopwatch -t upload --upload-port COM5
```

For macOS, use the dedicated environment and replace `<exact-port>` with the
serial device confirmed immediately before flashing:

```sh
pio run -e m5stack-stopwatch-macos
pio run -e m5stack-stopwatch-macos -t upload --upload-port <exact-port>
```

Or use the one-click script (finds esptool automatically, no PlatformIO
needed):

```powershell
powershell -ExecutionPolicy Bypass -File flash_codex.ps1 -Port COM5
```

A successful boot prints:

```text
CODEX_MICRO_STOPWATCH_READY
```

Verify that marker against the same resolved port:

```sh
python scripts/serial_probe_win.py COM5 --seconds 30 --expect CODEX_MICRO_STOPWATCH_READY
# macOS example:
python scripts/serial_probe_win.py /dev/cu.usbmodemXXXX --seconds 30 --expect CODEX_MICRO_STOPWATCH_READY
```

## Controls

| Watch input | macOS build | Windows build |
| --- | --- | --- |
| First short PWR press | Hold Voice `ACT10`; show `LISTENING` | Click Voice Chat `ACT09` |
| Second short PWR press | Release `ACT10`; hide `LISTENING` | Click `ACT09` again |
| Short BOOT press | Click Branch `ACT09` | — |
| Hold BOOT | Undo latest composer edit (`Command+Z`) | Hold Push to talk `ACT10` |
| Tap center quota dial | Send `ACT12` | Send `ACT12` |
| Swipe up / right / down / left | User configurable | User configurable |
| Hold PWR | Power off | Power off |

### macOS voice correction workflow

1. Press PWR once and speak while `LISTENING` is visible.
2. Press PWR again and wait for the transcript to appear in the composer.
3. If the whole dictated insertion is wrong, keep the ChatGPT composer focused,
   hold BOOT for about one second, and release it. The watch sends `Command+Z`.
4. Press PWR again to dictate a replacement.

`Command+Z` is sent to the currently focused Mac application. Do not long-press
BOOT while another application is focused. After installing a firmware version
that adds or changes the keyboard report, forget `Codex Micro` in macOS Bluetooth
settings and pair it again once.

## Quota companion and privacy

The Codex Micro HID interface does not include account rate limits. The Windows
companion (`companion-win/`) reads your local Codex `auth.json` access token
(`CODEX_HOME`, or `~/.codex`) and calls the usage endpoint directly, then sends
only this small snapshot to the explicitly bound watch:

- remaining percentage;
- reset countdown;

It does not send an API key, access token, account identifier, prompt, task
text, or audio to the watch. Local paths, tokens, and logs must never be
committed. See [docs/PORTING_WAVESHARE.md](docs/PORTING_WAVESHARE.md) for the
port details.

## Differences vs the upstream C152

| Item | Upstream C152 | This port (Waveshare 1.75C) |
| --- | --- | --- |
| Side keys | Left/right physical buttons | OS-specific BOOT/PWR actions |
| Touch | 465×465 full resolution | CST9217 0~232 mirrored coords; firmware mirrors + scales |
| Power | M5PM1 | AXP2101 (I2C on GPIO14/15) |
| Audio | M5PM1 driven | ES8311 completion chime; host microphone for dictation |
| BLE host | macOS (HOGP) | macOS encrypted HOGP / Windows hidbthle |
| Quota sync | Swift companion | Windows Python (bleak) companion included |

## Troubleshooting

### One tap pops the ChatGPT window several times / agent keeps flashing

The CST9217 can emit several press/release cycles for one physical tap. The
firmware applies a 600ms spot-lockout after each commit: trailing cycles at the
same spot are swallowed, while a press at a different spot (another agent, the
center Send dial) is allowed through immediately.

### Center dial does nothing

The center dial is the Send key. If you just tapped an agent, the 600ms
spot-lockout may swallow the center tap (anti-ghosting); tap again after a
moment.

### Bluetooth keeps dropping

- Upgrade the Intel Bluetooth driver to 24.x.
- Forget the device and pair again.
- Make sure no second "Codex Micro" device is connected.

### Controls work, then stop after the watch reconnects

Windows does not always re-subscribe HID notifications on reconnect. Delete
the pairing and pair again — the firmware forces the local CCCD, and a fresh
pairing always restores input.

### BOOT long-press does not undo on macOS

- Wait until the voice transcript appears in the composer.
- Keep the ChatGPT composer focused before holding BOOT.
- Hold BOOT for about one second, then release it.
- If this is the first firmware with undo support, forget `Codex Micro` and
  pair it again so macOS reloads the keyboard report.

## License / acknowledgements

MIT License. Ported from
[digitsisyph/codex-micro-stopwatch](https://github.com/digitsisyph/codex-micro-stopwatch)
and [imliubo/codex-micro-4-core2](https://github.com/imliubo/codex-micro-4-core2);
attribution preserved in [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). Space
Mono font is under the SIL Open Font License 1.1.
