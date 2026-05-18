# ESP32 Arduino 官方例程索引

> 本地路径: `~/.platformio/packages/framework-arduinoespressif32/libraries/`
> 检索方式: `grep -rl "关键词" <路径> --include="*.ino"`

---

## 芯片级例程 (ESP32/examples/)

### GPIO

| 例程 | 路径 | 功能 |
|------|------|------|
| BlinkRGB | GPIO/BlinkRGB/ | WS2812B RGB LED (neopixelWrite) |
| GPIOInterrupt | GPIO/GPIOInterrupt/ | GPIO 中断 |
| FunctionalInterrupt | GPIO/FunctionalInterrupt/ | 功能性中断回调 |
| FunctionalInterruptStruct | GPIO/FunctionalInterruptStruct/ | 中断结构体 |

### 模拟输出 (PWM)

| 例程 | 路径 | 功能 |
|------|------|------|
| LEDCSoftwareFade | AnalogOut/LEDCSoftwareFade/ | LEDC PWM 渐变 |
| ledcWrite_RGB | AnalogOut/ledcWrite_RGB/ | PWM RGB 控制 |
| ledcFrequency | AnalogOut/ledcFrequency/ | PWM 频率设置 |

### 串口

| 例程 | 路径 | 功能 |
|------|------|------|
| Serial | Serial/ | 基本串口通信 |
| HWCDC_Events | HWCDC_Events/ | USB CDC 事件 |

### 触摸

| 例程 | 路径 | 功能 |
|------|------|------|
| TouchButton | Touch/TouchButton/ | 电容触摸按键 |
| TouchButtonV2 | Touch/TouchButtonV2/ | 触摸按键 V2 |

### 定时器

| 例程 | 路径 | 功能 |
|------|------|------|
| Timer | Timer/ | 硬件定时器 |

### 其他

| 例程 | 路径 | 功能 |
|------|------|------|
| ChipID | ChipID/ | 读取芯片 ID |
| DeepSleep | DeepSleep/ | 深度睡眠 |
| ESPNow | ESPNow/ | ESP-NOW 通信 |
| FreeRTOS | FreeRTOS/ | RTOS 任务 |
| RMT | RMT/ | RMT 驱动 |
| TWAI | TWAI/ | CAN 总线 |
| ResetReason | ResetReason/ | 复位原因 |
| Camera | Camera/ | 摄像头 |
| I2S | I2S/ | 音频接口 |

---

## 通信库例程

### WiFi (WiFi/examples/)

| 例程 | 功能 |
|------|------|
| WiFiClient | WiFi 客户端连接 |
| WiFiClientBasic | 基本 WiFi 客户端 |
| WiFiClientConnect | WiFi 连接 |
| WiFiClientStaticIP | 静态 IP |
| WiFiClientEnterprise | 企业级 WiFi |
| WiFiAccessPoint | WiFi AP 模式 |
| WiFiScan | WiFi 扫描 |
| WiFiScanDualAntenna | 双天线扫描 |
| WiFiSmartConfig | SmartConfig 配网 |
| WiFiUDPClient | UDP 通信 |
| WiFiTelnetToSerial | Telnet 转串口 |
| WiFiMulti | 多 WiFi 自动切换 |
| WiFiIPv6 | IPv6 |
| WPS | WPS 配网 |
| FTM | 测距 |

### BLE (BLE/examples/)

| 例程 | 功能 |
|------|------|
| BLE_server | BLE 服务端 |
| BLE_client | BLE 客户端 |
| BLE_server_multiconnect | 多连接服务端 |
| BLE_uart | BLE 串口 |

### 蓝牙串口 (BluetoothSerial/examples/)

| 例程 | 功能 |
|------|------|
| SerialToSerialBTM | 蓝牙串口主 |
| SerialToSerialBTS | 蓝牙串口从 |
| GetMACAddress | 获取 MAC 地址 |

---

## 存储库例程

### Preferences (NVS)

| 例程 | 路径 | 功能 |
|------|------|------|
| StartCounter | Preferences/examples/StartCounter/ | NVS 计数器 |
| Prefs2Struct | Preferences/examples/Prefs2Struct/ | NVS 结构体存储 |

### 文件系统

| 库 | 例程 | 功能 |
|----|------|------|
| LittleFS | LittleFS/examples/ | LittleFS 文件系统 |
| SPIFFS | SPIFFS/examples/ | SPIFFS 文件系统 |
| FFat | FFat/examples/ | FAT 文件系统 |
| SD | SD/examples/ | SD 卡 |
| SD_MMC | SD_MMC/examples/ | SD MMC 接口 |

---

## 网络库例程

| 库 | 例程 | 功能 |
|----|------|------|
| WebServer | WebServer/examples/ | HTTP 服务器 |
| HTTPClient | HTTPClient/examples/ | HTTP 客户端 |
| HTTPUpdate | HTTPUpdate/examples/ | OTA HTTP 更新 |
| HTTPUpdateServer | HTTPUpdateServer/examples/ | OTA Web 更新 |
| ArduinoOTA | ArduinoOTA/examples/ | Arduino OTA 更新 |
| DNSServer | DNSServer/examples/ | DNS 服务器 |
| Ethernet | Ethernet/examples/ | 以太网 |

---

## 其他库例程

| 库 | 例程 | 功能 |
|----|------|------|
| Wire | Wire/examples/ | I2C 通信 |
| SPI | SPI/examples/ | SPI 通信 |
| EEPROM | EEPROM/examples/ | EEPROM 模拟 |
| Ticker | Ticker/examples/ | 软件定时器 |
| I2S | I2S/examples/ | 音频接口 |
| USB | USB/examples/ | USB 功能 |
| Update | Update/examples/ | 固件更新 |
| RainMaker | RainMaker/examples/ | ESP RainMaker |
| Insights | Insights/examples/ | ESP Insights |
| SimpleBLE | SimpleBLE/examples/ | 简单 BLE |
| NetBIOS | NetBIOS/examples/ | NetBIOS |
| ESPmDNS | ESPmDNS/examples/ | mDNS |
