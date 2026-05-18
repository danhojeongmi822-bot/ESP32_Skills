---
name: esp32-s3-framework
description: ESP32-S3 PlatformIO development extension for embedded-dev skill. MUST be used together with embedded-dev skill. Provides ESP32-S3-specific peripheral APIs (14 modules), PlatformIO build/flash commands, module templates, and debugging workflow. Trigger when working on ESP32-S3 with PlatformIO and embedded-dev is available. Do NOT use standalone — always follow embedded-dev's RIPER-5 protocol phases.
---

# ESP32-S3 Framework — embedded-dev 扩展

本 skill 是 `embedded-dev` 的 ESP32-S3 专有扩展。**必须配合 embedded-dev 使用**。

## 依赖关系

```
embedded-dev (主框架)                    esp32-s3-framework (扩展)
├── RESEARCH (研究)          ←→         ├── ESP32-S3 引脚速查
├── INNOVATE (创新)          ←→         ├── 模块库选型建议
├── PLAN (计划)              ←→         ├── 模块 API + 模板代码
├── EXECUTE (执行)           ←→         ├── PlatformIO 构建命令
└── REVIEW (审查)            ←→         └── 硬件验证方法
```

**原则**：嵌入式开发流程由 embedded-dev 的 RIPER-5 协议驱动，本 skill 在各阶段提供 ESP32-S3 专有信息和工具。

## 阶段配合说明

### 前置调查（工作流开始前必做）

在进入 RESEARCH 之前，必须先确认开发环境信息：

**Step 1: 询问端口号**

```
请告诉我：
1. 烧录端口是哪个？（COM 口号，用于 pio run --target upload）
2. 串口监视端口是哪个？（COM 口号，用于 pio device monitor）
```

**Step 2: 确认平台信息**

```
请确认：
1. 你的芯片型号？（ESP32-S3 / ESP32 / ESP32-C3 等）
2. 用的是 Arduino 框架还是 ESP-IDF？
3. PlatformIO 项目在哪个目录？
```

**Step 3: 运行设备检测（可选）**

```bash
pio device list    # 列出已连接设备，自动检测端口
```

将确认的端口记录下来，后续 EXECUTE 阶段所有烧录和串口命令使用这些端口：

```bash
# 示例（使用确认的端口）
pio run --target upload --upload-port COM10    # 烧录
pio device monitor --port COM9 --baud 115200   # 串口
```

**端口自动检测**：如用户不确定端口号，运行 `pio device list` 获取，或在烧录时不指定端口让 PlatformIO 自动检测：
```bash
pio run --target upload    # 自动检测端口
```

### RESEARCH 阶段（配合 embedded-dev）

embedded-dev 进行代码调研时，本 skill 提供：

- **开发板信息**：YD-ESP32-S3 V1.4 (VCC-GND Studio)，ESP32-S3-WROOM-1 模组，16MB Flash + 8MB Octal PSRAM
- **引脚能力速查**：见 `references/pin-reference.md`（包含板载外设、禁用引脚、可用 GPIO）
- **双 USB 接口**：USB 口 (GPIO19/20, 原生 CDC/JTAG) + COM 口 (GPIO43/44, CH343P 串口, 用于烧录/监视)
- **内置库清单**：WiFi.h, Wire.h, SPI.h 等不需要 lib_deps
- **已有模块**：14 个核心模块在 `lib/`，8 个扩展模块在 `lib_extensions/`
- **I2C 扫描**：`Wire.begin(sda, scl)` → 遍历 0x01-0x7F 检测设备
- **【最高优先级】官方例程检索**：遇到不熟悉的 API 时，先 `grep -rl` 搜本地 179 个 .ino 例程，再考虑联网搜索

#### 硬件接线调查流程（RESEARCH 必做）

**外设引脚由用户自行接线，AI 不得假设。** 在 RESEARCH 阶段必须执行以下流程：

**Step 1: 询问用户硬件配置**

```
请告诉我你的硬件接线：
1. 有哪些外设？（OLED、传感器、LED、按键等）
2. 每个外设接在哪个 GPIO？（SDA/SCL/TX/RX 等）
3. 有没有板载固定引脚？（如板载 LED、BOOT 按键）
```

