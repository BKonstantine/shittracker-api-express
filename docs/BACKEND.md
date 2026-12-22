# Backend (Express) — основной production API

## Принципы
Node.js + Express 5 + TypeScript (strict) + SQLite + Drizzle ORM + Zod. Модульный монолит. Не нужны Nest-стиль DI-контейнера, CQRS, микросервисы и избыточные абстракции.

## Структура (ориентир)
```text
src/
├── app.ts                # создание Express app, middleware, регистрация маршрутов
├── server.ts             # прослушивание порта и корректное завершение
├── config/               # env, security, session
├── db/
│   ├── schema/           # users, sessions, sources, tasks
│   ├── migrations/    # SQL-артефакты Drizzle публикуются в корневом drizzle/
│   └── index.ts
├── modules/
│   ├── auth/             # login, logout, me
│   ├── users/            # сервис/репозиторий для CLI
│   ├── sources/          # CRUD и счётчики
│   └── tasks/            # CRUD, фильтры, сортировка
├── middleware/           # auth, zod validation, errors, rate-limit, CSRF
├── cli/                  # create-user, grant-role, disable-user при необходимости
└── lib/                  # логгер, прикладные ошибки
docs/API.md                # постепенно обновляемая документация проверенных маршрутов
```

## Слои модулей
- `routes` — URL, метод, middleware.
- `controller` — превращает request в вызов сервиса, response/статус (без SQL).
- `service` — правила: дедлайн обязателен, владелец источника, смена статуса, запрет удаления занятого источника.
- `repository` — запросы SQLite/Drizzle с обязательным `userId`.
- `schema` — Zod-валидация на границе HTTP.

Разделять файлы только при реальной полезности; разрешён компактный модуль для простой логики.

## БД
`users` (id, username, passwordHash, role, isActive, createdAt), `sessions` (idHash, userId, expiresAt), `sources` (id, userId, name, iconKey), `tasks` (id, userId, sourceId, title, description, sourceUrl, status, deadline, createdAt, updatedAt).

- Внешние ключи включены; `tasks.sourceId` указывает на источник того же владельца (проверка сервисом; при возможности дополнительное ограничение БД/составной FK).
- Индексы: userId+status, userId+sourceId, userId+deadline, userId+name для источников; username — unique.
- Миграции версионируются и запускаются при релизе до переключения API; не использовать `drizzle-kit push` вместо миграций в production.

## Авторизация и безопасность
Серверные сессии в SQLite + HttpOnly cookie, логин через CLI-созданные аккаунты, проверка Origin/CSRF, rate limiting, HTTPS через Nginx; полный перечень в `docs/SECURITY.md`.

## Развёртывание
Express — **единственный backend production** на VPS. Слушает только локальный интерфейс/закрытый контейнерный порт. Не запускать Nest/Fastify на VPS. Подробности о том, что предстоит самостоятельно настроить для запуска, указаны в `README.md`.

## Порядок разработки REST API (Code First)
Не считать существующую в старых пакетах OpenAPI-схему утверждённой. Для каждого нового маршрута: обсуждение и решение → реализация Express → тесты → документирование фактического поведения в `docs/API.md`. OpenAPI будет оформляться пользователем вручную после появления работоспособного API.
