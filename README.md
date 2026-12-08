# Clip — Удаленный буфер обмена

Утилита для быстрой передачи текста и файлов через VPS: веб-интерфейс плюс
shell-команды (`clip`, `clipw`, `clipput`, …) для bash и zsh.

Развёрнуты независимые серверы:

| Профиль | Адрес / веб-интерфейс |
| :--- | :--- |
| `aeza` | [https://aeza.frn.dedyn.io:8443](https://aeza.frn.dedyn.io:8443) |
| `cncgbw` | [https://cpbrd.duckdns.org:8443](https://cpbrd.duckdns.org:8443) |
| `vdsn-com` | [https://77.238.227.223:8443](https://77.238.227.223:8443) |

Данные на серверах раздельные: текст и файлы с одного на другой не переносятся.

---
## Установка клиента

```bash
curl -L https://raw.githubusercontent.com/w00dwind/clip/refs/heads/main/client.sh -o /tmp/client.sh
CLIP_HOST=cpbrd.duckdns.org:8443 CLIP_NAME=cncgbw sh /tmp/client.sh
CLIP_HOST=aeza.frn.dedyn.io:8443 CLIP_NAME=aeza   sh /tmp/client.sh
source ~/.bashrc   # или ~/.zshrc
```

Установщик спросит токен, проверит соединение и запишет:

- **профиль сервера** в `~/.config/clip/hosts` (права 600) — строка `имя host token [tls]`;
  активный профиль — в `~/.config/clip/current`. Активным становится тот,
  что установлен последним;
- **сертификат профиля**, если задан `CLIP_CA_CERT`, в
  `~/.config/clip/certs/<имя>.pem`;
- **блок с командами** в `~/.bashrc` или `~/.zshrc` (токена в rc-файле нет).

Нужен только один сервер — достаточно `curl -L …/client.sh | sh`: на вопрос
`CLIP_HOST` жми Enter (по умолчанию `aeza.frn.dedyn.io:8443`).

Параметры установщика:

| Параметр | Назначение |
| :--- | :--- |
| `CLIP_HOST`, `CLIP_TOKEN` | адрес и токен сервера (иначе спросит) |
| `CLIP_NAME` / `--name` | имя профиля (по умолчанию — первая метка домена) |
| `CLIP_CA_CERT` | путь к доверенному PEM-сертификату для этого профиля |
| `CLIP_TLS="-k"` | отключить проверку TLS, если `CLIP_CA_CERT` не задан |
| `--shell bash\|zsh`, `--rc <файл>` | куда писать блок с командами |
| `--uninstall` | убрать блок из rc-файла (профили в `~/.config/clip` остаются) |

Доменные серверы используют сертификаты Let's Encrypt.

### Установка профиля `vdsn-com`

У сервера самоподписанный сертификат для IP. Скачай сертификат и актуальный
установщик по SSH, затем передай сертификат через `CLIP_CA_CERT`:

```bash
clip_install_dir=$(mktemp -d)
scp -P 2022 root@77.238.227.223:/opt/clip/client.sh \
  root@77.238.227.223:/etc/ssl/certs/clip.crt "$clip_install_dir/" &&
  CLIP_HOST=77.238.227.223:8443 CLIP_NAME=vdsn-com \
    CLIP_CA_CERT="$clip_install_dir/clip.crt" sh "$clip_install_dir/client.sh"
```

На запрос `CLIP_TOKEN` введи токен из `/etc/clip/clip.env` на сервере.
После успешной установки выполни `source ~/.zshrc` или `source ~/.bashrc`,
затем `clip switch vdsn-com` и `clipls`. Клиент проверяет сертификат по
сохранённой копии при каждом запросе. После замены сертификата на VPS повтори
установку. Браузер использует своё хранилище доверенных сертификатов.

### Переключение между серверами

```bash
clip switch          # список профилей, активный помечен *, плюс проверка доступности
clip switch cncgbw   # переключиться — действует сразу во всех открытых терминалах
```

Ещё один сервер добавляется повторным запуском установщика с другими
`CLIP_HOST` и `CLIP_NAME`; запуск с существующим именем обновляет профиль.

---

## 📋 Команды

### Работа с текстом
| Команда | Описание |
| :--- | :--- |
| `clip` | Вывести содержимое текста из буфера |
| `clipw <текст>` | Записать строку в буфер |
| `echo foo \| clipw` | Записать данные из конвейера (stdin) |
| `clipw < file.txt` | Записать содержимое файла в буфер |

### Работа с файлами
| Команда | Описание |
| :--- | :--- |
| `clipls` | Показать список файлов в хранилище |
| `clipget <name> [dir]` | Скачать файл (по умолчанию в текущую директорию) |
| `clipget last [dir]` | Скачать последний залитый файл |
| `clipput <file>...` | Загрузить один или несколько файлов подряд |
| `clipput <dir>...` | Упаковать каждый каталог в `<dir>.tar.gz` и загрузить. Лимит запроса зависит от версии сервера |
| `clip prune [N] [-y]` | Оставить N последних файлов (по умолчанию 10), остальные удалить. Спрашивает подтверждение, `-y` — без вопроса |

### Серверы
| Команда | Описание |
| :--- | :--- |
| `clip switch` | Список профилей и их доступность |
| `clip switch <имя>` | Переключиться на другой сервер |

### Помощь
| Команда | Описание |
| :--- | :--- |
| `cliphelp` | Показать справку и адрес активного сервера |
| `clip -h` | Альтернативный вызов справки |

Все команды работают с сервером активного профиля.

---

## 🧹 Очистка файлов

- **Автоматически.** После каждой загрузки сервер удаляет файлы, которые
  одновременно не входят в `CLIP_KEEP` самых новых **и** старше `CLIP_KEEP_DAYS`
  дней (по умолчанию 10 и 7). Пачка свежих файлов не пострадает, старьё уходит само.
- **Вручную.** `clip prune [N]` оставляет ровно N последних файлов независимо
  от возраста.

Удаление безвозвратное. Текст буфера очистка не затрагивает.

---

## 💡 Примеры использования

**Получение ссылки и скачивание:**
```bash
URL=$(clip); curl -O "$URL"
```

**Передать файл с одной машины на другую:**
```bash
clipput report.pdf            # на первой
clipget report.pdf ~/Downloads   # на второй
```

**Передать каталог:**
```bash
clipput ./project             # на первой → project.tar.gz
clipget last && tar -xzf project.tar.gz   # на второй
```

**Основной сервер заблокирован:**
```bash
clip switch            # видно, какой сервер недоступен
clip switch cncgbw
```

---

## Разворачивание на сервере

### Новый сервер `77.238.227.223`

Развёрнут 8 декабря 2026 года на Ubuntu 22.04. SSH — `ssh -p 2022 root@77.238.227.223`.
Установлены `app.py` из рабочей копии поверх коммита `2292950` и актуальный `client.sh`
в `/opt/clip`. SHA-256 установленного `app.py` —
`fbc566d7d1020765aaa1256b424d4cf557364318b8142c7a299720bbe5a38049`.

- Служба [`clip.service`](deploy/clip.service) установлена в systemd и включена
  в автозапуск. Gunicorn слушает `77.238.227.223:8443`, данные хранятся в
  `/var/lib/clip`. Буфер и файлы старых серверов не переносились.
- Токен хранится в `/etc/clip/clip.env` на сервере. Открытый сертификат для IP
  можно получить по SSH из `/etc/ssl/certs/clip.crt`.
- Снаружи проверены HTTPS с проверкой сертификата, `GET /` → 200 и запрос
  `GET /raw` без токена → 403. На сервере проверены вход, запись и чтение
  буфера, загрузка и скачивание файла 65 МиБ с проверкой SHA-256, а также
  отклонение запроса с объявленным размером выше 512 МиБ. Тестовый файл удалён,
  исходное содержимое буфера восстановлено.

Обновление `app.py` из корня рабочей копии:

```bash
scp -P 2022 app.py root@77.238.227.223:/opt/clip/.app.py.new &&
  ssh -p 2022 root@77.238.227.223 \
    'mv /opt/clip/.app.py.new /opt/clip/app.py && systemctl restart clip && systemctl is-active clip'
```

### Установка

```bash
# 1. Зависимости
sudo apt update && sudo apt install -y python3-venv git
sudo git clone https://github.com/w00dwind/clip /opt/clip
sudo python3 -m venv /opt/clip/venv
sudo /opt/clip/venv/bin/pip install flask gunicorn

# 2. Хранилище
sudo mkdir -p /var/lib/clip/files

# 3. TLS — self-signed. Без домена подставь IP сервера:
IP=1.2.3.4
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout /etc/ssl/private/clip.key -out /etc/ssl/certs/clip.crt \
  -subj "/CN=$IP" -addext "subjectAltName=IP:$IP"
# (для домена: -subj "/CN=example.org" -addext "subjectAltName=DNS:example.org",
#  либо сертификат Let's Encrypt)

# 4. systemd-юнит
sudo tee /etc/systemd/system/clip.service >/dev/null <<'EOF'
[Unit]
After=network.target

[Service]
Environment=CLIP_TOKEN=ЗАМЕНИ_НА_СВОЙ_ТОКЕН
# автоочистка: после загрузки удаляются файлы, которые не входят в CLIP_KEEP
# самых новых И старше CLIP_KEEP_DAYS дней. CLIP_KEEP=0 — выключить.
Environment=CLIP_KEEP=10
Environment=CLIP_KEEP_DAYS=7
WorkingDirectory=/opt/clip
ExecStart=/opt/clip/venv/bin/gunicorn -b 0.0.0.0:8443 \
  --certfile /etc/ssl/certs/clip.crt --keyfile /etc/ssl/private/clip.key app:app
Restart=always

[Install]
WantedBy=multi-user.target
EOF

# 5. Запуск
sudo systemctl daemon-reload && sudo systemctl enable --now clip
sudo ufw allow 8443/tcp
```

Проверка: `curl -k https://<server>:8443/raw -H "X-Token: <токен>"`

Обновление: `cd /opt/clip && sudo git pull && sudo systemctl restart clip`

Вместо TLS в gunicorn можно поставить перед ним nginx: gunicorn слушает
`127.0.0.1:<порт>` без сертификата, nginx терминирует TLS и проксирует на него.

### Переменные окружения сервера

| Переменная | По умолчанию | Назначение |
| :--- | :--- | :--- |
| `CLIP_TOKEN` | — (обязательна) | токен доступа |
| `CLIP_DATA` | `/var/lib/clip` | каталог с текстом буфера и файлами |
| `CLIP_KEEP` | `10` | сколько новых файлов автоочистка не трогает; `0` — выключить |
| `CLIP_KEEP_DAYS` | `7` | файлы моложе этого срока автоочистка не трогает |

### HTTP API

Авторизация — заголовок `X-Token`, cookie `token` или параметр `?t=`.

| Метод и путь | Назначение |
| :--- | :--- |
| `GET /raw`, `PUT /raw` | прочитать / записать текст |
| `GET /files` | список файлов (JSON: `name`, `size`, `mtime`) |
| `POST /upload` | загрузить файл (multipart, поле `file`, до 512 МиБ на запрос в текущей версии) |
| `GET /file/<name>` | скачать файл (`?inline=1` — открыть в браузере) |
| `DELETE /file/<name>` | удалить файл |
| `POST /prune?keep=N` | оставить N последних файлов; `&dry=1` — только показать, что удалится |
