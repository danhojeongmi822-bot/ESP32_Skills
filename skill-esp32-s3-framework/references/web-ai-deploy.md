# Web AI 部署指南 — ESP32-S3 + 大模型 API

> **可选功能**：本指南用于在 ESP32-S3 上部署 Web 聊天界面，连接 OpenAI 兼容 API（如小米 MiMo、ChatGPT、DeepSeek 等），实现通过浏览器与大模型对话并控制硬件。

---

## 适用场景

- 用户希望通过手机/电脑浏览器与 ESP32 对话
- 用户希望通过自然语言控制 LED、GPIO、传感器等硬件
- 用户有大模型 API Key（OpenAI 兼容格式）

## 不适用场景

- 不需要 Web 界面的纯固件项目
- 没有 WiFi 环境
- 没有大模型 API Key

---

## 架构概览

```
浏览器/手机 ←→ WebSocket ←→ ESP32-S3 (Web Server) ←→ HTTPS ←→ 大模型 API
                              ↓
                          WS2812 / GPIO / 传感器
```

### 数据流

1. 用户在 Web 界面输入自然语言消息
2. ESP32 通过 WiFi 将消息发送到大模型 API（HTTPS POST）
3. 大模型返回回复（包含硬件控制指令）
4. ESP32 解析指令，执行硬件操作
5. 将 AI 回复和硬件状态返回给 Web 界面

---

## 依赖库

```ini
; platformio.ini
lib_deps =
    esp32async/ESPAsyncWebServer@^3.6.0
    bblanchon/ArduinoJson@^7.0.0
    adafruit/Adafruit NeoPixel@^1.12.0    ; 如果控制 WS2812
```

---

## 模块结构

```
lib/
├── web_chat/           # WebSocket 服务器 + 聊天页面
│   ├── web_chat.h
│   └── web_chat.cpp
├── mimo_client/        # 大模型 API 客户端（OpenAI 兼容）
│   ├── mimo_client.h
│   └── mimo_client.cpp
├── cmd_parser/         # AI 指令解析器
│   ├── cmd_parser.h
│   └── cmd_parser.cpp
└── led_anim/           # LED 动画状态机（非阻塞）
    ├── led_anim.h
    └── led_anim.cpp
```

---

## 配置文件

### include/config.h

```c
#ifndef CONFIG_H
#define CONFIG_H

// WiFi
#define WIFI_SSID       "你的WiFi名称"
#define WIFI_PASSWORD   "你的WiFi密码"

// 大模型 API（OpenAI 兼容格式）
#define MIMO_API_BASE   "https://api.openai.com/v1"     // 或其他兼容 API
#define MIMO_API_KEY    "你的APIKey"
#define MIMO_MODEL      "gpt-4o-mini"                    // 或其他模型名
#define MIMO_MAX_TOKENS 1024

// System Prompt（定义 AI 的硬件控制能力）
#define SYSTEM_PROMPT \
"你是ESP32-S3控制助手。你可以控制连接在GPIO48上的WS2812 RGB LED。\n\n" \
"当用户要求控制LED时，请在回复中包含JSON格式的行为描述指令。\n\n" \
"支持的模式（mode）：\n" \
"- solid: 常亮，参数 color\n" \
"- blink: 闪烁，参数 color, period(毫秒), duty(亮占比0-100)\n" \
"- breathe: 呼吸灯，参数 color, period(毫秒)\n" \
"- fade: 颜色渐变，参数 colors(颜色数组), period(毫秒)\n" \
"- rainbow: 彩虹循环，参数 period(毫秒)\n" \
"- off: 关闭\n\n" \
"格式：<cmd>{\"mode\":\"blink\",\"color\":{\"r\":255,\"g\":0,\"b\":0},\"period\":2000,\"duty\":50,\"loop\":true}</cmd>\n\n" \
"请用自然语言回复用户，同时在回复末尾附上控制指令。" \
"如果用户没有要求控制硬件，不要输出任何指令。"

// 超时
#define WIFI_CONNECT_TIMEOUT_MS  15000
#define API_TIMEOUT_MS           30000

#endif
```

### include/pin_config.h

```c
#ifndef PIN_CONFIG_H
#define PIN_CONFIG_H

#define PIN_RGB             48      // WS2812 RGB LED
#define RGB_NUM_PIXELS      1
#define RGB_BRIGHTNESS      50

#endif
```

---

## AI 行为描述语言

### 设计理念

AI 不是执行预定义命令，而是**描述任意硬件行为**。ESP32 解释器执行这些描述。

### 指令格式

```json
{
  "mode": "solid|blink|breathe|fade|rainbow|off",
  "color": {"r": 255, "g": 0, "b": 0},
  "color2": {"r": 0, "g": 0, "b": 255},
  "colors": [{"r":255,"g":0,"b":0}, {"r":0,"g":0,"b":255}],
  "period": 2000,
  "duty": 50,
  "loop": true,
  "count": 0
}
```

### 用户输入 → AI 指令映射

