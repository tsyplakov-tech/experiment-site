# P1. Развёртывание агента и доказательство его автономности

Выбранная платформа — **ductor**, шлюз — Telegram. В отчёт включены конфигурация Linux VPS, выдержки из серверного журнала и скриншоты работы бота в личном чате и группе.

## Конфигурация

Ниже приведён сокращённый фрагмент фактического `~/.ductor/config/config.json`. Для публикации токен заменён на `REDACTED`, а два идентификатора пользователей и два идентификатора групп — условными числами. Поля `_comment` поясняют настройки. [Конфигурация ductor](https://github.com/PleasePrompto/ductor/blob/main/docs/config.md)

```json
{
  "_comment_runtime": "Codex CLI с моделью gpt-6.1-sol. Часовой пояс ductor — Europe/Moscow.",
  "log_level": "INFO",
  "provider": "codex",
  "model": "gpt-6.1-sol",
  "language": "ru",
  "ductor_home": "~/.ductor",
  "user_timezone": "Europe/Moscow",
  "reasoning_effort": "low",
  "cli_timeout": 1800.0,
  "_comment_transport": "Telegram используется для личных чатов и групп с темами.",
  "transport": "telegram",
  "transports": ["telegram"],
  "telegram_token": "REDACTED",
  "_comment_access": "В списках доступа по два пользователя и две группы. В разрешённых группах упоминание бота не требуется.",
  "allowed_user_ids": [100000001, 100000002],
  "allowed_group_ids": [-1000000000001, -1000000000002],
  "group_mention_only": false,
  "_comment_execution": "Контейнерная изоляция ductor отключена. Показаны фактические параметры доступа к файлам и режим разрешений.",
  "permission_mode": "bypassPermissions",
  "file_access": "all",
  "docker": { "enabled": false },
  "api": { "enabled": false },
  "webhooks": { "enabled": false },
  "heartbeat": { "enabled": false },
  "_comment_skills": "Синхронизация навыков включена, в том числе для Codex CLI.",
  "skills": {
    "sync_enabled": true,
    "sync": { "claude": true, "codex": true, "gemini": true, "grok": true }
  },
  "max_budget_usd": null
}
```

Список доступа ограничивает обращения к боту через Telegram. Для процесса агента Docker отключён и задан `file_access: all`.

<figure markdown="1">
![Вывод ls -la в каталоге ~/.ductor на сервере](screenshots/ductor-directory.png)
<figcaption>Содержимое каталога ~/.ductor на сервере. Видны каталоги config, logs и workspace, а также файлы состояния сессий и задач.</figcaption>
</figure>

Вывод `systemctl --user cat ductor` подтверждает, что агент установлен как пользовательская служба systemd. Имя пользователя в путях заменено на `<user>`.

```ini
[Unit]
Description=ductor - Telegram bot powered by AI CLIs
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# systemd запускает ductor из каталога исполняемых файлов пользователя.
ExecStart=/home/<user>/.local/bin/ductor
# При аварийном завершении служба запускается снова через 5 секунд.
Restart=on-failure
RestartSec=5
Environment=PATH=/home/<user>/.local/bin:/usr/local/bin:/usr/bin:/bin
Environment=HOME=/home/<user>
Environment=DUCTOR_SUPERVISOR=1

[Install]
# При включении службы она привязывается к стандартной цели systemd пользователя.
WantedBy=default.target
```

`loginctl show-user "$USER" --property=Linger` вернул `Linger=yes`. systemd может запустить пользовательский менеджер служб при загрузке VPS до интерактивного входа. [Установка и служба ductor на Linux](https://github.com/PleasePrompto/ductor/blob/main/docs/installation.md)

## Запуск и диалог через шлюз

Выдержки из `journalctl --user -u ductor -b --no-pager -o short-iso`. Ниже время приведено в UTC, как в журнале. Идентификаторы и домашние пути сокращены.

```text
2026-12-07T21:17:34+00:00 systemd: Started ductor.service - ductor - Telegram bot powered by AI CLIs.
2026-12-07T21:18:06+00:00 skill_sync: Skill link created: ~/.codex/skills/ai-droneview -> ~/.ductor/workspace/skills/ai-droneview
2026-12-07T21:18:06+00:00 skill_sync: Skill link created: ~/.codex/skills/skill-creator -> [каталог встроенных навыков]/skill-creator
2026-12-07T21:18:25+00:00 orchestrator.providers: [main] Provider [codex]: authenticated
2026-12-07T21:18:36+00:00 telegram.startup: [main] Bot online: @ruftech_codex_bot (id=[скрыт])
2026-12-07T21:18:36+00:00 aiogram.dispatcher: [main] Start polling
```

При старте ductor подготовил ссылки на навыки `ai-droneview` и `skill-creator` для Codex CLI. Эти записи подтверждают синхронизацию навыков.

### Контрольный вызов навыка ai-droneview

Боту предложили применить `ai-droneview` к учебному примеру без внешних запросов и вернуть результат с меткой `P1-SKILL-CHECK`. В присланном текстовом ответе бот указал шаг 1 навыка «Определи объект».

Для вымышленного участка с вершинами A(0, 0), B(40, 0), C(40, 30) и D(0, 30) бот определил замкнутый прямоугольный контур размером **40 × 30 м** и вычислил площадь **1 200 м²**. Бот сообщил, что выполнил расчёт по условным координатам без внешних запросов. Проверка охватывает определение объекта и расчёт площади.

8 декабря в 11:29:17 UTC бот принял сообщение из Telegram и создал сессию Codex с моделью `gpt-6.1-sol`. Фоновая задача завершилась успешно, и в 11:31:12 UTC бот отправил в Telegram файл `artist_day.png`.

<figure markdown="1">
![Открытый личный чат с ботом RufTECH Codex и уведомления о запуске](screenshots/telegram-allowed-account.png)
<figcaption>Рисунок 1. Личный чат с ботом из аккаунта, у которого есть доступ. Видны уведомления о запуске после перезагрузки 2 и 8 декабря.</figcaption>
</figure>

## Доказательство автономности

На рисунке 1 бот сообщает о двух перезагрузках. Для второй перезагрузки сопоставлены список загрузок (`journalctl --list-boots`), журнал службы `ductor` и системный журнал SSH. Все записи относятся к одной загрузке VPS.

| Событие | Время по журналу (UTC) | Время по Москве |
|---|---|---|
| Первая доступная запись текущей загрузки | 7 декабря 2026, 21:17:02 | 8 декабря, 00:17:02 |
| systemd запустил `ductor.service` | 7 декабря, 21:17:34 | 8 декабря, 00:17:34 |
| Бот вышел в Telegram и начал опрос обновлений | 7 декабря, 21:18:36 | 8 декабря, 00:18:36 |
| Первый зафиксированный успешный SSH-вход пользователя службы (`Accepted password`, `session opened`) | 9 декабря, 20:14:54 | 9 декабря, 23:14:54 |

systemd запустил службу через **32 секунды** после первой доступной записи загрузки. Бот был онлайн примерно за **47 часов** до первого зафиксированного SSH-входа. Время выхода в Telegram соответствует уведомлению о перезагрузке на рисунке 1.

Планировщик cron работает внутри серверного процесса ductor и запускает задачи независимо от состояния клиента Telegram. При старте в журнале появилась запись `CronObserver started (0 jobs scheduled)`. На момент запуска запланированных задач было ноль. [Справочник команд и планировщика ductor](https://github.com/PleasePrompto/ductor#how-chats-work)

## Доказательство изоляции доступа

| Проверка | Как провести | Что приложить |
|---|---|---|
| Посторонний аккаунт | Из контролируемого аккаунта вне `allowed_user_ids` отправить тестовое обращение. Сопоставить время обращения с журналом шлюза. Если бот игнорирует сообщение, журнал должен помочь отличить отказ от недоступности шлюза. | Снимок экрана с обращением и наблюдаемым результатом. При молчаливом отказе добавить запись журнала и контрольный ответ разрешённому аккаунту. |

<figure markdown="1">
![Диалог Telegram об отказе в доступе к боту после команды /start](screenshots/telegram-denied-account.png)
<figcaption>Рисунок 2. При попытке отправить /start из аккаунта без доступа Telegram показывает отказ.</figcaption>
</figure>

Серверный журнал также показывает ограничение доступа для групп: 9 декабря в 20:00:55 UTC бот автоматически вышел из группы, которой не было в списке доступа (`Auto-left unauthorized group`).

Перед публикацией снимков и журналов скрыть токены, ключи и идентификаторы аккаунтов.

## Подписка и лимиты использования

Codex CLI на VPS использует личную подписку **ChatGPT Plus**. Вызовы модели учитываются в квоте подписки. В конфигурации ductor денежный лимит не задан (`max_budget_usd: null`).

<figure markdown="1">
![Вывод codex login status: Logged in using ChatGPT](screenshots/codex-chatgpt-login.png)
<figcaption>Команда codex login status подтверждает вход через ChatGPT. Тариф ChatGPT Plus указан владельцем аккаунта.</figcaption>
</figure>

## Интеграция с группой Telegram с темами

<figure markdown="1">
![Команда /new и ответ бота в теме General](screenshots/telegram-general-topic.png)
<figcaption>Рисунок 3. Бот отвечает в теме General. На снимке видны подтверждение сброса сессии Codex после команды /new и продолжение диалога в той же теме.</figcaption>
</figure>

<figure markdown="1">
![Список тем группы Telegram с сообщениями бота](screenshots/telegram-group-topics.png)
<figcaption>Рисунок 4. Список тем группы с сообщениями бота, в том числе в темах «Express JS проект», «Python» и General.</figcaption>
</figure>

## Журнал отладки

1 декабря 2026 года шлюз Telegram зарегистрировал три типа ошибок за один эпизод опроса `GetUpdates`. Время приведено по журналу `aiogram.dispatcher`. В предоставленном отрывке видны автоматические повторы. Окончательное исправление и успешный контрольный запуск пока не зафиксированы.

| Время и ошибка | Сообщение журнала | Гипотеза | Проверка | Действие и результат |
|---|---|---|---|---|
| 01:11:06–01:11:10, `TelegramRetryAfter` | `Failed to fetch updates - TelegramRetryAfter: Telegram server says - Flood control exceeded on method 'GetUpdates'. Retry in 5 seconds.`<br>`Original description: Too Many Requests: retry after 5` | Повторы раньше указанного Telegram срока могли продлить ограничение. | В журнале четыре ответа с `retry after 5`. Задержки между попытками, объявленные диспетчером, составили 1,000, 1,331, 1,597 и 2,176 с. | Диспетчер автоматически увеличивал интервал, но все четыре паузы были короче 5 с. Для контрольного запуска нужно выдержать `retry_after` и проверить, возобновился ли приём обновлений. |
| 01:11:13 и 01:11:16, `TelegramServerError` | `Failed to fetch updates - TelegramServerError: Telegram server says - Bad Gateway` | Возможен временный сбой на стороне шлюза Bot API или промежуточного узла. | Журнал показывает два одинаковых ответа. Для проверки причины их нужно сопоставить с результатом запроса к Bot API с того же VPS и сетевыми журналами за этот интервал. | Диспетчер запланировал повторы через 2,878 и 3,843 с. Следующая ошибка в предоставленном журнале — тайм-аут. Успешный ответ пока не зафиксирован. |
| 01:12:30, `TelegramNetworkError` | `Failed to fetch updates - TelegramNetworkError: HTTP Client says - Request timeout error` | Ответ Bot API мог не уложиться в клиентский тайм-аут из-за задержки на сетевом пути или со стороны сервиса. | В отрывке есть запись о тайм-ауте. Для проверки нужны фактический тайм-аут HTTP-клиента и замер времени ответа Bot API с VPS. | Диспетчер запланировал повтор через 4,882 с. Отрывок заканчивается на этой записи, итог попытки неизвестен. |

### Подтверждённое восстановление соединения 8–9 декабря

| Ошибка и время UTC | Результат повторов |
|---|---|
| 8 декабря, 20:45:17 — `TelegramNetworkError: HTTP Client says - Request timeout error` | `Connection established (tryings = 1)` в 20:45:35, через 18 с. |
| 8 декабря, 22:19:20 — `ClientOSError: [Errno 104] Connection reset by peer` | `Connection established (tryings = 1)` в 22:19:32, через 12 с. |
| 9 декабря, 01:11:35–01:11:37 — три ответа `Bad Gateway` | `Connection established (tryings = 3)` в 01:12:30, через 55 с после первой ошибки. |

В этих трёх эпизодах диспетчер восстановил соединение после автоматических повторов. Результат события 1 декабря с ограничением частоты запросов по-прежнему неизвестен.

[Вернуться к T1. Сравнительный анализ платформ](../research/agent-platform.md)
