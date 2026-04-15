---
Проект: Oqapps University
Дата: 2026-03-21
Версия: 1.0
Статус: Draft
Автор: Евгений Агафонов
---

# Схема базы данных

## ER-диаграмма

```mermaid
erDiagram
    users ||--o{ enrollments : "записывается"
    users ||--o{ messages : "отправляет"
    users ||--o{ payments : "оплачивает"
    users ||--o{ lesson_progress : "проходит"

    courses ||--o{ modules : "содержит"
    modules ||--o{ lessons : "содержит"
    lessons ||--o{ lesson_materials : "имеет"
    lessons ||--o{ lesson_progress : "отслеживается"

    enrollments }o--|| courses : "на курс"

    payments }o--|| users : "от студента"
    payments }o--o| lessons : "за занятие"

    chat_rooms ||--o{ messages : "содержит"
    chat_rooms }o--|| users : "студент"
    chat_rooms }o--|| users : "куратор"

    users {
        uuid id PK
        string email
        string full_name
        string avatar_url
        string role
        timestamp created_at
    }

    courses {
        uuid id PK
        string title
        text description
        string image_url
        boolean is_published
        timestamp created_at
    }

    modules {
        uuid id PK
        uuid course_id FK
        string title
        text description
        int sort_order
    }

    lessons {
        uuid id PK
        uuid module_id FK
        string title
        text description
        text content
        int sort_order
        int price_kopecks
    }

    lesson_materials {
        uuid id PK
        uuid lesson_id FK
        string title
        string type
        string url
        string storage_path
    }

    lesson_progress {
        uuid id PK
        uuid user_id FK
        uuid lesson_id FK
        string status
        timestamp completed_at
    }

    enrollments {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        timestamp enrolled_at
    }

    payments {
        uuid id PK
        uuid user_id FK
        uuid lesson_id FK
        int amount_kopecks
        string status
        string payment_method
        timestamp created_at
    }

    chat_rooms {
        uuid id PK
        uuid student_id FK
        uuid curator_id FK
        string type
        timestamp created_at
    }

    messages {
        uuid id PK
        uuid chat_room_id FK
        uuid sender_id FK
        text content
        boolean is_read
        timestamp created_at
    }

    faq {
        uuid id PK
        string question
        text answer
        int sort_order
        boolean is_published
    }
```

## Список таблиц

| Таблица | Назначение | Связанные таблицы |
|---------|-----------|------------------|
| users | Профили пользователей (студенты, кураторы, менеджеры) | enrollments, messages, payments, lesson_progress |
| courses | Курсы (напр. "FlutterFlow разработчик") | modules, enrollments |
| modules | Модули/проекты внутри курса (Бургерная, ToDo, Химчистка) | lessons |
| lessons | Отдельные занятия | lesson_materials, lesson_progress, payments |
| lesson_materials | Материалы к занятию (файлы, ссылки) | lessons |
| lesson_progress | Прогресс студента по занятиям | users, lessons |
| enrollments | Записи студентов на курсы | users, courses |
| payments | Оплаты за занятия | users, lessons |
| chat_rooms | Чат-комнаты (студент-куратор, студент-менеджер) | messages, users |
| messages | Сообщения в чатах | chat_rooms, users |
| faq | Вопросы и ответы | — |

---

## Таблицы

### users

**Назначение:** Расширенный профиль пользователя (дополняет auth.users из Supabase Auth)

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK, совпадает с auth.users.id |
| email | text | Да | Email пользователя |
| full_name | text | Нет | Полное имя |
| avatar_url | text | Нет | URL аватара в Storage |
| role | user_role | Да | Роль: student, curator, manager, admin |
| telegram | text | Нет | Telegram username |
| created_at | timestamptz | Да | Дата создания |
| updated_at | timestamptz | Да | Дата обновления |

**Индексы:**

```sql
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_email ON users(email);
```

**Связи:**
- `id` → `auth.users.id` (один-к-одному)

---

### courses

**Назначение:** Каталог курсов

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| title | text | Да | Название курса |
| description | text | Нет | Описание |
| image_url | text | Нет | URL обложки |
| is_published | boolean | Да | Опубликован ли курс |
| created_at | timestamptz | Да | Дата создания |

---

### modules

**Назначение:** Модули/проекты внутри курса (напр. "Приложение бургерной", "Управление задачами")

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| course_id | uuid | Да | FK → courses.id |
| title | text | Да | Название модуля |
| description | text | Нет | Описание |
| sort_order | integer | Да | Порядок сортировки |
| created_at | timestamptz | Да | Дата создания |

---

### lessons

