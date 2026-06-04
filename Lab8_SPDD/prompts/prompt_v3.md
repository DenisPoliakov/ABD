# Структурированный промпт V3

## Назначение промпта

Третья версия промпта используется для реализации первой рабочей JavaScript-логики: выбор файла, drag-and-drop, отправка файла в существующий endpoint `/analyze`, обработка состояния загрузки и ошибок.

## REASONS Canvas

### Requirements

- Реализовать `web/app.js`.
- Подключиться к элементам формы загрузки.
- Поддержать выбор файла через input.
- Поддержать drag-and-drop.
- Отправлять файл в `POST /analyze` через `FormData`.
- Блокировать кнопку анализа на время запроса.
- Показывать toast-сообщения об ошибках и успехе.
- Сохранить последний отчет в переменной `lastReport`.

### Entities

- `fileInput`
- `uploadForm`
- `selectedFile`
- `analyzeButton`
- `toast`
- `lastReport`
- `AnalysisResponse`

### Approach

- Использовать браузерный `fetch`.
- Не подключать axios или другие зависимости.
- Вынести небольшие функции: `assignFile`, `showToast`, `loadModelInfo`, `renderReport`.
- Пока оставить `renderReport` как точку расширения для следующих промптов.

### Structure

- Все изменения внести в `web/app.js`.
- Не менять backend.
- Не менять endpoint `/analyze`.

### Operations

- Найти DOM-элементы через `querySelector`.
- Навесить обработчики `change`, `click`, `dragenter`, `dragover`, `dragleave`, `drop`, `submit`.
- При submit проверить наличие файла.
- Создать `FormData`.
- Выполнить `fetch("/analyze", { method: "POST", body: formData })`.
- При успешном ответе вызвать `renderReport(report)`.
- В `finally` восстановить кнопку.

### Norms

- Сообщения пользователю должны быть на русском языке.
- Ошибки логировать в консоль только для отладки.
- Пользователю показывать краткое понятное сообщение.

### Safeguards

- Не отправлять пустую форму.
- Не оставлять кнопку в disabled-состоянии после ошибки.
- Не падать, если API вернул ошибочный HTTP-статус.

## Текст промпта

Реализуй начальную JavaScript-логику фронтенда LogAI в `web/app.js`. Нужно сделать выбор файла, drag-and-drop, отправку файла в `/analyze`, состояния загрузки и toast-уведомления. Backend не изменяй. После успешного ответа сохрани JSON в `lastReport` и вызови функцию `renderReport(report)`, которую дальше можно будет расширять.
