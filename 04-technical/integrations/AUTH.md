---
Проект: Oqapps University
Дата: 2026-03-21
Версия: 1.0
Статус: Draft
Автор: Евгений Агафонов
---

# Аутентификация

## Провайдеры

### Email/Password

Основной и единственный способ аутентификации на MVP. Supabase Auth с email + пароль.

**Конфигурация:**

```typescript
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'password123'
});
```

**Требования к паролю:**
- Минимальная длина: 8 символов
- Минимум 1 буква и 1 цифра

## Flows (Потоки)

### Sign Up (Регистрация)

3-шаговая регистрация:

```typescript
// Шаг 1-3: сбор данных на фронте
// Финальный шаг: отправка в Supabase
const { data, error } = await supabase.auth.signUp({
  email,
  password,
  options: {
    data: {
      full_name: name,
    }
  }
});
```

**Шаги:**
1. Registration 1 — ввод email
2. Registration 2 — ввод пароля, имени
3. Registration 3 — согласие с условиями, завершение
4. Supabase создаёт пользователя, отправляет confirmation email
5. Триггер создаёт запись в таблице `users` (через database trigger)
6. Редирект на Main page

### Sign In (Вход)

```typescript
const { data, error } = await supabase.auth.signInWithPassword({
  email,
  password
});
```

### Password Reset (Восстановление пароля)

```typescript
const { data, error } = await supabase.auth.resetPasswordForEmail(
  email,
  { redirectTo: 'https://oqapps.com/auth/reset-password' }
);
```

### Sign Out (Выход)

```typescript
const { error } = await supabase.auth.signOut();
```

## Token Management

### Access Token
**Время жизни:** 3600 секунд (1 час)

### Refresh Token
**Время жизни:** 30 дней

### Token Refresh Strategy
- `@supabase/ssr` автоматически обновляет токены через middleware
- При истечении access token — автоматический refresh
- При истечении refresh token — редирект на логин

## Session Handling

Next.js App Router + `@supabase/ssr`:

```typescript
// middleware.ts — обновление сессии при каждом запросе
import { createServerClient } from '@supabase/ssr';
import { NextResponse } from 'next/server';

export async function middleware(request) {
  const response = NextResponse.next();
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { /* cookie handlers */ } }
  );
  await supabase.auth.getUser();
  return response;
}
```

### Защита маршрутов

```typescript
// Серверный компонент — проверка авторизации
const { data: { user } } = await supabase.auth.getUser();
if (!user) redirect('/auth/login');
```

## Security

- HTTPS обязателен на всех соединениях
- Cookies: httpOnly, secure, sameSite='lax'
- CSRF: защита через sameSite cookies
- Rate limiting: на уровне Supabase Auth (встроенный)
- Confirmation email обязателен при регистрации

## Email Configuration

**SMTP:** Настраивается в Supabase Dashboard (self-hosted)

**Email Templates:**

| Template | Назначение | Переменные |
|----------|-----------|-----------|
| Confirmation | Подтверждение email при регистрации | {{ .ConfirmationURL }} |
| Recovery | Восстановление пароля | {{ .ConfirmationURL }} |