**Назначение:** Отдельные занятия внутри модуля

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| module_id | uuid | Да | FK → modules.id |
| title | text | Да | Название занятия |
| description | text | Нет | Краткое описание |
| content | text | Нет | Контент занятия (markdown) |
| sort_order | integer | Да | Порядок в модуле |
| price_kopecks | integer | Да | Цена в копейках (320000 = 3200₽) |
| is_free | boolean | Да | Бесплатное ли занятие (для пробного доступа) |
| created_at | timestamptz | Да | Дата создания |

**Индексы:**

```sql
CREATE INDEX idx_lessons_module ON lessons(module_id);
```

---

### lesson_materials

**Назначение:** Материалы к занятию — файлы и ссылки

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| lesson_id | uuid | Да | FK → lessons.id |
| title | text | Да | Название материала |
| type | material_type | Да | Тип: file, link, video |
| url | text | Нет | Внешняя ссылка (YouTube, RuTube, docs) |
| storage_path | text | Нет | Путь в Supabase Storage |
| sort_order | integer | Да | Порядок |

---

### lesson_progress

**Назначение:** Трекинг прогресса студента по занятиям

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| user_id | uuid | Да | FK → users.id |
| lesson_id | uuid | Да | FK → lessons.id |
| status | progress_status | Да | Статус: not_started, in_progress, completed |
| completed_at | timestamptz | Нет | Когда завершено |
| created_at | timestamptz | Да | Дата создания |

**Индексы:**

```sql
CREATE UNIQUE INDEX idx_lesson_progress_unique ON lesson_progress(user_id, lesson_id);
```

---

### enrollments

**Назначение:** Записи студентов на курсы

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| user_id | uuid | Да | FK → users.id |
| course_id | uuid | Да | FK → courses.id |
| enrolled_at | timestamptz | Да | Дата записи |

**Индексы:**

```sql
CREATE UNIQUE INDEX idx_enrollment_unique ON enrollments(user_id, course_id);
```

---

### payments

**Назначение:** Оплаты за занятия

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| user_id | uuid | Да | FK → users.id |
| lesson_id | uuid | Нет | FK → lessons.id (null для пакетов) |
| amount_kopecks | integer | Да | Сумма в копейках |
| status | payment_status | Да | Статус: pending, completed, failed, refunded |
| payment_method | text | Нет | Способ оплаты |
| external_id | text | Нет | ID в платёжной системе |
| created_at | timestamptz | Да | Дата создания |

**Индексы:**

```sql
CREATE INDEX idx_payments_user ON payments(user_id);
CREATE INDEX idx_payments_status ON payments(status);
```

---

### chat_rooms

**Назначение:** Чат-комнаты между студентом и куратором/менеджером/техподдержкой

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| student_id | uuid | Да | FK → users.id |
| curator_id | uuid | Да | FK → users.id |
| type | chat_type | Да | Тип: curator, manager, support |
| created_at | timestamptz | Да | Дата создания |

**Индексы:**

```sql
CREATE INDEX idx_chat_rooms_student ON chat_rooms(student_id);
```

---

### messages

**Назначение:** Сообщения в чатах

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| chat_room_id | uuid | Да | FK → chat_rooms.id |
| sender_id | uuid | Да | FK → users.id |
| content | text | Да | Текст сообщения |
| is_read | boolean | Да | Прочитано ли |
| created_at | timestamptz | Да | Дата отправки |

**Индексы:**

```sql
CREATE INDEX idx_messages_chat_room ON messages(chat_room_id, created_at);
CREATE INDEX idx_messages_unread ON messages(chat_room_id, is_read) WHERE is_read = false;
```

---

### faq

**Назначение:** Часто задаваемые вопросы

**Колонки:**

| Колонка | Тип | Обязательна | Описание |
|---------|-----|------------|---------|
| id | uuid | Да | PK |
| question | text | Да | Текст вопроса |
| answer | text | Да | Текст ответа |
| sort_order | integer | Да | Порядок |
| is_published | boolean | Да | Опубликован ли |
| created_at | timestamptz | Да | Дата создания |

---

## Enums

```sql
CREATE TYPE user_role AS ENUM ('student', 'curator', 'manager', 'admin');
CREATE TYPE progress_status AS ENUM ('not_started', 'in_progress', 'completed');
CREATE TYPE payment_status AS ENUM ('pending', 'completed', 'failed', 'refunded');
CREATE TYPE material_type AS ENUM ('file', 'link', 'video');
CREATE TYPE chat_type AS ENUM ('curator', 'manager', 'support');
```

## Общие паттерны

### Timestamps

Все таблицы используют `created_at` с дефолтным значением `now()`. Таблицы с изменяемыми данными имеют `updated_at` с триггером:

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### UUID as Primary Key

Все таблицы используют UUID v4 в качестве первичного ключа:

```sql
CREATE TABLE example (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY
);
```

### Soft Delete

Не используется в MVP. Удаление — hard delete с каскадом через FK constraints.
