# ESP32-S3 引脚规划指南

> YD-ESP32-S3 V1.4 (VCC-GND Studio)

---

## 核心原则

**ESP32-S3 的大部分外设引脚是灵活的**，通过 GPIO 矩阵（IO MUX）可以映射到几乎任意 GPIO。

AI 在规划引脚时，必须：
1. 先询问用户开发板的**可用 GPIO 列表**
2. 区分"硬件锁定"和"软件可配置"的外设
3. 生成 `include/pin_config.h`，所有引脚通过宏定义
4. **不得假设任何外设引脚**，除非用户明确指定

---

## 开发板信息

| 项目 | 规格 |
|------|------|
| 硬件型号 | YD-ESP32-S3 核心开发板 V1.4 |
| 制造商 | 源地工作室 (VCC-GND Studio) |
| 模组 | ESP32-S3-WROOM-1 |
| Flash | 16MB SPI (N16) |
| PSRAM | 8MB Octal PSRAM (R8) |
| 处理器 | Xtensa LX7 双核 240MHz |
| PlatformIO 板型 | `esp32-s3-devkitc-1` |

---

## 双 USB 接口

| 接口 | 芯片 | 引脚 | 功能 |
|------|------|------|------|
| **USB** (Type-C) | 直连芯片 | GPIO19 (D-), GPIO20 (D+) | 原生 USB CDC + JTAG 调试 |
| **COM** (Type-C) | CH343P 串口芯片 | GPIO43 (TX), GPIO44 (RX) | 串口通信（烧录/监视） |

**烧录/串口监视使用 COM 口**（CH343P），USB 口用于原生 USB CDC 和 JTAG。

---

## 板载外设引脚映射

| 外设 | 引脚 | 说明 |
|------|------|------|
| WS2812B RGB LED | GPIO48 | 板载彩灯 |
| BOOT 按键 | GPIO0 | 低电平有效，可进入烧录模式 |
| RST 按键 | — | 物理复位，重启芯片 |

---

## 禁用引脚（严禁操作）

| 引脚 | 原因 | 操作后果 |
|------|------|---------|
| GPIO 26-32 | 连接内部 Flash | 系统崩溃或无法启动 |
| GPIO 33-37 | 连接内部 PSRAM | 系统崩溃或无法启动 |

**这些引脚绝对不能在代码中使用！**

---

## 启动约束引脚（谨慎使用）

| 引脚 | 说明 | 建议 |
|------|------|------|
| GPIO45 | STRAP 引脚，上电时电平影响启动逻辑 | 仅作输出，避免外接强拉电阻 |
| GPIO46 | STRAP 引脚，上电时高=调试模式 | 仅作输出，避免外接强拉电阻 |

---

## 可用 GPIO（可分配给外设）

排除禁用、板载固定、USB、STRAP 引脚后：

**可用于外设分配**: GPIO 1, 2, 4-18, 21, 38-42, 47

---

## 一、硬件锁定的外设（引脚不可更改）

### ADC（模数转换）

每个 ADC 通道绑定固定 GPIO，不可通过 GPIO 矩阵更改：

| 通道 | 绑定 GPIO | 备注 |
|------|----------|------|
| ADC1_CH0 | GPIO1 | |
| ADC1_CH1 | GPIO2 | |
| ADC1_CH2 | GPIO4 | 兼触摸 T3 |
| ADC1_CH3 | GPIO5 | 兼触摸 T4 |
| ADC1_CH4 | GPIO6 | 兼触摸 T5 |
| ADC1_CH5 | GPIO7 | 兼触摸 T6 |
| ADC1_CH6 | GPIO8 | 兼触摸 T7 |
| ADC1_CH7 | GPIO9 | 兼触摸 T8 |
| ADC1_CH8 | GPIO10 | 兼触摸 T9 |
| ADC1_CH9 | GPIO11 | 兼触摸 T10 |
| ADC2_CH0 | GPIO13 | WiFi 使用时不可靠 |
| ADC2_CH1 | GPIO14 | WiFi 使用时不可靠 |
| ADC2_CH2 | GPIO15 | WiFi 使用时不可靠 |
| ADC2_CH3 | GPIO16 | WiFi 使用时不可靠 |
| ADC2_CH4 | GPIO17 | WiFi 使用时不可靠 |
| ADC2_CH5 | GPIO18 | WiFi 使用时不可靠 |
| ADC2_CH6 | GPIO19 | USB Type-C 引脚，通常不可用 |
| ADC2_CH7 | GPIO20 | USB Type-C 引脚，通常不可用 |
| ADC2_CH8 | GPIO21 | |

