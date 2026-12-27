**English** | [简体中文](README.md)

# Round LED Clock

Watch the project demo video: [https://www.bilibili.com/video/BV1b54y187s4/](https://www.bilibili.com/video/BV1b54y187s4/)

### Project Overview

Based on the original open-source project **Round-LED-Clock**: [https://github.com/leonvandenbeukel/Round-LED-Clock](https://github.com/leonvandenbeukel/Round-LED-Clock)

This repository is an improved version with the following enhancements:

1. Refactored the main firmware and comments for clarity.
2. Fixed an issue where the original firmware would freeze after running for a period of time.
3. Switched the NTP server to a reliable domestic server (Alibaba Cloud) for more stable time syncing in China.
4. Added **SmartConfig** support so you can configure Wi-Fi credentials from your smartphone on first boot.
5. Added a capacitive touch button to reset Wi-Fi credentials (and leave room for future functions).
6. Redesigned the controller enclosure 3D model to be smaller and include a dedicated mounting cutout for the TTP223 touch sensor module.

### Hardware Architecture

**Bill of Materials:**

1. ESP8266 Wemos D1 Mini development board
2. TTP223 capacitive touch button module
3. 1 m WS2812 addressable LED strip (60 LEDs/m)
4. 3D-printed enclosure parts

**Wiring Diagram:**

![Wiring Diagram](%E8%AF%B4%E6%98%8E/1.png)

**Power Supply:**

Powered through the Micro-USB port on the ESP8266 D1 Mini board. A `5V / 2A` power adapter is recommended.

### Software Setup

Developed with **Arduino IDE 1.8.13**.

> **Note:** Arduino IDE does not include ESP8266 board support out of the box. You must install the ESP8266 board package as well as the `NTPClient` and `FastLED` libraries before compiling.

**1. Install the ESP8266 Board Package:**

In **File → Preferences → Additional Boards Manager URLs**, add:

```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```

![Arduino IDE Preferences - Additional Boards Manager URLs](images_en/arduino_preferences.jpg)

Open **Boards Manager**, search for `esp8266`, and click **Install**:

![Arduino IDE Boards Manager - Install esp8266](images_en/arduino_board_manager.png)

Select the **LOLIN(WEMOS) D1 R2 & mini** board and matching upload parameters under **Tools**:

![Arduino IDE Tools - Board Settings](images_en/arduino_board_settings.jpg)

**2. Install Required Libraries:**

Open **Library Manager**, search for `NTPClient` and `FastLED`, and install both:

![Arduino IDE Library Manager - NTPClient](images_en/arduino_lib_ntpclient.jpg)

![Arduino IDE Library Manager - FastLED](images_en/arduino_lib_fastled.png)

### Usage Instructions

1. **First-time Wi-Fi Setup**: Keep your phone near the clock, open WeChat, and follow the official account `"安可信科技"` (Ai-Thinker Technology). Tap `"微信配网"` (WeChat Wi-Fi Setup) in the bottom-right menu, or scan the QR code below with WeChat to send your Wi-Fi credentials.
   - Make sure your phone is connected to the **same Wi-Fi network** you want the clock to join.
   - The ESP8266 chip only supports **2.4 GHz** Wi-Fi networks (5 GHz / 5.8 GHz networks are not supported).

![WeChat SmartConfig QR Code](%E8%AF%B4%E6%98%8E/6.png)

2. **Reset Wi-Fi Credentials**: Press and hold the capacitive touch button for `5 seconds` to clear the saved Wi-Fi credentials and reboot.
3. **LED Ring Status Indicators**:
   - **Solid White**: Waiting for Wi-Fi provisioning (SmartConfig).
   - **Solid Red**: Connecting to Wi-Fi.
   - **Solid Green**: Connected to Wi-Fi and syncing time with the NTP server.

### Contributors

1. Lyu Tong (吕桐)
