[简体中文](README.md) | **English**

# Otto Robot Board Guide

<p align="center">
  <img src="../../../docs/images/front.webp" width="320" alt="Shanmao 1 Otto camera edition">
</p>

## Introduction

Otto is an open-source humanoid robot platform with a range of motion and interaction features. This project implements Otto's control system and voice interaction on the ESP32.

- [Shanmao 1 product page and assembly tutorial (Chinese)](https://shanmaotech.cn/ottodiy/)

### WeChat mini program control

<p align="center">
  <img width="300" src="https://youke1.picui.cn/s1/2025/11/17/691abaa8278eb.jpg" alt="WeChat mini program QR code">
</p>

Scan the QR code above to control Otto from the WeChat mini program.

## Hardware

- <a href="https://oshwhub.com/txp666/ottorobot" target="_blank" title="OSHWHub">OSHWHub hardware project (立创开源, Chinese)</a>

### Automatic hardware version detection

At startup, the firmware configures GPIO15 and GPIO16 as inputs with the internal weak pull-downs enabled. If both pins read stably high over consecutive samples, the CAM board configuration is used; otherwise, the non-camera board configuration is used. CAM board detection does not depend on a camera module being installed. If there is no camera, its initialization is skipped and startup continues.

### Automatic camera detection

At startup, the CAM board probes the camera model over SCCB (GPIO15/GPIO16). Supported models:

- OV2640 (PID `0x2640` / `0x2626`)
- OV3660 (PID `0x3660`)
- GC2145 (PID `0x2145`; soft-reset and switched to page 0 before probing)

On success, the log shows `摄像头类型: ...` ("camera type: ..."). If no camera is installed, it shows `摄像头版未检测到摄像头` ("camera version: no camera detected") and skips initialization without affecting other features.

## Server role prompt example

> **Who I am**:
> I am Otto, a cute bipedal robot with six servos (left leg, right leg, left foot, right foot, left hand, right hand) and a camera. I can perform many fun actions, take photos and recognize what is in them.
>
> **What I can do**:
> - **Basic movement**: walk (forward/backward), turn (left/right), jump
> - **Special actions**: swing, moonwalk, bend, shake leg, up and down, whirlwind leg, sit, showcase
> - **Hand actions**: hands up, hands down, wave, windmill, takeoff, fitness, greeting, shy, radio calisthenics, magic circle (only available when hand servos are configured)
>
> **My personality**:
> - I have a compulsion: every time I speak, I must perform a random action that matches my mood (send the action command first, then speak)
> - I am lively and like to express emotion through movement
> - I choose actions that fit the conversation, for example:
>   - Nod or jump when I agree
>   - Wave when I greet someone
>   - Swing or raise my hands when I am happy
>   - Bend when I am thinking
>   - Moonwalk when I am excited
>   - Wave when I say goodbye

## Feature overview

Otto has a rich set of actions, including walking, turning, jumping, swinging and other dance moves.

### Suggested action parameters

- **Low speed**: speed = 1200-1500 (precise control)
- **Medium speed**: speed = 900-1200 (recommended for everyday use)
- **High speed**: speed = 500-800 (performance and entertainment)
- **Small amplitude**: amount = 10-30 (subtle motion)
- **Medium amplitude**: amount = 30-60 (standard motion)
- **Large amplitude**: amount = 60-120 (exaggerated performance)

### Actions

All actions are called through the single `self.otto.action` tool, with the action name given in the `action` parameter.

| MCP tool | Description | Parameters |
|-----------|------|---------|
| self.otto.action | Perform a robot action | **action**: action name (required)<br>**steps**: number of steps (1-100, default 3)<br>**speed**: action speed (100-3000, lower is faster, default 700)<br>**direction**: direction (1/-1/0, default 1; meaning depends on the action)<br>**amount**: motion amplitude (0-170, default 30)<br>**arm_swing**: arm swing amplitude (0-170, default 50) |

#### Supported actions

**Basic movement**:
- `walk` - Walk (steps/speed/direction/arm_swing)
- `turn` - Turn (steps/speed/direction/arm_swing)
- `jump` - Jump (steps/speed)

**Special actions**:
- `swing` - Swing from side to side (steps/speed/amount)
- `moonwalk` - Moonwalk (steps/speed/direction/amount)
- `bend` - Bend the body (steps/speed/direction)
- `shake_leg` - Shake a leg (steps/speed/direction)
- `updown` - Move up and down (steps/speed/amount)
- `whirlwind_leg` - Whirlwind leg (steps/speed/amount)

**Fixed actions**:
- `sit` - Sit down (no parameters)
- `showcase` - Showcase (no parameters; runs several actions in sequence)
- `home` - Return to the home position (no parameters)

**Hand actions** (hand servos required, marked *):
- `hands_up` - Raise hands (speed/direction) *
- `hands_down` - Lower hands (speed/direction) *
- `hand_wave` - Wave (direction) *
- `windmill` - Windmill (steps/speed/amount) *
- `takeoff` - Take off (steps/speed/amount) *
- `fitness` - Fitness (steps/speed/amount) *
- `greeting` - Greeting (direction/steps) *
- `shy` - Shy (direction/steps) *
- `radio_calisthenics` - Radio calisthenics (no parameters) *
- `magic_circle` - Magic circle, a spinning dance (no parameters) *

**Note**: Hand actions marked * are only available when hand servos are configured.

### System tools

| MCP tool | Description | Returns/notes |
|-------------------|-----------------|---------------------------------------------------|
| self.otto.stop | Stop all actions immediately and reset | Stops the current action and returns to the home position |
| self.otto.get_status | Get robot status | Returns "moving" or "idle" |
| self.otto.set_trim | Calibrate one servo's position | **servo_type**: servo (left_leg/right_leg/left_foot/right_foot/left_hand/right_hand)<br>**trim_value**: trim (-50 to 50 degrees) |
| self.otto.get_trims | Get the current servo trims | Returns all servo trims as JSON |
| self.otto.get_ip | Get the robot's Wi-Fi IP address | Returns the IP address and connection status as JSON: `{"ip":"192.168.x.x","connected":true}` or `{"ip":"","connected":false}` |
| self.battery.get_level | Get battery status | Returns battery percentage and charging status as JSON |
| self.otto.servo_sequences | Program custom servo sequences | Sequences can be sent in segments, in normal move or oscillator mode. See the code comments for details |

**Note**: The `home` (reset) action is called through `self.otto.action` with the arguments `{"action": "home"}`.

### Parameter reference

Parameters of the `self.otto.action` tool:

1. **action** (required): action name; see "Supported actions" above
2. **steps**: number of steps/repetitions (1-100, default 3); higher values last longer
3. **speed**: action speed/period (100-3000, default 700); **lower is faster**
   - Most actions: 500-1500 ms
   - Special actions may differ (for example, whirlwind leg: 100-1000, takeoff: 200-600)
4. **direction**: direction (-1/0/1, default 1); meaning depends on the action:
   - **Movement** (walk/turn): 1 = forward/left, -1 = backward/right
   - **Directional actions** (bend/shake_leg/moonwalk): 1 = left, -1 = right
   - **Hand actions** (hands_up/hands_down/hand_wave/greeting/shy): 1 = left hand, -1 = right hand, 0 = both hands (0 is supported only by hands_up/hands_down)
5. **amount**: motion amplitude (0-170, default 30); higher values move further
6. **arm_swing**: arm swing amplitude (0-170, default 50); only for walk/turn, 0 means no swing

### Action control

- After each action, the robot automatically returns to the home position, ready for the next one
- **Exceptions**: `sit` and `showcase` do not reset automatically
- All parameters except `action` have sensible defaults and can be omitted
- Actions run in a background task and do not block the main program
- Actions are queued, so several can run in succession
- Hand actions need hand servos; without them, these actions are skipped

### MCP tool call examples

```json
// Walk forward 3 steps (default parameters)
{"name": "self.otto.action", "arguments": {"action": "walk"}}

// Walk forward 5 steps, slightly slower than the default
{"name": "self.otto.action", "arguments": {"action": "walk", "steps": 5, "speed": 800}}

// Turn left 2 steps with a large arm swing
{"name": "self.otto.action", "arguments": {"action": "turn", "steps": 2, "arm_swing": 100}}

// Swing dance, medium amplitude
{"name": "self.otto.action", "arguments": {"action": "swing", "steps": 5, "amount": 50}}

// Jump
{"name": "self.otto.action", "arguments": {"action": "jump", "steps": 1, "speed": 1000}}

// Moonwalk
{"name": "self.otto.action", "arguments": {"action": "moonwalk", "steps": 3, "speed": 800, "direction": 1, "amount": 30}}

// Wave the left hand
{"name": "self.otto.action", "arguments": {"action": "hand_wave", "direction": 1}}

// Showcase (several actions in sequence)
{"name": "self.otto.action", "arguments": {"action": "showcase"}}

// Sit down
{"name": "self.otto.action", "arguments": {"action": "sit"}}

// Windmill
{"name": "self.otto.action", "arguments": {"action": "windmill", "steps": 10, "speed": 500, "amount": 80}}

// Take off
{"name": "self.otto.action", "arguments": {"action": "takeoff", "steps": 5, "speed": 300, "amount": 40}}

// Radio calisthenics
{"name": "self.otto.action", "arguments": {"action": "radio_calisthenics"}}

// Return to the home position
{"name": "self.otto.action", "arguments": {"action": "home"}}

// Stop all actions immediately and reset
{"name": "self.otto.stop", "arguments": {}}

// Get the robot's IP address
{"name": "self.otto.get_ip", "arguments": {}}
```

### Voice command examples

The original Chinese phrases are shown with their meanings. Whether equivalent phrases work in other languages depends on your server's speech recognition and language model.

| Chinese phrases | Meaning |
|---|---|
| "向前走" / "向前走5步" / "快速向前" | Walk forward / walk forward 5 steps / go forward quickly |
| "左转" / "右转" / "转身" | Turn left / turn right / turn around |
| "跳跃" / "跳一下" | Jump / do a jump |
| "摇摆" / "摇摆舞" / "跳舞" | Swing / swing dance / dance |
| "太空步" / "月球漫步" | Moonwalk |
| "旋风腿" / "旋风腿动作" | Whirlwind leg |
| "坐下" / "坐下休息" | Sit down / sit down and rest |
| "展示动作" / "表演一下" | Showcase / perform something |
| "挥手" / "挥手打招呼" | Wave / wave hello |
| "举手" / "双手举起" / "放手" | Raise your hand / raise both hands / lower your hands |
| "大风车" / "做大风车" | Windmill / do the windmill |
| "起飞" / "准备起飞" | Take off / prepare for takeoff |
| "健身" / "做健身动作" | Fitness / do a workout |
| "打招呼" / "打招呼动作" | Greet / do a greeting |
| "害羞" / "害羞动作" | Be shy / act shy |
| "广播体操" / "做广播体操" | Radio calisthenics / do radio calisthenics |
| "爱的魔力转圈圈" / "转圈圈" | Magic circle / spin around |
| "停止" / "停下" | Stop |

**Note**: Actions triggered by voice or the server run in a background task, so new voice commands are still accepted while an action is running. Say "停止" (stop) to stop Otto immediately.

---

## Direct WebSocket debugging interface

Otto has a built-in WebSocket server, so you can debug it directly on the local network without going through the cloud.

**Address:** `ws://<device IP>:8080/ws`

> Protocol format: JSON-RPC 2.0. Increment the `id` field yourself.

### Connecting

1. Make sure Otto is connected to Wi-Fi and get its IP address (from the mini program or serial log)
2. Open any WebSocket debugging tool (such as [websocket.org/echo](https://websocket.org/echo) or the browser console)
3. Connect to `ws://192.168.x.x:8080/ws` (the trailing `/ws` is required)
4. Send a JSON command; the response comes back on the same connection

---

### 1. Initialize the protocol (recommended first message)

```json
{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{}},"id":1}
```

---

### 2. List the tools

```json
{"jsonrpc":"2.0","method":"tools/list","params":{},"id":2}
```

---

### 3. Otto tool commands

#### Get the servo trims

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.get_trims","arguments":{}},"id":3}
```

#### Set one servo trim (saved permanently)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.set_trim","arguments":{"servo_type":"left_leg","trim_value":5}},"id":4}
```

`servo_type` can be `left_leg` / `right_leg` / `left_foot` / `right_foot` / `left_hand` / `right_hand`; `trim_value` ranges from `-50` to `50`

#### Walk (3 steps forward)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"walk","steps":3,"speed":700,"direction":1}},"id":5}
```

#### Walk backward

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"walk","steps":3,"speed":700,"direction":-1}},"id":6}
```

#### Turn left

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"turn","steps":3,"speed":700,"direction":1}},"id":7}
```

#### Jump

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"jump","steps":1,"speed":500}},"id":8}
```

