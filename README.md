# Telegram-бот для медиа-мониторинга (Telethon + PostgreSQL + Webhook)

## 1) Краткое резюме предлагаемого решения

Ниже — практичная архитектура для бота, который:
- хранит пользователей и источники мониторинга в PostgreSQL;
- периодически проверяет новые посты в публичных Telegram-каналах через **Telethon**;
- отправляет пользователю новые найденные публикации (текст + метаданные + медиа);
- умеет экспортировать последние `N` постов в XLSX и отправлять файл в Telegram.

### Ключевое предположение
Будем использовать **два клиента Telegram**:
1. **Bot API** (например, через `aiogram`) — для команд `/start`, `/add_source`, `/export` и отправки сообщений пользователю.
2. **Telethon (MTProto)** — для чтения постов из публичных каналов, где бот не админ.

Это разделение хорошо масштабируется и соответствует SOLID: разные клиенты отвечают за разные задачи.

---

## 2) Архитектура и структура проекта

### 2.1 Слои (layered architecture)

Предлагаю 4 слоя:

1. **Presentation (интерфейс)**
   - Telegram-команды, webhook endpoint.
   - Ничего не знает о SQL-запросах и деталях Telethon.

2. **Application (use cases / сервисы)**
   - Сценарии: добавить источник, удалить источник, экспортировать посты, отправить уведомление.
   - Координирует репозитории и внешние адаптеры.

3. **Domain (модели и правила)**
   - Сущности: `User`, `Source`, `Post`.
   - Enum-типы (`SourceType = TG | VK`), валидация ссылок, бизнес-ограничения.

4. **Infrastructure (внешний мир)**
   - PostgreSQL (SQLAlchemy), Telethon, aiogram, XLSX-генерация, планировщик задач.

### 2.2 Основные классы и ответственность

- `BotApp` — сборка приложения (DI-контейнер «вручную»), запуск webhook и фонового мониторинга.
- `WebhookController` — принимает update от Telegram и передаёт в command handlers.
- `CommandHandler` (набор обработчиков) — `/start`, `/add_source`, `/list_sources`, `/remove_source`, `/export`.
- `MonitoringService` — периодически обходит источники, запрашивает новые посты из Telethon, сохраняет и уведомляет.
- `SourceRepository` — CRUD для источников пользователя.
- `PostRepository` — сохранение/чтение постов, выборка последних N для экспорта.
- `TelegramReaderClient` — адаптер над Telethon: получает посты, ссылки, медиа.
- `BotNotifier` — адаптер над Bot API: отправка текста/медиа/файлов пользователю.
- `XlsxExportService` — формирует XLSX во временной папке.
- `SchedulerService` — управляет периодическим запуском `MonitoringService` (например, APScheduler).

### 2.3 Как это взаимодействует

1. Пользователь пишет `/add_source`.
2. `CommandHandler` вызывает `AddSourceUseCase`.
3. Use case валидирует источник и сохраняет через `SourceRepository`.
4. `MonitoringService` по расписанию берёт активные источники.
5. Через `TelegramReaderClient` получает новые посты после `last_post_external_id`.
6. Сохраняет посты через `PostRepository`.
7. Вызывает `BotNotifier` и отправляет пользователю карточку поста + медиа.
8. По `/export` — `ExportPostsUseCase` получает `N`, вызывает `XlsxExportService`, затем `BotNotifier.send_document`.

### 2.4 SOLID (коротко и по делу)

- **S (Single Responsibility):** репозитории работают только с БД, `Telethon`-клиент только читает каналы, экспорт только строит XLSX.
- **O (Open/Closed):** можно добавить `VkReaderClient`, не меняя основной use case (через интерфейс `SourceReader`).
- **L (Liskov):** `TelegramReaderClient` и будущий `VkReaderClient` взаимозаменяемы в `MonitoringService`.
- **I (Interface Segregation):** отдельные интерфейсы `SourceRepository`, `PostRepository`, `Notifier`, `SourceReader`.
- **D (Dependency Inversion):** use case зависит от абстракций, а не от конкретного SQLAlchemy/Telethon.

### 2.5 Пример структуры директорий