| 用户说 | AI 生成的指令 |
|--------|-------------|
| "把灯变成红色" | `mode:solid, color:red` |
| "以两秒间隔闪烁" | `mode:blink, period:2000` |
| "快闪警告" | `mode:blink, period:200, duty:50` |
| "呼吸灯" | `mode:breathe, period:3000` |
| "彩虹循环" | `mode:rainbow, period:3000` |
| "闪烁5次后常亮" | `mode:blink, count:5, loop:false` |
| "关灯" | `mode:off` |

### 关键：System Prompt 要教 AI 理解意图

System Prompt 不是列出固定命令，而是告诉 AI：
- 有哪些模式可用
- 每个模式的参数含义
- **根据用户自然语言描述灵活组合参数**
- 用户说"快闪"→短 period，"慢闪"→长 period

---

## 核心模块 API

### web_chat.h

```c
typedef void (*web_chat_msg_cb_t)(const char* user_msg, char* response, size_t max_len);

int  web_chat_init(uint16_t port);           // 初始化 Web 服务器
void web_chat_set_msg_cb(web_chat_msg_cb_t cb);  // 设置消息回调
void web_chat_handle(void);                  // 在 loop() 中调用
void web_chat_broadcast_status(const char* status_json);  // 广播状态
```

### mimo_client.h

```c
int mimo_client_init(const char* api_base, const char* api_key, const char* model);
int mimo_chat(const char* messages_json, char* response, size_t max_len);
int mimo_send(const char* user_msg, const char* system_prompt, char* response, size_t max_len);
```

### cmd_parser.h

```c
bool cmd_parse(char* text, led_anim_cmd_t* cmd);  // 从 AI 回复提取 <cmd> JSON
```

### led_anim.h

```c
int  led_anim_init(uint8_t pin, uint8_t num_pixels, uint8_t brightness);
void led_anim_set(const led_anim_cmd_t* cmd);
void led_anim_off(void);
void led_anim_update(void);  // 在 loop() 中非阻塞调用
```

---

## main.cpp 编排模板

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <ArduinoJson.h>
#include "config.h"
#include "pin_config.h"
#include "led_anim.h"
#include "mimo_client.h"
#include "cmd_parser.h"
#include "web_chat.h"

// 消息回调
static void on_user_message(const char* user_msg, char* response, size_t max_len) {
    // 1. 构建 messages JSON（含历史）
    // 2. 调用 mimo_chat()
    // 3. cmd_parse() 提取指令
    // 4. led_anim_set() 执行
    // 5. 返回 AI 回复
}

void setup() {
    Serial.begin(115200);
    led_anim_init(PIN_RGB, RGB_NUM_PIXELS, RGB_BRIGHTNESS);

    // WiFi 连接
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    // ... 等待连接 ...

    // 初始化 API 客户端
    mimo_client_init(MIMO_API_BASE, MIMO_API_KEY, MIMO_MODEL);

    // 初始化 Web 服务器
    web_chat_init(80);
    web_chat_set_msg_cb(on_user_message);
}

void loop() {
    led_anim_update();    // 非阻塞动画更新
    web_chat_handle();    // WebSocket 维护
}
```

---

## 关键注意事项

### 1. HTTPS 请求必须用 FreeRTOS 任务

**问题**：`HTTPClient::POST()` 是阻塞调用，会触发看门狗超时导致 ESP32 崩溃。

**解决**：在 WebSocket 回调中不直接调用 API，而是创建 FreeRTOS 任务：

```c
static void _chat_task(void* param) {
    // 在这里调用 mimo_chat()
    vTaskDelete(NULL);
}

// WebSocket 回调中：
xTaskCreatePinnedToCore(_chat_task, "chat_api", 8192, params, 1, NULL, 0);
```

### 2. ArduinoJson v7 API

```c
// v7 正确写法
JsonObject obj = array.add<JsonVariant>().to<JsonObject>();

// v6 写法（v7 中已废弃）
JsonObject obj = array.add<JsonObject>();  // 不要用
```

### 3. 对话历史管理

保留最近几轮对话作为上下文，让 AI 能理解连续对话：

```c
#define MAX_HISTORY 6
static char _history[MAX_HISTORY][2048];
```

### 4. 指令标签格式

AI 在回复中嵌入 `<cmd>...</cmd>` 标签，ESP32 解析后移除标签，只显示纯文本给用户。

### 5. Web 页面用 PROGMEM 内嵌

HTML/CSS/JS 存储为 `const char[] PROGMEM`，避免依赖 LittleFS 文件系统。

---

## 扩展方向

| 扩展 | 说明 |
|------|------|
| 多硬件控制 | 在 System Prompt 中添加 GPIO、PWM、传感器的描述 |
| Function Calling | 如果 API 支持，使用 OpenAI function calling 格式 |
| 流式响应 | 使用 SSE 流式返回，提升用户体验 |
| OTA 更新 | 通过 Web 界面上传新固件 |
| 多用户 | 支持多个 WebSocket 客户端同时连接 |
| LittleFS | Web 页面存储在文件系统中，支持热更新 |

---

## 完整项目参考

完整实现见 `ESP32_Tset` 项目：
- `Test/src/main.cpp` — 主程序
- `Test/lib/web_chat/` — WebSocket 服务器
- `Test/lib/mimo_client/` — API 客户端
- `Test/lib/cmd_parser/` — 指令解析器
- `Test/lib/led_anim/` — LED 动画状态机
- `Test/include/config.h` — 配置文件