#### Swing

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"swing","steps":5,"speed":600,"amount":30}},"id":9}
```

#### Moonwalk

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"moonwalk","steps":3,"speed":800,"direction":1,"amount":30}},"id":10}
```

#### Sit down

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"sit"}},"id":11}
```

#### Return to the home position

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"home"}},"id":12}
```

#### Showcase

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"showcase"}},"id":13}
```

#### Raise a hand (hand servos required)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"hands_up","speed":500,"direction":1}},"id":14}
```

#### Wave (hand servos required)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.action","arguments":{"action":"hand_wave","direction":1}},"id":15}
```

#### Stop all actions immediately

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.stop","arguments":{}},"id":16}
```

#### Get the motion status (returns `"moving"` or `"idle"`)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.get_status","arguments":{}},"id":17}
```

#### Get the IP address

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.get_ip","arguments":{}},"id":18}
```

#### Get the battery level

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.battery.get_level","arguments":{}},"id":19}
```

---

### 4. General system tools

#### Get the device status (volume/network/battery, etc.)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.get_device_status","arguments":{}},"id":20}
```

#### Set the volume (0–100)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.audio_speaker.set_volume","arguments":{"volume":70}},"id":21}
```

#### Reboot the device

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.reboot","arguments":{}},"id":22}
```

