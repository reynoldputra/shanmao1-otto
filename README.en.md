<p align="right"><a href="README.md">简体中文</a> | <b>English</b></p>

<h1 align="center">Shanmao 1 Otto Camera Edition</h1>

<p align="center">
  <b>Open-source AI desktop humanoid robot hardware from Shanmao Technology (闪猫科技)</b><br>
  It listens, speaks, sees and moves: a robot you can really take apart, reprogram and re-shell.
</p>

<p align="center">
  <b>This repository provides the complete voice firmware for this hardware.</b>
</p>

<p align="center">
  <img alt="MCU: ESP32-S3" src="https://img.shields.io/badge/MCU-ESP32--S3-1f6feb?style=flat-square">
  <img alt="ESP-IDF 6.0.1+" src="https://img.shields.io/badge/ESP--IDF-6.0.1%2B-black?style=flat-square">
  <img alt="6 servos" src="https://img.shields.io/badge/Servos-6-orange?style=flat-square">
  <img alt="Camera" src="https://img.shields.io/badge/Camera-OV2640%20%2F%20OV3660%20%2F%20GC2145-7c3aed?style=flat-square">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square">
</p>

<p align="center">
  <a href="#introduction"><b>Introduction</b></a> ·
  <a href="#open-hardware"><b>Hardware</b></a> ·
  <a href="#building"><b>Build and flash</b></a> ·
  <a href="#customizing-the-firmware"><b>Customize</b></a>
</p>

---

## Introduction

Shanmao 1 (闪猫1号) is an open-source AI desktop humanoid robot from Shanmao Technology. Six servos, a 1.54-inch screen, a microphone, a speaker, an ESP32-S3 controller and an optional camera are all integrated into one compact body.

It has two legs, two feet and two hands. With a camera installed it can see what is on your desk; without one it can still listen, speak and move. The shell, structural parts, electronics and firmware are all open, so it suits both learning AI hardware from scratch and building your own desktop robot.

The value of this hardware is not only that it works once assembled, but that it brings the common capabilities of an AI device together in one body:

- **Voice**: microphone and speaker, with wake word, conversation and spoken feedback;
- **Vision**: optional OV2640 / OV3660 / GC2145, detected automatically;
- **Display and expressions**: 1.54-inch screen with two-eye expressions and photo preview;
- **Motion**: six servos driving both legs, feet and hands;
- **Compute and connectivity**: ESP32-S3, Wi-Fi and a rechargeable battery;
- **Tools and extensions**: MCP toolchain for connecting your own server, models and skills.

### Software: complete voice firmware

This repository provides complete voice interaction firmware, covering voice, motion, screen, camera, MCP, Wi-Fi provisioning and build logic. It can connect to your own server and models.

Use it as a ready-to-run voice robot, or as an AI hardware development base: change the motions, swap the expressions, tune the camera, connect your own MCP tools, or build your own interaction from scratch.

The project is under active development. You are welcome to turn it into your own robot.

## Product photos

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/front.webp" alt="Front"><br><sub>Front</sub></td>
    <td align="center" width="50%"><img src="docs/images/back.webp" alt="Back"><br><sub>Back</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/left.webp" alt="Left side"><br><sub>Left side</sub></td>
    <td align="center"><img src="docs/images/right.webp" alt="Right side"><br><sub>Right side</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/side.webp" alt="Angled side view"><br><sub>Angled side view</sub></td>
    <td align="center"><img src="docs/images/bottom.webp" alt="Bottom"><br><sub>Bottom</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/exploded.png" width="760" alt="Shanmao 1 exploded view"><br>
  <sub>Shanmao 1 exploded view</sub>
</p>

## Firmware features

- **Offline wake word**: "你好小智" (*nihao xiaozhi*) by default; can be switched to other pretrained ESP-SR wake words;
- **AI voice conversation**: real-time voice over WebSocket, supporting servers for mainstream large language models;
- **Six-servo motion**: walk, turn, jump, swing, moonwalk, sit, showcase and more;
- **Expression system**: 1.54-inch ST7789 screen with two-eye expressions and photo preview;
- **Camera vision**: automatic detection of OV2640 / OV3660 / GC2145, with photo recognition;
- **MCP tools**: `self.otto.action`, `self.camera.take_photo` and others;
- **Provisioning and battery**: Wi-Fi provisioning, plus battery level and USB/charging status reporting;
- **Hardware adaptation**: distinguishes the camera and non-camera Otto versions; camera initialization is skipped when no camera is installed.

