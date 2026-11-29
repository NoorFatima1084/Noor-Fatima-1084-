# ESP32 Wi-Fi Connection Using Static IP Address

**Course:** Embedded IoT Systems
**Instructor:** Dr. Nasir Mahmood
**Student:** Noor Fatima Malik (24-NTU-CS-FL-1084)
**Assignment:** Homework 3

---

## 1. Objective

The objective of this project is to connect an ESP32 to a Wi-Fi network using a **Static IP address** instead of DHCP.

In this project, I:

- Set the ESP32 to Station (STA) mode.
- Set the IP address, gateway, subnet mask and DNS manually using `WiFi.config()`.
- Connected to Wi-Fi using `WiFi.begin()`.
- Checked the connection using `WiFi.status()` and `WL_CONNECTED`.
- Printed the network details on the Serial Monitor.

---

## 2. Hardware / Simulation Setup

| Item | Details |
|---|---|
| Board | ESP32 DevKit (`board-esp32-devkit-c-v4` in Wokwi) |
| Framework | Arduino |
| IDE | VS Code with PlatformIO |
| Simulator | Wokwi for VS Code |
| Serial speed | 115200 baud |

No extra hardware (LEDs, sensors, wires) is needed. Only the ESP32 board is used.

---

## 3. Wi-Fi Configuration

Wokwi has its own test Wi-Fi network. It does not have my home Wi-Fi, so the home router settings do not work in the simulator.

| Setting | Value |
|---|---|
| SSID | `Wokwi-GUEST` |
| Password | *(empty)* |
| Channel | 6 |

---

## 4. Static IP Parameters

These settings are used in `src/main.cpp` for the Wokwi simulation (Wokwi network: `10.13.37.x`):

| Parameter | Value |
|---|---|
| Static IP Address | `10.13.37.200` |
| Gateway | `10.13.37.1` |
| Subnet Mask | `255.255.255.0` |
| Primary DNS | `8.8.8.8` |
| Secondary DNS (optional) | `8.8.4.4` |

> **Note:** `WiFi.config()` is called **before** `WiFi.begin()`. If `WiFi.begin()` is called first, the ESP32 will take an IP from DHCP and the static settings will not be used.

---

## 5. Project Structure

```
ESP32-Static-IP-Homework/
├── src/
│   └── main.cpp        # Main program (Wokwi version)
├── include/
├── lib/
├── test/
├── platformio.ini      # PlatformIO settings
├── wokwi.toml          # Wokwi settings
├── diagram.json        # Wokwi circuit (ESP32 board)
├── .gitignore
└── README.md
```

---

## 6. How the Program Works

1. Include the `WiFi.h` library.
2. Define the SSID, password, static IP, gateway, subnet mask and DNS.
3. Start the Serial Monitor.
4. Set Station mode with `WiFi.mode(WIFI_STA)`.
5. Set the static IP with `WiFi.config(local_IP, gateway, subnet, primaryDNS, secondaryDNS)`.
6. Connect with `WiFi.begin(ssid, password, 6)`.
7. Wait in a loop until `WiFi.status() == WL_CONNECTED` (maximum 20 seconds).
8. Print the connection status and network details.

---

## 7. How to Run the Project

### Run in Wokwi (VS Code)

1. Install **VS Code**, the **PlatformIO IDE** extension and the **Wokwi Simulator** extension.
2. Activate the Wokwi license: press `F1` and select **Wokwi: Request a New License**.
3. Clone or download this repository and open the project folder in VS Code.
4. Build the project: click the **PlatformIO: Build** (tick) button.
   This creates `.pio/build/esp32dev/firmware.bin` and `firmware.elf`.
5. Open `diagram.json` and click the green **Start Simulation** button.
6. Open the Serial Monitor in the Wokwi terminal and check the output.

### Run on a real ESP32 board

1. Open `src/main.cpp` and replace the Wi-Fi name, password and network values with your own router settings. The static IP must be in your router's subnet and must not be used by another device.
2. Connect the ESP32 with a USB cable.
3. Click **PlatformIO: Upload**, then **PlatformIO: Serial Monitor**.

> I also tested this program on a real ESP32 board with my home router (static IP `192.168.1.200`). The real-board version is available in the commit history of this repository. My Wi-Fi name and password are not uploaded for security.

---

## 8. Expected Output

### Wokwi simulation

```
ESP32 Static IP Homework
------------------------
Static IP Configured Successfully!
Connecting to WiFi...
.
WiFi Connected Successfully!
------------------------
Network Configuration
IP Address: 10.13.37.200
Gateway: 10.13.37.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4
------------------------
```

### Real ESP32 board (home router)

```
Connecting to WiFi...
WiFi Connected Successfully!

Network Configuration:
IP Address: 192.168.1.200
Gateway: 192.168.1.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4
```

---

## 9. Problem and Solution

**Problem:** At first, the ESP32 did not connect in Wokwi. The Serial Monitor showed `WiFi Status Code: 1` (`WL_NO_SSID_AVAIL`), which means the Wi-Fi name was not found.

**Reason:** Wokwi does not have my home Wi-Fi network, and the `192.168.1.x` addresses do not belong to the Wokwi network.

**Solution:** I used the `Wokwi-GUEST` network (no password) and Wokwi-compatible addresses (`10.13.37.200` and gateway `10.13.37.1`). After this, the ESP32 connected successfully.

---

## 10. DHCP vs Static IP (Short Summary)

| Point | DHCP | Static IP |
|---|---|---|
| IP assignment | Automatic, by the router | Manual, set in the code |
| Address | Can change | Always the same |
| Good for | Simple sensor devices | Web servers, MQTT brokers, gateways |
| Risk | Address may change | IP conflict if two devices use the same IP |

---

## 11. Author

**Noor Fatima Malik**
Roll No: 24-NTU-CS-FL-1084
National Textile University, Department of Computer Science