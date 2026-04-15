---
Проект: Oqapps University
Дата: 2026-03-21
Версия: 1.0
Статус: Draft
Автор: Евгений Агафонов
---

# Файловое хранилище

## Бакеты

| Бакет | Назначение | Публичный | Max Size | Retention |
|-------|-----------|----------|----------|-----------|
| avatars | Аватары пользователей | Да | 5MB | Бессрочно |
| lesson-materials | Материалы к занятиям (zip, fig, pdf) | Нет | 100MB | Бессрочно |

### Создание бакетов

```typescript
// Аватары — публичный бакет
await supabase.storage.createBucket('avatars', {
  public: true,
  fileSizeLimit: 5 * 1024 * 1024, // 5MB
  allowedMimeTypes: ['image/jpeg', 'image/png', 'image/webp']
});

// Материалы к занятиям — приватный бакет
await supabase.storage.createBucket('lesson-materials', {
  public: false,
  fileSizeLimit: 100 * 1024 * 1024 // 100MB
});
```

## Политики доступа

### Аватары (публичный доступ на чтение)

```sql
-- Все могут видеть аватары
CREATE POLICY "Public avatar access"
  ON storage.objects FOR SELECT
  USING (bucket_id = 'avatars');

-- Пользователь загружает/обновляет только свой аватар
CREATE POLICY "Users can upload own avatar"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars'
    AND (storage.foldername(name))[1] = auth.uid()::text
  );

CREATE POLICY "Users can update own avatar"
  ON storage.objects FOR UPDATE
  USING (
    bucket_id = 'avatars'
    AND (storage.foldername(name))[1] = auth.uid()::text
  );
```

### Материалы к занятиям (приватный доступ)

```sql
-- Доступ к материалам только для оплативших занятие
CREATE POLICY "Paid lesson materials access"
  ON storage.objects FOR SELECT
  USING (
    bucket_id = 'lesson-materials'
    AND EXISTS (
      SELECT 1 FROM lesson_materials lm
      JOIN payments p ON p.lesson_id = lm.lesson_id
      WHERE lm.storage_path = name
      AND p.user_id = auth.uid()
      AND p.status = 'completed'
    )
  );
```

## Примеры использования

### Загрузка аватара

```typescript
const { data, error } = await supabase.storage
  .from('avatars')
  .upload(`${userId}/avatar.jpg`, file, {
    cacheControl: '3600',
    upsert: true
  });
```

### Скачивание материалов (signed URL)

```typescript
const { data, error } = await supabase.storage
  .from('lesson-materials')
  .createSignedUrl('course-1/lesson-2/sample.zip', 3600); // 1 час
```

## Лимиты

| Параметр | Лимит |
|----------|-------|
| Максимальный размер аватара | 5MB |
| Максимальный размер материала | 100MB |
| Допустимые форматы аватара | JPEG, PNG, WebP |

## Структура папок

```
avatars/
└── {user_id}/
    └── avatar.jpg

lesson-materials/
└── {course_slug}/
    └── {lesson_slug}/
        ├── sample.zip
        ├── project.fig
        └── guide.pdf
```
