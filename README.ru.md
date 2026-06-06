# ESP32-C3 OLED Shutdown Button

Проект под ESP-IDF v6 для платы ESP32-C3 с маленьким OLED 0.42" SSD1306. Плата отправляет UDP broadcast-команды в домашнюю сеть. Windows-агент на ПК принимает команду и ставит или отменяет таймер выключения Windows.

English documentation: [README.md](README.md)

## Возможности

- Прошивка ESP32-C3 под ESP-IDF v6.x.
- Разметка экрана под 0.42" SSD1306, обычно 72×40 пикселей.
- Одна кнопка на плате, обычно BOOT/GPIO9.
- Таймеры: 1, 30, 60, 90 и 120 минут.
- Короткое нажатие переключает таймер.
- Удержание примерно 0.9–2.5 секунды отправляет команду выключения.
- Удержание 2.5+ секунды отправляет отмену, аналог `shutdown /a`.
- UDP broadcast, поэтому фиксированные IP компьютеров не нужны.
- Агент отправляет ACK-ответ; OLED показывает последний ответивший IP, например `hit .102`.
- Windows-агент может ограничивать команды по Wi-Fi SSID, подсети и опциональному токену.
- Скрытый автозапуск через Планировщик заданий Windows.

## Структура репозитория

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

## Настройки железа

Настройки по умолчанию находятся в `main/app_config.h`:

```c
#define BUTTON_GPIO 9
#define OLED_SDA_GPIO 5
#define OLED_SCL_GPIO 6
#define OLED_I2C_ADDR 0x3C
#define OLED_WIDTH 72
#define OLED_PAGES 5
#define OLED_COL_OFFSET 28
```

Если у твоей платы другие пины OLED, адрес или смещение, измени `main/app_config.h`.

## Настройка ESP

Впиши Wi-Fi в `main/app_config.h`:

```c
#define WIFI_SSID       "YOUR_WIFI_NAME"
#define WIFI_PASSWORD   "YOUR_WIFI_PASSWORD"
```

ESP32-C3 работает только с Wi-Fi 2.4 GHz.

### Сборка и прошивка из ESP-IDF PowerShell

На Windows лучше держать проект в коротком пути, например `C:\e\shutdown-button`, чтобы не ловить ошибки длинных путей.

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

Замени `COM9` на свой порт.

Если прошивка не начинается, переведи плату в download mode вручную:

1. Зажми BOOT.
2. Нажми и отпусти RESET/EN.
3. Отпусти BOOT.
4. Повтори команду прошивки.

## Настройка Windows-агента

Установи Python 3 и проверь, что работает команда `python` или `py`.

Открой `pc_agent/agent_config.json`:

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

Для проверки конкретной Wi-Fi сети укажи имя сети:

```json
"allowed_wifi_ssids": ["YOUR_WIFI_NAME"]
```

Если в `agent_config.json` задан `token`, такой же токен должен быть в `main/app_config.h`:

```c
#define AGENT_TOKEN "same-token-here"
```

### Запуск с окном для теста

```powershell
cd pc_agent
python windows_shutdown_agent.py
```

Локальные тесты:

```text
http://127.0.0.1:8765/ping
http://127.0.0.1:8765/shutdown?delay=60
http://127.0.0.1:8765/cancel
```

### Открыть порт в Windows Firewall

Запусти от имени администратора:

```text
pc_agent\allow_firewall_port_8765_admin.bat
```

Скрипт открывает TCP и UDP порт `8765` для частных/доменнных сетей.

### Скрытый автозапуск

```text
pc_agent\install_autostart_current_user.bat
```

Удалить автозапуск:

```text
pc_agent\uninstall_autostart_current_user.bat
```

Лог агента:

```text
pc_agent\agent.log
```

## Управление кнопкой

```text
Короткое нажатие      -> следующий таймер: 1 / 30 / 60 / 90 / 120 минут
Удержание 0.9–2.5 сек -> отправить таймер выключения
Удержание 2.5+ сек    -> отменить таймер выключения
```

Действие выполняется при отпускании кнопки.

## Сообщения на OLED

```text
1m / 30m / 60m ...  выбранный таймер
send                отправка выключения
cancel              отправка отмены
bc .255             UDP broadcast
hit .102            агент на 192.168.1.102 ответил
ok 1                один агент подтвердил получение
no ack              никто не ответил
```

## Диагностика

### `This chip is ESP32-C3, not ESP32`

ESP-IDF или VS Code всё ещё пытается собирать/шить как обычный ESP32. Выполни:

```powershell
Remove-Item Env:IDF_TARGET -ErrorAction SilentlyContinue
idf.py fullclean
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
Remove-Item -Force sdkconfig -ErrorAction SilentlyContinue
idf.py set-target esp32c3
idf.py build
idf.py -p COM9 flash monitor
```

В VS Code также выполни:

```text
ESP-IDF: Set Espressif Device Target -> esp32c3
```

### На OLED `no ack`

Проверь:

- Windows-агент запущен;
- UDP порт 8765 разрешён в Windows Firewall;
- ПК и ESP находятся в одной локальной сети;
- `allowed_client_subnets` включает подсеть ESP;
- `token` совпадает на ESP и ПК либо пустой на обеих сторонах.

### ACK есть, но таймер Windows не появляется

Проверь `pc_agent/agent.log`. Агент пишет туда код возврата и вывод `shutdown.exe`.

### OLED сдвинут или обрезан

Попробуй поменять в `main/app_config.h`:

```c
#define OLED_COL_OFFSET 28
#define OLED_PAGE_OFFSET 0
```

Частые значения `OLED_COL_OFFSET` для маленьких SSD1306: `0`, `28`, `32`.

## Предупреждение

Проект намеренно принимает команды выключения из локальной сети. Используй доверенную LAN, ограничивай подсеть и включи токен, если к Wi-Fi могут подключаться посторонние устройства.
