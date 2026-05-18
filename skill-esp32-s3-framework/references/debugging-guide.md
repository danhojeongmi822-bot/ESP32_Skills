# ESP32-S3 AI 调试流程

## 调试循环

### Step 1: 编写调试代码

在 main.cpp 或模块中添加串口打印：

```c
Serial.printf("[DEBUG] Sensor: %d\n", value);
Serial.printf("[ERROR] Init failed: %s\n", reason);
Serial.printf("[OK] WiFi connected: %s\n", ip);
Serial.printf("[WARN] Low memory: %d KB\n", ESP.getFreeHeap()/1024);
```

打印规范：
- 带前缀标签：`[DEBUG]` / `[ERROR]` / `[OK]` / `[WARN]`
- 每行一个完整信息
- 计数值 `%d`，电压 `%.2f`，字符串 `%s`

### Step 2: 编译烧录

```bash
pio run --target upload --upload-port COM9
```

烧录失败 → 命令用户：
```
请执行以下操作：
1. 按住开发板上的 BOOT 按键
2. 保持按住的同时按 RESET 按键
3. 松开 RESET，然后松开 BOOT
4. 告诉我已完成，我重新烧录
```

### Step 3: 读取串口

```bash
pio device monitor --port COM9 --baud 115200 --filter time
```

- 启动后等待 5 秒
- 扫描 `[DEBUG]` / `[ERROR]` / `[OK]` / `[WARN]` 标签
- 与预期结果对比

### Step 4: 判断结果

| 情况 | 动作 |
|------|------|
| 输出符合预期 | 标记功能正常，清理调试代码 |
| 输出错误值 | 修改代码逻辑，重新烧录 |
| 无任何输出 | 检查 Serial.begin() 和波特率 |
| 输出乱码 | 检查波特率是否匹配 |
| 编译错误 | 读取错误信息，修复 |

### Step 5: 命令用户操作

```
请执行：[具体操作描述]
完成后回复我，我继续调试
```

常见场景：
- 按按键测试中断
- 倾斜开发板测试传感器
- 连接 WiFi 测试网络
- 查看 OLED 显示
- 拍照展示硬件

### Step 6: 调试完成后清理

**保留**：
- `[OK] Sensor initialized`
- `[INFO] WiFi connected`
- `LOG_I()` 输出

**删除**：
- `[DEBUG] value=123`
- 循环中高频打印（每帧/每秒多次）
- 临时变量打印

```bash
pio run                          # 重新编译确认
git add -A && git commit -m "feat(模块): 简短描述"
```

## test 层 — 永久调试模块

可复用的调试代码封装到 `test/` 目录（默认不编译）。

```bash
mkdir -p test/test_adc/
```

```c
// test/test_adc/test_adc.h
#ifndef TEST_ADC_H
#define TEST_ADC_H
#include <Arduino.h>
void test_adc_run(void);
#endif

// test/test_adc/test_adc.cpp
#include "test_adc.h"
#include "adc_mgr.h"
#include "pin_config.h"
void test_adc_run(void) {
    Serial.println("=== ADC 调试模式 ===");
    for (int i = 0; i < 10; i++) {
        int raw = adc_mgr_read(PIN_ADC);
        float voltage = adc_mgr_read_voltage(PIN_ADC);
        Serial.printf("[DEBUG] ADC: %d (%.2fV)\n", raw, voltage);
        delay(500);
    }
    Serial.println("=== ADC 调试完成 ===");
}
```

启用调试：`cp -r test/test_adc/ lib/` → main.cpp 调用 `test_adc_run()`
调试完成：`rm -rf lib/test_adc/`（test/ 目录保留）

## ESP32-S3 USB CDC 串口说明

- COM9 = USB CDC（Arduino Serial 输出）
- COM10 = UART0（boot 启动消息）
- 调试输出在 COM9 上
- 烧录端口可能是 COM10