**Step 2: 查阅芯片能力约束**

读取 `references/pin-reference.md`，确认用户选择的引脚是否支持所需功能：
- ADC → 检查该 GPIO 是否有 ADC 通道
- I2C → 检查该 GPIO 是否支持 Wire/Wire1
- UART → 检查该 GPIO 是否支持 UART1/UART2
- PWM → 检查该 GPIO 是否有 LEDC 通道
- 触摸 → 检查该 GPIO 是否有触摸通道

**Step 3: 生成 `include/pin_config.h`**

根据用户回答创建引脚配置文件：

```c
#ifndef PIN_CONFIG_H
#define PIN_CONFIG_H

// ===========================================
// YD-ESP32-S3 V1.4 (VCC-GND Studio)
// 板载固定引脚（不可修改）
// ===========================================

// BOOT 按键 (低电平有效)
#define PIN_BOOT            0

// WS2812B RGB LED (板载)
#define PIN_RGB             48

// STRAP 引脚（谨慎使用，仅作输出）
#define PIN_STRAP_45        45
#define PIN_STRAP_46        46

// ===========================================
// 禁用引脚（严禁操作，会导致系统崩溃）
// GPIO 26-32: 内部 Flash
// GPIO 33-37: 内部 PSRAM
// ===========================================

// ===========================================
// 可用外设引脚（根据实际接线填写）
// 可用: GPIO 1, 2, 4-18, 21, 38-42, 47
// ===========================================

// 示例（取消注释并根据接线填写）:
// #define PIN_I2C_SDA       8
// #define PIN_I2C_SCL       9

#endif
```

**Step 4: 引脚冲突检测**

检查用户引脚是否存在冲突：
- 同一 GPIO 被多个外设使用
- 特殊引脚（GPIO45/46 STRAP）被错误分配
- ADC 引脚在 WiFi 使用时不可靠（ADC2）
- 同一 I2C 总线上地址冲突

如有冲突，向用户报告并建议修改方案。

**Step 5: 更新硬件资源表**

将确认的引脚分配写入 `硬件资源表.md`，供 embedded-dev 后续阶段参考。

### INNOVATE 阶段（配合 embedded-dev）

embedded-dev 评估方案时，本 skill 提供：

- **模块选择建议**：根据需求推荐使用哪些已有模块
- **扩展模块评估**：lib_extensions/ 中 8 个模块的功能说明
- **外部库搜索**：`pio lib search "keyword"` 搜索 PlatformIO 库
- **架构约束**：模块间零依赖，通过 main.cpp 传递数据

### PLAN 阶段（配合 embedded-dev）

embedded-dev 制定计划时，本 skill 提供：

- **新模块模板**：.h + .cpp 骨架代码（API 签名遵循模块架构规范，AI 可直接推断）
- **main.cpp 调用模板**：setup()/loop() 中如何组织模块调用
- **引脚分配表**：根据 hardware resources table 规划引脚
- **PlatformIO 配置**：platformio.ini 的 lib_deps、build_flags

### EXECUTE 阶段（配合 embedded-dev）

embedded-dev 编写代码时，本 skill 提供：

**PlatformIO 命令**：
```bash
pio run                                          # 编译
pio run --target upload                          # 烧录（自动端口）
pio run --target upload --upload-port COM9       # 指定端口烧录
pio device monitor --port COM9 --baud 115200     # 串口监视
pio run --target clean                           # 清理缓存
pio device list                                  # 列出设备
```

**串口调试规范**：
- 使用 `[DEBUG]` / `[ERROR]` / `[OK]` / `[WARN]` 前缀
- `Serial.printf()` 格式化输出
- 每行一个完整信息

**烧录失败处理**（嵌入式特有）：
```
请执行：按住 BOOT → 按 RESET → 松开 RESET → 松开 BOOT
完成后告诉我，我重新烧录
```

**调试完成后清理**：
- 删除 `[DEBUG]` 临时打印
- 保留 `[OK]` / `[INFO]` 关键状态
- 可复用调试代码封装到 `test/` 目录

