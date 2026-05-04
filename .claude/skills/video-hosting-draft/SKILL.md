# Skill: video-hosting-draft

Заполняет черновики для очереди видео в Google Sheets: для каждого клипа с транскриптом генерирует 3 варианта заголовка, текста обложки и описания.

**Материалы:** `/Users/aleksandrsavostyanov/datapeople/DataPeople — Module 07 inputs/`
**Конфиг:** `.claude/skills/video-hosting-draft/config.md` (создаётся автоматически)

> ⚠️ **Идемпотентность:** клипы, уже присутствующие в таблице, пропускаются. Повторный запуск безопасен.

---

## Шаг 1 — проверь gws

```bash
gws auth status
```

Если `auth_method` = `none` — скажи пользователю выполнить `gws auth login --services sheets` и остановись.

---

## Шаг 2 — прочитай или создай конфиг таблицы

Проверь, существует ли `.claude/skills/video-hosting-draft/config.md`.

**Если файл есть** — прочитай его и извлеки `SPREADSHEET_ID`.

**Если файла нет** — создай новую таблицу:

```bash
gws sheets spreadsheets create --json '{
  "properties": {"title": "DataPeople Video Drafts"},
  "sheets": [{"properties": {"title": "Drafts"}}]
}'
```

Из ответа возьми `spreadsheetId`. Запиши заголовочную строку:

```bash
python3 << 'PYEOF'
import subprocess, json

SPREADSHEET_ID = "ПОДСТАВИТЬ"

headers = [
  "clip_id", "video_type",
  "title_1", "title_2", "title_3",
  "thumb_text_1", "thumb_text_2", "thumb_text_3",
  "desc_1", "desc_2", "desc_3",
  "final_title", "final_thumb_text", "final_desc",
  "approved", "published", "video_id"
]

result = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "update",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": "Drafts!A1",
        "valueInputOption": "RAW"
    }),
    "--json", json.dumps({"values": [headers]})
], capture_output=True, text=True)

if result.returncode != 0:
    print("ERROR:", result.stderr)
else:
    print("Заголовки записаны")
PYEOF
```

Затем сохрани конфиг:

```
.claude/skills/video-hosting-draft/config.md
---
SPREADSHEET_ID: <id>
SHEET_URL: https://docs.google.com/spreadsheets/d/<id>/edit
---
```

---

## Шаг 3 — прочитай уже обработанные клипы

```bash
python3 << 'PYEOF'
import subprocess, json, sys

SPREADSHEET_ID = "ПОДСТАВИТЬ"

result = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "get",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": "Drafts!A2:A"
    })
], capture_output=True, text=True)

if result.returncode != 0:
    print("ERROR:", result.stderr)
    sys.exit(1)

data = json.loads(result.stdout)
existing = [row[0] for row in data.get("values", []) if row]
print(json.dumps(existing))
PYEOF
```

Запомни список уже обработанных `clip_id`.

---

## Шаг 4 — обработай каждый клип

Папка с видео: `/Users/aleksandrsavostyanov/datapeople/DataPeople — Module 07 inputs/videos/`
Папка с транскриптами: `/Users/aleksandrsavostyanov/datapeople/DataPeople — Module 07 inputs/transcripts/`

Для каждого `.mp4` файла в папке `videos/`:

1. Извлеки `clip_id` из имени файла (без расширения)
2. Если `clip_id` уже в списке из шага 3 — пропусти
3. Проверь наличие файла `transcripts/<clip_id>.txt`. Если нет — пропусти с сообщением: `⚠️ <clip_id>: транскрипт не найден, пропускаю`
4. Прочитай транскрипт

### 4a. Классификация типа видео

Определи тип на основе содержимого транскрипта:
- **`case`** — рассказ о конкретном клиенте/компании с результатами (есть название компании + метрики/цифры + проблема, которую решили)
- **`educational`** — объяснение концепции, инструкции, how-to, общие рекомендации без конкретного клиента

### 4b. Генерация 3 вариантов

На основе транскрипта сгенерируй **3 варианта** каждого из трёх полей. Требования:

