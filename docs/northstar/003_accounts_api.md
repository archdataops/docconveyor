# Учётные записи: контракт REST API

Метод `POST /v1/users` позволяет создать учётную запись. Адрес и контракт полностью вымышленные.

## Запрос

```json
{
  "id": "mock-accounts-003",
  "role": "viewer",
  "dry_run": true
}
```

```bash
curl -X POST 'https://api.northstar.example/v1/users' -H 'Content-Type: application/json' -d '{"id": "mock-accounts-003", "role": "viewer", "dry_run": true}'
```

## Ответ HTTP 201

```json
{
  "id": "mock-accounts-003",
  "state": "ready",
  "event": "user.created"
}
```

| Код | Значение |
| --- | --- |
| 201 | Создано |
| 400 | `ROLE_NOT_ALLOWED` |
| 503 | Сервис временно недоступен |

Состояние `ready` относится только к ответу песочницы. Приглашение отправляется только после подтверждения администратора.