### REVIEW 阶段（配合 embedded-dev）

embedded-dev 审查代码时，本 skill 提供：

- **硬件验证方法**：编译成功 ≠ 功能正确，需烧录 + 串口 + 观察
- **test 层验证**：`cp test/test_xxx/ lib/` → 调用 `test_xxx_run()` 验证
- **引脚一致性检查**：代码引脚 vs 硬件资源表 vs 实际接线
- **串口输出验证**：检查 `[OK]` / `[ERROR]` 标签是否符合预期

## 模块架构规范

每个 `lib/` 模块遵循 embedded-dev 的模块化编程要求：

- **零硬编码**：所有 pin/参数通过 init 函数传入
- **零跨依赖**：模块之间不互相引用，数据传递通过 main.cpp
- **统一返回值**：0=成功，负数=错误码
- **私有状态**：用 `static` 存储内部状态
- **单一职责**：每个模块只做一件事
- **main.cpp 只做编排**：不超过 10 行连续业务逻辑

## 核心模块速查

### 14 个核心模块（lib/ 始终编译）

| 模块 | 功能 | 关键 API |
|------|------|---------|
| board_init | 串口+系统信息 | `board_init()` |
| gpio_led | LED 输出 | `gpio_led_init/set/toggle()` |
| gpio_btn | 按键中断+长按 | `gpio_btn_init/is_pressed()` |
| i2c_mgr | I2C 总线 | `init/scan/read/write()` |
| spi_mgr | SPI 总线 | `init/transfer/read/write()` |
| uart_mgr | 多串口 | `init/send/available/read()` |
| adc_mgr | ADC 采样 | `init/read/read_voltage()` |
| pwm_mgr | PWM LEDC | `init/set_duty/set_percent()` |
| timer_mgr | 硬件定时器 | `init/start/stop()` |
| touch_mgr | 电容触摸 | `init/is_touched/read_raw()` |
| ws2812 | RGB LED | `init/set_rgb/set_all/off()` |
| wifi_ap | WiFi AP | `init/update/get_info()` |
| wifi_sta | WiFi STA | `init/update/get_info()` |
| wifi_web | Web 服务器 | `init/handle/set_led_cb()` |

API 签名遵循模块架构规范：`module_init(cfg)` / `module_update()` / `module_deinit()`，AI 根据模块名和功能直接推断

### 8 个扩展模块（lib_extensions/ 按需引入）

```
mqtt_mgr / http_client / ntp_sync / ota_mgr / nvs_mgr / ble_mgr / oled_ui / mpu6050
```

启用：`cp -r lib_extensions/xxx/ lib/`

## 新模块创建模板

遵循 embedded-dev 的编码规范：

```c
// lib/new_module/new_module.h
#ifndef NEW_MODULE_H
#define NEW_MODULE_H
#include <Arduino.h>
typedef struct { uint8_t pin; /* 其他参数 */ } new_module_cfg_t;
int  new_module_init(const new_module_cfg_t* cfg);
int  new_module_update(void);
void new_module_deinit(void);
#endif

// lib/new_module/new_module.cpp
#include "new_module.h"
static struct { bool initialized; } mod;
int new_module_init(const new_module_cfg_t* cfg) {
    // 根据 cfg 配置硬件
    mod.initialized = true;
    return 0;
}
int new_module_update(void) { return 0; }
void new_module_deinit(void) { mod.initialized = false; }
```

## 官方例程动态检索

**平台已固定为 ESP32-S3 + Arduino，本地官方例程是最高优先级参考源。**

### 工具优先级覆盖（本 skill 优先于 embedded-dev 的通用优先级）

对于 ESP32-S3 平台相关任务，工具优先级为：

```
1. 本地官方例程 (grep -rl 搜 179 个 .ino)     ← 最高优先级
2. 框架内置库 (#include <WiFi.h> 等)
3. 本地 refs/ 离线参考
4. Context7 MCP (固件库 API)
5. pio lib search (PlatformIO 库搜索)
6. grok-search (联网搜索)
```