```text
app/
  main.py
  core/
    config.py
    logging.py
  presentation/
    webhook.py
    handlers/
      start.py
      source_commands.py
      export_commands.py
  application/
    use_cases/
      add_source.py
      remove_source.py
      list_sources.py
      export_posts.py
    services/
      monitoring_service.py
      scheduler_service.py
  domain/
    entities.py
    enums.py
    dto.py
    ports.py
  infrastructure/
    db/
      base.py
      models.py
      session.py
      repositories/
        source_repository_sqlalchemy.py
        post_repository_sqlalchemy.py
        user_repository_sqlalchemy.py
    telegram/
      bot_notifier_aiogram.py
      telethon_reader.py
    export/
      xlsx_exporter_openpyxl.py
  migrations/
    versions/
  tests/
.env.example
Dockerfile
docker-compose.yml
alembic.ini
```

---

## 3) Модель данных и схема PostgreSQL

Ниже минимальная схема под ваши требования.

### 3.1 Таблицы

1. `users`
- `id` (PK)
- `telegram_user_id` (BIGINT, unique)
- `username` (nullable)
- `created_at`

2. `sources`
- `id` (PK)
- `user_id` (FK -> users.id)
- `source_type` (`tg` / `vk`)
- `title` (название)
- `external_id` (например, `@channel_name`)
- `url` (ссылка)
- `is_active` (bool)
- `last_checked_at`
- `last_post_external_id` (для инкрементальной загрузки)

3. `posts`
- `id` (PK)
- `source_id` (FK -> sources.id)
- `external_post_id` (ID поста в источнике)
- `published_at`
- `post_url`
- `text`
- `media_count` (int)
- `media_paths` (JSONB массив путей/идентификаторов)
- `created_at`

### 3.2 SQLAlchemy модели (пример)

```python
# app/infrastructure/db/models.py
from __future__ import annotations

from datetime import datetime
from sqlalchemy import BigInteger, Boolean, DateTime, ForeignKey, Integer, String, Text
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class UserModel(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    telegram_user_id: Mapped[int] = mapped_column(BigInteger, unique=True, index=True)
    username: Mapped[str | None] = mapped_column(String(255), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    sources: Mapped[list[SourceModel]] = relationship(back_populates="user")


class SourceModel(Base):
    __tablename__ = "sources"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    source_type: Mapped[str] = mapped_column(String(10), default="tg")
    title: Mapped[str] = mapped_column(String(255))
    external_id: Mapped[str] = mapped_column(String(255), index=True)
    url: Mapped[str] = mapped_column(String(500))
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    last_checked_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True)
    last_post_external_id: Mapped[int | None] = mapped_column(Integer, nullable=True)

    user: Mapped[UserModel] = relationship(back_populates="sources")
    posts: Mapped[list[PostModel]] = relationship(back_populates="source")


class PostModel(Base):
    __tablename__ = "posts"

    id: Mapped[int] = mapped_column(primary_key=True)
    source_id: Mapped[int] = mapped_column(ForeignKey("sources.id", ondelete="CASCADE"), index=True)
    external_post_id: Mapped[int] = mapped_column(Integer, index=True)
    published_at: Mapped[datetime] = mapped_column(DateTime, index=True)
    post_url: Mapped[str] = mapped_column(String(500))
    text: Mapped[str] = mapped_column(Text, default="")
    media_count: Mapped[int] = mapped_column(Integer, default=0)
    media_paths: Mapped[list[str]] = mapped_column(JSONB, default=list)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    source: Mapped[SourceModel] = relationship(back_populates="posts")
```

---

## 4) Пример кода (ключевые части, с комментариями)

> Ниже демонстрационный код: не «полный production», но с реалистичной структурой.

### 4.1 Конфиг `.env`

```env
# Bot API
BOT_TOKEN=123456:ABC...
WEBHOOK_BASE_URL=https://your-domain.example.com
WEBHOOK_PATH=/telegram/webhook

# Telethon
TG_API_ID=123456
TG_API_HASH=your_api_hash
TG_SESSION_NAME=telethon_monitor

# PostgreSQL
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=tg_monitor
DB_USER=tg_monitor_user
DB_PASSWORD=strong_password

# Monitoring
MONITOR_INTERVAL_SECONDS=60
MEDIA_STORAGE_PATH=./storage/media
```