## Open hardware

| Item | Specification |
|---|---|
| Controller | ESP32-S3, 16MB flash |
| Screen | ST7789 240×240, SPI |
| Servos | 6 channels: left/right leg, left/right foot, left/right hand |
| Microphone | I2S digital microphone, 16kHz |
| Speaker | I2S amplifier, 16kHz |
| Camera | OV2640 / OV3660 / GC2145, auto-detected |
| Power | Lithium battery + USB charging/detection |
| Interaction | Voice, MCP, WebSocket, WeChat mini program |

### Servo pins

| Joint | GPIO | Safe range |
|---|---:|---|
| Left leg | 5 | 0–180°, normally 75–105° |
| Right leg | 43 | 0–180°, normally 75–105° |
| Left foot | 6 | 0–180°, normally 80–100° |
| Right foot | 44 | 0–180°, normally 80–100° |
| Left hand | 4 | 0–180°; confirm mechanical limits with small angles first |
| Right hand | 7 | 0–180°; confirm mechanical limits with small angles first |

> Hardware batches may differ. Before changing pins or limits, check the board silkscreen and `main/boards/otto-robot/config.h`.

### Camera

| Model | PID | Notes |
|---|---|---|
| OV2640 | `0x2640` / `0x2626` | Preview uses Otto's common 270° rotation |
| OV3660 | `0x3660` | Preview uses Otto's common 270° rotation |
| GC2145 | `0x2145` | Additionally disables hmirror/vflip |

Camera orientation is handled in the Otto preview path: 270° by default, with board-level hmirror/vflip disabled separately for the GC2145. If the orientation is still wrong after changing modules, first determine whether the cause is the sensor flip or the preview rotation. Do not change both layers at once.

## Repository contents

This repository focuses on the Shanmao 1 Otto camera edition and contains:

```text
main/boards/common/       # Shared board interfaces, Wi-Fi, camera, battery
main/boards/otto-robot/   # Shanmao 1 Otto camera edition
```

The board selection is fixed to:

```text
CONFIG_BOARD_TYPE_OTTO_ROBOT=y
```

You therefore don't have to search through code for many unrelated boards when customizing it.

## Requirements

- ESP-IDF **6.0.1+** (`release/v6.1` recommended)
- Python **3.10+**
- Git, CMake, Ninja
- A USB-C cable that supports data

Install ESP-IDF:

```bash
mkdir -p ~/esp
cd ~/esp
git clone -b v6.0.1 --recursive https://github.com/espressif/esp-idf.git esp-idf-v6.0.1
cd esp-idf-v6.0.1
./install.sh esp32s3
source export.sh
```

If the source is in a path containing Chinese characters, ESP-IDF 6.0.1 may report a `picolibc.specs` error on macOS. Copy the repository to an ASCII-only path before building, for example:

```bash
cp -R /path/to/shanmao1-otto ~/shanmao1-otto-build
cd ~/shanmao1-otto-build
```

## Building

```bash
source ~/esp/esp-idf-v6.0.1/export.sh
cd shanmao1-otto

python3 scripts/build.py otto-robot \
  --name otto-robot \
  --language zh-CN \
  --wake-word wn9_nihaoxiaozhi_tts
```

