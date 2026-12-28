# Domio

Приложение для управления заявками на обслуживание жилых домов. Общий код для Android и iOS написан на Kotlin Multiplatform, интерфейс — на Compose Multiplatform.

## Модули и зависимости

- `:androidApp` запускает `App()` из `:shared` через `MainActivity`.
- `iosApp` — проект Xcode. Он открывает тот же интерфейс через `MainViewController` из фреймворка `Shared`.
- `:shared` отвечает за интерфейс и зависит от `:core`. Тема находится в `designsystem`, переходы между экранами — в `navigation`.
- `:core` предназначен для бизнес-правил и работы с данными. У него нет зависимостей от Compose и `:shared`.

## Куда добавлять код

Общий код платформ лежит в `src/commonMain/kotlin` каждого KMP-модуля. Для платформенных реализаций используем `androidMain` и `iosMain`.

Код группируем по функциональности (feature-first). На примере заявок структура выглядит так.

| Пакет относительно корня модуля | Назначение |
| --- | --- |
| `shared/feature/orders` | Экраны заявок, ViewModel и состояние интерфейса |
| `core/feature/orders/domain` | Бизнес-модели, интерфейсы репозиториев и бизнес-сценарии |
| `core/feature/orders/data` | Реализации репозиториев, запросы, локальные данные и преобразования моделей |
| `core/feature/orders/di` | Связывание реализаций с их интерфейсами |
| `core/common` | Код, который используют несколько функциональных разделов |

Корневой пакет в `:shared` — `com.umedev.domio`, в `:core` — `com.umedev.domio.core`. Пустые папки сохранены с помощью `.gitkeep`. При добавлении первого файла в папку заглушку можно удалить.

## Сборка и тесты

В PowerShell из корня проекта выполните `.\gradlew.bat :androidApp:assembleDebug` для сборки Android. Для запуска iOS откройте `iosApp/iosApp.xcodeproj` в Xcode на macOS.

Для локальных тестов Android используйте `.\gradlew.bat :core:testAndroidHostTest :shared:testAndroidHostTest`. На macOS для симулятора iOS на Apple Silicon используйте `./gradlew :core:iosSimulatorArm64Test :shared:iosSimulatorArm64Test`.
