---
Проект: Oqapps University
Дата: 2026-03-21
Версия: 1.0
Статус: Draft
Автор: Евгений Агафонов
---

# Row Level Security — Политики доступа

## Общий подход

RLS включён на всех таблицах. Каждый пользователь видит только свои данные (прогресс, чаты, оплаты). Публичные данные (курсы, занятия, FAQ) доступны всем аутентифицированным пользователям.

**Принципы:**
- RLS включён на КАЖДОЙ таблице без исключений
- Deny by default — если нет политики, доступ закрыт
- Кураторы/менеджеры видят данные своих студентов через chat_rooms
- Admin роль имеет полный доступ через service_role key (серверные операции)

## Роли

### anon
Нет доступа ни к каким данным. Все страницы кроме auth требуют аутентификации.

### authenticated
Основная роль для студентов и кураторов. Доступ определяется политиками ниже.

### service_role
Серверные операции (Edge Functions, триггеры). Полный доступ ко всем данным. Используется только на бэкенде, никогда на клиенте.

## Таблица политик

| Таблица | Операция | Политика | Описание |
|---------|----------|----------|---------|
| users | SELECT | own_profile | Пользователь видит только свой профиль |
| users | UPDATE | own_profile | Пользователь редактирует только свой профиль |
| courses | SELECT | all_authenticated | Все аутентифицированные видят опубликованные курсы |
| modules | SELECT | all_authenticated | Все аутентифицированные видят модули |
| lessons | SELECT | all_authenticated | Все видят метаданные занятий (контент — по оплате) |
| lesson_materials | SELECT | paid_access | Только оплатившие занятие видят материалы |
| lesson_progress | SELECT | own_progress | Студент видит только свой прогресс |
| lesson_progress | INSERT/UPDATE | own_progress | Студент управляет только своим прогрессом |
| enrollments | SELECT | own_enrollments | Студент видит свои записи на курсы |
| payments | SELECT | own_payments | Студент видит свои оплаты |
| chat_rooms | SELECT | participant | Участник чата видит свои чат-комнаты |
| messages | SELECT | chat_participant | Участник чата видит сообщения в своих чатах |
| messages | INSERT | chat_participant | Участник чата отправляет сообщения в свои чаты |
| faq | SELECT | all_authenticated | Все видят опубликованные FAQ |

## SQL политики

### users

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);
```

### courses, modules, lessons

```sql
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE modules ENABLE ROW LEVEL SECURITY;
ALTER TABLE lessons ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Authenticated users can view published courses"
  ON courses FOR SELECT
  USING (is_published = true);

CREATE POLICY "Authenticated users can view modules"
  ON modules FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE courses.id = modules.course_id
      AND courses.is_published = true
    )
  );

CREATE POLICY "Authenticated users can view lessons"
  ON lessons FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM modules
      JOIN courses ON courses.id = modules.course_id
      WHERE modules.id = lessons.module_id
      AND courses.is_published = true
    )
  );
```

### lesson_materials

```sql
ALTER TABLE lesson_materials ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view materials for paid lessons"
  ON lesson_materials FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM payments
      WHERE payments.user_id = auth.uid()
      AND payments.lesson_id = lesson_materials.lesson_id
      AND payments.status = 'completed'
    )
    OR
    EXISTS (
      SELECT 1 FROM lessons
      WHERE lessons.id = lesson_materials.lesson_id
      AND lessons.is_free = true
    )
  );
```

### lesson_progress

```sql
ALTER TABLE lesson_progress ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own progress"
  ON lesson_progress FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own progress"
  ON lesson_progress FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own progress"
  ON lesson_progress FOR UPDATE
  USING (auth.uid() = user_id);
```

### payments

```sql
ALTER TABLE payments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own payments"
  ON payments FOR SELECT
  USING (auth.uid() = user_id);
```

### chat_rooms & messages

```sql
ALTER TABLE chat_rooms ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own chat rooms"
  ON chat_rooms FOR SELECT
  USING (auth.uid() = student_id OR auth.uid() = curator_id);

CREATE POLICY "Users can view messages in their chats"
  ON messages FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM chat_rooms
      WHERE chat_rooms.id = messages.chat_room_id
      AND (chat_rooms.student_id = auth.uid() OR chat_rooms.curator_id = auth.uid())
    )
  );

CREATE POLICY "Users can send messages in their chats"
  ON messages FOR INSERT
  WITH CHECK (
    auth.uid() = sender_id
    AND EXISTS (
      SELECT 1 FROM chat_rooms
      WHERE chat_rooms.id = messages.chat_room_id
      AND (chat_rooms.student_id = auth.uid() OR chat_rooms.curator_id = auth.uid())
    )
  );
```

### faq

```sql
ALTER TABLE faq ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Authenticated users can view published FAQ"
  ON faq FOR SELECT
  USING (is_published = true);
```

## Тестирование политик

```sql
-- Проверка всех политик для таблицы
SELECT * FROM pg_policies WHERE tablename = 'messages';

-- Тест от имени конкретного пользователя
SET request.jwt.claim.sub = 'user-uuid-here';
SELECT * FROM lessons; -- должен вернуть только опубликованные
```
