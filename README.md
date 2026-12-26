# aiplotdiz

Слой автоматического распознавания графиков, который готовит черновик данных для
редактора ручной коррекции (human-in-the-loop). Редактор — отдельный сервис;
интеграция с ним идёт через его REST API.

## Возможности

- находит рамку графика и засечки осей;
- опционально читает подписи осей через Tesseract;
- строит калибровку «пиксель → значение» для линейной и логарифмической шкал;
- извлекает кривые тремя режимами: `color` (кластеры по оттенку), `line`
  (трассировка наклонных линий номограмм), `ink` (компоненты связности);
- отбраковывает горизонтальные/вертикальные аннотации и зигзаги;
- отдаёт JSON с пиксельными и пересчитанными значениями;
- по `--push` создаёт сессию в редакторе и заливает калибровку и кривые.

## Установка

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r ai\requirements.txt
```

## Запуск

```powershell
# распознавание одного изображения
.venv\Scripts\python -m aiplot.cli in\valve.png `
  --x-range 3 3000 --x-scale log --y-range 10 1000 --y-scale log `
  --overlay out\valve_overlay.png --json out\valve.json --push

# HTTP-сервис распознавания
.venv\Scripts\python -m uvicorn aiplot.service:app --port 8010 --app-dir ai
```

`--overlay` рисует найденную рамку, засечки и трассы поверх исходника — главный
инструмент проверки перед ручной правкой.

### HTTP API

- `POST /recognize` — multipart `file` + `x_min/x_max/y_min/y_max`, `x_scale/y_scale`;
  возвращает полный JSON распознавания.
- `POST /recognize/push` — то же плюс создаёт сессию в редакторе (`base` — адрес API).
- `GET /health` — доступность OCR и адрес редактора по умолчанию.
- `GET /sessions/last` — id последней сессии и ссылка на UI.

Подробности, ограничения и тесты — в [ai/README.md](ai/README.md).

## Структура

```
ai/
  aiplot/       пакет распознавания (axes, frame, calibration, curves, ocr, push, service)
  tests/        синтетический график и регрессионный тест на реальном скане
  requirements.txt
upstream/
  react-editor/ редактор графиков (React + FastAPI) — исходники
  py-algorithms/ Python-библиотека оцифровки — исходники
```

## Тесты

```powershell
cd ai; ..\.venv\Scripts\python -m pytest -q
```

## Лицензии

Код в `ai/` — оригинальный. В `upstream/` лежат исходники сторонних проектов
(без файла лицензии) для справки и совместного запуска; из них в git входят только
исходники, без `node_modules`, `dist`, `temp`, кэшей и runtime-данных.

`in/` (сканы из каталогов производителей) и `out/` (рабочие артефакты) в git не
входят и лежат только локально.
