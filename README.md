# בית המדרש להלכה

מאגר חומרי הלכה לחיילים ולמפקדים — גיליונות, חוברות, זמני היום ושיעורים מוקלטים.

**כתובת האתר:** [https://beit-hamidrash.rabaz.co.il](https://beit-hamidrash.rabaz.co.il)

## מקורות המידע

האתר נבנה כאתר סטטי ומתעדכן אוטומטית מדי יום (ב־03:17 UTC) ובכל `push` ל־`main`:

- **Google Drive** (`scripts/crawl.py`) — סורק את תיקיית המאגר הציבורית (`14PifxaezRR8-LCZtONNsUS1iPUlkmITk`), מפיק עץ תיקיות, כריכות (`covers.py`, `foldercovers.py`), טקסט מלא לחיפוש בתוך הקונטרסים (`fulltext.py`) וטבלת לוחות זמנים (`zmanim.py`). תיקיית `פנימי – לא לפרסום` מסוננת ואינה מתפרסמת.
- **YouTube** (`scripts/videos.py`) — שואב סרטונים מפיד הערוץ (`UCNySKxULy7VBPkZIY5N0_3g`) וממזג עם הרשימה הקיימת.
- **Spotify** (`scripts/spotify.py`) — שואב פרקים מתוכנית הפודקאסט (`14hwNL6upLWg2VC1Z67pr5`) וממזג עם הרשימה הקיימת.

## מבנה הפרויקט

- `src/` — תבנית האתר (`template.html`), לוגואים (`logos.json`) ורשימות התחלה לווידאו וספוטיפיי.
- `scripts/` — סקריפטי Python לסריקה, עיבוד ובניית `_site/`.
- `static/` — תמונות Hero, אייקונים ולוגו תחום ניהו״ג (`nihug-logo.png`).
- `tools/drive-organizer/` — כלי עזר לארגון וקטלוג תיקיות ה־Drive (לא חלק מה־build של האתר).
- `.github/workflows/deploy-production.yml` — בניית `_site` ופריסה ל־Vercel Production.

## בנייה מקומית

דרישות: Python 3.12, `poppler-utils`, `catdoc`, וחבילות Python `python-docx` ו־`pillow`.

```bash
pip install python-docx pillow
python scripts/crawl.py data-items.json
python scripts/build.py data-items.json data-docs.json data-new.json
python scripts/tree.py data-items.json data-tree.json
python scripts/check.py data-docs.json
mkdir -p _site
python scripts/videos.py src/videos.json data-videos.json
python scripts/spotify.py src/spotify.json data-spotify.json
python scripts/assemble.py src data-docs.json data-tree.json _site/index.html data-new.json data-videos.json data-spotify.json
cp robots.txt .nojekyll static/* _site/
```

## פריסה (Production)

הפריסה מתבצעת דרך GitHub Actions (`.github/workflows/deploy-production.yml`) אל פרויקט `beit-hamidrash` ב־Vercel (`nihugs-projects`) בדומיין `beit-hamidrash.rabaz.co.il`.
Auto-deploy של Vercel Git כבוי (`vercel.json`) כדי שכל הפריסות יעברו דרך ה־workflow.

להרצה ידנית:

```bash
gh workflow run "Deploy Production" -R nihug-rabaz/beit-hamidrash --ref main
```

---

פותח ע״י בית המדרש להלכה בשיתוף תחום ניהו״ג · מטה הרבנות הצבאית
