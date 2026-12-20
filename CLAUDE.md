# brino-auto-demo-app

## Стек технологий
- **Язык:** Kotlin
- **Сборка:** Gradle (Kotlin DSL — `build.gradle.kts`, `settings.gradle.kts`)
- **Основной модуль:** `app/`

## Структура проекта
```
brino-auto-demo-app/
├── .github/              # CI/CD workflows
├── app/                  # Основной модуль приложения (исходники, ресурсы)
├── build.gradle.kts      # Конфигурация сборки корневого проекта
├── settings.gradle.kts   # Подключение модулей
├── gradle.properties     # Свойства Gradle
└── README.md             # Описание проекта
```

## Правила работы с Cline
1. **Перед любыми изменениями** уточняй задачу и предлагай план.
2. **Не модифицируй файлы вне `app/`** без явного согласия (кроме `build.gradle.kts`/`settings.gradle.kts` при необходимости).
3. **Проверяй сборку:** после изменений в Kotlin/Gradle файлах запускай `./gradlew build` (Windows: `gradlew.bat build`).
4. **Коммитируй поэтапно:** отдельные коммиты для отдельных функциональных изменений с понятными сообщениями.
5. **Экономия токенов:** если задача разбивается на несколько шагов, используйоследовательное обдумывание (sequential-thinking MCP) перед выполнением.

## Полезные команды
- `./gradlew build` — сборка проекта
- `./gradlew test` — запуск тестов
- `./gradlew clean` — очистка сборки

## Git
- Ветка по умолчанию: `main`
- Remote: `origin` → `https://github.com/pachkatrue/brino-auto-demo-app.git`
