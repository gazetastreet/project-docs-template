# 📋 [PROJECT_NAME] — Навигатор документации

> **Статус проекта:** 🟡 В разработке
> **Стек:** [Flutter / React Native / FlutterFlow]
> **Бэкенд:** Supabase
> **Дата старта:** YYYY-MM-DD
> **Последнее обновление:** YYYY-MM-DD

---

## Структура документации

### 00 — Мета
Служебные файлы проекта: глоссарий, контакты, правила ведения документации.

| Файл | Описание |
|------|----------|
| [GLOSSARY.md](00-meta/GLOSSARY.md) | Глоссарий терминов проекта |
| [CONVENTIONS.md](00-meta/CONVENTIONS.md) | Соглашения: как вести документы, нейминг, версионирование |

### 01 — Исследование (Research)
Большие исследовательские документы по нише, рынку, конкурентам, пользователям.

| Файл | Описание |
|------|----------|
| [MARKET-RESEARCH.md](01-research/MARKET-RESEARCH.md) | Исследование рынка и ниши (50-150 стр) |
| [COMPETITOR-ANALYSIS.md](01-research/COMPETITOR-ANALYSIS.md) | Разбор конкурентов |
| [USER-PERSONAS.md](01-research/USER-PERSONAS.md) | Портреты пользователей, сегменты аудитории |
| [DOMAIN-DEEP-DIVE.md](01-research/DOMAIN-DEEP-DIVE.md) | Глубокое погружение в предметную область |

### 02 — Продукт (Product)
Что приложение делает, как себя ведёт, какие фичи, какие экраны.

| Файл | Описание |
|------|----------|
| [VISION.md](02-product/VISION.md) | Видение продукта, цели, метрики успеха |
| [FEATURES.md](02-product/FEATURES.md) | Полный список функционала с приоритетами |
| [USER-FLOWS.md](02-product/USER-FLOWS.md) | Пользовательские сценарии (onboarding, core loop, retention) |
| [SCREENS.md](02-product/SCREENS.md) | Карта экранов с описанием каждого |
| [ROADMAP.md](02-product/ROADMAP.md) | Дорожная карта: что делаем когда |

### 03 — Дизайн (Design)
Всё про UI/UX, стилистику, компоненты.

| Файл | Описание |
|------|----------|
| [DESIGN-SYSTEM.md](03-design/DESIGN-SYSTEM.md) | Цвета, шрифты, отступы, компоненты |
| [UI-KIT.md](03-design/UI-KIT.md) | Описание UI-компонентов (кнопки, карточки, модалки) |
| [NAVIGATION.md](03-design/NAVIGATION.md) | Навигационная структура приложения (табы, стеки) |

### 04 — Техническая документация (Technical)
Ядро: база данных, API, функции, интеграции.

| Файл | Описание |
|------|----------|
| [ARCHITECTURE.md](04-technical/ARCHITECTURE.md) | Общая архитектура системы (диаграмма + описание) |
| **База данных** | |
| [DATABASE-SCHEMA.md](04-technical/database/DATABASE-SCHEMA.md) | Схема БД: таблицы, связи, индексы |
| [RLS-POLICIES.md](04-technical/database/RLS-POLICIES.md) | Row Level Security — политики доступа Supabase |
| [MIGRATIONS.md](04-technical/database/MIGRATIONS.md) | Лог миграций базы данных |
| **API и функции** | |
| [API-ENDPOINTS.md](04-technical/api/API-ENDPOINTS.md) | Все API эндпоинты (Edge Functions, REST) |
| [EDGE-FUNCTIONS.md](04-technical/functions/EDGE-FUNCTIONS.md) | Описание каждой Edge Function: что делает, триггеры |
| [TRIGGERS-WEBHOOKS.md](04-technical/functions/TRIGGERS-WEBHOOKS.md) | Триггеры БД, вебхуки, cron-задачи |
| **Интеграции** | |
| [AUTH.md](04-technical/integrations/AUTH.md) | Аутентификация (Supabase Auth, OAuth провайдеры) |
| [STORAGE.md](04-technical/integrations/STORAGE.md) | Файловое хранилище (Supabase Storage, CDN) |
| [AI-INTEGRATIONS.md](04-technical/integrations/AI-INTEGRATIONS.md) | AI-сервисы (OpenAI, Anthropic и т.д.) |
| [PUSH-NOTIFICATIONS.md](04-technical/integrations/PUSH-NOTIFICATIONS.md) | Пуш-уведомления (FCM, APNs) |
| [THIRD-PARTY.md](04-technical/integrations/THIRD-PARTY.md) | Прочие внешние сервисы (аналитика, крашлитика) |

### 05 — Бизнес-модель (Business)
Монетизация, цены, подписки, юнит-экономика.

| Файл | Описание |
|------|----------|
| [MONETIZATION.md](05-business/MONETIZATION.md) | Модель монетизации: подписки, токены, in-app purchases |
| [PRICING.md](05-business/PRICING.md) | Ценообразование, тарифы, пакеты |
| [UNIT-ECONOMICS.md](05-business/UNIT-ECONOMICS.md) | Юнит-экономика: LTV, CAC, ARPU, retention |
| [TOKEN-SYSTEM.md](05-business/TOKEN-SYSTEM.md) | Система токенов / кредитов (если есть) |

### 06 — Аналитика (Analytics)
Трекинг, метрики, события.

| Файл | Описание |
|------|----------|
| [EVENTS.md](06-analytics/EVENTS.md) | Список всех аналитических событий |
| [KPI-DASHBOARD.md](06-analytics/KPI-DASHBOARD.md) | Ключевые метрики и как их отслеживать |
| [AB-TESTS.md](06-analytics/AB-TESTS.md) | A/B тесты: что тестируем, результаты |

### 07 — Деплой (Deployment)
Сборка, публикация, CI/CD, среды.

| Файл | Описание |
|------|----------|
| [ENVIRONMENTS.md](07-deployment/ENVIRONMENTS.md) | Dev / Staging / Prod — настройки окружений |
| [BUILD-DEPLOY.md](07-deployment/BUILD-DEPLOY.md) | Как собирать и деплоить |
| [APP-STORE.md](07-deployment/APP-STORE.md) | Публикация в App Store / Google Play |

### 08 — Changelog
История изменений.

| Файл | Описание |
|------|----------|
| [CHANGELOG.md](08-changelog/CHANGELOG.md) | Лог всех значимых изменений по датам |
| [DECISIONS.md](08-changelog/DECISIONS.md) | Архитектурные решения (ADR): почему выбрали X вместо Y |

---

## Как пользоваться

1. **Скопируй папку** `project-docs-template` и переименуй под свой проект
2. **Замени** `[PROJECT_NAME]` на название проекта
3. **Заполняй постепенно** — не нужно всё сразу, начни с Research и Product
4. **Каждый файл** — самостоятельный документ с оглавлением и описанием
5. **Передавай ИИ** нужный файл для работы, а не весь проект целиком
