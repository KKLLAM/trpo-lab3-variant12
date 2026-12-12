# ТРПО — лабораторная работа №3

**Студент:** Кедич Глеб Сергеевич  
**Вариант:** №12  
**Тема проекта:** «Каталог роботов и автоботов»

## Задача

Клиент отправляет серверу две даты в формате `ДД.ММ.ГГГГ`. Сервер проверяет их корректность, вычисляет полное количество дней между датами, выводит результат в консоль и возвращает его клиенту.

## Используемое ПО

- Git Bash
- Visual Studio Code
- Node.js
- Express
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

Microsoft SQL Server установлен в соответствии с общим заданием лабораторной работы. Для задачи варианта №12 база данных непосредственно не требуется, поскольку даты не сохраняются, а результат вычисляется сразу после получения запроса.

## Запуск

```bash
npm install
npm start
```

После запуска сервер доступен по адресу:

```text
http://localhost:3000
```

В браузере по этому адресу открывается простая клиентская страница.

## Endpoint

```http
POST /api/v1/dates/difference
Content-Type: application/json
```

Пример запроса:

```json
{
  "dateFrom": "01.12.2026",
  "dateTo": "12.12.2026"
}
```

Пример ответа:

```json
{
  "data": {
    "dateFrom": "01.12.2026",
    "dateTo": "12.12.2026",
    "days": 11
  }
}
```

## Проверка через curl

```bash
curl -X POST http://localhost:3000/api/v1/dates/difference \
  -H "Content-Type: application/json" \
  -d '{"dateFrom":"01.12.2026","dateTo":"12.12.2026"}'
```

Проверка високосного года:

```bash
curl -X POST http://localhost:3000/api/v1/dates/difference \
  -H "Content-Type: application/json" \
  -d '{"dateFrom":"28.02.2024","dateTo":"01.03.2024"}'
```

Ожидается `days = 2`.

Проверка несуществующей даты:

```bash
curl -X POST http://localhost:3000/api/v1/dates/difference \
  -H "Content-Type: application/json" \
  -d '{"dateFrom":"31.02.2026","dateTo":"12.12.2026"}'
```

Сервер вернёт HTTP 400 и `VALIDATION_ERROR`.

## Обрабатываемые ошибки

Сервер проверяет:

- отсутствие `dateFrom` или `dateTo`;
- неверный тип данных;
- нарушение формата `ДД.ММ.ГГГГ`;
- несуществующие календарные даты;
- високосные годы;
- некорректный JSON;
- внутренние ошибки сервера.

## Публикация на GitHub

```bash
git init
git add .
git commit -m "Lab 3 variant 12"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/trpo-lab3-variant12.git
git push -u origin main
```

После публикации ссылку на репозиторий нужно вставить в отчёт перед сдачей.