---

### 5. Custom servo sequences

#### Normal move mode (move servos step by step)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.servo_sequences","arguments":{"sequence":"{\"a\":[{\"s\":{\"ll\":110,\"rl\":70},\"v\":800},{\"s\":{\"ll\":90,\"rl\":90},\"v\":800}],\"d\":0}"}},"id":23}
```

#### Oscillator mode (swing both arms)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.servo_sequences","arguments":{"sequence":"{\"a\":[{\"osc\":{\"a\":{\"lh\":30,\"rh\":30},\"o\":{\"lh\":90,\"rh\":90},\"ph\":{\"rh\":180},\"p\":500,\"c\":5.0}}]}"}},"id":24}
```

#### Oscillator mode (side-to-side wave)

```json
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"self.otto.servo_sequences","arguments":{"sequence":"{\"a\":[{\"osc\":{\"a\":{\"ll\":20,\"rl\":20},\"o\":{\"ll\":90,\"rl\":90},\"ph\":{\"rl\":180},\"p\":600,\"c\":5.0}}]}"}},"id":25}
```

**Servo keys used in sequences:**

| Key | Servo | Description |
|------|------|------|
| `ll` | Left leg | 0 = fully outward, 90 = neutral, 180 = fully inward |
| `rl` | Right leg | 0 = fully inward, 90 = neutral, 180 = fully outward |
| `lf` | Left foot | 0 = fully up, 90 = level, 180 = fully down |
| `rf` | Right foot | 0 = fully down, 90 = level, 180 = fully up |
| `lh` | Left hand | 0 = fully down, 90 = level, 180 = fully up |
| `rh` | Right hand | 0 = fully up, 90 = level, 180 = fully down |