**原则**：平台已固定，不需要繁琐搜索。本地 179 个官方例程覆盖了 GPIO、PWM、I2C、SPI、UART、WiFi、BLE、存储、触摸、定时器等所有常用功能，优先从例程中找答案。

### 本地例程路径

```
~/.platformio/packages/framework-arduinoespressif32/libraries/
├── ESP32/examples/          # 芯片级例程（GPIO, ADC, Timer, RMT, Touch 等）
├── WiFi/examples/           # WiFi 例程
├── Wire/examples/           # I2C 例程
├── SPI/examples/            # SPI 例程
├── BLE/examples/            # 蓝牙例程
├── SD/examples/             # SD 卡例程
├── Preferences/examples/    # NVS 存储例程
└── ...                      # 每个库都有 examples/ 目录
```

### 检索方法

**按功能关键词搜索**（在 EXECUTE/RESEARCH 阶段使用）：

```bash
# 搜索包含关键词的例程文件
grep -rl "关键词" ~/.platformio/packages/framework-arduinoespressif32/libraries/*/examples/ --include="*.ino"

# 按库名查找例程目录
ls ~/.platformio/packages/framework-arduinoespressif32/libraries/<库名>/examples/
```

**常用搜索关键词**：

| 需求 | 搜索关键词 | 例程位置 |
|------|-----------|---------|
| WS2812B / RGB LED | `neopixelWrite`, `RGB_BUILTIN` | ESP32/examples/GPIO/BlinkRGB/ |
| GPIO 中断 | `attachInterrupt`, `IRAM_ATTR` | ESP32/examples/GPIO/GPIOInterrupt/ |
| ADC 读取 | `analogRead`, `adc1_get_raw` | ESP32/examples/AnalogRead/ |
| PWM 输出 | `ledcWrite`, `ledcSetup` | ESP32/examples/AnalogOut/ |
| I2C 通信 | `Wire.begin`, `Wire.requestFrom` | Wire/examples/ |
| SPI 通信 | `SPI.begin`, `SPI.transfer` | SPI/examples/ |
| 串口通信 | `Serial.begin`, `HardwareSerial` | ESP32/examples/Serial/ |
| 电容触摸 | `touchRead`, `TouchInterrupt` | ESP32/examples/Touch/ |
| 定时器 | `timerBegin`, `timerAttachInterrupt` | ESP32/examples/Timer/ |
| 深度睡眠 | `esp_deep_sleep_start` | ESP32/examples/DeepSleep/ |
| NVS 存储 | `Preferences`, `putInt`, `getInt` | Preferences/examples/ |
| WiFi | `WiFi.begin`, `WiFiAP` | WiFi/examples/ |
| BLE | `BLEDevice`, `BLEServer` | BLE/examples/ |
| OTA 升级 | `ArduinoOTA`, `HTTPUpdate` | ArduinoOTA/examples/, HTTPUpdate/examples/ |
| RMT (红外/WS2812) | `rmt_init`, `rmt_write` | ESP32/examples/RMT/ |

### 使用规则

1. **遇到不熟悉的 API** → 先用 `grep -rl` 搜本地例程
2. **读取例程代码** → 理解初始化顺序、参数含义、错误处理
3. **参考但不复制** → 例程是参考，代码需适配项目规范（模块化、错误码、begin/end 生命周期）
4. **例程中的坑** → 官方例程常用 `delay()` 和全局变量，项目代码需改用 `millis()` 和模块化结构

### 示例：查找 WS2812B 驱动方式

```bash
# 搜索 WS2812 相关例程
grep -rl "neopixelWrite\|WS2812\|RGB_BUILTIN" ~/.platformio/packages/framework-arduinoespressif32/libraries/ --include="*.ino"

# 读取找到的例程
cat ~/.platformio/packages/framework-arduinoespressif32/libraries/ESP32/examples/GPIO/BlinkRGB/BlinkRGB.ino
```

结果：ESP32 Arduino 框架内置 `neopixelWrite(pin, r, g, b)` 函数，无需额外库即可驱动 WS2812B。

## 驱动库查找流程（ESP32-S3 专用优先级）

