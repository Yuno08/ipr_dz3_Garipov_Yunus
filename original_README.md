# Использовал нейронку чтобы привести readme в читабельный вид, оригинал, который набирал пальцами по клавиатуре прикладываю.

##4 балла##

Логи: <br>
2026-11-19 15:03:48,778 listening port=8000 storage=sqlite <br>
2026-11-19 15:05:21,834 http 172.17.0.1 "POST /increment HTTP/1.1" 200 - <br>
2026-11-19 15:05:21,844 http 172.17.0.1 "POST /increment HTTP/1.1" 200 - <br>
2026-11-19 15:05:21,856 http 172.17.0.1 "POST /increment HTTP/1.1" 200 - <br>
2026-11-19 15:05:21,868 http 172.17.0.1 "GET / HTTP/1.1" 200 - <br>

##6 баллов##

Сборка через: <br>
docker compose up -d --build <br>
Для настройки приветствия и порта надо изменить файл .env <br>
Именованный volume создан и называется saved-data
Логи:<br>

Увеличиваем count до трех:<br>
curl -fsS -X POST http://127.0.0.1:8080/increment<br>
curl -fsS -X POST http://127.0.0.1:8080/increment<br>
curl -fsS -X POST http://127.0.0.1:8080/increment<br>
curl -fsS http://127.0.0.1:8080/<br>

Удаляем контейнер: <br>
docker compose down <br>

Поднимаем контейнер: <br>
docker compose up -d 

Смотрим значение:<br>
curl -fsS http://127.0.0.1:8080/ <br>
{"greeting": "Hello!", "count": 3, "hostname": "eaab97e928c4", "storage": "sqlite"} <br>
Значение сохранилось. <br>

##8 баллов##

Поднимаем: <br>
docker compose up -d --build<br>
Чекаем: <br>
docker compose ps <br>
NAME                            IMAGE              COMMAND                  SERVICE   CREATED          STATUS                    PORTS <br>
garipov_iunus_ipr_dz3-app-1     ipr-counter:1      "python -u app.py"       app       12 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8000/tcp <br>
garipov_iunus_ipr_dz3-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     12 seconds ago   Up 12 seconds (healthy)   6379/tcp <br>
Увеличиваем: <br>
curl -fsS -X POST http://127.0.0.1:8080/increment <br>
curl -fsS -X POST http://127.0.0.1:8080/increment <br>
curl -fsS -X POST http://127.0.0.1:8080/increment <br>
Раняем + поднимаем: <br>
docker compose down <br>
docker compose up -d <br>
Все сохранилось! <br>
curl -fsS http://127.0.0.1:8080/ <br> 
{"greeting": "Hello!", "count": 3, "hostname": "5a4a3f114c65", "storage": "redis"} <br>

Раняем redis: <br>
curl -s -o /dev/null -w 'healthz: %{http_code}\n'  http://127.0.0.1:8080/healthz <br>
healthz: 200 <br>
curl -s -o /dev/null -w 'readyz: %{http_code}\n'   http://127.0.0.1:8080/readyz <br>
readyz: 503 <br>
curl -s -o /dev/null -w 'GET /: %{http_code}\n'    http://127.0.0.1:8080/ <br>
GET /: 503 <br>
curl -s -o /dev/null -w 'increment: %{http_code}\n' -X POST http://127.0.0.1:8080/increment <br>
increment: 503 <br>


