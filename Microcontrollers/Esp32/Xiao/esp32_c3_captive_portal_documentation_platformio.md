# ESP32-C3 Captive Portal & Documentation Web Server (PlatformIO)

This guide documents the complete process of setting up a **PlatformIO** project for an **ESP32-C3** microcontroller and deploying a standalone Wi-Fi Access Point (`WIFI_AP`) with a captive portal web server for hosting editable step-by-step notes.

## 1. Prerequisites

* **Hardware:** ESP32-C3 development board (e.g., ESP32-C3-DevKitM-1, SuperMini, etc.) and a data-capable USB cable.
* **Software:** Visual Studio Code with the **PlatformIO IDE** extension installed (or PlatformIO Core CLI).

## 2. Create & Configure the PlatformIO Project

### Step 1: Initialize a New Project

1. Open **VS Code** and click the **PlatformIO** icon in the left Activity Bar.
2. Select **PIO Home → Open → + New Project**.
3. Configure the project settings:
   * **Name:** `esp32c3-captive-portal`
   * **Board:** `Espressif ESP32-C3-DevKitM-1` (`esp32-c3-devkitm-1`)
   * **Framework:** `Arduino`
4. Click **Finish** and wait for PlatformIO to download the `espressif32` platform and toolchain.

### Step 2: Configure `platformio.ini`

Open `platformio.ini` in the root of your project and update it to match the following configuration:

```ini
[env:esp32c3]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
monitor_speed = 115200

; Enable native USB CDC serial output on boards using the ESP32-C3's built-in USB
build_flags =
  -DARDUINO_USB_MODE=1
  -DARDUINO_USB_CDC_ON_BOOT=1
```

> **Note on USB-to-UART Bridges:** If your board uses a dedicated USB-to-serial bridge chip (such as CH340 or CP2102) instead of native USB on the ESP32-C3, remove the `build_flags` lines if Serial Monitor output is missing or garbled.

## 3. Application Code (`src/main.cpp`)

Replace the contents of `src/main.cpp` with the following code. It creates a local Wi-Fi network (`ESP32C3-Setup`), runs a wildcard DNS server on port `53` to trigger captive portal detection on phones and laptops, and serves an HTTP web page on port `80` where documentation steps can be edited and viewed.

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <WebServer.h>
#include <DNSServer.h>

const char* AP_SSID     = "ESP32C3-Setup";
const char* AP_PASSWORD = "ChangeMe123"; // Must be at least 8 characters, or nullptr for open Wi-Fi

const byte DNS_PORT = 53;
String docsText = "1. Connect to ESP32C3-Setup Wi-Fi\n2. Open http://192.168.4.1\n3. Update steps here";

DNSServer dnsServer;
WebServer server(80);

String escapeHtml(const String& input) {
  String out;
  out.reserve(input.length() + 16);
  for (size_t i = 0; i < input.length(); i++) {
    char c = input[i];
    if (c == '&')      out += "&amp;";
    else if (c == '<') out += "&lt;";
    else if (c == '>') out += "&gt;";
    else if (c == '"') out += "&quot;";
    else               out += c;
  }
  return out;
}

String buildHtmlPage() {
  String safeText = escapeHtml(docsText);
  String html = "<!DOCTYPE html><html><head>"
                "<meta name='viewport' content='width=device-width, initial-scale=1'>"
                "<title>ESP32-C3 Documentation Steps</title>"
                "<style>"
                "body{font-family:system-ui,sans-serif;max-width:560px;margin:32px auto;padding:0 16px;}"
                "textarea{width:100%;height:180px;font-family:monospace;font-size:14px;padding:10px;"
                "box-sizing:border-box;border:1px solid #ccc;border-radius:6px;}"
                ".btn{margin-top:12px;padding:12px 20px;font-size:16px;background:#0b57d0;"
                "color:#fff;border:none;border-radius:6px;cursor:pointer;}"
                ".box{background:#f5f7fa;padding:14px;border-radius:6px;white-space:pre-wrap;"
                "font-family:monospace;margin-top:16px;border:1px solid #e0e4eb;}"
                "</style></head><body>"
                "<h1>Documentation Steps</h1>"
                "<form action='/save' method='POST'>"
                "<textarea name='steps' placeholder='Write the steps you took...'>" + safeText + "</textarea>"
                "<button class='btn' type='submit'>Save Steps</button>"
                "</form>"
                "<h2>Current Saved Steps</h2>"
                "<div class='box'>" + safeText + "</div>"
                "</body></html>";
  return html;
}

