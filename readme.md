# Честная лотерея — Loto RNG Service (Backend) + Vue Frontend

Документация проекта «прозрачный генератор лотерейных тиражей и аудит случайности». README объединяет **backend (FastAPI)** и **frontend (Vue 3 + Vite)**: как запустить, как пользоваться рядовым пользователям, как проверять честность и как аудировать внешние последовательности (полный NIST SP 800‑22).

Более подробные readme для каждой части находятся в соответствующих папках

[Презентация](https://www.figma.com/slides/QeiYh9VPEAeIKvxiTBOUHG/%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BF%D1%80%D0%B5%D0%B7%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D0%B8-%D1%83%D1%87%D0%B0%D1%81%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2_%D0%9E%D0%A2%D0%91%D0%9E%D0%A0--Copy-?node-id=1-107)

> Если вы спешите: см. раздел **[Быстрый старт](#быстрый-старт)** или **[Короткая инструкция для пользователя](#короткая-инструкция-для-пользователя)**.

---

## Оглавление

* [Архитектура и возможности](#архитектура-и-возможности)
* [Скриншоты интерфейса](#скриншоты-интерфейса)
* [Требования](#требования)
* [Быстрый старт](#быстрый-старт)
* [Запуск в Docker / Docker Compose](#запуск-в-docker--docker-compose)
* [Переменные окружения](#переменные-окружения)
* [Локальная разработка (Dev)](#локальная-разработка-dev)
* [Продакшн-развёртывание](#продакшн-развёртывание)
* [Короткая инструкция для пользователя](#короткая-инструкция-для-пользователя)
* [Пошаговые сценарии и примеры запросов](#пошаговые-сценарии-и-примеры-запросов)
* [API (краткая сводка)](#api-краткая-сводка)
* [Форматы потоковых событий (WS/SSE)](#форматы-потоковых-событий-wssse)
* [NIST SP 800‑22: как это работает](#nist-sp-80022-как-это-работает)
* [Паспорт честности и верификация](#паспорт-честности-и-верификация)
* [Отладка и типичные проблемы](#отладка-и-типичные-проблемы)
* [Структура репозитория](#структура-репозитория)
* [Безопасность и ограничения](#безопасность-и-ограничения)
* [Лицензирование](#лицензирование)

---

## Архитектура и возможности

### Backend — **Loto RNG Service (FastAPI)**

* Генерация тиражей с поэтапной визуализацией: **entropy → whitening → seed → draw → NIST** (SSE/WS).
* Аудит внешних генераторов: загрузка `bits` или файла, базовые тесты и **полный набор NIST SP 800‑22**.
* Демонстрационный режим («пояснялка» шагов) для презентаций.
* Swagger UI: `/swagger`, OpenAPI JSON: `/openapi.json`.
* Цифровой слепок результата (SHA‑256) для общественной верификации.
* Источники энтропии:

  * Внешние: `news` (RSS), `weather` (Open‑Meteo), `solar` (NASA SDO / NOAA SUVI), `meteo_sat` (GOES/Himawari/VIIRS).
  * Локальные: `os` (`os.urandom`), `time` (джиттер `perf_counter_ns`).
* Вайтинг (экстрактор фон Неймана), затем `seed` → `random.Random(seed).sample` без смещения.
* Полный NIST через `nistrng` (поддержка eligibility и отчётов).

### Frontend — **Vue 3 + Vite**

* Страницы: `/draw` (розыгрыш), `/verify` (аудит NIST), `/passport` (демо‑паспорт честности).
* Онлайновый прогресс по WebSocket (SSE в демо), выгрузка межуточных битов `bits.txt`.
* Визуализации: этапы, p‑values, PASS/FAIL, цифровой слепок `fingerprint`.

---

## Скриншоты интерфейса

> Файлы‑плейсхолдеры. Замените на реальные скриншоты из вашего билда (поместите изображения в `docs/screenshots/`).

1. **Розыгрыш тиража** — выбор источников, прогресс этапов, итоговые числа и fingerprint
   ![Draw Page](docs/screenshots/01-draw-page.png)
2. **Аудит NIST** — ввод бит/чисел/файла, прогресс тестов, p‑values
   ![Verify Page](docs/screenshots/02-verify-page.png)
3. **Паспорт честности** — поток событий, пояснения, история
   ![Passport Page](docs/screenshots/03-passport-page.png)

**Как сделать скриншот:**

1. Откройте нужную страницу, завершите сценарий до финального состояния.
2. Нажмите `Win+Shift+S` (Windows) или `⌘+Shift+4` (macOS), выделите область окна.
3. Сохраните в `docs/screenshots/` под именем как выше.

---

## Требования

**Backend:** Python 3.10+, доступ в интернет (по желанию) для внешних источников (`news`, `weather`, `solar`, `meteo_sat`). При недоступности сервис продолжит работу на `os` и `time`.

**Frontend:** Node.js `>=20.19` или `>=22.12`, npm 9/10; запущенный backend API (по умолчанию `http://localhost:8000`).

**Docker:** Docker 24+ и Docker Compose v2.

---

## Быстрый старт

### Вариант А: всё локально (без Docker)

**Backend**

```bash
pip install -r requirements.txt
python run.py  # http://localhost:8000
```

Swagger: [http://localhost:8000/swagger](http://localhost:8000/swagger)

**Frontend**

```bash
cd frontend
npm install
npm run dev  # http://localhost:5173
```

Откройте:

* `http://localhost:5173/draw` — основной поток розыгрыша
* `http://localhost:5173/verify` — аудит NIST
* `http://localhost:5173/passport` — демонстрация «паспорт честности»

### Вариант Б: Docker Compose (рекомендуется)

```bash
docker compose up --build
```

* Frontend: `http://localhost` (порт 80 → 5173)
* Backend: `http://localhost:8000` (Swagger: `/swagger`)

Остановка:

```bash
docker compose down
```

---

## Запуск в Docker / Docker Compose

### Быстрый Docker‑запуск backend

```bash
docker build -t loto-rng .
docker run --rm -p 8000:8000 \
  -e UVICORN_WORKERS=1 -e THREAD_POOL_WORKERS=16 \
  loto-rng
```

### Полный Compose (frontend + backend)

> В репозитории уже есть `docker-compose.yml`. Ниже — ориентир, если хотите собрать свой.

```yaml\ nversion: "3.9"
services:
  backend:
    build: .
    environment:
      HOST: 0.0.0.0
      PORT: 8000
      UVICORN_WORKERS: 1
      THREAD_POOL_WORKERS: 16
    ports:
      - "8000:8000"

  frontend:
    build: ./frontend
    environment:
      VITE_API_HTTP_BASE: http://backend:8000
      VITE_API_WS_BASE: ws://backend:8000
      HMR_CLIENT_PORT: 80
    ports:
      - "80:5173"
    depends_on:
      - backend
```

> В продакшне обычно ставят обратный прокси (Nginx/Caddy) перед фронтом/бэком. Примеры — в разделе «Продакшн‑развёртывание».

---

## Переменные окружения

### Backend

* `HOST`, `PORT` — адрес и порт (по умолчанию `0.0.0.0:8000`).
* `UVICORN_WORKERS`/`WEB_CONCURRENCY` — число процессов Uvicorn (по умолчанию 1). При `>1`

  > состояние задач хранится в памяти каждого процесса — используйте Redis/БД для общего состояния.
* `THREAD_POOL_WORKERS` — пул потоков для тяжёлых задач (≈ `CPU*4`, минимум 8, максимум 64).
* `PROXY_HEADERS`, `FORWARDED_ALLOW_IPS` — поддержка прокси‑заголовков.
* `WS_PING_INTERVAL`, `WS_PING_TIMEOUT`, `WS_MAX_SIZE` — тайминги/лимиты WebSocket.

### Frontend

* `VITE_API_HTTP_BASE` — базовый HTTP‑URL backend для `/api/*` в дев‑режиме (проксируется Vite).
* `VITE_API_WS_BASE` — базовый WebSocket‑URL.
* `HMR_CLIENT_PORT` — порт HMR клиента (в контейнере удобно `80`).

`.env.local` пример:

```ini
VITE_API_HTTP_BASE=http://localhost:8000
VITE_API_WS_BASE=ws://localhost:8000
```

---

## Локальная разработка (Dev)

**Frontend**

```bash
npm run dev        # Vite‑сервер
npm run type-check # vue-tsc
npm run lint       # ESLint
npm run format     # Prettier
npm run build      # прод‑сборка
npm run preview    # предпросмотр
```

**Backend** — запускается через `python run.py` (Uvicorn). Для тестирования NIST на сохранённых битах см. раздел ниже.

**Makefile** (если есть):

```
make dev     # npm run dev
make build   # docker compose build
make deploy  # docker compose up -d
make down    # docker compose down
```

---

## Продакшн‑развёртывание

### За обратным прокси (пример Nginx)

```nginx
server {
  listen 80;
  server_name lottery.example.com;

  location /api/ {
    proxy_pass http://backend:8000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  location / {
    proxy_pass http://frontend:5173/;
  }
}
```

### Systemd (если без Docker)

`/etc/systemd/system/loto-rng.service`

```ini
[Unit]
Description=Loto RNG Service
After=network.target

[Service]
WorkingDirectory=/opt/loto-rng
ExecStart=/usr/bin/python3 run.py
Environment=HOST=0.0.0.0 PORT=8000 UVICORN_WORKERS=1 THREAD_POOL_WORKERS=16
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

## Короткая инструкция для пользователя

1. Зайдите на `/draw`.
2. Выберите источники энтропии (по умолчанию оставьте всё включенным). Укажите:

   * **bits** — сколько «очищенных» (whitened) бит собрать (например, 4096);
   * **numbers / max_number** — параметры тиража (например, 6 чисел от 1 до 49).
3. Нажмите **Start**. На экране появится онлайн‑прогресс.
4. Дождитесь финала: увидите выпавшие числа, **fingerprint** (SHA‑256 слепок) и сводку тестов.
5. Скачайте `bits.txt` (кнопка «Download bits») — это межуточная последовательность бит, на которой строился seed.
6. Для проверки честности передайте `fingerprint` и `bits.txt` аудитору или опубликуйте в сети. Любой сможет прогнать полный NIST и сверить слепок.

**Аудит внешней последовательности** (`/verify`):

* Вставьте строку из `0/1`, список чисел или загрузите файл. Нажмите **Run NIST**.
* Следите за прогрессом и результатами тестов (PASS/FAIL + p‑values). Финальный отчёт можно сохранить.

**Паспорт честности** (`/passport`):

* Смотрите пояснения шагов и поток событий для демонстрации публичной аудитории.

---

## Пошаговые сценарии и примеры запросов

### 1) Проведение тиража (онлайн)

**REST**

```bash
curl -s -X POST http://localhost:8000/draw/start \
  -H "Content-Type: application/json" \
  -d '{
        "sources": ["news","weather","os","time"],
        "bits": 4096,
        "numbers": 6,
        "max_number": 49
      }'
# => {"job_id":"<uuid>"}
```

Поток (SSE):

```bash
curl -N http://localhost:8000/draw/stream/<job_id>
```

Итог:

```bash
curl -s http://localhost:8000/draw/result/<job_id> | jq
```

Экспорт бит:

```bash
curl -s http://localhost:8000/draw/bits/<job_id> | jq -r .bits > bits.txt
```

### 2) Аудит внешнего генератора

```bash
# Битовая строка
curl -s -X POST http://localhost:8000/audit/analyze \
  -H "Content-Type: application/json" \
  -d '{"sequence_bits":"010011001101..."}' | jq

# Список чисел
curl -s -X POST http://localhost:8000/audit/analyze \
  -H "Content-Type: application/json" \
  -d '{"numbers":[12,7,33,45,3]}' | jq

# Файл с битами
curl -s -X POST http://localhost:8000/audit/upload \
  -H "Content-Type: multipart/form-data" \
  -F file=@bits.txt | jq
```

**Полный NIST:**

```bash
curl -s -X POST http://localhost:8000/audit/nist/start \
  -H "Content-Type: application/json" \
  -d '{"sequence_bits":"0101..."}'
# => {"job_id":"<uuid>"}

curl -N http://localhost:8000/audit/nist/stream/<job_id>
# или WebSocket: ws://localhost:8000/audit/nist/ws/<job_id>

curl -s http://localhost:8000/audit/nist/result/<job_id> | jq
```

### 3) Демонстрация

```bash
curl -N "http://localhost:8000/demo/stream?scenario=default"
# или WS: ws://localhost:8000/demo/ws
```

---

## API (краткая сводка)

**Health**

* `GET /health` — проверка доступности
* `GET /` — краткая сводка сервиса

**Draw**

* `POST /draw/start` — старт генерации тиража
* `GET /draw/stream/{job_id}` — SSE поток этапов
* `WS  /draw/ws/{job_id}` — WebSocket поток этапов
* `GET /draw/ws-info/{job_id}` — формат WS‑сообщений
* `GET /draw/result/{job_id}` — итог тиража
* `GET /draw/bits/{job_id}` — белёные биты для аудита

**Audit (быстрый анализ)**

* `POST /audit/analyze` — анализ бит/чисел
* `POST /audit/upload` — анализ файла с битами

**Audit (NIST)**

* `POST /audit/nist/start` — полный набор тестов
* `GET /audit/nist/stream/{job_id}` — SSE прогресс
* `WS  /audit/nist/ws/{job_id}` — WS прогресс
* `GET /audit/nist/ws-info/{job_id}` — формат WS‑сообщений
* `GET /audit/nist/result/{job_id}` — результат

**Draw → NIST**

* `POST /draw/{job_id}/nist/start` — полный NIST на битах конкретного тиража

Полные описания, теги и примеры — в Swagger UI (`/swagger`).

---

## Форматы потоковых событий (WS/SSE)

События передаются как JSON `{ "event": string, "data": object }`.

### Пример WS‑клиента (браузер)

```js
const ws = new WebSocket(`ws://localhost:8000/draw/ws/${jobId}`);
ws.onmessage = (ev) => {
  const msg = JSON.parse(ev.data);
  console.log(msg.event, msg.data);
  if (msg.event === 'final') {
    // отобразить результат
  }
};
```

### Типичные события `draw/ws`

* `entropy:start | step | done`
* `whitening:start | done`
* `seed:ready`
* `draw:progress | done`
* `tests:summary` (базовые)
* `final`

### Типичные события `audit/nist/ws`

* `nist:start`
* `nist:eligibility`
* `nist:run`
* `nist:run:test` (имя теста, прогресс)
* `nist:test` (результат отдельного теста)
* `nist:summary`
* `nist:done`

---

## NIST SP 800‑22: как это работает

* После генерации тиража можно автоматически (или вручную) прогнать **всю батарею тестов NIST**.
* Некоторые тесты требуют длинных последовательностей (сотни тысяч+ бит). Если часть тестов **ineligible**, увеличьте `bits` при старте тиража.

**Ручной запуск на сохранённых битах**

```python
from nistrng import check_eligibility_all_battery, run_all_battery, SP800_22R1A_BATTERY
import numpy as np

with open('bits.txt','r') as f:
    bits = ''.join(ch for ch in f.read() if ch in '01')
seq = np.array([int(b) for b in bits], dtype=int)
elig = check_eligibility_all_battery(seq, SP800_22R1A_BATTERY)
results = run_all_battery(seq, elig, SP800_22R1A_BATTERY)
print('Eligible:', sum(elig.values()), 'of', len(elig))
passed = 0
for (res, _), name in zip(results, elig):
    if elig[name]:
        print(name, 'PASS' if res.passed else 'FAIL', 'p=', res.score)
        passed += int(res.passed)
print('Summary:', passed, 'tests passed')
```

---

## Паспорт честности и верификация

* **Fingerprint (SHA‑256)** публикуется вместе с метаданными тиража. Любой может сверить:

  1. что `bits.txt` соответствует слепку;
  2. что из `bits.txt` через описанный алгоритм получается такой же `seed` и тот же набор чисел;
  3. что последовательность проходит (или не проходит) тесты так же, как в отчёте.
* **Внешний аудит**: передайте `bits.txt` и fingerprint. Аудитор может воспроизвести pipeline локально, прогнать NIST и подтвердить честность.

---

## Отладка и типичные проблемы

* **CORS/прокси не работает (Frontend Dev)** — задайте `VITE_API_HTTP_BASE` и перезапустите `npm run dev`.
* **WS не подключается** — проверьте `VITE_API_WS_BASE` (например, `ws://localhost:8000`).
* **SSE не видно в Swagger** — используйте браузер/`curl -N` или WS‑клиент.
* **Некоторые NIST‑тесты пропущены (ineligible)** — увеличьте `bits` до 131072+ (или больше).
* **Uvicorn `workers > 1`** — state задач не общий. Для горизонтального масштабирования подключите Redis/БД (пулы задач, результаты) или используйте один процесс.
* **Порт 80 занят** — измените маппинг (например, `8080:5173`) и обновите ссылки.
* **HMR в контейнере** — проверьте `HMR_CLIENT_PORT=80` и настройки `vite.config.ts` (allowedHosts и пр.).

---

## Структура репозитория

```text
backend/
  app/
    main.py                 # FastAPI приложение и подключение роутеров
    domain/
      schemas.py            # Pydantic‑схемы запросов/ответов
    core/
      tags.py               # Описания тегов для Swagger
      state.py              # In‑memory хранилище задач
      concurrency.py        # ThreadPoolExecutor
    routers/
      draw.py               # Тираж: старт/результат/стрим/биты/NIST для тиража
      audit.py              # Аудит: быстрые тесты + полный NIST
      demo.py               # Демонстрационный SSE/WS поток
      health.py             # /health и корневой роут
    parsers/
      news_parser.py        # RSS‑новости (feedparser)
      solar_parser.py       # Снимки Солнца (NASA SDO, NOAA SUVI)
      meteo_sat_parser.py   # Метеоспутники (GOES, Himawari, VIIRS, MODIS)
      weather_parser.py     # Open‑Meteo
    services/
      entropy.py            # Сбор энтропии, вайтинг, слепок (SHA‑256)
      generator.py          # Сценарий генерации тиража
      nist_runner.py        # Обёртка полной батареи NIST
      stat_tests.py         # Базовые статистические тесты
      logging.py            # Логгер этапов (для SSE/WS)
    utils/
      sse.py                # Утилиты SSE
  lib/
    NistRng/                # Вендорная библиотека NIST SP 800‑22 (nistrng)
  run.py                    # Точка входа (Uvicorn, sys.path для lib/NistRng)
  requirements.txt
  Dockerfile

frontend/
  src/
    components/             # UI‑блоки (формы, прогресс, NIST‑виджеты)
    pages/                  # DrawPageNew.vue, VerifyPage.vue, PassportPage.vue
    types/                  # типы draw/audit
    utils/                  # сеть/WS‑база
  package.json
  vite.config.ts
  Dockerfile

docs/
  screenshots/              # 01-draw-page.png, 02-verify-page.png, 03-passport-page.png

docker-compose.yml
README.md (этот файл)
```