# Гарипов Юныс 262 ДЗ№3

## 4 балла

**Логи:**

```text
2026-11-19 15:03:48,778 listening port=8000 storage=sqlite
2026-11-19 15:05:21,834 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
2026-11-19 15:05:21,844 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
2026-11-19 15:05:21,856 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
2026-11-19 15:05:21,868 http 172.17.0.1 "GET / HTTP/1.1" 200 -
```

## 6 баллов

**Сборка через:**

```bash
docker compose up -d --build
```

Для настройки приветствия и порта надо изменить файл `.env`.

Именованный volume создан и называется `saved-data`.

**Логи:**

Увеличиваем `count` до трёх:

```bash
curl -fsS -X POST http://127.0.0.1:8080/increment
curl -fsS -X POST http://127.0.0.1:8080/increment
curl -fsS -X POST http://127.0.0.1:8080/increment
curl -fsS http://127.0.0.1:8080/
```

Удаляем контейнер:

```bash
docker compose down
```

Поднимаем контейнер:

```bash
docker compose up -d
```

Смотрим значение:

```bash
curl -fsS http://127.0.0.1:8080/
```

```json
{"greeting": "Hello!", "count": 3, "hostname": "eaab97e928c4", "storage": "sqlite"}
```

Значение сохранилось.

## 8 баллов

Поднимаем:

```bash
docker compose up -d --build
```

Чекаем:

```bash
docker compose ps
```

```text
NAME                            IMAGE              COMMAND                  SERVICE   CREATED          STATUS                    PORTS
garipov_iunus_ipr_dz3-app-1     ipr-counter:1      "python -u app.py"       app       12 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8000/tcp
garipov_iunus_ipr_dz3-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     12 seconds ago   Up 12 seconds (healthy)   6379/tcp
```

Увеличиваем:

```bash
curl -fsS -X POST http://127.0.0.1:8080/increment
curl -fsS -X POST http://127.0.0.1:8080/increment
curl -fsS -X POST http://127.0.0.1:8080/increment
```

Роняем и поднимаем:

```bash
docker compose down
docker compose up -d
```

Всё сохранилось!

```bash
curl -fsS http://127.0.0.1:8080/
```

```json
{"greeting": "Hello!", "count": 3, "hostname": "5a4a3f114c65", "storage": "redis"}
```

Роняем redis:

```bash
curl -s -o /dev/null -w 'healthz: %{http_code}\n'  http://127.0.0.1:8080/healthz
curl -s -o /dev/null -w 'readyz: %{http_code}\n'   http://127.0.0.1:8080/readyz
curl -s -o /dev/null -w 'GET /: %{http_code}\n'    http://127.0.0.1:8080/
curl -s -o /dev/null -w 'increment: %{http_code}\n' -X POST http://127.0.0.1:8080/increment
```

```text
healthz: 200
readyz: 503
GET /: 503
increment: 503
```