This builds the Simplified Chinese firmware. See [Language](#language) for other languages.

Output:

```text
build/xiaozhi.bin          # app
build/generated_assets.bin # Expression/voice/wake word assets
build/merged-binary.bin    # Complete merged image
build/flash_args           # Flash address table for this build
```

## Flashing

### First flash / full recovery

```bash
python -m esptool --chip esp32s3 -p /dev/cu.usbmodemXXXX -b 460800 \
  write_flash 0x0 build/merged-binary.bin
```

> The complete image is written from `0x0` and overwrites NVS, so saved Wi-Fi settings are lost.

### Update only the app and keep Wi-Fi settings

```bash
cat build/flash_args
```

Write to the actual app address, for example:

```bash
python -m esptool --chip esp32s3 -p /dev/cu.usbmodemXXXX -b 460800 \
  write_flash 0x20000 build/xiaozhi.bin
```

If you changed the wake word model or the expression/voice assets, also update the `model` / `assets` partitions. Use the addresses in `build/flash_args` and the partition table.

## Configuration

### Wake word

Default:

```text
CONFIG_SR_WN_WN9_NIHAOXIAOZHI_TTS=y
```

You can switch to another pretrained wake word included with ESP-SR, then rebuild and update the model/assets partitions.

A custom "你好闪猫 / nihaoshanmao" wake word needs a new WakeNet model. Changing only the pinyin or configuration string is not enough:

- [ESP-SR wake word customization](https://docs.espressif.com/projects/esp-sr/en/latest/esp32s3/wake_word_engine/ESP_Wake_Words_Customization.html)
- [Wake word request / TTS training](https://github.com/espressif/esp-sr/issues/88)

### Language

The default is Simplified Chinese:

```bash
--language zh-CN
```

Language resources are in `main/assets/locales/`. For English, use `--language en-US`. This does not change the wake word, which is set separately.

### Board configuration

- GPIO, audio, screen and camera pins: `main/boards/otto-robot/config.h`
- Build variants and camera models: `main/boards/otto-robot/config.json`
- Board selection: `main/Kconfig.projbuild` (only `BOARD_TYPE_OTTO_ROBOT` is kept)

## Project structure

```text
main/
├── application.cc              # Main application flow, state machine, provisioning/activation
├── mcp_server.cc               # Device-side MCP tools
├── audio/                      # Audio pipeline, AFE, wake word, codecs
├── display/                    # LVGL display, expressions, fonts
├── protocols/                  # WebSocket / MQTT transports
└── boards/
    ├── common/                 # Shared board interfaces, camera, Wi-Fi, battery
    └── otto-robot/             # Shanmao 1 Otto camera edition
        ├── config.h            # Pins and hardware parameters
        ├── config.json         # Build variants
        ├── otto_robot.cc       # Board initialization, camera, audio, WebSocket
        ├── otto_controller.cc  # Action queue, MCP action tools
        ├── otto_movements.cc   # Six-servo motion primitives
        ├── otto_emoji_display.cc # Expressions and photo preview
        ├── oscillator.cc       # Servo PWM
        └── websocket_control_server.cc
```

## Customizing the firmware

### Add an action

1. Add the action to `ActionType` in `otto_controller.cc`;
2. Implement it in `ActionTask()`;
3. Register the action name in the string mapping for `QueueAction()`;
4. Update the action description of the MCP tool `self.otto.action`;
5. Build, then test the limits on a real robot.

### Change the camera

- Camera initialization: `InitializeCamera()` in `otto_robot.cc`;
- Capture/preview: `main/boards/common/esp32_camera.cc`;
- Preview rotation: `preview_rotation_` in `otto_emoji_display.h`;
- Do not flip both the sensor and the preview, or you will compensate twice.

### Change the screen expressions

- Default expressions/preview: `otto_emoji_display.cc`;
- Startup/provisioning prompts: `main/application.cc`, `main/boards/common/wifi_board.cc`;
- GIF and prompt sound assets are in `main/assets/`; update the assets partition after changing them.

### Change the audio

- Board sample rates/pins: `config.h`;
- AFE noise reduction/AGC: `main/audio/engines/afe_audio_engine.cc`;
- Duplex I2S input and output sample rates must match;
- Check the raw microphone level before adding gain.

## Actions and MCP

For board actions, parameters and the tool list, see:

[`main/boards/otto-robot/README.en.md`](main/boards/otto-robot/README.en.md)

Common tools:

- `self.otto.action`: perform an action;
- `self.otto.stop`: stop and return to the home position;
- `self.otto.get_status`: query status;
- `self.otto.get_ip`: query the IP address;
- `self.battery.get_level`: battery level/charging status;
- `self.camera.take_photo`: take and recognize a photo (camera required).

## Safety

- Before running hand servo actions, confirm the mechanical limits with small angles so the hands don't hit the shell;
- Do not force the servos by hand while the robot is powered on;
- Disconnect power before removing or installing servos;
- Test actions with the robot raised off the surface, and confirm the directions before putting it down;
- A successful build is not hardware validation. Camera orientation, servo direction, audio and battery still need checking on a real robot.

## Origin and license

This project is released under the **MIT License**. Some of the underlying voice interaction capabilities come from the open-source community; see [LICENSE](LICENSE) for copyright and license information. The Shanmao 1 hardware, shell and product materials are provided by Shanmao Technology.

- Product and assembly: [shanmaotech.cn](https://shanmaotech.cn/)
- Shanmao 1 details: [shanmaotech.cn/ottodiy](https://shanmaotech.cn/ottodiy/)

## Related links

- [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/)
- [ESP-SR wake word documentation](https://docs.espressif.com/projects/esp-sr/)
- [MCP protocol](https://modelcontextprotocol.io/)
