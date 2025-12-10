##Нормализация до 1NF (Первая нормальная форма)
Решено: Все атрибуты атомарны
Изменения:
Категории вынесены в отдельную таблицу

Было: category: "Кухня" (строка в каждой задаче)

Стало: Categories таблица с уникальными категориями

Разделены составные сущности

Выделены отдельные таблицы для каждой сущности

Убраны повторяющиеся группы данных

##Нормализация до 2NF (Вторая нормальная форма)
Решено: Устранены частичные зависимости
Изменения:
Данные пользователей вынесены в отдельную таблицу Users

Было: неявный один пользователь

Стало: поддержка многопользовательской системы

Данные проектов вынесены в таблицу Projects

Было: все задачи в одном списке

Стало: группировка задач по проектам/комнатам

Разделены типы задач

Было: поле type: "once" | "recurring"

Стало: структурированные поля для регулярных задач

##Нормализация до 3NF (Третья нормальная форма)
Решено: Устранены транзитивные зависимости
Результат: Каждая таблица содержит только атрибуты, зависящие от ее PK

Устраненные транзитивные зависимости:
Было: Задача → Категория → Иконка категории
Стало: Задача → Category_id → Категория (иконка в таблице Categories)

Было: Задача → Пользователь → Настройки уведомлений
Стало: Задача → User_id → Пользователь (настройки в таблице Users)

# 🗃️ Конечная схема нормализации (3NF) - Умный планировщик уборки

## 📊 Полная ER-диаграмма после нормализации

```mermaid
erDiagram
    USER ||--o{ TASK : "создает"
    USER ||--o{ PROJECT : "владеет"
    PROJECT ||--o{ TASK : "содержит"
    TASK ||--o{ TASK_HISTORY : "имеет историю"
    TASK }o--o{ CATEGORY : "классифицируется через"
    
    USER {
        integer user_id PK
        string username UK
        string email UK
        datetime created_at
        boolean notification_enabled
        string theme
    }
    
    TASK {
        integer task_id PK
        string title
        text description
        datetime due_date
        string priority
        string status
        string task_type
        string recurrence_interval
        datetime reminder_time
        integer estimated_duration
        string location
        datetime created_at
        datetime completed_at
        integer user_id FK
        integer project_id FK
    }
    
    CATEGORY {
        integer category_id PK
        string name UK
        string icon
        string color
        datetime created_at
    }
    
    PROJECT {
        integer project_id PK
        string name
        text description
        integer user_id FK
        datetime created_at
    }
    
    TASK_CATEGORY {
        integer task_id PK,FK
        integer category_id PK,FK
        datetime assigned_at
    }
    
    TASK_HISTORY {
        integer history_id PK
        integer task_id FK
        datetime completed_at
        integer duration
        text notes
    }