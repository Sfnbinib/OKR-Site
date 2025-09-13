# Minimal CSV Dashboard — OKR / Tasks

Клиентская одностраничка (HTML+JS) для простого учёта OKR/задач через CSV.
Без бэкенда, без сборки. Идеально для Vercel/GitHub Pages.

## Файлы
- `index.html` — приложение.
- `data/areas.csv` — список областей (и веса).
- `data/krs.csv` — Key Results (target/current).
- `data/tasks.csv` — задачи (points, impact/urgency/effort/confidence).
- `data/daily.csv` — дневные отметки “1% лучше”.

## Импорт/Экспорт
1) Откройте сайт → **Импорт CSV** → выберите любые или все файлы.
2) После правок нажмите **Экспорт CSV**, чтобы сохранить актуальные версии.

## Формулы
- **OKR% (per Area)** = sum(current) / sum(target) по KR области (обрезано 100%).
- **Velocity** = сумма `points` у задач со статусом "Done".
- **PriorityScore** = `(impact * urgency * confidence) / effort`.

## Деплой на Vercel
- Import Git Repository → Framework Preset: **Other**  
- Build Command: _пусто_  
- Output Directory: `.`  
- Deploy → прикрепите свой домен в **Settings → Domains**.

---

Короткая README для GitHub (10 строк):

- Статичный дашборд для OKR/тасков на CSV
- Импорт/экспорт CSV прямо в браузере
- Chart.js + PapaParse с CDN
- Без сборки и сервера, готово для Vercel/GitHub Pages
- Файлы: `index.html`, `data/*.csv`
- Сортировка задач и визуализация OKR
- Редактируйте CSV — обновляйте сайт одной кнопкой
- Деплой: Framework=Other, Build=пусто, Output=.
- Домены подключаются в Settings → Domains
- MIT (по желанию)
