# Android — карточки

Небольшой браузерный тренажёр по лекциям Android и Kotlin: карточки по теории и отдельный раздел с 23 задачами на Kotlin — функции, типы, nullable, строки, коллекции, циклы, Compose и корутины.

Прогресс карточек и черновики кода сохраняются в localStorage этого браузера. Редактор кода не запускает и не отправляет решения; для компиляции код можно вручную перенести в Kotlin Playground.

Сайт: https://ssanekmix.github.io/android-cards/

## Публикация

Каждый push в `main` запускает GitHub Actions workflow `.github/workflows/pages.yml`, который публикует корень репозитория в GitHub Pages.
