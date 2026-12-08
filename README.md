# DevOps-Cloud
Practical works of subject "DevOps and Cloud Computing"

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