**关键约束**：ADC2 通道在 WiFi 开启时不可靠，优先使用 ADC1。

### Touch（电容触摸）

每个触摸通道绑定固定 GPIO：

| 通道 | 绑定 GPIO |
|------|----------|
| T1 | GPIO1 |
| T2 | GPIO2 |
| T3 | GPIO4 |
| T4 | GPIO5 |
| T5 | GPIO6 |
| T6 | GPIO7 |
| T7 | GPIO8 |
| T8 | GPIO9 |
| T9 | GPIO10 |
| T10 | GPIO11 |
| T11 | GPIO12 |
| T12 | GPIO13 |
| T13 | GPIO14 |
| T14 | GPIO15 |

---

## 二、软件可配置的外设（通过 GPIO 矩阵映射）

以下外设可以映射到**几乎任意 GPIO**，由代码中的 `pin_config.h` 决定：

| 外设 | 灵活度 | 说明 |
|------|--------|------|
| **I2C** | 任意 GPIO | Wire / Wire1 的 SDA/SCL 可任意指定 |
| **SPI** | 任意 GPIO | MOSI/MISO/SCK/CS 可任意指定 |
| **UART** | 任意 GPIO | UART1/UART2 的 TX/RX 可任意指定（UART0 固定为 USB CDC） |
| **PWM (LEDC)** | 任意 GPIO | 8 个通道，频率 1Hz-40MHz，分辨率 1-16 位 |
| **RMT** | 大部分 GPIO | 用于 WS2812 等协议，GPIO48 常用但非唯一 |
| **GPIO 输入/输出** | 任意 GPIO | 基本数字 IO |

**结论**：比赛时根据外设需求灵活分配引脚，不需要预先固定。

---

## 三、引脚规划流程（比赛时使用）

比赛时拿到外设需求后，按以下步骤分配引脚：

### Step 1: 列出所有外设需求

```
例：
- OLED (I2C) → 需要 SDA + SCL
- 电机 (PWM) → 需要 1-2 个 PWM 引脚
- 编码器 → 需要 2 个 GPIO 输入
- 电池电压 (ADC) → 需要 1 个 ADC 引脚
```

### Step 2: 先分配硬件锁定的外设

ADC 必须用固定引脚，先确定：
```
电池电压检测 → ADC1_CH0 (GPIO1)  ← 只能用这个引脚
```

### Step 3: 再分配灵活外设

I2C/SPI/UART/PWM 从剩余 GPIO 中自由选择：
```
OLED SDA → GPIO8
OLED SCL → GPIO9
电机 PWM → GPIO15
编码器 A → GPIO38
编码器 B → GPIO39
```

### Step 4: 冲突检测

检查是否有：
- 同一 GPIO 被多个外设占用
- 禁用引脚 (GPIO 26-37) 被误分配
- STRAP 引脚 (GPIO45/46) 被随意使用
- ADC2 引脚在 WiFi 场景下使用
- USB 引脚 (GPIO19/20) 被占用

### Step 5: 生成 pin_config.h

```c
#ifndef PIN_CONFIG_H
#define PIN_CONFIG_H

// YD-ESP32-S3 V1.4 板载固定（不可修改）
#define PIN_BOOT            0       // BOOT 按键
#define PIN_RGB             48      // 板载 WS2812B RGB LED

// 用户外设（根据实际接线填写）
#define PIN_OLED_SDA        8
#define PIN_OLED_SCL        9
#define PIN_MOTOR_PWM       15
#define PIN_ENCODER_A       38
#define PIN_ENCODER_B       39
#define PIN_BATTERY_ADC     1   // ADC1_CH0

#endif
```

---

## 四、常见错误

| 错误 | 正确做法 |
|------|---------|
| 使用 GPIO 26-37 | 严禁！连接内部 Flash/PSRAM，系统崩溃 |
| 把 I2C 引脚写死为 GPIO21/22 | I2C 可以用任意 GPIO，由 pin_config.h 决定 |
| 用 ADC2 + WiFi | ADC2 在 WiFi 开启时不可靠，优先 ADC1 |
| 占用 GPIO19/20 | 这是 USB 引脚，除非明确不用 USB 否则保留 |
| GPIO45/46 外接强拉电阻 | STRAP 引脚，仅作输出 |
| COM 口使用 GPIO19/20 | COM 口是 GPIO43/44 (CH343P) |
| 把 ADC 引脚当普通 GPIO 用 | 可以，但浪费了 ADC 能力，且部分兼触摸 |
