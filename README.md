# ESP32-C3 OLED Shutdown Button

ESP-IDF v6 project for an ESP32-C3 board with a tiny 0.42-inch SSD1306 OLED. The board sends UDP broadcast commands to Windows PCs in the local network. A small Windows agent receives the command and schedules or cancels a Windows shutdown timer.

Russian documentation: [README.ru.md](README.ru.md)

## Features

- ESP32-C3 firmware for ESP-IDF v6.x.
- 0.42-inch SSD1306 OLED layout, usually 72×40 pixels.
- One on-board button, usually BOOT/GPIO9.
- Timer choices: 1, 30, 60, 90, and 120 minutes.
- Short press changes the timer.
- Hold for about 0.9–2.5 seconds sends the shutdown command.
- Hold for 2.5+ seconds sends cancel, equivalent to `shutdown /a`.
- UDP broadcast, so no fixed PC IP addresses are needed.
- Agent replies with ACK packets; OLED shows the last responding IP suffix, for example `hit .102`.
- Windows agent can restrict commands by Wi-Fi SSID, client subnet, and optional token.
- Hidden autostart through Windows Task Scheduler.

## Repository layout

```text
.
├─ CMakeLists.txt
├─ sdkconfig.defaults
├─ main/
│  ├─ CMakeLists.txt
│  ├─ app_config.h
│  └─ main.c
├─ pc_agent/
│  ├─ windows_shutdown_agent.py
│  ├─ agent_config.json
│  ├─ allow_firewall_port_8765_admin.bat
│  ├─ install_autostart_current_user.bat
│  ├─ uninstall_autostart_current_user.bat
│  ├─ start_agent_visible.bat
│  └─ start_agent_hidden.vbs
├─ README.md
├─ README.ru.md
└─ LICENSE
```

## Hardware assumptions

Default settings are in `main/app_config.h`:

```c
#define BUTTON_GPIO 9
#define OLED_SDA_GPIO 5
#define OLED_SCL_GPIO 6
#define OLED_I2C_ADDR 0x3C
#define OLED_WIDTH 72
#define OLED_PAGES 5
#define OLED_COL_OFFSET 28
```

If your board has different OLED pins, address, or offset, edit `main/app_config.h`.

## ESP setup

Edit Wi-Fi credentials in `main/app_config.h`:

```c
#define WIFI_SSID       "YOUR_WIFI_NAME"
#define WIFI_PASSWORD   "YOUR_WIFI_PASSWORD"
```

ESP32-C3 supports 2.4 GHz Wi-Fi only.

### Build and flash from ESP-IDF PowerShell

Use a short project path on Windows, for example `C:\e\shutdown-button`, to avoid long-path build issues.

```powershell
cd C:\e\shutdown-button
& 'C:\Espressif\tools\Microsoft.v6.0.1.PowerShell_profile.ps1'
Remove-Item Env:IDF_TARGET -ErrorAction SilentlyContinue
idf.py fullclean
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
Remove-Item -Force sdkconfig -ErrorAction SilentlyContinue
idf.py set-target esp32c3
idf.py build
idf.py -p COM9 flash monitor
```

Replace `COM9` with your actual serial port.

If flashing fails, put the board into download mode manually:

1. Hold BOOT.
2. Press and release RESET/EN.
3. Release BOOT.
4. Run the flash command again.

## Windows agent setup

Install Python 3 and ensure `python` or `py` is available.

Edit `pc_agent/agent_config.json`:

```json
{
  "allowed_wifi_ssids": [],
  "allowed_client_subnets": ["192.168.1.0/24"],
  "token": "",
  "port": 8765,
  "default_delay_seconds": 1800,
  "max_delay_seconds": 86400,
  "replace_existing_timer": true,
  "log_file": "agent.log"
}
```

For stricter network checking, set your Wi-Fi name:

```json
"allowed_wifi_ssids": ["YOUR_WIFI_NAME"]
```

If `token` is set in `agent_config.json`, set the same token in `main/app_config.h`:

```c
#define AGENT_TOKEN "same-token-here"
```

### Run visible for testing

```powershell
cd pc_agent
python windows_shutdown_agent.py
```

Manual local tests:

```text
http://127.0.0.1:8765/ping
http://127.0.0.1:8765/shutdown?delay=60
http://127.0.0.1:8765/cancel
```

### Open Windows Firewall

Run as Administrator:

```text
pc_agent\allow_firewall_port_8765_admin.bat
```

This opens TCP and UDP port `8765` for private/domain networks.

### Install hidden autostart

```text
pc_agent\install_autostart_current_user.bat
```

Remove autostart:

```text
pc_agent\uninstall_autostart_current_user.bat
```

Agent logs are written to:

```text
pc_agent\agent.log
```

## Button usage

```text
Short press        -> next timer: 1 / 30 / 60 / 90 / 120 minutes
Hold 0.9–2.5 sec   -> send shutdown timer
Hold 2.5+ sec      -> cancel shutdown timer
```

The action is performed when you release the button.

## OLED messages

```text
1m / 30m / 60m ...  selected timer
send                sending shutdown
cancel              sending cancel
bc .255             UDP broadcast target
hit .102            agent at 192.168.1.102 answered
ok 1                one agent acknowledged
no ack              no agent replied
```

## Troubleshooting

### `This chip is ESP32-C3, not ESP32`

Your ESP-IDF environment or VS Code target is still set to `esp32`. Run:

```powershell
Remove-Item Env:IDF_TARGET -ErrorAction SilentlyContinue
idf.py fullclean
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
Remove-Item -Force sdkconfig -ErrorAction SilentlyContinue
idf.py set-target esp32c3
idf.py build
idf.py -p COM9 flash monitor
```

In VS Code, also run:

```text
ESP-IDF: Set Espressif Device Target -> esp32c3
```

### `no ack` on OLED

Check that:

- the Windows agent is running;
- UDP port 8765 is allowed in Windows Firewall;
- the PC and ESP are on the same local network;
- `allowed_client_subnets` includes the ESP subnet;
- `token` matches on both sides, or is empty on both sides.

### ACK received but no Windows timer

Check `pc_agent/agent.log`. The agent logs the `shutdown.exe` return code and stderr/stdout.

### OLED is shifted or cropped

Try changing these values in `main/app_config.h`:

```c
#define OLED_COL_OFFSET 28
#define OLED_PAGE_OFFSET 0
```

Common `OLED_COL_OFFSET` values for tiny SSD1306 modules are `0`, `28`, and `32`.

## Safety note

This project intentionally accepts shutdown commands on a local network. Keep it on a trusted LAN, use a restrictive subnet, and set a token if other devices can join your Wi-Fi.
