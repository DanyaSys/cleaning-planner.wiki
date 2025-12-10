Этап 1: Анализ требований и определение сущностей
Исходные данные:

Существующая структура LocalStorage

Функциональные требования к приложению

Выявленные сущности:
Пользователь (User) - владелец задач

Задача (Task) - основная единица планирования уборки

Категория (Category) - тип/место уборки (кухня, ванная и т.д.)

Проект (Project) - группа задач (комната, зона уборки)

История задач (Task_History) - выполнение задач для статистики

Атрибуты для каждой сущности:
sql
-- Пользователь: user_id, username, email, created_at, notification_enabled, theme
-- Задача: task_id, title, description, due_date, priority, status, task_type, ...
-- Категория: category_id, name, icon, color, created_at
-- Проект: project_id, name, description, user_id, created_at
-- История: history_id, task_id, completed_at, duration, notes

Этап 2: Создание концептуальной модели (ER-диаграмма)
Определение связей:
User → Task (1:∞) - один пользователь создает много задач

Project → Task (1:∞) - один проект содержит много задач

Task → Category (∞:∞) - задача может иметь несколько категорий

Task → Task_History (1:∞) - задача имеет историю выполнений

Концептуальная схема:
text
      Users
        |
        | 1:∞
        |
     Projects
        |
        | 1:∞
        |
      Tasks
     /      \
    /        \
 ∞:∞      1:∞
 /          \
Categories  Task_History

Этап 3: Логическое проектирование (Нормализация)
Начальная структура (денормализованная):
json
{
  "tasks": [
    {
      "id": 1,
      "title": "Помыть посуду",
      "category": "Кухня",          // Дублирование!
      "icon": "🍽️",               // Избыточность!
      "priority": "medium",
      "user_name": "Алексей",      // Транзитивная зависимость!
      "user_email": "alex@mail.com"
    }
  ]
}
Процесс нормализации:
Шаг 1: Приведение к 1NF (Первая нормальная форма)

text
Проблема: Составные атрибуты, повторяющиеся группы
Решение:
1. Все атрибуты сделаны атомарными
2. Категории вынесены в отдельную таблицу
3. Установлены первичные ключи

Результат:
Categories(category_id, name, icon, color)
Tasks(task_id, title, category_id, ...)
Шаг 2: Приведение к 2NF (Вторая нормальная форма)

text
Проблема: Частичные зависимости от составного ключа
Решение:
1. Пользователи выделены в таблицу Users
2. Проекты выделены в таблицу Projects
3. Установлены внешние ключи

Результат:
Users(user_id, username, email, ...)
Projects(project_id, name, user_id, ...)
Tasks(task_id, title, user_id, project_id, ...)
Шаг 3: Приведение к 3NF (Третья нормальная форма)

text
Проблема: Транзитивные зависимости
Решение:
1. M:M связь через Task_Categories
2. История вынесена в отдельную таблицу
3. Все неключевые атрибуты зависят только от PK

Результат (финальный):
Users(user_id PK, ...)           ← зависит только от user_id
Categories(category_id PK, ...)  ← зависит только от category_id
Tasks(task_id PK, ...)           ← зависит только от task_id
Task_Categories(PK: task_id+category_id) ← составной PK
Task_History(history_id PK, ...) ← зависит только от history_id