### 4.2 Конфиг-класс

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    bot_token: str
    webhook_base_url: str
    webhook_path: str = "/telegram/webhook"

    tg_api_id: int
    tg_api_hash: str
    tg_session_name: str = "telethon_monitor"

    db_host: str
    db_port: int = 5432
    db_name: str
    db_user: str
    db_password: str

    monitor_interval_seconds: int = 60
    media_storage_path: str = "./storage/media"

    @property
    def webhook_url(self) -> str:
        return f"{self.webhook_base_url}{self.webhook_path}"

    @property
    def sqlalchemy_url(self) -> str:
        return (
            f"postgresql+psycopg://{self.db_user}:{self.db_password}"
            f"@{self.db_host}:{self.db_port}/{self.db_name}"
        )
```

### 4.3 Webhook и команды (aiogram)

```python
# app/presentation/webhook.py
from aiogram import Bot, Dispatcher, Router
from aiogram.filters import Command
from aiogram.types import Message
from fastapi import FastAPI, Request

router = Router()


@router.message(Command("start"))
async def start_handler(message: Message) -> None:
    await message.answer(
        "Привет! Я бот для медиа-мониторинга.\n"
        "Команды:\n"
        "/add_source - добавить источник\n"
        "/list_sources - список источников\n"
        "/remove_source - удалить источник\n"
        "/export - выгрузить последние N постов"
    )


@router.message(Command("list_sources"))
async def list_sources_handler(message: Message) -> None:
    # Здесь вызывается application use case
    # sources = await list_sources_use_case.execute(user_tg_id=message.from_user.id)
    # Ниже заглушка для примера
    sources = ["@bbc", "@meduzalive"]
    if not sources:
        await message.answer("Источники пока не добавлены.")
        return
    await message.answer("Текущие источники:\n" + "\n".join(f"- {s}" for s in sources))


def build_app(bot: Bot, dispatcher: Dispatcher) -> FastAPI:
    app = FastAPI()

    @app.post("/telegram/webhook")
    async def telegram_webhook(request: Request):
        data = await request.json()
        await dispatcher.feed_raw_update(bot=bot, update=data)
        return {"ok": True}

    return app
```

### 4.4 Адаптер Telethon (чтение постов)

```python
# app/infrastructure/telegram/telethon_reader.py
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime
from telethon import TelegramClient


@dataclass
class ReadPostDTO:
    external_post_id: int
    published_at: datetime
    text: str
    post_url: str
    media_paths: list[str]


class TelegramReaderClient:
    """Читает публичные каналы через Telethon."""

    def __init__(self, api_id: int, api_hash: str, session_name: str, media_dir: str):
        self._client = TelegramClient(session_name, api_id, api_hash)
        self._media_dir = media_dir

    async def connect(self) -> None:
        await self._client.start()

    async def disconnect(self) -> None:
        await self._client.disconnect()

    async def fetch_new_posts(self, channel: str, last_post_id: int | None, limit: int = 30) -> list[ReadPostDTO]:
        """
        Возвращает новые посты (ID > last_post_id).
        channel: @username или ссылка вида https://t.me/channel_name
        """
        entity = await self._client.get_entity(channel)
        messages = await self._client.get_messages(entity, limit=limit)

        new_posts: list[ReadPostDTO] = []
        for msg in reversed(messages):
            if not msg.id:
                continue
            if last_post_id is not None and msg.id <= last_post_id:
                continue

            media_paths: list[str] = []
            if msg.media:
                # Скачиваем медиа локально, чтобы потом отправлять через Bot API
                file_path = await self._client.download_media(msg.media, file=self._media_dir)
                if file_path:
                    media_paths.append(file_path)

            channel_username = getattr(entity, "username", None)
            if channel_username:
                post_url = f"https://t.me/{channel_username}/{msg.id}"
            else:
                post_url = "(private_or_unknown_link)"

            new_posts.append(
                ReadPostDTO(
                    external_post_id=msg.id,
                    published_at=msg.date,
                    text=msg.message or "",
                    post_url=post_url,
                    media_paths=media_paths,
                )
            )

        return new_posts
```

### 4.5 Сервис мониторинга

```python
# app/application/services/monitoring_service.py
from datetime import datetime, timezone