void handleRoot() {
  server.send(200, "text/html", buildHtmlPage());
}

void handleSave() {
  if (server.hasArg("steps")) {
    docsText = server.arg("steps");
    Serial.println("--- Updated Documentation Steps ---");
    Serial.println(docsText);
  }
  server.sendHeader("Location", "/");
  server.send(303);
}

void handleNotFound() {
  server.sendHeader("Location", "http://192.168.4.1/", true);
  server.send(302, "text/plain", "");
}

void setup() {
  Serial.begin(115200);

  WiFi.mode(WIFI_AP);
  WiFi.softAP(AP_SSID, AP_PASSWORD);

  IPAddress apIP = WiFi.softAPIP();
  Serial.print("AP started! SSID: ");
  Serial.println(AP_SSID);
  Serial.print("Connect to IP: http://");
  Serial.println(apIP);

  dnsServer.start(DNS_PORT, "*", apIP);

  server.on("/", handleRoot);
  server.on("/generate_204", handleRoot);
  server.on("/hotspot-detect.html", handleRoot);
  server.on("/ncsi.txt", handleRoot);
  server.on("/connecttest.txt", handleRoot);
  server.on("/save", HTTP_POST, handleSave);
  server.onNotFound(handleNotFound);

  server.begin();
  Serial.println("Documentation captive portal started");
}

void loop() {
  dnsServer.processNextRequest();
  server.handleClient();
}
```

## 4. Building, Flashing & Accessing the Web Page

1. **Build & Upload Firmware:**
   * Connect your ESP32-C3 via USB.
   * Click the **Upload** arrow (`→`) in the bottom PlatformIO status bar, or run via terminal:
     ```bash
     pio run -t upload
     ```
2. **Verify Startup via Serial Monitor:**
   * Click the **Serial Monitor** plug icon in the bottom status bar, or run:
     ```bash
     pio device monitor -b 115200
     ```
   * Confirm the logs show `AP started! SSID: ESP32C3-Setup` and `Connect to IP: http://192.168.4.1`.
3. **Connect to the ESP32-C3 Wi-Fi Network:**
   * Open Wi-Fi settings on your phone or computer.
   * Select **`ESP32C3-Setup`** and enter the password **`ChangeMe123`**.
   * If prompted that the network has no internet connection, choose to stay connected.
4. **Open the Documentation Page:**
   * Your device should automatically open the captive portal popup window.
   * If it does not open automatically, open a web browser and navigate manually to **`http://192.168.4.1`** (ensure you use `http://`, not `https://`).
5. **Edit & View Steps:**
   * Enter your documentation notes in the text box and click **Save Steps**.
   * The saved steps will immediately display below the form and remain stored in RAM until the board is powered off or reset.

## 5. Key Technical Notes

* **Built-In Libraries Only:** `WiFi.h`, `WebServer.h`, and `DNSServer.h` are bundled with the `espressif32` Arduino framework, so no extra `lib_deps` entries are needed in `platformio.ini`.
* **No External LED Required:** All onboard LED toggling is omitted because many ESP32-C3 boards only include a hardwired power/status indicator LED.
* **Volatile Storage (RAM):** `docsText` is stored in a `String` variable in RAM. Power-cycling or pressing the `RST` button on the ESP32-C3 resets the text back to the default string in `src/main.cpp`.
* **Password Length Requirement:** ESP32 SoftAP WPA2 passwords must be at least **8 characters** long; shorter passwords will prevent the Access Point from starting properly.