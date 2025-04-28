# Database Schema

## Структура базы данных

```mermaid
erDiagram
    CITIES ||--o{ WEATHER_DATA : contains
    CITIES {
        string name PK "Название города"
        string country "Страна"
        string temperature "Температура"
        string description "Описание погоды"
    }
```
## SQL-файл
[SQL](sql/create_tables.sql)