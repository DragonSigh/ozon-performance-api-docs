#  [](https://docs.ozon.ru/api/performance?__rr=1#tag/Token)Как получить API-ключ
Для получения авторизационного токена отправьте запрос:
```
POST /api/client/token HTTP/1.1
Host: https://api-performance.ozon.ru
Content-Type: application/json
Accept: application/json

{
    "client_id":"XYZ@advertising.performance.ozon.ru", 
    "client_secret":"b1u5XXDQW3wEqQ7dG...ancMyuhQtMNBI", 
    "grant_type":"client_credentials"
}
```

Сервис авторизации вернёт токен с указанием периода его действия в секундах:
```
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.WyJFTWhVVU...qTz2XXZBv41h4",
    "expires_in": 1800,
    "token_type": "Bearer"
}
```
