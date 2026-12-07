# VPN Subscriptions (GitHub Edition)

Автоматический сбор и проверка VPN-конфигов по белым спискам и скорости.
Обновление подписок выполняется автоматически каждые 3 часа.

- Последнее обновление: **2026-12-07 01:22:04**
- Всего конфигов: **100000**
- Активных серверов: **104**

## 📡 Основные подписки

| Категория | Конфигов | Средний пинг | Ссылка (.txt) | Base64 формат (для клиентов) | Папка |
|---|---|---|---|---|---|
| `all` | 104 | 1032 мс | [all.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/all.txt) ([просмотр](https://github.com/h84509253-netizen/vpnparser/blob/main/all.txt)) | [all_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/all_base64.txt) | [`all/`](https://github.com/h84509253-netizen/vpnparser/blob/main/all) |
| `stable` | 102 | 1032 мс | [stable.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/stable.txt) ([просмотр](https://github.com/h84509253-netizen/vpnparser/blob/main/stable.txt)) | [stable_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/stable_base64.txt) | — |
| `speed` | 100 | 917 мс | [speed.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/speed.txt) ([просмотр](https://github.com/h84509253-netizen/vpnparser/blob/main/speed.txt)) | [speed_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/speed_base64.txt) | [`speed/`](https://github.com/h84509253-netizen/vpnparser/blob/main/speed) |
| `good` | 52 | 449 мс | [good.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/good.txt) ([просмотр](https://github.com/h84509253-netizen/vpnparser/blob/main/good.txt)) | [good_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/good_base64.txt) | [`good/`](https://github.com/h84509253-netizen/vpnparser/blob/main/good) |
| `white` | 17 | 1088 мс | [white.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/white.txt) ([просмотр](https://github.com/h84509253-netizen/vpnparser/blob/main/white.txt)) | [white_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/white_base64.txt) | [`white/`](https://github.com/h84509253-netizen/vpnparser/blob/main/white) |

## 🔌 Подписки по протоколам (`protocols/`)

| Протокол | Ссылка (.txt) | Base64 формат | Просмотр |
|---|---|---|---|
| `VLESS` | [vless.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/vless.txt) | [vless_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/vless_base64.txt) | [`protocols/vless.txt`](https://github.com/h84509253-netizen/vpnparser/blob/main/protocols/vless.txt) |
| `VMESS` | [vmess.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/vmess.txt) | [vmess_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/vmess_base64.txt) | [`protocols/vmess.txt`](https://github.com/h84509253-netizen/vpnparser/blob/main/protocols/vmess.txt) |
| `TROJAN` | [trojan.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/trojan.txt) | [trojan_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/trojan_base64.txt) | [`protocols/trojan.txt`](https://github.com/h84509253-netizen/vpnparser/blob/main/protocols/trojan.txt) |
| `SS` | [ss.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/ss.txt) | [ss_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/ss_base64.txt) | [`protocols/ss.txt`](https://github.com/h84509253-netizen/vpnparser/blob/main/protocols/ss.txt) |
| `HY2` | [hy2.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/hy2.txt) | [hy2_base64.txt](https://raw.githubusercontent.com/h84509253-netizen/vpnparser/main/protocols/hy2_base64.txt) | [`protocols/hy2.txt`](https://github.com/h84509253-netizen/vpnparser/blob/main/protocols/hy2.txt) |

## 📁 Структура репозитория

- `all/` — полная база проверенных серверов (`all.txt`, `all_base64.txt`, `working.txt`)
- `speed/` — высокоскоростные сервера (`speed.txt`, `speed_base64.txt`)
- `good/` — стабильные проверенные сервера (`good.txt`, `stable.txt`)
- `white/` — сервера с белыми списками РКН (`white.txt`, `white_ranges.txt`)
- `protocols/` — разбивка по протоколам (VLESS, VMess, Trojan, Shadowsocks, Hysteria2)

## 🛠️ Как подключить подписку

1. Скопируйте ссылку на Base64 файл (например, `white_base64.txt` или `all_base64.txt`).
2. Вставьте в ваш клиент (**v2rayNG**, **Nekoray**, **Hiddify**, **sing-box**) как URL подписки.
3. Обновление ключей происходит автоматически.

---
Хостинг подписок: [GitHub](https://github.com/h84509253-netizen/vpnparser)