class MonitoringService:
    """Периодически обходит источники, сохраняет новые посты и шлёт уведомления."""

    def __init__(self, source_repo, post_repo, tg_reader, notifier):
        self._source_repo = source_repo
        self._post_repo = post_repo
        self._tg_reader = tg_reader
        self._notifier = notifier

    async def run_once(self) -> None:
        sources = await self._source_repo.get_all_active_tg_sources()

        for source in sources:
            posts = await self._tg_reader.fetch_new_posts(
                channel=source.external_id,
                last_post_id=source.last_post_external_id,
                limit=50,
            )

            for post in posts:
                # 1) Сохраняем пост в БД
                saved_post = await self._post_repo.create_post(
                    source_id=source.id,
                    external_post_id=post.external_post_id,
                    published_at=post.published_at,
                    post_url=post.post_url,
                    text=post.text,
                    media_paths=post.media_paths,
                )

                # 2) Уведомляем пользователя
                msg = (
                    f"Источник: {source.title}\n"
                    f"Дата: {saved_post.published_at:%Y-%m-%d %H:%M:%S}\n"
                    f"Ссылка: {saved_post.post_url}\n\n"
                    f"Текст:\n{saved_post.text[:3500]}"
                )
                await self._notifier.send_text(chat_id=source.user.telegram_user_id, text=msg)

                for media_path in saved_post.media_paths:
                    await self._notifier.send_media(chat_id=source.user.telegram_user_id, media_path=media_path)

                # 3) Обновляем "последний обработанный пост"
                source.last_post_external_id = post.external_post_id

            source.last_checked_at = datetime.now(timezone.utc)
            await self._source_repo.save(source)
```

### 4.6 Планировщик (периодический запуск)

```python
# app/application/services/scheduler_service.py
from apscheduler.schedulers.asyncio import AsyncIOScheduler


class SchedulerService:
    def __init__(self, monitoring_service, interval_seconds: int):
        self._monitoring_service = monitoring_service
        self._interval_seconds = interval_seconds
        self._scheduler = AsyncIOScheduler()

    def start(self) -> None:
        self._scheduler.add_job(
            self._monitoring_service.run_once,
            trigger="interval",
            seconds=self._interval_seconds,
            max_instances=1,  # защита от наложения задач
            coalesce=True,
        )
        self._scheduler.start()

    def shutdown(self) -> None:
        self._scheduler.shutdown(wait=False)
```

### 4.7 Настройка webhook при старте

```python
# app/main.py
import uvicorn
from aiogram import Bot, Dispatcher

from app.core.config import Settings
from app.presentation.webhook import router, build_app


async def on_startup(bot: Bot, settings: Settings) -> None:
    await bot.set_webhook(url=settings.webhook_url)


def run() -> None:
    settings = Settings()

    bot = Bot(token=settings.bot_token)
    dp = Dispatcher()
    dp.include_router(router)

    app = build_app(bot, dp)

    # Удобно для локального запуска через ngrok
    # На VPS запускайте за reverse proxy (nginx/caddy) с HTTPS
    uvicorn.run(app, host="0.0.0.0", port=8080)
```

---

## 5) Инструкция по установке и настройке PostgreSQL

Ниже — максимально простой путь.

### 5.1 Windows

1. Скачайте инсталлятор PostgreSQL с официального сайта: `https://www.postgresql.org/download/windows/`.
2. Установите (запомните пароль для пользователя `postgres`).
3. Откройте **SQL Shell (psql)**.

### 5.2 Ubuntu / Debian

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

Перейти в psql:

```bash
sudo -u postgres psql
```

### 5.3 Создание БД, пользователя, прав

Внутри `psql` выполните:

```sql
CREATE DATABASE tg_monitor;
CREATE USER tg_monitor_user WITH ENCRYPTED PASSWORD 'strong_password';
GRANT ALL PRIVILEGES ON DATABASE tg_monitor TO tg_monitor_user;
```

Дополнительно (после подключения к БД):

```sql
\c tg_monitor
GRANT ALL ON SCHEMA public TO tg_monitor_user;
ALTER SCHEMA public OWNER TO tg_monitor_user;
```

### 5.4 Подключение из Python

Установить зависимости:

```bash
pip install sqlalchemy psycopg[binary] alembic
```

Строка подключения:

```text
postgresql+psycopg://tg_monitor_user:strong_password@127.0.0.1:5432/tg_monitor
```

### 5.5 Миграции Alembic (минимально)

Инициализация:

```bash
alembic init migrations
```

В `alembic.ini` задайте URL БД.

В `migrations/env.py` подключите метаданные:

```python
from app.infrastructure.db.models import Base

target_metadata = Base.metadata
```

Создать миграцию:

```bash
alembic revision --autogenerate -m "init tables"
```

Применить:

```bash
alembic upgrade head
```

---

## 6) Пример реализации экспорта в XLSX

