# Материалы для запуска

[English](README.md) · [Русский](README.ru.md)

Материалы German Business Kit для LinkedIn и YouTube в дизайне «Beleg» (чек)
вместе с исходниками. Люди в примерах вымышлены; три ответа на слайдах 5–7 —
настоящие ответы в сокращении. Здесь нет деловых записей и налоговых
консультаций. Готовые видео (MP4) в Git не хранятся; соберите их командами ниже.

## Готово к использованию

| Файл | Назначение |
| --- | --- |
| `carousel-en/german-business-kit-carousel-en.pdf` | Английский документ для LinkedIn: 12 слайдов 1080×1350, три настоящих вопроса с ответами на английском (слайды 5–7) |
| `carousel-de/german-business-kit-carousel-de.pdf` | Немецкая версия: те же вопросы, заданные и отвеченные по-немецки |
| `carousel-ru/german-business-kit-carousel-ru.pdf` | Русская версия: те же три ситуации, заданные по-русски выпущенному набору 0.14 |
| `carousel-*/slides/*.png` | Слайды как изображения 1080×1350 для постов или комментариев |
| `post/linkedin-post.md` | Английский и немецкий посты, первый комментарий (EN · DE · RU), пост с видео и пост «настоящие вопросы» |
| `post/youtube.md`, `post/youtube.de.md`, `post/youtube.ru.md` | Название, описание с главами и теги YouTube для каждого языка |
| `post/scripts.md`, `post/scripts.de.md`, `post/scripts.ru.md` | Текст озвучки обоих видео на каждом языке; из него же строятся субтитры |
| `post/real-examples.md`, `post/real-examples.de.md`, `post/real-examples.ru.md` | Три настоящих вопроса с полными неотредактированными ответами |
| `video/*.srt`, `video/*.chapters.json` | Субтитры и время глав из последней сборки |
| `video/youtube-thumbnail.png` | Обложка YouTube, 1280×720 |
| `video/youtube-avatar.png`, `video/youtube-banner.png` | Аватар канала YouTube (800×800) и баннер (2560×1440, текст в безопасной зоне 1546×423) |

Видео для LinkedIn (4:5; английское около 99 с, немецкое 1:50, русское 1:47) и
обзоры для YouTube (16:9; 5:38, 6:17, 6:12) собираются локально в `video/` и
игнорируются Git. Немецкие и русские файлы оканчиваются на `-de` и `-ru`.

## Опубликовано

