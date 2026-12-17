# Отчет по ДЗ 5

Я нарешал на **10**.

## 4. Готовый инструмент на localhost

Запустил исходный сервер из `starter/`:

```bash
python server.py --host 127.0.0.1 --port 8000
```

Ниже приведены команды и полученные ответы:

### `initialize`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "hw5-curl-client",
      "version": "1.0.0"
    }
  }
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### `notifications/initialized`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```

```text
HTTP/1.1 202 Accepted
```

### `tools/list`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### `tools/call`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В `inputSchema` инструмента `ping` указан тип `object` и пустой `properties`. Обязательных аргументов нет, поэтому передал `arguments: {}`. Для уведомления `notifications/initialized` получен HTTP 202 с пустым телом.

## 6. Поиск аудитории на localhost

Реализовал `lookup_club_room` в `starter/tools.py` и вписал его в `starter/server.py`. Поиск учитывает регистр идентификатора.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов

После перезапуска сервера повторил `initialize`, `notifications/initialized` и `tools/list` из предыдущего раздела.

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

У нового инструмента обязательный строковый аргумент `club_id`.

### Поиск `orbit`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Поиск `ORBIT`

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

В обоих случаях `isError: false`: отсутствие клуба является обычным результатом поиска.

## 8. Контейнер на локальном ноутбуке

Вместо облачной ВМ использовал свой ноутбук. Dockerfile находится в [`starter/Dockerfile`](starter/Dockerfile).

### Сборка и запуск

Из папки `starter/`:

```bash
docker build -t hw5-mcp:latest .
docker run -d \
  --name hw5-mcp \
  -p 127.0.0.1:8000:8000 \
  hw5-mcp:latest
```

Сборка завершилась успешно за 51,1 с.

### Проверка контейнера

```bash
docker ps
docker logs hw5-mcp
curl -i http://127.0.0.1:8000/healthz
```

```text
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS         PORTS                      NAMES
95203d5cbd28   hw5-mcp:latest   "python server.py --…"   5 minutes ago   Up 5 minutes   127.0.0.1:8000->8000/tcp   hw5-mcp
INFO:     Started server process [1]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
HTTP/1.1 200 OK
{"status":"ok"}
```

В том же сеансе повторил `initialize` и `notifications/initialized` (HTTP 202) для проверки полной работоспособности сборки.

### Список инструментов в контейнере

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызов поиска в контейнере

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```text
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

Клиент — LM Studio, модель `google/gemma-4-e4b` (MLX). Подключил запущенный в Docker MCP-сервер по HTTP через `mcp.json`:

```json
{
  "mcpServers": {
    "club-schedule": {
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

Диалог в LM Studio:

![Диалог в LM Studio](screens/01-lm-studio.png)
