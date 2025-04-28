# Диаграмма файлов приложения SuperWeather

## Основная структура проекта
```mermaid
graph TD
    A[SuperWeather] --> B[app]
    A --> C[.github/workflows]
    A --> D[assets]
    B --> E[src/main]
    B --> F[src/test]
    E --> G[java/by/bsu/superweather]
    E --> H[res]
    G --> I[data]
    G --> J[files]
    G --> K[ui]
    G --> L[MainActivity.kt]
```
## Ключевые директории и файлы

### 1. Модуль данных (`data/`)

| Файл                  | Назначение                                                                 |
|-----------------------|---------------------------------------------------------------------------|
| `CityDatabaseHelper.kt` | **Управление SQLite БД**:<br>- Создание/обновление таблиц<br>- Кэширование городов<br>- Работа с историей поиска |
| `Data.kt`              | **Модель данных погоды**:<br>- Поля: `city`, `time`, `temp` и др.<br>- Парсинг JSON из API |

### 2. UI компоненты (`files/`)

| Компонент            | Функционал                                                                 |
|----------------------|---------------------------------------------------------------------------|
| `MainCard.kt`        | **Главный экран с**:<br>- Текущей погодой<br>- Кнопками управления           |
| `TabLayout.kt`       | **Система вкладок**:<br>- Hours/Day/History                                 |
| `SearchComponents.kt`| **Поиск и история**:<br>- Диалог `dSearch`<br>- Список `SearchHistoryList`   |

### 3. Ресурсы (res/)
![Структура ресурсов](images/res_structure.png)

### 4. Тесты (src/test/)
![Распределение тестов](images/tests_distribution.png)

## Полная структура
```gherkin
SuperWeather/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/by/bsu/superweather/
│   │   │   │   ├── data/
│   │   │   │   │   ├── CityDatabaseHelper.kt
│   │   │   │   │   └── Data.kt
│   │   │   │   ├── files/
│   │   │   │   │   ├── MainCard.kt
│   │   │   │   │   ├── TabLayout.kt
│   │   │   │   │   └── SearchComponents.kt
│   │   │   │   └── MainActivity.kt
│   │   │   └── res/
│   │   │       ├── drawable/
│   │   │       ├── mipmap/
│   │   │       └── values/
│   │   └── test/
│   │       └── java/by/bsu/superweather/
│   │           ├── UITests.kt
│   │           └── DatabaseTests.kt
├── .github/
│   └── workflows/
│       └── android-ci.yml
└── assets/
    ├── screenshots/
    └── diagrams/
```