```
遇到不熟悉的 API / 外设 / 功能
    │
    ├─ 1. 搜索本地官方例程 (grep -rl 搜 179 个 .ino)
    │     └─ 例程中找答案，直接参考实现
    │
    ├─ 2. 检查框架内置库 (#include <WiFi.h> 等)
    │     └─ 不需要 lib_deps，直接用
    │
    ├─ 3. 本地 refs/ 离线参考
    │     └─ pin-reference.md, esp32-arduino-examples-index.md
    │
    ├─ 4. Context7 MCP (固件库 API 详细文档)
    │
    ├─ 5. pio lib search (PlatformIO 第三方库)
    │
    └─ 6. grok-search (联网搜索，最后手段)
```

**禁止跳过步骤 1 直接联网搜索。** 本地例程是 ESP 官方维护的，最可靠、最匹配平台。

## ESP32-S3 特殊约束

### YD-ESP32-S3 V1.4 硬件约束

- **双 USB 接口**：USB 口 (GPIO19/20, 原生 CDC/JTAG) + COM 口 (GPIO43/44, CH343P 串口)
- **烧录/监视使用 COM 口**（CH343P），USB 口用于原生 USB CDC 和 JTAG
- **板载外设**：WS2812B RGB LED (GPIO48), BOOT 按键 (GPIO0), RST 按键
- **禁用引脚**：GPIO 26-32 (内部 Flash), GPIO 33-37 (内部 PSRAM) — 严禁操作！
- **STRAP 引脚**：GPIO45/46 — 仅作输出，避免外接强拉电阻

### 芯片级约束

- **UART0**：HWCDC 类型（用 `Serial`，不是 `Serial0`）
- **LEDC**：共 8 个通道
- **I2C**：2 个硬件 I2C（Wire, Wire1）
- **SPI**：3 个硬件 SPI（SPI, SPI1, SPI2）

### PlatformIO 编译配置

```ini
[env:esp32s3dev]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
board_build.arduino.memory_type = qio_opi
build_flags =
    -D BOARD_HAS_PSRAM
    -D ARDUINO_USB_CDC_ON_BOOT=1
monitor_speed = 115200
```

## 可选功能：Web AI 聊天部署

**触发条件**：用户要求"Web 端 AI 对话"、"大模型控制硬件"、"浏览器聊天"等。

**详细指南**：`references/web-ai-deploy.md`

**核心架构**：
```
浏览器 ←→ WebSocket ←→ ESP32-S3 ←→ HTTPS ←→ 大模型 API (OpenAI 兼容)
                          ↓
                      WS2812 / GPIO
```

**关键点**：
- 使用 ESPAsyncWebServer 提供 WebSocket
- 大模型 API 使用 OpenAI 兼容格式（`/v1/chat/completions`）
- AI 通过 `<cmd>...</cmd>` 标签返回硬件控制指令
- **HTTPS 请求必须用 FreeRTOS 任务**，避免阻塞 async_tcp 触发看门狗
- System Prompt 教 AI 理解用户意图，灵活组合参数（不是预定义命令）

**本功能为可选**，仅在用户明确需要 Web AI 交互时使用。

## 参考文件

| 文件 | 内容 |
|------|------|
| `references/pin-reference.md` | YD-ESP32-S3 V1.4 引脚规划指南（板载外设、禁用引脚、可用 GPIO） |
| `references/esp32-arduino-examples-index.md` | ESP32 Arduino 官方例程快速索引（按功能分类） |
| `references/debugging-guide.md` | AI 调试流程 + test 层使用 |
| `references/web-ai-deploy.md` | **[可选]** Web AI 聊天部署指南（大模型 + WebSocket + 硬件控制） |

## 与其他 Skill 的关系

| Skill | 角色 | 职责 |
|-------|------|------|
| **embedded-dev** | 主框架 | RIPER-5 协议、编码规范、引脚规划、调试方法论 |
| **esp32-s3-framework** | 扩展 | ESP32-S3 API、PlatformIO 命令、模块模板 |

**使用方式**：安装两个 skill，embedded-dev 驱动开发流程，esp32-s3-framework 在各阶段提供 ESP32-S3 专有信息。