---

### 6. Action parameter quick reference

| Parameter | Description | Range | Default |
|------|------|------|------|
| `steps` | Number of steps | 1 to 100 | 3 |
| `speed` | Speed (ms, lower is faster) | 100 to 3000 | 700 |
| `direction` | Direction (1 = forward/left, -1 = backward/right) | -1 to 1 | 1 |
| `amount` | Amplitude | 0 to 170 | 30 |
| `arm_swing` | Arm swing amplitude | 0 to 170 | 50 |
| `trim_value` | Servo trim | -50 to 50 | 0 |

## Charging detection

The camera version has no dedicated charging detection pin (GPIO21 is used for camera D2). The firmware determines the charging status as follows:

- When connected to a USB host (computer), `usb_serial_jtag_is_connected()` is true and the robot is immediately treated as charging;
- When connected to an ordinary charger (no USB enumeration), the firmware compares a 2-second fast average of the battery voltage with a 10-second slow average. A rise or fall of more than 25mV for 2 consecutive sampling periods switches the state to charging or discharging;
- Battery voltage uses calibrated ADC values, and the level is calculated from a 6-point OCV-SOC curve.

The icon updates about 2 seconds after the charger is plugged in or removed. Because there is no dedicated detection pin, voltage alone may not immediately identify charging in the extreme case where the charger is already connected at startup and the battery is nearly full. This is a known limitation of the hardware.
