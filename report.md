# Отчет по ДЗ 5

Я нарешала на 10

## 4. Готовый инструмент на localhost

### initialize
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "curl-client",
        "version": "1.0.0"
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:16:53 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### notifications/initialized
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
```

HTTP-статус:
```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:17:01 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### tools/list
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:17:07 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {},
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:17:15 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

**На что я посмотрел в inputSchema, чтобы выбрать аргументы:** В `inputSchema` инструмента `ping` указаны `"type": "object"` и пустой словарь `"properties": {}` (обязательных полей `required` нет), поэтому при вызове в `arguments` я передал пустой объект `{}`.

## 6. Поиск аудитории на localhost

### Результат тестов
```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### tools/list с новым инструментом
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:20:25 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызов lookup_club_room для `orbit`
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      },
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:20:31 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Вызов lookup_club_room для `ORBIT`
Команда:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      },
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:20:38 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

### Dockerfile
```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

### Команды сборки и запуска
```bash
docker build -t mcp-club-server .
docker run -d --name mcp-server -p 127.0.0.1:8000:8000 mcp-club-server
```

### Проверка в одном сеансе (`docker ps`, `tools/list`, `tools/call`)
```text
maria@MacBook-Pro-Maria starter % docker ps
CONTAINER ID   IMAGE              COMMAND                  CREATED         STATUS                        PORTS                                         NAMES
1569d2c1f16b   mcp-club-server    "python server.py --…"   8 seconds ago   Up 7 seconds                  127.0.0.1:8000->8000/tcp                      mcp-server
```

Запрос `tools/list`:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:43:13 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Запрос `tools/call` для `orbit`:
```bash
curl -i -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      },
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2025-11-25",
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:43:21 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
## 10. Вопрос ассистенту

* **Клиент:** VS Code (GitHub Copilot Chat, режим Agent)
* **Подключение MCP-сервера:** локальный HTTP-сервер `http://localhost:8000/mcp` (запущен в Docker-контейнере)

### Реальный диалог

* **Вопрос пользователя:**
  > Где встречается клуб с идентификатором orbit?

* **Раскрытый вызов инструмента:**
  * **Инструмент:** `lookup_club_room` (сервер `my-mcp-server-715254f6`)
  * **Аргументы:**
    ```json
    {
      "club_id": "orbit"
    }
    ```
  * **Результат вызова:**
    ```text
    Б-204
    ```

* **Ответ ассистента:**
  > Клуб с идентификатором orbit встречается в аудитории Б-204.
