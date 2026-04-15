---
Проект: Oqapps University
Дата: 2026-03-21
Версия: 1.0
Статус: Draft
Автор: Евгений Агафонов
---

# Архитектура системы

## Обзор архитектуры

Веб-приложение на Next.js с бэкендом на self-hosted Supabase. Деплой фронтенда на Vercel. Архитектура — классический клиент-серверный паттерн с серверным рендерингом (SSR/SSG) и real-time коммуникацией через Supabase Realtime.

**Стек технологий:**
- Frontend: Next.js (React), TypeScript, Tailwind CSS
- Backend: Supabase (self-hosted) — PostgreSQL, Auth, Storage, Realtime, Edge Functions
- Deploy: Vercel (frontend), VPS (Supabase self-hosted)
- Дизайн: Figma

**Принципы:**
- Server-first рендеринг (SSR для SEO, SSG для статических страниц)
- Row Level Security (RLS) на уровне БД для авторизации
- Mobile-first адаптивный дизайн
- Минимальная сложность — монолитный фронтенд, BaaS вместо кастомного бэкенда

## Диаграмма

```mermaid
graph TB
    subgraph "Client"
        A[Next.js App<br/>Vercel] --> |SSR/SSG| B[React Components]
        B --> C[Supabase JS Client]
    end

    subgraph "Supabase (Self-hosted VPS)"
        D[PostgreSQL] --> E[Auth]
        D --> F[Storage]
        D --> G[Realtime]
        D --> H[Edge Functions]
        I[PostgREST API]
    end

    C --> |REST API| I
    C --> |Auth| E
    C --> |File Upload/Download| F
    C --> |WebSocket| G
    C --> |HTTP| H

    subgraph "External"
        J[YouTube / RuTube]
        K[Vercel CDN]
    end

    A --> K
    B --> |Video embeds| J
```

## Клиент (Next.js)

**Платформы:**
- Web: все современные браузеры (Chrome, Safari, Firefox, Edge)
- Адаптив: mobile (375px), tablet (768px), desktop (1440px)

**Ключевые библиотеки:**
- `next` — фреймворк (App Router)
- `react` — UI
- `@supabase/supabase-js` — клиент Supabase
- `@supabase/ssr` — SSR-интеграция Supabase с Next.js
- `tailwindcss` — стили
- `lucide-react` или `huge-icons` — иконки

**Структура проекта:**
```
src/
├── app/                    # Next.js App Router
│   ├── (auth)/             # Группа: онбординг, регистрация, вход
│   ├── (main)/             # Группа: главная, уроки, чат
│   ├── layout.tsx          # Корневой layout
│   └── globals.css         # Глобальные стили
├── components/             # Переиспользуемые UI-компоненты
│   ├── ui/                 # Базовые компоненты (Button, Input, Card)
│   └── features/           # Фичевые компоненты (LessonCard, ChatMessage)
├── lib/                    # Утилиты и клиент Supabase
│   ├── supabase/           # Клиент, middleware, серверные утилиты
│   └── utils.ts            # Общие утилиты
├── types/                  # TypeScript типы
└── hooks/                  # Custom React hooks
```

## Бэкенд (Supabase Self-hosted)

Supabase развёрнут на VPS через Docker Compose.

**Компоненты:**
- **PostgreSQL:** Основная БД — пользователи, курсы, занятия, прогресс, чаты, оплаты
- **Auth:** Email + пароль, JWT-токены, подтверждение email
- **Storage:** Bucket для материалов к занятиям (zip, fig, pdf), аватары пользователей
- **Edge Functions:** Обработка webhooks оплаты, уведомления
- **Realtime:** Чат с куратором — подписка на новые сообщения в реальном времени

## Внешние сервисы

| Сервис | Назначение | Документация |
|--------|-----------|-------------|
| Vercel | Хостинг и CDN для Next.js | vercel.com/docs |
| YouTube / RuTube | Видео-материалы к занятиям (embed) | — |
| Telegram | Контакт с поддержкой (внешняя ссылка) | — |

## Потоки данных

**Загрузка страницы урока:**
1. Пользователь открывает `/lesson/[id]`
2. Next.js SSR → запрос к Supabase (lesson + materials) с JWT
3. RLS проверяет, есть ли у пользователя доступ (оплачено ли занятие)
4. Рендер страницы с данными
5. Материалы загружаются из Supabase Storage по signed URL

**Отправка сообщения в чат:**
1. Пользователь набирает сообщение → POST в таблицу `messages`
2. Supabase Realtime отправляет событие подписчикам (куратор)
3. Куратор видит сообщение → отвечает → Realtime доставляет ответ студенту

## Безопасность

- **HTTPS:** Обязательно на всех соединениях (Vercel + VPS с SSL)
- **Аутентификация:** Supabase Auth, JWT-токены, httpOnly cookies через @supabase/ssr
- **Авторизация:** Row Level Security (RLS) на каждой таблице — пользователь видит только свои данные
- **Шифрование:** Пароли хешируются через bcrypt (Supabase Auth), данные в transit через TLS
- **Rate limiting:** На уровне Supabase Edge Functions + Vercel middleware
