# MedGrapher

[![CI](https://github.com/FQingLars/MedGrapher/actions/workflows/ci.yml/badge.svg)](https://github.com/FQingLars/MedGrapher/actions/workflows/ci.yml)

Готовые сборки: [GitHub Releases](https://github.com/FQingLars/MedGrapher/releases).

Desktop-приложение (Tauri + SvelteKit) для подбора кодов МКФ, процедур Физио/ЛФК
и шкал оценки по клиническим диагнозам. Работает через **OpenAI-совместимый API**
(по умолчанию — бесплатная модель **Z.ai GLM-4.7-Flash**; также можно выбрать
OpenRouter или любого другого провайдера) и использует **RAG** — ретрив
релевантных карточек из встроенной медицинской ВБД (собрана из проекта
[MedGrapher2](https://github.com/FQingLars/MedGrapher2)).

## Как это работает

1. Пользователь вводит клинические диагнозы и выбирает шкалы.
2. `query_openrouter` (Rust, `src-tauri/src/lib.rs`):
   - **RAG-ретрив**: для каждого диагноза ищет top-N релевантных карточек во
     встроенной SQLite-ВБД (`src-tauri/tables/medgrapher_rag.db`, ~1.7 МБ:
     3021 диагноз, 1495 кодов МКФ, противопоказания Физио/ЛФК). Поиск —
     лексический (взвешенное пересечение токенов + МКБ-коды + фразовое вхождение),
     без внешних процессов и ONNX-моделей.
   - Собирает компактный контекст из карточек (коды МКФ с названиями, шкалы,
     процедуры с противопоказаниями) и подставляет его в промпт.
   - **Ограничение процедур**: Физио/ЛФК разрешены только из списка существующих
     (allow-list из БД и справочников). Модель не может выдумывать процедуры
     (например, «электросон»); неизвестные процедуры автоматически вырезаются
     из таблиц ответа.
   - Отправляет запрос выбранному провайдеру (`POST <base>/chat/completions`,
     Bearer-ключ, SSE-стриминг), парсит `choices[].delta.content`.
     По умолчанию: Z.ai, `https://api.z.ai/api/paas/v4`, модель `glm-4.7-flash`.
3. Ответ парсится на фронтенде (`parseResult`) и рендерится как Markdown-таблицы.

## Справочник

Панель «📚 Справочник» (кнопка в шапке) показывает справочные материалы из
`src-tauri/tables`:

- **Процедуры** — аппаратура, параметры, время, курс (из «Таблица физио общая.docx»);
- **Противопоказания** — абсолютные и относительные (из «ИИ3.docx»);
- **Процедуры ↔ МКФ** — коды МКФ, показания, ожидаемый эффект (из «ИИ2.docx»);
- **Протокол** — клинический протокол по инсульту (из «МР Инсульт.pdf»).

Данные загружаются в `medgrapher_rag.db` (таблицы `procedures`, `contra_full`,
`proc_icf`, `documents`) и дополнительно обогащают RAG-контекст.

Пересобрать справочник из docx/pdf:

```bash
python3 tools/import_reference.py   # нужен pdftotext (poppler-utils)
```

## Настройки

- **Провайдер**: Z.ai (по умолчанию), OpenRouter или «Другой OpenAI-совместимый API».
  Для последнего укажите Base URL вида `https://api.example.com/v1`.
- **Z.ai**: ключ создаётся на [z.ai](https://z.ai) в разделе API Keys (карта не нужна).
  Бесплатная модель — `glm-4.7-flash`.
- **OpenRouter**: ключ [openrouter.ai/keys](https://openrouter.ai/keys) → `sk-or-...`,
  модели — [openrouter.ai/models](https://openrouter.ai/models).
- **Модель**: у каждого провайдера свой реестр. Добавляйте ID модели вручную и
  выбирайте активную; список хранится в настройках приложения.

## Разработка

```bash
npm install
npm run tauri dev      # запуск приложения
npm run check          # svelte-check
cd src-tauri && cargo test --lib   # юнит + golden-тесты RAG
```

Golden-тест RAG: `src-tauri/tests/golden/rag_context_pneumonia.txt`.
Перегенерация: `UPDATE_GOLDEN=1 cargo test --lib golden_rag_context`.