- Английский обзор [https://youtu.be/RQgjXzsnpFw](https://youtu.be/RQgjXzsnpFw) на английском канале
  автора [Ilya Fedotov (@ilyafedotov-en)](https://www.youtube.com/@ilyafedotov-en)
  (публичный с 10 декабря 2026 года, английские субтитры из `video/german-business-kit-youtube.srt`).
- Русский обзор [https://youtu.be/m3wRKJi8hS8](https://youtu.be/m3wRKJi8hS8) на русском канале
  автора [Ilya Fedotov (@ilyafedotov-ops)](https://www.youtube.com/@ilyafedotov-ops)
  (публичный с 12 декабря 2026 года, русские субтитры из `video/german-business-kit-youtube-ru.srt`).
  Описания обоих видео ссылаются друг на друга.
- Немецкий обзор снят с публикации вместе с прежним каналом продукта @GermanBusinessKit и больше не
  доступен на YouTube; файл остаётся в `video/` (`german-business-kit-youtube-de.mp4`, собирается локально).
  Впервые обзоры вышли на том канале 25 ноября 2026 года.
- Посты LinkedIn в `post/linkedin-post.md` ссылаются на обзор на своём языке, слайды в PDF и репозиторий.

## Что показывают видео

- Сцены-чеки с тем же содержанием, что и карусели.
- **Настоящие приложения:** неотредактированные скриншоты Claude и Codex с
  установленным набором из `installer/images/`: ответ с первым шагом в Claude,
  семь скиллов в Codex и разговор в Codex на языке видео (в английском видео —
  немецкий разговор в Codex). Разговоры — вымышленные
  примеры, ничего не отправляется. Они заменили прежнюю запись удалённого
  вымышленного браузерного прототипа.
- Три настоящих вопроса (Берлин, Гамбург, Мюнхен), каждый в новом сеансе Claude
  Code (Opus 5.5, высокое усилие) 25 ноября 2026 года. Английские и немецкие
  ответы получены с выпущенным пакетом `v0.13.0-preview.2`, и в подписях осталась
  эта версия; русские вопросы заданы по-русски с выпущенным пакетом
  `v0.14.0-preview.1` и подписаны 0.14.

## Дизайн

- `PRODUCT.md`: факты о продукте, использованные в дизайне.
- `DIRECTION.md`: выбранное направление (чек / Beleg).
- `DESIGN.md`: токены, шрифты, компоненты и правила «чекового» стиля.

## Пересборка

Нужны зависимости разработки репозитория (`npm ci` в корне и
`npx playwright install chromium`), а для видео — `ffmpeg`. Из
`presentation/build/`:

```sh
python3 make_receipts.py                 # пишет receipt-{en,de,ru}.html и scenes-receipt-yt-{en,de,ru}.html
node render-receipts.cjs en              # carousel-en: PNG + PDF (также de, ru)
node render-video.cjs linkedin           # video/german-business-kit-linkedin.mp4 + .srt + .chapters.json
node render-video.cjs youtube            # video/german-business-kit-youtube.mp4 + .srt + .chapters.json
node render-video.cjs youtube --lang de  # video/german-business-kit-youtube-de.mp4 (также linkedin и --lang ru)
node render-thumbnail.cjs thumbnail-receipt.html
node render-channel-art.cjs              # video/youtube-avatar.png + youtube-banner.png
```

`render-video.cjs` берёт текст озвучки из `post/scripts.md` (с `--lang` — из
`post/scripts.de.md` или `post/scripts.ru.md`), а звук — из `audio/*.mp3` (или
`audio/de/`, `audio/ru/`). Кадрирование скриншотов считается по их высоте, так что
для новых скриншотов не нужно подбирать смещения. Флаг `--stills 3,20,45` сохраняет отдельные кадры для проверки,
`CAPS=only` печатает таймлайн и разбивку субтитров без сборки. Шрифт Martian Mono
и библиотеки QR/штрихкода загружаются из Google Fonts и cdnjs во время сборки.
`swift check-qr.swift <png>` декодирует QR-коды. После пересборки обновите время
глав в `post/youtube*.md` по соответствующему `video/*.chapters.json`.

## Озвучка и музыка

Озвучка и инструментальная подложка созданы в Runway (Eleven v4): английский голос
«Niki», немецкий «Carla Blum», русский «Angelina». `audio/tasks.json`,
`audio/de/tasks.json` и `audio/ru/tasks.json` содержат ID задачи каждого текущего
фрагмента. Если меняется строка в файле озвучки, этот фрагмент нужно сгенерировать
заново тем же голосом.

## Новые настоящие вопросы

1. Экспортируйте выпущенный пакет в пустую папку:
   `git archive v<VERSION> .claude-plugin plugin.json skills | tar -x -C <kit-dir>`.
2. Для каждого вопроса запустите `build/qa/run.sh <kit-dir> <empty-work-root> <name> "<question>"`.
   Скрипт открывает изолированный сеанс Claude Code без пользовательских
   настроек, плагинов и MCP-серверов; инструменты ограничены веб-поиском,
   чтением и Python для арифметики. Журналы сеансов храните вне Git.
3. Проверьте запуск через `build/qa/summarize.py <name>/turn1.jsonl`, выгрузите
   ответы через `build/qa/export.py <work-root> <out.md> [de|ru]` и обновите
   содержимое слайдов в `build/make_receipts.py`. Каждая строка OK должна
   называть страницу, которую сеанс действительно открыл; недоступные источники
   показывайте красным.
