# Быстрый старт

## Шаги установки

1.  **Клонировать проект**

```bash
git clone <repository-url>
cd auth_service
```
2.  **Настроить переменные окружения**

```bash
cp .env.example .env
# Отредактируйте файл .env при необходимости
```
3.  **Запустить сервис**

```bash
docker-compose up --build
```
4. **Доступ к документации API**

Swagger UI: http://localhost:8000/docs

ReDoc: http://localhost:8000/redoc

Конечные точки API
1. Регистрация пользователя

POST /register

Создает новую учетную запись пользователя.

Тело запроса: {"email": "user@example.com", "password": "password123"}

2. Вход пользователя

POST /login

Авторизация пользователя и получение JWT-токена.

Тело запроса: {"email": "user@example.com", "password": "password123"}

3. Обновление токена

POST /refresh

Получение нового access token с помощью refresh token.

Тело запроса: {"refresh_token": "your_refresh_token"}

4. Обновление информации о пользователе

PUT /user/update

Обновляет email или пароль пользователя.

Требуется аутентификация: Bearer Token

Тело запроса: {"email": "new@example.com", "password": "newpassword"}

5. Просмотр истории входов

GET /user/history

Получает историю входов пользователя.

Требуется аутентификация: Bearer Token

6. Выход пользователя

POST /logout

Деактивирует текущий токен.

Требуется аутентификация: Bearer Token