```python
# app/infrastructure/export/xlsx_exporter_openpyxl.py
from __future__ import annotations

from datetime import datetime
from pathlib import Path
from tempfile import gettempdir
from openpyxl import Workbook


class XlsxExportService:
    """Формирует XLSX из списка постов."""

    def export_posts(self, posts: list, filename_prefix: str = "posts_export") -> Path:
        wb = Workbook()
        ws = wb.active
        ws.title = "Posts"

        # Заголовки таблицы
        ws.append([
            "ID",
            "Название источника",
            "Дата/время",
            "Ссылка",
            "Текст поста",
            "Наличие/кол-во медиа",
        ])

        for p in posts:
            media_info = "нет" if p.media_count == 0 else f"да ({p.media_count})"
            ws.append([
                p.id,
                p.source_title,
                p.published_at.strftime("%Y-%m-%d %H:%M:%S"),
                p.post_url,
                p.text,
                media_info,
            ])

        # Немного авто-ширины колонок для удобства чтения
        ws.column_dimensions["A"].width = 10
        ws.column_dimensions["B"].width = 28
        ws.column_dimensions["C"].width = 20
        ws.column_dimensions["D"].width = 50
        ws.column_dimensions["E"].width = 80
        ws.column_dimensions["F"].width = 20

        tmp_dir = Path(gettempdir())
        file_path = tmp_dir / f"{filename_prefix}_{datetime.now().strftime('%Y%m%d_%H%M%S')}.xlsx"
        wb.save(file_path)
        return file_path
```

Пример отправки файла пользователю:

```python
# application use case (фрагмент)
async def export_last_posts_for_user(user_id: int, limit: int, post_repo, exporter, notifier):
    posts = await post_repo.get_last_posts_by_user(user_id=user_id, limit=limit)
    file_path = exporter.export_posts(posts)
    await notifier.send_document(chat_id=user_id, file_path=str(file_path), caption=f"Экспорт {limit} постов")
```

---

## 7) Рекомендации по развёртыванию (локально + VPS/роутер)

### 7.1 Локально (разработка)

1. Поднимите PostgreSQL.
2. Заполните `.env`.
3. Примените миграции `alembic upgrade head`.
4. Запустите приложение (`uvicorn app.main:app --host 0.0.0.0 --port 8080`).
5. Поднимите туннель HTTPS (например, ngrok):
   ```bash
   ngrok http 8080
   ```
6. Укажите `WEBHOOK_BASE_URL` как публичный HTTPS URL ngrok и вызовите `setWebhook`.

### 7.2 VPS (боевой или тестовый)

- Запуск через `Docker Compose` или `systemd`.
- Перед приложением — reverse proxy (Nginx/Caddy) + TLS (Let’s Encrypt).
- PostgreSQL либо локально на VPS, либо отдельным managed-сервисом.
- Обязательно:
  - бэкап БД;
  - ротация логов;
  - ограничение прав DB-пользователя;
  - переменные окружения через `.env`/secret manager.

### 7.3 Keenetic Giga (роутер)

Роутер обычно ограничен по CPU/RAM и удобству администрирования. Практичный подход:
- держать роутер только как сетевой узел (проброс, DDNS, firewall);
- бота и PostgreSQL запускать на mini-PC / VPS / NAS.

Если всё же запускать рядом с роутером — лучше в Docker на отдельном устройстве в локальной сети.

---

## Зависимости (пример)

```text
aiogram>=3.0
telethon>=1.35
fastapi>=0.115
uvicorn>=0.30
sqlalchemy>=2.0
psycopg[binary]>=3.2
alembic>=1.13
openpyxl>=3.1
apscheduler>=3.10
pydantic-settings>=2.5
```

---

## Почему такой стек

- **Telethon**: надёжно читает публичные каналы через MTProto (это критично для мониторинга).
- **aiogram + webhook**: удобно для командного интерфейса бота и отправки файлов/медиа.
- **SQLAlchemy + Alembic + PostgreSQL**: понятный и индустриальный путь, легко масштабировать при росте пользователей.
- **APScheduler**: простая и достаточная периодика для нагрузки 10–50 источников на старте.

Если захотите, следующим шагом можно сделать «боевой шаблон» репозитория (готовые файлы `app/main.py`, `docker-compose.yml`, `alembic`, минимальные репозитории и 2–3 рабочие команды) прямо в этом проекте.
