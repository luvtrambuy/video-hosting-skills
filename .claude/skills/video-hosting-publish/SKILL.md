# Skill: video-hosting-publish

Публикует одобренные редактором видео на видеохостинг. Читает из Google Sheets строки с `approved = да`, рендерит обложку через Pillow, загружает на `agentsim.online/video-hosting`.

**Конфиг:** `.claude/skills/video-hosting-draft/config.md` (создаётся скиллом `/video-hosting-draft`)
**API:** `https://agentsim.online/video_hosting/api/videos`
**Token:** `vh_3563cca7a2fb1045f85b9552b7a4286a872e3883`

> ⚠️ **Идемпотентность:** строки с `published = да` пропускаются. Повторный запуск безопасен.

---

## Шаг 1 — проверь gws

```bash
gws auth status
```

Если `auth_method` = `none` — скажи пользователю выполнить `gws auth login --services sheets` и остановись.

---

## Шаг 2 — прочитай конфиг таблицы

Прочитай `.claude/skills/video-hosting-draft/config.md` и извлеки `SPREADSHEET_ID`.

Если файл не существует — скажи пользователю сначала запустить `/video-hosting-draft` и остановись.

---

## Шаг 3 — прочитай таблицу и найди одобренные строки

```bash
python3 << 'PYEOF'
import subprocess, json, sys

SPREADSHEET_ID = "ПОДСТАВИТЬ"

result = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "get",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": "Drafts!A1:Q"
    })
], capture_output=True, text=True)

if result.returncode != 0:
    print("ERROR:" + result.stderr, file=sys.stderr)
    sys.exit(1)

data = json.loads(result.stdout)
rows = data.get("values", [])
if len(rows) < 2:
    print(json.dumps({"to_publish": [], "header": []}))
    sys.exit(0)

header = rows[0]
col = {h: i for i, h in enumerate(header)}

to_publish = []
for i, row in enumerate(rows[1:], start=2):  # row index in sheet (1-based, +1 for header)
    def get(field):
        idx = col.get(field)
        if idx is None or idx >= len(row):
            return ""
        return row[idx].strip()

    if get("approved").lower() == "да" and get("published").lower() != "да":
        to_publish.append({
            "sheet_row": i,
            "clip_id": get("clip_id"),
            "video_type": get("video_type"),
            "final_title": get("final_title"),
            "final_thumb_text": get("final_thumb_text"),
            "final_desc": get("final_desc"),
        })

print(json.dumps({"to_publish": to_publish, "col": col}, ensure_ascii=False, indent=2))
PYEOF
```

Если `to_publish` пуст — сообщи пользователю, что нет одобренных строк, и остановись.

---

## Шаг 4 — для каждой одобренной строки: рендер обложки и публикация

Для каждой записи из `to_publish`:

### 4a. Валидация final_thumb_text

```bash
python3 << 'PYEOF'
import sys, re

def validate_thumb(text):
    if not (12 <= len(text) <= 55):
        return f"Длина {len(text)} символов, нужно 12–55"
    if text and text[-1] in ('!', '?', '…', '.'):
        return f"Запрещённый символ в конце: '{text[-1]}'"
    emoji_pattern = re.compile("[\U00010000-\U0010ffff]", flags=re.UNICODE)
    if emoji_pattern.search(text):
        return "Содержит эмодзи"
    for token in text.split():
        clean = re.sub(r'[^A-Za-zА-Яа-яЁё]', '', token)
        if len(clean) > 3 and clean.upper() == clean and re.search(r'[A-Z]', clean):
            return f"ALL-CAPS токен длиннее 3 букв: '{token}'"
    return "OK"

text = "ПОДСТАВИТЬ"
result = validate_thumb(text)
print(result)
PYEOF
```

Если не `OK` — пропусти строку с сообщением об ошибке редактору.

### 4b. Рендер обложки

