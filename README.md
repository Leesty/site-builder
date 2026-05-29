# site-builder

> Промпт-инструкция для Claude: как собирать продающие лендинги по карточкам бизнеса и заливать на GitHub Pages.

## Зачем это

Один раз скопировал промпт в чат с Claude — и он начинает делать сайты по нашему отработанному шаблону: 10 секций, нужный адаптив, правильные цветовые схемы под отрасль, автоматический пуш на `leesty.github.io/<slug>/`.

## Как использовать

### Вариант 1 — Claude Code (CLI на машине)

```bash
# 1. Открой Claude Code в любой папке
cd ~/Desktop/sites
claude

# 2. Скопируй содержимое SITE_BUILDER_PROMPT.md и вставь первым сообщением
# 3. Дальше пиши обычными словами:
#    "Сделай сайт по этой карточке: https://yandex.ru/maps/-/..."
#    или
#    "Сделай лендинг 'Маникюр в Казани', контакты возьми из брифа: ..."
```

### Вариант 2 — Claude.ai (веб-чат)

1. Открой [claude.ai](https://claude.ai)
2. Создай новый проект → Project Knowledge → загрузи `SITE_BUILDER_PROMPT.md`
3. В системный промпт вставь короткую инструкцию: «Следуй инструкциям из SITE_BUILDER_PROMPT.md в контексте»
4. Пиши брифы в чат

### Вариант 3 — Cursor / Windsurf / другие IDE с Claude

В настройках агента → System Prompt → вставь содержимое `SITE_BUILDER_PROMPT.md`.

### Вариант 4 — Telegram-бот (на будущее)

Если будем делать бота на Claude Agent SDK, этот промпт идёт в `systemPrompt` при инициализации сессии.

## Что нужно для работы

- GitHub аккаунт **Leesty** (доступ авторизован через `gh auth login`)
- Email: `seric212121@gmail.com`
- Доступ к Bash, файловой системе, gh CLI

## Файлы в этом репо

- [`SITE_BUILDER_PROMPT.md`](SITE_BUILDER_PROMPT.md) — основной промпт (копируется в Claude)
- `README.md` — этот файл

## Готовые референсы (что получается на выходе)

| Сайт | Стиль | Репо |
|---|---|---|
| https://leesty.github.io/ant-omoda/ | Dark Premium авто | [ant-omoda](https://github.com/Leesty/ant-omoda) |
| https://leesty.github.io/nezauryadny/ | Маркетинг lime | [nezauryadny](https://github.com/Leesty/nezauryadny) |
| https://leesty.github.io/asfaltirovanie-omsk/ | Строительство orange | [asfaltirovanie-omsk](https://github.com/Leesty/asfaltirovanie-omsk) |
| https://leesty.github.io/ant-omoda-styles/ | Каталог 5 стилей | [ant-omoda-styles](https://github.com/Leesty/ant-omoda-styles) |

## Лицензия / использование

Для внутреннего использования. Не публикуй ключи / токены / реальные клиентские данные в этом репо.