**`thumb_text` (текст на обложке):**
- Длина: 12–55 символов (с пробелами). Жёсткое ограничение.
- Sentence case: первая буква заглавная, остальные строчные
- Запрещено: эмодзи; знаки `!`, `?`, `…` в конце; точки в конце; ALL-CAPS слова длиннее 3 букв (аббревиатуры LLM, API, HR, B2B допустимы)
- Запрещено для `case`: начинать со слова «Кейс», включать «DataPeople»
- Запрещено для `educational`: начинать со слов «Обучение»/«Урок», включать «DataPeople»
- Хорошо работает двоеточие как разделитель: `Компания: результат` или `Тема: уточнение`
- Не более 3 строк при переносе по словам

**`title` (заголовок видео):**
- До 200 символов
- Привлекательный, информативный, отражает суть ролика
- Sentence case

**`desc` (описание):**
- 2–3 предложения, русский язык
- Кратко: о чём ролик, что зритель узнает

Три варианта должны быть разными по подаче:
- Вариант 1: безопасный, информативный
- Вариант 2: более смелый/эмоциональный
- Вариант 3: конкретика с цифрами/деталями из транскрипта

### 4c. Валидация thumb_text

Для каждого из трёх `thumb_text` выполни:

```bash
python3 << 'PYEOF'
import sys, re, json

def validate_thumb(text):
    if not (12 <= len(text) <= 55):
        return f"Длина {len(text)} символов, нужно 12–55"
    if text[-1] in ('!', '?', '…', '.'):
        return f"Запрещённый символ в конце: '{text[-1]}'"
    if re.search(r'\bDataPeople\b', text, re.IGNORECASE):
        return "Содержит 'DataPeople'"
    for token in text.split():
        clean = re.sub(r'[^A-Za-zА-Яа-яЁё]', '', token)
        if len(clean) > 3 and clean.upper() == clean and re.search(r'[A-Z]', clean):
            return f"ALL-CAPS токен длиннее 3 букв: '{token}'"
    # emoji check
    emoji_pattern = re.compile("[\U00010000-\U0010ffff]", flags=re.UNICODE)
    if emoji_pattern.search(text):
        return "Содержит эмодзи"
    return "OK"

# Подставить текст для проверки
texts = [
    "ПОДСТАВИТЬ_1",
    "ПОДСТАВИТЬ_2",
    "ПОДСТАВИТЬ_3"
]
for i, t in enumerate(texts, 1):
    print(f"{i}: {validate_thumb(t)}")
PYEOF
```

Если валидация вернула не `OK` — скорректируй вариант и повтори.

### 4d. Запись в таблицу

```bash
python3 << 'PYEOF'
import subprocess, json, sys

SPREADSHEET_ID = "ПОДСТАВИТЬ"

# Подставить реальные значения
row = [
    "clip_XXXXX",       # clip_id
    "educational",      # video_type
    "Заголовок 1",      # title_1
    "Заголовок 2",      # title_2
    "Заголовок 3",      # title_3
    "Текст обложки 1",  # thumb_text_1
    "Текст обложки 2",  # thumb_text_2
    "Текст обложки 3",  # thumb_text_3
    "Описание 1",       # desc_1
    "Описание 2",       # desc_2
    "Описание 3",       # desc_3
    "Заголовок 1",      # final_title (pre-fill = variant 1)
    "Текст обложки 1",  # final_thumb_text (pre-fill = variant 1)
    "Описание 1",       # final_desc (pre-fill = variant 1)
    "",                 # approved
    "",                 # published
    ""                  # video_id
]

result = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "append",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": "Drafts!A1",
        "valueInputOption": "RAW",
        "insertDataOption": "INSERT_ROWS"
    }),
    "--json", json.dumps({"values": [row]})
], capture_output=True, text=True)

if result.returncode != 0:
    print("ERROR:", result.stderr)
    sys.exit(1)
print("Строка добавлена")
PYEOF
```

---

## Шаг 5 — отчитайся

Выведи:
- Ссылку на таблицу (из конфига)
- Список обработанных клипов с типом (case/educational)
- Список пропущенных клипов с причиной
- Инструкцию редактору: просмотреть колонки C–K, при необходимости отредактировать L–N, поставить `да` в колонку O (approved)
