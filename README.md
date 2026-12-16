# DevOps-Cloud
Practical works of subject "DevOps and Cloud Computing"

---

# LifeDays — Практична робота №1 (Docker)

Контейнеризація та локальне розгортання вебзастосунку **LifeDays** (калькулятор повних календарних днів від дати народження) за допомогою **Docker Engine**.

* **Стек:** Python 3.12, Flask, Gunicorn, Docker
* **Поточна версія:** `1.1.0`
* **Docker Hub:** [taomka/lifedays](https://hub.docker.com/r/taomka/lifedays) (теги `1.1`, `latest`)
* **Звіт:** [Звіт з практичної роботи №1 (DOCX)](./docs/Звіт_з_Практичної_роботи_№1_Коваленко_М.А.643П.docx)

## Структура проєкту

```text
.
├── Dockerfile              # Опис побудови Docker-образу
├── .dockerignore           # Файли, виключені з контексту збірки
├── app.py                  # Flask-застосунок та endpoint /health
├── calculator.py           # Логіка розрахунку кількості днів
├── VERSION                 # Поточна версія застосунку (1.1.0)
├── requirements.txt        # Залежності для запуску (Flask, Gunicorn)
├── requirements-dev.txt    # Залежності для тестування (pytest)
├── templates/
│   └── index.html          # HTML-шаблон вебінтерфейсу
├── static/
│   └── style.css           # Стилі інтерфейсу
└── tests/
    ├── test_app.py         # Тести вебмаршрутів
    └── test_calculator.py  # Модульні тести розрахунку
```

## Швидкий запуск із Docker Hub

```bash
docker run -d --name lifedays -p 8080:8000 taomka/lifedays:1.1
```

Після запуску застосунок доступний за адресами:
* Вебінтерфейс: `http://localhost:8080` (або `http://<IP_ВМ>:8080`)
* Перевірка стану: `curl http://localhost:8080/health` → `{"status":"ok","version":"1.1.0"}`

## Локальна збірка образу

```bash
docker build -t lifedays:1.1 .
docker run -d --name lifedays -p 8080:8000 lifedays:1.1
```

## Основні команди керування контейнером

```bash
docker ps                    # активні контейнери та статус HEALTHCHECK
docker logs lifedays         # журнал роботи Gunicorn
docker stop lifedays         # зупинення контейнера
docker start lifedays        # повторний запуск
docker rm -f lifedays        # видалення контейнера
```

## Особливості реалізації

* Базовий образ — `python:3.12-slim`.
* Застосунок працює через WSGI-сервер **Gunicorn** (2 воркери, внутрішній порт `8000`) від непривілейованого системного користувача `web`.
* Налаштовано автоматичну перевірку працездатності (`HEALTHCHECK`) через endpoint `/health`.
* Введена дата народження передається POST-запитом і не зберігається (`Cache-Control: no-store`).

---

# LifeDays — Практична робота №2 (Jenkins CI/CD)

Побудова повного декларативного CI/CD-конвеєра для вебзастосунку **LifeDays** на базі **Jenkins** у розподіленій інфраструктурі з трьох віртуальних машин Ubuntu 24.04 LTS.

* **Стек:** Jenkins (OpenJDK 21), Python 3.12, Flask, pytest, Gunicorn, systemd, Nginx, SSH (Ed25519)
* **Каталог проєкту:** [`./jenkins/`](./jenkins/)
* **Поточна версія:** `1.0.1`
* **Звіт:** [Звіт з практичної роботи №2 (DOCX)](./docs/Звіт_з_Практичної_роботи_№2_Коваленко_М.А.643П.docx)

## Архітектура інфраструктури (VirtualBox, Bridged)

| Віртуальна машина | IP-адреса | Роль та компоненти |
| :--- | :--- | :--- |
| `jenkins-controller` | `192.168.0.183` | Jenkins-контролер (`:8080`), OpenJDK 21, плагіни `Pipeline`, `Git`, `JUnit`, `SSH Build Agents`, `SSH Agent`, Jenkins Credentials (`agent-ssh`, `github-ssh`, `deploy-ssh`) |
| `jenkins-agent` | `192.168.0.123` | Постійний SSH-агент із міткою `linux-python`, OpenJDK 21, `python3-venv`, `git`, `curl` |
| `lifedays-deploy` | `192.168.0.118` | Користувач `deploy`, `/opt/lifedays`, `systemd`-служба `lifedays.service` (Gunicorn `127.0.0.1:8000`, 2 воркери), зворотний проксі Nginx (`:80`) |

## Структура каталогу `jenkins/`

```text
jenkins/
├── Jenkinsfile             # Декларативний CI/CD-конвеєр (6 стадій)
├── app.py                  # Flask-застосунок та endpoint /health
├── calculator.py           # Логіка розрахунку кількості днів
├── VERSION                 # Версія застосунку
├── requirements.txt        # Runtime-залежності (Flask, Gunicorn)
├── requirements-dev.txt    # Dev-залежності (pytest)
├── scripts/
│   └── deploy.sh           # Скрипт розгортання з перемиканням симлінка та автовідкатом
├── templates/
│   └── index.html          # HTML-шаблон форми
├── static/
│   └── style.css           # Стилі інтерфейсу
└── tests/
    ├── test_app.py         # Тести маршрутів Flask (GET /, POST /, /health, 400)
    └── test_calculator.py  # Модульні тести calculate_days (включно з негативними)
```

## Стадії конвеєра (`jenkins/Jenkinsfile`)

Задача `lifedays-pipeline` виконується на вузлі з міткою `linux-python` і запускається автоматично за тригером `pollSCM('H/2 * * * *')`:

1. **Checkout** — очищення робочої директорії (`deleteDir()`) та отримання коду з `main` через Read-only Deploy key (`github-ssh`).
2. **Dependencies** — створення ізольованого `.venv` та встановлення залежностей із `requirements-dev.txt`.
3. **Tests** — запуск 11 тестів `.venv/bin/python -m pytest -q --junitxml=results.xml` і публікація JUnit-звіту; провал будь-якого тесту блокує подальші стадії.
4. **Package** — формування архіву `dist/lifedays.tar.gz` та збереження артефакту в Jenkins (`fingerprint: true`).
5. **Deploy** — передача архіву через `scp` у `/opt/lifedays/incoming/$BUILD_NUMBER.tar.gz` (через `sshagent` із `deploy-ssh`) та виконання `scripts/deploy.sh`: розпакування в `/opt/lifedays/releases/$BUILD_NUMBER`, встановлення `.venv`, атомарне перемикання симлінка `/opt/lifedays/current`, перезапуск `lifedays.service` і локальна перевірка `http://127.0.0.1/health` із відкатом при збої.
6. **Smoke test** — зовнішня перевірка `http://192.168.0.118/health` та наявності інтерфейсу `LifeDays` на `http://192.168.0.118/`.

## Локальний запуск тестів

```bash
cd jenkins
python -m venv .venv
.venv/bin/pip install -r requirements-dev.txt   # Windows: .venv\Scripts\pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q                   # Windows: .venv\Scripts\python -m pytest -q
```

## Перевірка розгорнутого сервісу

* Вебінтерфейс: `http://192.168.0.118/`
* Перевірка стану: `curl http://192.168.0.118/health` → `{"status":"ok","version":"1.0.1"}`
* Перевірка поточного релізу та служби на `lifedays-deploy`:

```bash
readlink -f /opt/lifedays/current
sudo systemctl status lifedays.service --no-pager
```