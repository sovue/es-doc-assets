# API RKK Project 410 для авторов модов

:::info
**Другие языки:** эта страница также доступна на [английском](/docs/rkk_project_410_api_en) и [немецком](/docs/rkk_project_410_api_de) языках.
:::

Актуально для: **RKK Hook `1.6.0` (pkg 50)** · **`rkk-mod-api/1.0`** · **Ren'Py 7.4.11 (Python 2.7) и 8.x** · **Windows и Linux**

## Зачем это нужно и нужно ли вашему моду

При разборе багов от игроков обычно не хватает базовых данных: какая версия мода стояла у пользователя, на каком руте или дне произошёл вылет и какие сцены он открывал перед этим. Другая частая проблема: если название мода задаётся через `_()` или переменную, статический парсер менеджера не может прочитать его из файлов. А авторам менеджеров сохранений и UI-утилит нужен список активных модов и владелец текущей сцены без ковыряния во внутренних файлах менеджера.

Эти задачи решает **RKK Hook**, встроенный компаньон менеджера **RKK Project 410**. Менеджер ставит его автоматически. Если у игрока нет RKK Project 410, мод с заглушками продолжает работать как обычно.

| Какой у вас мод | Что пригодится | Время на внедрение |
| :--- | :--- | :--- |
| Обычный сюжетный мод | [Быстрый старт](#быстрый-старт): версия мода и контекст для отчётов о вылетах | ~1 минута |
| Крупный мод с рутами, переводами и ачивками | [Практические рецепты](#практические-рецепты): версия, динамическое название, контекст, заметки, ачивки | ~5 минут |
| Утилита, менеджер сохранений, UI-мод или серия из нескольких частей | [Практические рецепты](#практические-рецепты) (Event Bus) и [Продвинутый Mod API](#продвинутый-mod-api) (`rkk-mod-api/1.0`) | ~15 минут |
| Небольшой тестовый мод или отказ от любых интеграций | Ничего. Подключать API не обязательно | 0 минут |

:::attention
**Мод обязан работать и без RKK Project 410.** Пакет `RKK Hook` (11 файлов `.rpy` и иконка) ставится самим менеджером. **Не включайте файлы `RKK Hook` в архив вашего мода.** Если менеджера у игрока нет, функций `rkk_*` в игре не существует, и прямой вызов приведёт к `NameError`. Чтобы этого избежать, добавьте файл с заглушками (shim) из раздела ниже.
:::

## Быстрый старт

Создайте в папке вашего мода отдельный файл, например `rkk_compat.rpy`, и добавьте заглушки. Код совместим с Ren'Py 7.4.11 (Python 2.7) и Ren'Py 8.x:

```renpy
# Файл: game/my_mod/rkk_compat.rpy
# Приоритет -1500 нужен, чтобы заглушки загрузились раньше самого RKK Hook (init -995 и init 0).
# Если менеджер установлен, настоящие функции перезапишут их автоматически.
init -1500 python:
    if "rkk_report_mod_version" not in dir(store):
        def rkk_report_mod_version(mod_label, version):
            pass
    if "rkk_report_mod_title" not in dir(store):
        def rkk_report_mod_title(mod_label, title):
            pass
    if "rkk_set_context" not in dir(store):
        def rkk_set_context(key, value):
            pass
    if "rkk_note" not in dir(store):
        def rkk_note(text, tag=None):
            pass
```

В файле инициализации вашего мода передайте его версию в блоке `init 10:` (ключ должен совпадать с тем, под которым мод зарегистрирован в `mods[...]`):

```renpy
# Файл: game/my_mod/init.rpy
init:
    $ mods["my_mod"] = "Моя история"

# Важно: именно init 10:, а не обычный init:
init 10:
    $ rkk_report_mod_version("my_mod", "1.4.2")
```

В ключевых точках сюжета (начало рута, смена дня, сложные сцены) обновляйте контекст и ставьте заметки:

```renpy
# Файл: game/my_mod/scenario.rpy
label my_mod_day3_cafeteria:
    $ rkk_set_context("route", "Ulyana")
    $ rkk_set_context("day", "3")
    $ rkk_note("Началась вечерняя сцена у столовой", tag="scene")

    scene cg_cafeteria_evening
    "У столовой уже никого не было."
    return
```

**Почему `init 10:`, а не `init:`?** Базовые функции `rkk_*` создаются хуком на приоритете `init 0`. При одинаковом приоритете Ren'Py выполняет файлы по алфавиту, поэтому моды из Steam Workshop (их папки начинаются с цифр, например `123456789/...`) и локальные моды на буквы `a–q` запустятся раньше `RKK Hook` и вызовут пустую заглушку вместо настоящей функции. Приоритет `init 10:` гарантирует, что хук уже загружен. Подробнее о приоритетах читайте в статье [«Инициализация»](/docs/init).

### Как изменится отчёт о вылете

Без API вы видите только саму ошибку:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
```

С вызовами выше RKK Project 410 приложит к ошибке версию мода, состояние прохождения и последние события:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
Мод: my_mod v1.4.2
Контекст: route=Ulyana, day=3
Последние заметки:
  [scene] Началась вечерняя сцена у столовой (label: my_mod_day3_cafeteria)
```

:::tip
**Если нужен один разовый вызов без файла заглушек**, проверьте наличие функции через `hasattr`:

```renpy
python:
    if hasattr(store, "rkk_note"):
        rkk_note("Открыта секретная галерея")
```
:::

## Практические рецепты

Примеры ниже предполагают, что вы подключили нужные заглушки из [быстрого старта](#быстрый-старт) или полный шаблон из раздела [«Шпаргалка и правила безопасности»](#шпаргалка-и-правила-безопасности).

### Версия и динамическое название мода

`rkk_report_mod_version(mod_label, version)` привязывает версию мода к отчётам о вылетах и статистике сессии. `rkk_report_mod_title(mod_label, title)` нужна, когда название в `mods[...]` вычисляется через переменную или функцию перевода `_()`, из-за чего статический парсер менеджера не может прочитать его из кода.

```renpy
# Файл инициализации вашего мода (строго init 10)
init 10 python:
    my_mod_title = _("Моя история")
    mods["my_mod"] = my_mod_title
    rkk_report_mod_version("my_mod", "1.4.2")
    rkk_report_mod_title("my_mod", my_mod_title)
```

- **Лимиты:** `mod_label` (ключ из `mods[...]`) до 80 символов, `version` до 40 символов, `title` до 120 символов.
- **Особенность Ren'Py 7.4.11 (Python 2.7):** в `rkk_report_mod_version` передавайте только ASCII-символы (латиница, цифры, `_`, `.`, `-`), иначе на Python 2.7 вызов молча проигнорируется. В `rkk_report_mod_title` кириллица и любой Unicode работают без ограничений.
- **Хранение:** названия сохраняются в `{game}/rkk/mod-titles.json` и попадают в экспорт сессии.

### Контекст сессии и заметки для краш-логов

Используйте `rkk_set_context(key, value)` для текущего состояния, которое держится какое-то время (рут, день, глава, активная мини-игра), а `rkk_note(text, tag=None)` для разовых событий (вход в развилку, открытие сложного экрана, запуск мини-игры).

```renpy
# В сюжетных label-ах
label my_mod_day4_cards:
    $ rkk_set_context("route", "Slavya")
    $ rkk_set_context("day", "4")
    $ rkk_set_context("minigame", "cards")
    $ rkk_note("Запущена карточная мини-игра", tag="minigame")

    call my_mod_card_minigame

    # После завершения мини-игры убираем временный ключ (None или "")
    $ rkk_set_context("minigame", None)
    return
```

Если нужно прочитать текущий словарь контекста обратно в коде мода, вызовите `rkk_get_context()`.

- **Лимиты контекста:** до 16 ключей одновременно (при добавлении 17-го вытесняется самый старый по принципу FIFO), ключ до 40 символов, значение до 80 символов.
- **Лимиты заметок:** текст до 160 символов (лишнее обрезается с `…`), тег до 40 символов. В отчёте сохраняются последние 20 заметок. Каждая заметка также отправляется в шину событий как `rkk.note`.
- **Чего не стоит делать:** не вызывайте `rkk_note` на каждой реплике и внутри `interact_callbacks`, иначе буфер из 20 записей моментально заполнится мусором.

### Ачивки мода в экране «Чтение»

Выданные ачивки сохраняются в `{game}/rkk/mod-achievements.json` и отображаются игроку в менеджере на экране «Чтение». Повторный вызов для той же пары `(mod_label, ach_id)` ничего не делает и возвращает `False`.

Для простой выдачи достаточно одной функции `rkk_unlock_achievement`. Если вы хотите задать иконку, переводы, флаг скрытой/редкой ачивки или показать её в списке до получения, предварительно зарегистрируйте метаданные через `rkk_register_achievement` в `init 10`:

```renpy
# Необязательная регистрация в каталоге ачивок (init 10)
init 10 python:
    rkk_register_achievement(
        "my_mod",
        "true_ending",
        "True Ending",
        desc="Reached the secret ending",
        hidden=True,
        rare=True,
        icon="my_mod/images/ach_true.png",
        titles={"ru": "Истинная концовка", "de": "Wahres Ende"},
        descs={"ru": "Открыта секретная концовка", "de": "Geheimes Ende erreicht"},
    )
```

```renpy
# Выдача и проверка в сюжете
label my_mod_ending:
    # Выдача со стандартным уведомлением renpy.notify:
    $ rkk_unlock_achievement("my_mod", "true_ending", "Истинная концовка", "Открыта секретная концовка")

    # Если у мода своя плашка ачивок, отключите стандартное уведомление:
    $ rkk_unlock_achievement("my_mod", "gallery_100", "Коллекционер", notify=False)

    # Проверка, получена ли уже ачивка:
    if rkk_has_achievement("my_mod", "true_ending"):
        "Секретный эпилог открыт."
    return
```

- **Лимиты:** `mod_label` ≤ 80, `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160. Всего хранится до 512 выданных ачивок и до 256 записей каталога.
- **Иконка и локали:** `icon` должен быть относительным путём внутри мода (≤ 180 символов, без `..`, без ведущего `/` и без `http://`/`file:`). Поддерживаемые коды языков в `titles` и `descs`: `en`, `ru`, `de`, `es`, `es419`.
- **Своё уведомление:** при первой выдаче `rkk_unlock_achievement` всегда отправляет событие `rkk.achievement` (`{"mod", "id", "title", "desc"}`), даже если передано `notify=False`. На него можно подписаться через Event Bus и показать собственную плашку.

### События и межмодовая память (Event Bus)

Шина событий позволяет модам обмениваться данными без жёстких зависимостей и сохранять события между запусками игры. Например, сиквел может проверить, какую концовку игрок получил в первой части, даже если первая часть уже отключена.

В первой части (приквеле) отправляем событие при получении концовки:

```renpy
# В сюжете первого мода
label prequel_good_ending:
    $ rkk_emit("PrequelMod.ending", {"route": "ulyana", "outcome": "good"})
    return
```

Во второй части (сиквеле) читаем сохранённое значение напрямую или подписываемся на событие при инициализации:

```renpy
# В сюжете второго мода: чтение последнего значения и истории
label sequel_start:
    $ last_ending = rkk_bus_get("PrequelMod.ending")
    if last_ending and last_ending.get("outcome") == "good":
        "Она сразу узнала тебя."

    # При необходимости можно получить историю прошлых событий:
    $ recent_choices = rkk_bus_history("PrequelMod.ending", limit=10)
    return
```

Если нужна реакция на событие в реальном времени (например, при работе двух модов одновременно), подпишитесь в `init 10 python:` (подписки восстанавливаются после `Shift+R`):

```renpy
init 10 python:
    sequel_prequel_done = False

    def my_mod_on_prequel_done(event, data):
        global sequel_prequel_done
        sequel_prequel_done = True

    # replay=True сразу вызовет обработчик с последним значением с диска, если оно есть
    rkk_subscribe("PrequelMod.ending", my_mod_on_prequel_done, owner="my_mod", replay=True)
```

Чтобы отписаться от всех обработчиков вашего мода, вызовите `rkk_unsubscribe(owner="my_mod")`.

:::warning
**`rkk/bus-memory.json` — это общая память кампании, а не слот сохранения.** Данные шины переживают перезапуск игры и не откатываются при загрузке старого сейва. Это подходит для связи между частями серии или глобальных отметок, но **не храните через `rkk_emit` / `rkk_bus_get` обычные переменные текущего прохождения**. Для них используйте стандартные переменные Ren'Py.
:::

- **Системные события `rkk.*`:** отправлять события с префиксом `rkk.` модам запрещено (`rkk_emit` вернёт `False`), но на них можно подписываться: `rkk.label`, `rkk.note`, `rkk.crash`, `rkk.exit`, `rkk.achievement`, `rkk.save`, `rkk.load`. Исключения внутри колбэков перехватываются шиной и не роняют игру.
- **Лимиты:** имя события ≤ 80 символов; до 64 активных имён с подписками и до 32 подписчиков на имя; `data` принимает `None`, строку до 200 символов или словарь до 8 ключей (ключ ≤ 40, значение ≤ 80). На диске хранится до 2048 последних ключей и до 2048 записей журнала.

### Кнопка возврата в менеджер и информация о компаньоне

Перед тем как показывать кнопку возврата в менеджер, проверьте `rkk_is_companion_available()`. Функция возвращает `True`, только если найден `hook.ini` и существует исполняемый файл менеджера (на macOS всегда `False`).

```renpy
# В файле с экранами (screens.rpy)
screen my_mod_toolbar():
    if rkk_is_companion_available():
        textbutton _("Открыть RKK Project 410"):
            action Function(rkk_open_manager)
```

При вызове `rkk_open_manager()` хук сначала запускает менеджер (или выводит на передний план уже запущенный в трее экземпляр) и ждёт подтверждения около 1 секунды. Только после успешного запуска сохраняется `session.json` и вызывается `renpy.quit()`. Если запустить менеджер не удалось, игра не закроется: на экране появится `renpy.notify`, а причина запишется в `rkk/hook-launch.log`.

Для получения технических сведений о хуке используйте `rkk_companion_info()`. Без менеджера функция вернёт `{"available": False}`, с установленным RKK Hook `1.6.0` — словарь из 15 полей.

:::details Список всех 15 полей rkk_companion_info()

| Ключ | Тип | Описание |
| :--- | :--- | :--- |
| `available` | `bool` | Активна ли интеграция с менеджером (`hook.ini` + валидный путь) |
| `detect_crashes` | `bool` | Включён ли перехват крашей |
| `session_id` | `str` | Уникальный идентификатор текущей игровой сессии |
| `hook_version` | `int` | Числовая версия пакета хука (сейчас `50`) |
| `hook_version_label` | `str` | Читаемая версия пакета (сейчас `"1.6.0"`) |
| `event_bus` | `bool` | Доступна ли шина событий (`True` в `1.6.0`) |
| `event_bus_memory` | `bool` | Доступна ли файловая память шины (`True` в `1.6.0`) |
| `devtools` | `bool` | Доступен ли оверлей DevTools `Shift+F8` (`True` в `1.6.0`) |
| `achievements` | `bool` | Доступен ли SDK ачивок (`True` в `1.6.0`) |
| `contact_site` | `str` | Сайт разработчиков (`"http://rkk-union.com"`) |
| `contact_email` | `str` | Контактная почта (`"team@rkk-union.com"`) |
| `copyright` | `str` | Правообладатель (`"RKK UNION"`) |
| `vfs` | `bool` | Активен ли VFS-загрузчик RKK Bridge |
| `vfs_source` | `str` | Источник данных VFS (`"live"`, `"disk"` или `""`) |
| `vfs_mod_count` | `int` | Количество модов, подключённых через VFS |

:::

### Проверка соседних модов

`rkk_get_active_mods()` возвращает словарь `{mod_label: version}` для всех модов, которые вызвали `rkk_report_mod_version` в текущей сессии. Если вы вызываете её при инициализации, используйте `init 20:` (после `init 10:`, где моды сообщают свои версии), либо вызывайте уже в сюжете:

```renpy
# В label вашего мода (или в init 20 python:)
label my_mod_compat_check:
    $ active_versions = rkk_get_active_mods()
    if "busy_patch" in active_versions:
        $ rkk_note("Обнаружен busy_patch %s" % active_versions["busy_patch"], tag="compat")
    return
```

Если нужен полный список всех установленных или включённых модов (в том числе тех, которые не используют RKK API), переходите к разделу [«Продвинутый Mod API»](#продвинутый-mod-api) и функции `rkk_list_mods()`.

## Продвинутый Mod API

Контракт **`rkk-mod-api/1.0`** рассчитан на авторов системных модов, менеджеров сохранений, каталогов и UI-утилит. Он даёт доступ к полному каталогу модов, определению владельца метки или файла поверх VFS, `.rpa` и Workshop, событиям сохранения и управлению окном менеджера.

:::danger
**Не открывайте `{game}/rkk/rkk.db` и внутренние файлы в `{game}/rkk/*` напрямую.** Прямое чтение `rkk.db` через `sqlite3` конфликтует с блокировками SQLite WAL на Windows, мешает миграциям схемы и сломается при обновлении менеджера. Используйте только Python-фасады **`rkk-mod-api/1.0`**.
:::

### Как не нужно делать (на примере менеджера сохранений)

Допустим, вы пишете мод, который группирует сохранения по сюжетным модам и хочет подписывать каждый сейв реальным названием мода. Без API разработчики часто пытаются вытащить эти данные из внутренностей менеджера напрямую, и такой подход быстро ломается:

- **Чтение `{game}/rkk/rkk.db` через `sqlite3` (`SELECT ... FROM mods`):** схема таблиц и имена колонок не являются публичным контрактом и могут измениться в любом обновлении, а параллельное чтение на Windows создаёт конфликты с SQLite WAL. Вместо этого вызывайте `list_mods()` и `get_mod_info(mod_id)`.
- **Разбор `rkk_modloader-load-order.json`, регулярки по `/workshop/content/...` и обход диска через `os.path.isfile`:** такой поиск не видит файлы внутри `.rpa`-архивов, виртуальные пути VFS и часть локальных/AMRP-модов. Вместо этого один вызов `resolve_label_owner(label)` или `resolve_path_owner(filename)` вернёт `mod_id` с учётом всех источников.
- **Хардкод названий вроде `"rkk компаньон"`, чтобы отфильтровать служебные моды:** перестанет работать, как только игрок сменит язык интерфейса или название обновится. Вместо этого используйте `is_service_mod(mod_id)`.
- **Прямое вмешательство в объекты `store.rkk_store`:** внутреннее устройство хука меняется между версиями, и такие патчи легко роняют загрузку.

### Вызовы без регистрации (с `init -995`)

Функции `rkk-mod-api/1.0` загружаются хуком на **`init -995`**, раньше большинства сторонних модов. Для простых read-only запросов их можно вызывать напрямую. Лимит составляет **600 вызовов в минуту** на каждый мод-источник:

- `rkk_api_info()` → метаданные контракта (`api_contract`, `api_major`, `api_minor`, `available_scopes`).
- `rkk_is_service_mod(label_or_id)` → `True`, если это служебный мод (например, `RKKModManager`, `RKK Hook` или локализованный «RKK Компаньон»). Не проверяйте такие названия хардкодом.
- `rkk_resolve_label_owner(label)` → `mod_id` владельца Ren'Py-метки (через Rust VFS `0.5`, Cython VFS `0.4`, `.rpa` и Workshop/`game/mods/`) или `None` для ванильной игры.
- `rkk_resolve_path_owner(filename)` → `mod_id` владельца логического или физического пути файла, либо `None`.
- `rkk_list_mods(active_only=True)` → список копий словарей публичного каталога (`catalog.v1.json`).
- `rkk_get_mod_info(mod_id)` → словарь одного мода (поиск по `id`, `workshop_id` или `amrp_uid` без учёта регистра) или `None`.

### Зарегистрированный клиент `rkk_api_register` (рекомендуется)

Для утилит лучше один раз зарегистрировать клиент на **`init 100 python:`**. Он получает доступ только к явно указанным `scopes`, возвращает свежие копии словарей и перехватывает исключения внутри себя.

```renpy
# Файл: game/my_save_tool/rkk_integration.rpy
# Важно: строго в init 100 python:, НЕ через default
init 100 python:
    my_tool_rkk = None
    _rkk_reg = getattr(store, "rkk_api_register", None)

    if callable(_rkk_reg):
        my_tool_rkk = _rkk_reg(
            "my_save_tool",
            name="My Save Tool",
            version="2.0.0",
            scopes=(
                "catalog.read",
                "owner.resolve",
                "events.read",
                # Opt-in scope: будет отклонён, пока игрок не включит его в менеджере
                "collections.read",
            ),
            api_version="1.0",
        )

    def my_tool_get_mod_title_for_label(label_name):
        if my_tool_rkk is None:
            return None
        mod_id = my_tool_rkk.resolve_label_owner(label_name)
        if not mod_id or my_tool_rkk.is_service_mod(mod_id):
            return None
        info = my_tool_rkk.get_mod_info(mod_id)
        return info.get("title") if info else mod_id

    def _my_tool_on_save(event, data):
        pass

    if my_tool_rkk is not None:
        my_tool_rkk.on("rkk.save", _my_tool_on_save)
```

:::warning
**Не сохраняйте `RkkApiClient` в переменную `default`.** Класс `RkkApiClient` наследует `NoRollback` и не сохраняет живое состояние в сейвах. Если создать его через `default`, после загрузки сохранения объект станет неактивным (`dead: True`), все методы начнут возвращать пустые значения, а в аудит запишется `client.dead`. Храните клиент в обычной переменной внутри `init 100 python:` или в отдельном [store](/docs/stores).
:::

### Разрешения (11 scopes) и безопасность

Все клиенты, их реальные владельцы и журнал вызовов (`{game}/rkk/api-audit.ndjson`) видны пользователю в менеджере: **Настройки → Игра → Доступ и аудит Mod API**.

RKK Hook проверяет путь файла, из которого вызван `rkk_api_register`, и вычисляет `verified_owner`. Если мод пытается выдать себя за чужой `mod_id` (`owner_mismatch: True`), все **Opt-in** права для него принудительно блокируются. Вызов метода, чей scope не указан в `scopes=(...)`, также отклоняется (`undeclared_scope`).

| Scope | Уровень | По умолчанию | Методы `RkkApiClient` | Примечания |
| :--- | :--- | :--- | :--- | :--- |
| `catalog.read` | **Auto** | Вкл | `list_mods(active_only=True)`, `get_mod_info(mod_id)`, `has_mod(mod_id, active_only=True)`, `is_service_mod(label_or_id)` | Только публичные поля (без личных заметок, `user_tag` и путей ОС) |
| `owner.resolve` | **Auto** | Вкл | `resolve_label_owner(label)`, `resolve_path_owner(filename)` | Кэшированный поиск по Rust/Cython VFS, `.rpa` и Workshop |
| `runtime.read` | **Auto** | Вкл | `get_environment()` | Версия хука, VFS, Ren'Py, Steam Deck, язык, подключение IPC |
| `events.read` | **Auto** | Вкл | `on(event, fn)`, `off(event=None, fn=None)` | Разрешены только `rkk.label`, `rkk.save`, `rkk.load`, `rkk.exit` |
| `telemetry.write` | **Auto** | Вкл | `note(text, tag=None)`, `set_context(key, value)`, `report_version(version, mod_label=None)`, `report_title(title, mod_label=None)` | Действия привязываются к `mod_id` клиента |
| `achievements` | **Auto** | Вкл | `unlock_achievement(...)`, `has_achievement(...)`, `register_achievement(...)` | `mod_label` по умолчанию равен `mod_id` клиента |
| `bus` | **Auto** | Вкл | `emit(...)`, `subscribe(...)`, `unsubscribe(...)`, `bus_get(...)`, `bus_history(...)` | Межмодовая шина (`rkk.*` зарезервировано) |
| `collections.read` | **Opt-in** | **Выкл** | `list_collections()` | Файл `public/collections.v1.json` не создаётся, пока игрок не выдаст доступ |
| `updates.read` | **Opt-in** | **Выкл** | `get_update_status(mod_id)`, `list_updates()` | Файл `public/updates.v1.json` пишется только при выданном доступе |
| `manager.navigate` | **Opt-in** | **Выкл** | `open_manager(screen=None, mod_id=None)`, `open_workshop_item(workshop_id)` | Экраны: `""`, `"mods"`, `"workshop"`, `"settings"`; числовой `workshop_id`; 1 раз в 3 с; нужен запущенный менеджер (`proto 2`) |
| `manager.notify` | **Opt-in** | **Выкл** | `notify(title, message, level="info")` | `level`: `"info"`/`"warn"`, `title` ≤ 80, `message` ≤ 240; 1 раз в 10 с, макс. 5 за сессию; нужен `proto 2` |

Метод `client.info()` доступен без scope и возвращает текущий статус клиента (`api_contract`, `api_version`, `api_major`, `api_minor`, `mod_id`, `dead`, `owner_mismatch`, `granted_scopes`, `denied_scopes`, `available_scopes`).

:::details Схемы данных RkkApiClient (catalog, updates, collections, environment)

**Элемент каталога** (`list_mods` / `get_mod_info`):

```json
{
  "id": "331470001",
  "workshop_id": "331470001",
  "amrp_uid": "",
  "title": "My Save Tool",
  "steam_title": "My Save Tool",
  "author": "AuthorName",
  "tags": ["qol", "utility"],
  "source_kind": "workshop",
  "is_active": true,
  "is_technical": false,
  "dialogue_words": 4200,
  "dialogue_blocks": 310,
  "size_bytes": 1048576,
  "steam_time_created": 1700000001,
  "steam_time_updated": 1700050000,
  "steam_subscriptions": 2500,
  "load_order": 0,
  "vfs_mode": "strict"
}
```

**Статус обновления** (`get_update_status(mod_id)`, scope `updates.read`):

```json
{
  "id": "331470001",
  "update_available": true,
  "source": "amrp",
  "observed_at": 1700123456,
  "detail": "v2.1\nBugfixes"
}
```

(`list_updates()` возвращает список записей `{mod_id, source, observed_at, detail}`.)

**Коллекция** (`list_collections()`, scope `collections.read`):

```json
{
  "id": 1,
  "name": "Favorites",
  "mod_ids": ["331470001", "331470002"],
  "is_active": true
}
```

**Окружение** (`get_environment()`, scope `runtime.read`):

```json
{
  "hook_version": 50,
  "hook_version_label": "1.6.0",
  "vfs_backend": "rust-0.5",
  "renpy_version": "Ren'Py 7.4.11",
  "is_steam_deck": false,
  "manager_connected": true,
  "is_studio_attached": false,
  "language": "ru"
}
```

:::

## Шпаргалка и правила безопасности

### Сводная таблица публичных функций

| Функция | Раздел | Аргументы и лимиты | Без менеджера | Когда вызывать |
| :--- | :--- | :--- | :--- | :--- |
| `rkk_report_mod_version(mod_label, version)` | База | ASCII; `mod_label` ≤ 80, `version` ≤ 40 | `None` | `init 10:` |
| `rkk_report_mod_title(mod_label, title)` | База | `mod_label` ≤ 80, `title` ≤ 120 | `None` | `init 10:` |
| `rkk_set_context(key, value)` | База | ≤ 16 ключей (FIFO); `key` ≤ 40, `value` ≤ 80; `None`/`""` удаляет | `None` | В сюжете (`label`) |
| `rkk_get_context()` | База | без аргументов | `{}` | В сюжете / UI |
| `rkk_note(text, tag=None)` | База | `text` ≤ 160, `tag` ≤ 40; последние 20 в отчёте | `None` | Ключевые развилки |
| `rkk_unlock_achievement(mod_label, ach_id, title, desc=None, notify=True)` | Рецепты | `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160; ≤ 512 анлоков | `False` | В сюжете (`label`) |
| `rkk_has_achievement(mod_label, ach_id)` | Рецепты | `mod_label` ≤ 80, `ach_id` ≤ 64 | `False` | В сюжете / UI |
| `rkk_register_achievement(mod_label, ach_id, title, desc=None, hidden=False, rare=False, icon=None, titles=None, descs=None)` | Рецепты | ≤ 256 записей; `icon` ≤ 180 (относит.); локали `en/ru/de/es/es419` | `False` | `init 10:` |
| `rkk_emit(event, data=None)` | Рецепты | `event` ≤ 80 (не `rkk.*`); `data` ≤ 200 или dict ≤ 8 ключей | `False` | В сюжете (`label`) |
| `rkk_subscribe(event, fn, owner=None, replay=False)` | Рецепты | ≤ 64 имён, ≤ 32 подписчиков/имя; `fn(event, data)` | `False` | `init 10 python:` |
| `rkk_unsubscribe(event=None, fn=None, owner=None)` | Рецепты | фильтр по имени, функции и/или `owner` | `None` | Любое место |
| `rkk_bus_get(event)` | Рецепты | `event` ≤ 80 (читает `bus-memory.json`) | `None` | В сюжете / `init 10:` |
| `rkk_bus_history(event=None, limit=None)` | Рецепты | до 2048 записей, от старых к новым | `[]` | В сюжете / UI |
| `rkk_get_active_mods()` | Рецепты | без аргументов; моды с `rkk_report_mod_version` | `{}` | В сюжете / `init 20:` |
| `rkk_is_companion_available()` | Рецепты | без аргументов (`False` на macOS) | `False` | `screen` / `label` |
| `rkk_companion_info()` | Рецепты | без аргументов (15 ключей при активном хуке) | `{"available": False}` | `screen` / `label` |
| `rkk_open_manager()` | Рецепты | вызывать только если `rkk_is_companion_available()` | `None` | `Function(...)` в `screen` |
| `rkk_api_register(mod_id, name=None, version=None, scopes=(), api_version="1.0")` | Mod API | возвращает `RkkApiClient` (`NoRollback`) или `None` | `None` | `init 100 python:` |
| `rkk_api_info()` | Mod API | без аргументов | `{"api_contract": "rkk-mod-api/1.0", "api_major": 1, "api_minor": 0, "available_scopes": []}` | `init -994+` / runtime |
| `rkk_is_service_mod(label_or_id)` | Mod API | лимит 600/мин на источник | `False` | `init -994+` / runtime |
| `rkk_resolve_label_owner(label)` | Mod API | лимит 600/мин на источник | `None` | `init -994+` / runtime |
| `rkk_resolve_path_owner(filename)` | Mod API | лимит 600/мин на источник | `None` | `init -994+` / runtime |
| `rkk_list_mods(active_only=True)` | Mod API | лимит 600/мин на источник | `[]` | `init -994+` / runtime |
| `rkk_get_mod_info(mod_id)` | Mod API | поиск по `id`/`workshop_id`/`amrp_uid`; 600/мин | `None` | `init -994+` / runtime |

### Полный шаблон заглушек

:::details Полный канонический shim (copy-paste для всех публичных функций)

Положите этот блок в отдельный файл вашего мода (например, `game/my_mod/rkk_compat.rpy`). Код совместим с Ren'Py 7.4.11 (Python 2.7) и Ren'Py 8.x. Если у игрока установлен RKK Project 410, настоящие функции из `rkk_55_modapi.rpy` (`init -995`) и `rkk_50_api.rpy` (`init 0`) автоматически заменят эти заглушки.

```renpy
init -1500 python:
    if "rkk_note" not in dir(store):
        def rkk_note(text, tag=None):
            pass
    if "rkk_report_mod_version" not in dir(store):
        def rkk_report_mod_version(mod_label, version):
            pass
    if "rkk_report_mod_title" not in dir(store):
        def rkk_report_mod_title(mod_label, title):
            pass
    if "rkk_is_companion_available" not in dir(store):
        def rkk_is_companion_available():
            return False
    if "rkk_companion_info" not in dir(store):
        def rkk_companion_info():
            return {"available": False}
    if "rkk_get_active_mods" not in dir(store):
        def rkk_get_active_mods():
            return {}
    if "rkk_set_context" not in dir(store):
        def rkk_set_context(key, value):
            pass
    if "rkk_get_context" not in dir(store):
        def rkk_get_context():
            return {}
    if "rkk_open_manager" not in dir(store):
        def rkk_open_manager():
            pass
    if "rkk_emit" not in dir(store):
        def rkk_emit(event, data=None):
            return False
    if "rkk_subscribe" not in dir(store):
        def rkk_subscribe(event, fn, owner=None, replay=False):
            return False
    if "rkk_unsubscribe" not in dir(store):
        def rkk_unsubscribe(event=None, fn=None, owner=None):
            pass
    if "rkk_bus_get" not in dir(store):
        def rkk_bus_get(event):
            return None
    if "rkk_bus_history" not in dir(store):
        def rkk_bus_history(event=None, limit=None):
            return []
    if "rkk_unlock_achievement" not in dir(store):
        def rkk_unlock_achievement(mod_label, ach_id, title, desc=None, notify=True):
            return False
    if "rkk_has_achievement" not in dir(store):
        def rkk_has_achievement(mod_label, ach_id):
            return False
    if "rkk_register_achievement" not in dir(store):
        def rkk_register_achievement(mod_label, ach_id, title, desc=None, hidden=False, rare=False, icon=None, titles=None, descs=None):
            return False
    if "rkk_api_register" not in dir(store):
        def rkk_api_register(mod_id, name=None, version=None, scopes=(), api_version="1.0"):
            return None
    if "rkk_api_info" not in dir(store):
        def rkk_api_info():
            return {"api_contract": "rkk-mod-api/1.0", "api_major": 1, "api_minor": 0, "available_scopes": []}
    if "rkk_is_service_mod" not in dir(store):
        def rkk_is_service_mod(label_or_id):
            return False
    if "rkk_resolve_label_owner" not in dir(store):
        def rkk_resolve_label_owner(label):
            return None
    if "rkk_resolve_path_owner" not in dir(store):
        def rkk_resolve_path_owner(filename):
            return None
    if "rkk_list_mods" not in dir(store):
        def rkk_list_mods(active_only=True):
            return []
    if "rkk_get_mod_info" not in dir(store):
        def rkk_get_mod_info(mod_id):
            return None
```

:::

### Правила безопасности для разработчиков и ИИ-помощников

Десять ограничений, которые стоит соблюдать при интеграции вручную или с помощью ИИ-помощника:

1. **Синтаксис Python 2.7** (для Ren'Py 7.4.11): без f-strings (`f"..."`), `pathlib`, `nonlocal` и аннотаций типов. Используйте `"%s" % val` и стандартные модули.
2. **Приоритеты `init`:** заглушки (shim) в `init -1500 python:`; вызовы `rkk_report_mod_version`, `rkk_report_mod_title`, `rkk_subscribe`, `rkk_register_achievement` строго в `init 10:` (не в `init:`); вызов `rkk_api_register(...)` в `init 100 python:`.
3. **Только ASCII в `rkk_report_mod_version`:** передавайте латинский ключ `mod_label` и ASCII-строку `version` (например, `"1.4.2"`), чтобы вызов не отбросился на Python 2.7.
4. **Не храните `RkkApiClient` в `default`:** создавайте клиент в обычной переменной внутри `init 100 python:`, иначе после загрузки сейва он станет `dead: True`.
5. **Запрашивайте все нужные `scopes` сразу:** любой метод `RkkApiClient`, чей scope не перечислен в `rkk_api_register(..., scopes=(...))`, молча отклоняется.
6. **Не открывайте `{game}/rkk/rkk.db` напрямую:** работайте только через `rkk-mod-api/1.0`, иначе сломаете SQLite WAL и миграции базы игрока.
7. **Не включайте файлы `RKK Hook` в архив мода:** компаньон ставит сам менеджер; в моде должны быть только ваш код и заглушки.
8. **Не перезаписывайте колбэки Ren'Py:** никогда не пишите `config.label_callbacks = []` (или `interact_callbacks` / `quit_callbacks`), добавляйте функции через `.append(...)`. При переопределении `config.exception_handler` или `renpy.quit` сохраняйте и вызывайте предыдущий обработчик (см. [«Конфликты переменных и файлов»](/docs/conflicts)).
9. **Не путайте Event Bus с сейв-слотом:** `rkk_emit` и `rkk_bus_get` пишут в общий файл кампании `rkk/bus-memory.json` и не откатываются при загрузке сохранения.
10. **Не спамьте `rkk_note` и проверяйте автономный запуск:** не вызывайте `rkk_note` на каждом шаге `interact` и всегда тестируйте мод при отключённом `RKK Hook`.

### Как проверить, что интеграция заработала

1. **Запуск без менеджера:** временно отключите или уберите `RKK Hook` и запустите мод. Не должно быть `NameError` и нерабочих кнопок менеджера в UI (при проблемах с путями или запуском см. [«Распространённые ошибки»](/docs/errors)).
2. **Оверлей DevTools в игре:** нажмите **`Shift+F8`** или **`F7`**. В панели отображаются текущий `context`, последние события `bus` и статус самопроверки хука (`rkk/selftest/latest.json`).
3. **Проверка в RKK Project 410:** после закрытия игры откройте экран **«Чтение»** (сессия и выданные ачивки) и **Настройки → Игра → Доступ и аудит Mod API** (зарегистрированный клиент, выданные/отклонённые scopes и журнал `rkk/api-audit.ndjson`).
4. **Тестовый вылет (по желанию):** временно добавьте `$ raise RuntimeError("test")` после вызовов `rkk_set_context` и `rkk_note`, затем проверьте, что в отчёте менеджера появились версия мода, контекст и заметки.

### Как получить бейдж `RKK API` в библиотеке менеджера

Моды с рабочей интеграцией RKK Hook или `rkk-mod-api/1.0` могут получить в библиотеке RKK Project 410 зелёный бейдж **`RKK API`** и карточку «Поддержка экосистемы RKK» через реестр совместимости (`supports_mod_api`). Для добавления напишите команде RKK UNION на `team@rkk-union.com` или свяжитесь через [rkk-union.com](http://rkk-union.com), указав ID мода в Steam Workshop (или AMRP UID) и краткий список используемых возможностей API.

### Под капотом

:::details Какие механизмы Ren'Py использует RKK Hook

Вся внутренняя логика RKK Hook `1.6.0` изолирована в отдельном модуле `rkk_store` и синглтоне `sys.modules["_rkk_runtime"]` (объект наследует `NoRollback` и не сохраняется в сейвы). При загрузке хук подключается к механизмам Ren'Py без перезаписи чужих обработчиков и без дублирования после `Shift+R`:

- `config.exception_handler`: перехват сбоев с обязательным вызовом предыдущего обработчика; поддерживаются обе сигнатуры (3-аргументная Ren'Py 7.3.5–8.3.x и одноаргументная Ren'Py 8.4+).
- `os.startfile` и `webbrowser.open`: блокируют только автооткрытие файлов `traceback.txt`, `errors.txt`, `error.txt` и `mod-logging.log`, чтобы при вылете не всплывало окно Проводника; остальные пути и URL не затрагиваются.
- `renpy.quit`, `config.quit_callbacks`, `config.python_exit_callbacks`: фиксация итогов сессии при любом способе выхода.
- `config.label_callbacks` (или fallback `config.label_callback` с цепочкой), `config.interact_callbacks`: сбор таймлайна, heartbeat, команд и позиций (добавляются через `.append`).
- `config.save_json_callbacks` и `config.after_load_callbacks`: события `rkk.save` / `rkk.load` и восстановление ссылки на хук после загрузки сейва.
- `config.keymap`, `_default_keymap`, `config.underlay`, `config.overlay_screens`: горячие клавиши DevTools (`Shift+F8` и `F7`; штатный `profile_once` переносится с `K_F8` на `noshift_K_F8`).
- `config.periodic_callbacks`: опрос канала Studio IPC, только когда открыт инструмент Studio.
- Корневой `logging.Handler` стандартного модуля `logging`: копирует записи `INFO+` в `{game}/rkk/mod-logging.log` (лимит 256 КБ), не отключая чужие обработчики и `print`.

:::

:::details Служебные функции для разработчиков инструментов

В публичном `store` есть ещё 2 служебные функции, которые не нужны обычным сюжетным и UI-модам и поэтому не включены в базовый shim:

- `rkk_toggle_devtools()`: программно открывает или закрывает диагностический оверлей DevTools (аналог `Shift+F8` / `F7`).
- `rkk_visual_poll_reload()`: внутренний хелпер hot-reload для Visual Author (`rkk/reload.request` с проверкой `session_id` и legacy-метка `.rkk_visual_reload`). Хук вызывает её автоматически на каждом `on_interact()`, поэтому вручную вызывать её в моде не нужно.

:::