```bash
python3 << 'PYEOF'
import sys
from pathlib import Path
from PIL import Image, ImageDraw, ImageFont
import textwrap

MATERIALS = Path("/Users/aleksandrsavostyanov/datapeople/DataPeople — Module 07 inputs")
FONT_PATH = "/System/Library/Fonts/HelveticaNeue.ttc"
FONT_INDEX = 1

# Подставить реальные значения
clip_id = "ПОДСТАВИТЬ"
video_type = "ПОДСТАВИТЬ"  # "case" или "educational"
thumb_text = "ПОДСТАВИТЬ"
out_path = f"/tmp/{clip_id}_thumb.png"

template_path = MATERIALS / "thumbnails" / video_type / "template.png"
if not template_path.exists():
    print(f"ERROR: шаблон не найден: {template_path}", file=sys.stderr)
    sys.exit(1)

img = Image.open(template_path).convert("RGBA")
W, H = img.size  # 1280x720

# Текстовая зона: case = правая половина (50%–96% W), educational = левая (4%–50% W)
if video_type == "case":
    x_left = int(0.50 * W)
    x_right = int(0.96 * W)
else:
    x_left = int(0.04 * W)
    x_right = int(0.50 * W)

zone_width = x_right - x_left
COLOR = (26, 26, 58)  # #1A1A3A

def try_render(text, font_size):
    font = ImageFont.truetype(FONT_PATH, size=font_size, index=FONT_INDEX)
    # Разбиваем по словам, ищем разбивку не более 3 строк
    words = text.split()
    lines = []
    current = ""
    for word in words:
        test = (current + " " + word).strip()
        bbox = font.getbbox(test)
        if bbox[2] - bbox[0] > zone_width and current:
            lines.append(current)
            current = word
        else:
            current = test
    if current:
        lines.append(current)
    if len(lines) > 3:
        return None, None
    return font, lines

font = None
lines = None
for size in range(96, 34, -2):
    font, lines = try_render(thumb_text, size)
    if lines is not None:
        break

if lines is None:
    print(f"ERROR: текст '{thumb_text}' не влезает в 3 строки при минимальном шрифте", file=sys.stderr)
    sys.exit(1)

# Вертикальное центрирование
draw = ImageDraw.Draw(img)
line_height = font.getbbox("Ag")[3] - font.getbbox("Ag")[1]
line_spacing = int(line_height * 0.25)
total_h = len(lines) * line_height + (len(lines) - 1) * line_spacing
y_start = (H - total_h) // 2

for i, line in enumerate(lines):
    y = y_start + i * (line_height + line_spacing)
    draw.text((x_left, y), line, font=font, fill=COLOR)

img = img.convert("RGB")
img.save(out_path, "PNG")
print(f"OK:{out_path}")
PYEOF
```

Прочитай `out_path` из вывода (строка после `OK:`).

### 4c. Загрузка на видеохостинг

```bash
python3 << 'PYEOF'
import requests, sys
from pathlib import Path

MATERIALS = Path("/Users/aleksandrsavostyanov/datapeople/DataPeople — Module 07 inputs")
TOKEN = "vh_3563cca7a2fb1045f85b9552b7a4286a872e3883"
API_URL = "https://agentsim.online/video_hosting/api/videos"

# Подставить реальные значения
clip_id = "ПОДСТАВИТЬ"
title = "ПОДСТАВИТЬ"
description = "ПОДСТАВИТЬ"
thumb_path = "ПОДСТАВИТЬ"  # путь из шага 4b

video_path = MATERIALS / "videos" / f"{clip_id}.mp4"
if not video_path.exists():
    print(f"ERROR: видео не найдено: {video_path}", file=sys.stderr)
    sys.exit(1)

with open(video_path, "rb") as vf, open(thumb_path, "rb") as tf:
    resp = requests.post(
        API_URL,
        headers={"Authorization": f"Bearer {TOKEN}"},
        files={"video": (f"{clip_id}.mp4", vf), "thumbnail": (f"{clip_id}_thumb.png", tf)},
        data={"title": title, "description": description},
        timeout=120
    )

if resp.status_code == 201:
    data = resp.json()
    print(f"OK:{data['video_id']}")
else:
    print(f"ERROR: {resp.status_code} {resp.text}", file=sys.stderr)
    sys.exit(1)
PYEOF
```

Прочитай `video_id` из вывода (строка после `OK:`).

Удали временный thumbnail: `rm /tmp/<clip_id>_thumb.png`

### 4d. Обнови строку в таблице

```bash
python3 << 'PYEOF'
import subprocess, json, sys

SPREADSHEET_ID = "ПОДСТАВИТЬ"
sheet_row = 0  # ПОДСТАВИТЬ номер строки (из to_publish)
published_col = "P"  # колонка published
video_id_col = "Q"   # колонка video_id
video_id = "ПОДСТАВИТЬ"

# Обновить P (published = да)
r1 = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "update",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": f"Drafts!{published_col}{sheet_row}",
        "valueInputOption": "RAW"
    }),
    "--json", json.dumps({"values": [["да"]]})
], capture_output=True, text=True)

# Обновить Q (video_id)
r2 = subprocess.run([
    "gws", "sheets", "spreadsheets", "values", "update",
    "--params", json.dumps({
        "spreadsheetId": SPREADSHEET_ID,
        "range": f"Drafts!{video_id_col}{sheet_row}",
        "valueInputOption": "RAW"
    }),
    "--json", json.dumps({"values": [[video_id]]})
], capture_output=True, text=True)

if r1.returncode != 0 or r2.returncode != 0:
    print(f"ERROR при обновлении строки: {r1.stderr} {r2.stderr}", file=sys.stderr)
    sys.exit(1)
print(f"Строка {sheet_row} обновлена: published=да, video_id={video_id}")
PYEOF
```

---

## Шаг 5 — отчитайся

Выведи:
- Количество опубликованных видео
- Для каждого: `clip_id` → `video_id` → заголовок
- Ссылку на галерею: `https://agentsim.online/video-hosting`
- Список пропущенных строк с причиной (ошибка валидации или API)
