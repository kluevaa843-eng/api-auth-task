Данный проект демонстрирует работу с REST API:
- регистрация пользователя
- авторизация (login)
- использование JWT токена
- получение данных текущего пользователя

1. Регистрация пользователя
POST /api/users/registration
Body: 
{
  "login": "kristina123",
  "password": "123456",
  "surname": "Ivanova",
  "name": "Kristina",
  "role": "JOURNALIST"
}

2. Логин (получение токена)
POST /api/auth/login
Body:
{
  "login": "kristina123",
  "password": "123456"
}
response:
{
  "accessToken": "JWT_TOKEN",
  "refreshToken": "REFRESH_TOKEN"
}

3. Использование токена
Authorization: Bearer <accessToken>

4. Получение текущего пользователя
GET  /api/users/current/get
Header: Authorization: Bearer <accessToken>
Response:
{
  "id": "uuid",
  "login": "kristina123",
  "name": "Kristina",
  "surname": "Ivanova",
  "roles": [
    {
      "role": "JOURNALIST"
    }
  ]
}

