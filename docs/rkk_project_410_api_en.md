# RKK Project 410 API for Mod Authors

:::info
**Other languages:** this page is also available in [Russian](/docs/rkk_project_410_api) and [German](/docs/rkk_project_410_api_de).
:::

Applies to: **RKK Hook `1.6.0` (pkg 50)** · **`rkk-mod-api/1.0`** · **Ren'Py 7.4.11 (Python 2.7) & 8.x** · **Windows & Linux**

## Why this API exists and whether your mod needs it

Bug reports from players usually miss the basics: which version of your mod was installed, what route or day they were on, and which scenes ran right before the crash. Another common snag is localization: if your mod title is computed via `_()` or a variable, the launcher's static parser cannot read it from disk. Finally, save managers and UI utilities need the active mod list and scene owners without poking into the manager's internal files.

**RKK Hook**, the built-in companion of **RKK Project 410**, handles these cases. The manager installs the hook automatically. With the fallback shims below, players who do not use RKK Project 410 can run your mod without any changes.

| What kind of mod you are making | What you need from this page | Time needed |
| :--- | :--- | :--- |
| Regular story mod | [Quick start](#quick-start): mod version and crash context | ~1 minute |
| Large mod with routes, translations, and achievements | [Practical recipes](#practical-recipes): version, dynamic title, context, notes, achievements | ~5 minutes |
| Utility, save manager, UI mod, or multi-part sequel series | [Practical recipes](#practical-recipes) (Event Bus) and [Advanced Mod API](#advanced-mod-api) (`rkk-mod-api/1.0`) | ~15 minutes |
| Small test mod or strict zero-integration setup | Nothing. You do not need to integrate this API | 0 minutes |

:::attention
**Your mod must work without RKK Project 410 installed.** The `RKK Hook` package (11 `.rpy` files and an icon) is installed by the manager itself. **Never bundle `RKK Hook` files inside your mod.** When a player does not have the manager, the `rkk_*` functions do not exist and calling them directly raises a `NameError`. Add the fallback shim file below to prevent crashes on standalone installs.
:::

## Quick Start

Create a separate file in your mod folder, such as `rkk_compat.rpy`, and add the fallback shims. This code is compatible with both Ren'Py 7.4.11 (Python 2.7) and Ren'Py 8.x:

```renpy
# File: game/my_mod/rkk_compat.rpy
# Priority -1500 ensures these fallbacks load before RKK Hook (init -995 and init 0).
# When the manager is installed, the real functions override them automatically.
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

In your mod's init file, report your version inside an `init 10:` block (using the same key you registered in `mods[...]`):

```renpy
# File: game/my_mod/init.rpy
init:
    $ mods["my_mod"] = "My Story"

# Important: use init 10:, NOT plain init:
init 10:
    $ rkk_report_mod_version("my_mod", "1.4.2")
```

Update the context and add notes at key points in your script (route start, day transitions, complex scenes):

```renpy
# File: game/my_mod/scenario.rpy
label my_mod_day3_cafeteria:
    $ rkk_set_context("route", "Ulyana")
    $ rkk_set_context("day", "3")
    $ rkk_note("Started evening cafeteria scene", tag="scene")

    scene cg_cafeteria_evening
    "There was nobody left outside the cafeteria."
    return
```

**Why `init 10:` instead of plain `init:`?** The hook registers its base `rkk_*` functions at priority `init 0`. When two `init` blocks share the same priority, Ren'Py executes them in alphabetical path order. Because of that, Steam Workshop mods (folders starting with digits like `123456789/...`) and local mods starting with `a–q` run before `RKK Hook` and hit your empty shim instead of the real function. Using `init 10:` guarantees the real hook is already loaded. See also [Initialization (RU)](/docs/init).

### What changes in a crash report

Without the API, you only get the raw traceback message:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
```

With the calls above, the RKK Project 410 crash report attaches your mod version, current state, and recent breadcrumbs:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
Mod: my_mod v1.4.2
Context: route=Ulyana, day=3
Recent notes:
  [scene] Started evening cafeteria scene (label: my_mod_day3_cafeteria)
```

:::tip
**If you only need a single one-off call without a shim file**, check for the function with `hasattr`:

```renpy
python:
    if hasattr(store, "rkk_note"):
        rkk_note("Opened the secret gallery")
```
:::

## Practical Recipes

The examples below assume you included the shims from [Quick Start](#quick-start) or the full template from [Quick Reference and Safety Rules](#quick-reference-and-safety-rules).

### Mod version and dynamic title

`rkk_report_mod_version(mod_label, version)` attaches your build version to crash reports and session stats. `rkk_report_mod_title(mod_label, title)` is needed when `mods[...]` is computed from a variable or `_()` localization call so the manager's static parser cannot read it from disk.

```renpy
# Your mod's init file (must be init 10)
init 10 python:
    my_mod_title = _("My Story")
    mods["my_mod"] = my_mod_title
    rkk_report_mod_version("my_mod", "1.4.2")
    rkk_report_mod_title("my_mod", my_mod_title)
```

- **Limits:** `mod_label` (same key as `mods[...]`) up to 80 chars, `version` up to 40 chars, `title` up to 120 chars.
- **Ren'Py 7.4.11 (Python 2.7) note:** pass ASCII-only strings to `rkk_report_mod_version` (letters, digits, `_`, `.`, `-`), otherwise Python 2.7 silently drops the call. `rkk_report_mod_title` supports full Unicode.
- **Storage:** titles are written to `{game}/rkk/mod-titles.json` and included in session exports.

### Session context and crash notes

Use `rkk_set_context(key, value)` for ongoing state that stays relevant for a while (route, day, chapter, active minigame), and `rkk_note(text, tag=None)` for one-off milestones (entering a branch, opening a complex screen, starting a minigame).

```renpy
# Inside story labels
label my_mod_day4_cards:
    $ rkk_set_context("route", "Slavya")
    $ rkk_set_context("day", "4")
    $ rkk_set_context("minigame", "cards")
    $ rkk_note("Started card minigame", tag="minigame")

    call my_mod_card_minigame

    # Clear temporary keys after the minigame ends (None or "")
    $ rkk_set_context("minigame", None)
    return
```

To read back a copy of the current context dictionary in your script, call `rkk_get_context()`.

- **Context limits:** up to 16 active keys (adding a 17th evicts the oldest key FIFO), key up to 40 chars, value up to 80 chars.
- **Note limits:** text up to 160 chars (longer text is truncated with `…`), tag up to 40 chars. The last 20 notes are kept in crash reports, and each note is also emitted on the event bus as `rkk.note`.
- **Avoid spam:** do not call `rkk_note` on every dialogue line or inside `interact_callbacks`, or you will immediately overwrite the 20-entry buffer.

### Mod achievements in the Reading screen

Unlocked achievements are saved to `{game}/rkk/mod-achievements.json` and displayed in the manager's Reading screen. Calling unlock again for the same `(mod_label, ach_id)` pair does nothing and returns `False`.

For basic unlocks, `rkk_unlock_achievement` is enough on its own. If you want an icon, localized titles, hidden/rare flags, or the achievement to appear in the catalog before it is earned, register its metadata in `init 10` via `rkk_register_achievement`:

```renpy
# Optional catalog registration (init 10)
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
# Unlocking and checking in your script
label my_mod_ending:
    # Standard unlock with a renpy.notify toast:
    $ rkk_unlock_achievement("my_mod", "true_ending", "True Ending", "Reached the secret ending")

    # If your mod renders its own popup, disable the default toast:
    $ rkk_unlock_achievement("my_mod", "gallery_100", "Collector", notify=False)

    # Check whether an achievement is already unlocked:
    if rkk_has_achievement("my_mod", "true_ending"):
        "The secret epilogue is unlocked."
    return
```

- **Limits:** `mod_label` ≤ 80, `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160. Up to 512 total unlocks and up to 256 catalog entries.
- **Icon and locales:** `icon` must be a relative path inside your mod (≤ 180 chars, no `..`, no leading `/`, no `http://` or `file:`). Supported locale keys in `titles` and `descs` are `en`, `ru`, `de`, `es`, `es419`.
- **Custom popup:** on a first-time unlock, `rkk_unlock_achievement` always emits `rkk.achievement` (`{"mod", "id", "title", "desc"}`), even with `notify=False`. You can subscribe to it on the Event Bus to render your own notification.

### Events and cross-mod memory (Event Bus)

The event bus lets mods pass data without hard dependencies and persist events across game restarts. For example, a sequel can check which ending the player reached in part one, even if part one is no longer enabled.

In part one (the prequel), emit an event when the ending is reached:

```renpy
# Inside the first mod's script
label prequel_good_ending:
    $ rkk_emit("PrequelMod.ending", {"route": "ulyana", "outcome": "good"})
    return
```

In part two (the sequel), read the stored value directly or inspect its history:

```renpy
# Inside the second mod's script
label sequel_start:
    $ last_ending = rkk_bus_get("PrequelMod.ending")
    if last_ending and last_ending.get("outcome") == "good":
        "She recognized you right away."

    # Optional: fetch chronological history of past events
    $ recent_choices = rkk_bus_history("PrequelMod.ending", limit=10)
    return
```

If you need to react to events live (for example, while two mods are active together), subscribe inside `init 10 python:` (subscriptions are restored automatically after `Shift+R`):

```renpy
init 10 python:
    sequel_prequel_done = False

    def my_mod_on_prequel_done(event, data):
        global sequel_prequel_done
        sequel_prequel_done = True

    # replay=True immediately invokes the callback with the last stored value from disk
    rkk_subscribe("PrequelMod.ending", my_mod_on_prequel_done, owner="my_mod", replay=True)
```

To remove all subscriptions belonging to your mod, call `rkk_unsubscribe(owner="my_mod")`.

:::warning
**`rkk/bus-memory.json` is shared campaign memory, not a save slot.** Event bus data survives game restarts and does not roll back when loading an older save. Use it for prequel-to-sequel flags or global milestones, **never for regular story variables of the current playthrough**. Use standard Ren'Py variables for playthrough state.
:::

- **Reserved `rkk.*` events:** mods cannot emit names starting with `rkk.` (`rkk_emit` returns `False`), but can subscribe to them: `rkk.label`, `rkk.note`, `rkk.crash`, `rkk.exit`, `rkk.achievement`, `rkk.save`, `rkk.load`. Exceptions inside subscriber callbacks are caught so they do not crash the game.
- **Limits:** event name ≤ 80 chars; up to 64 subscribed event names and 32 subscribers per name; `data` accepts `None`, a string up to 200 chars, or a dict with up to 8 keys (key ≤ 40, value ≤ 80). Disk memory stores up to 2048 latest keys and 2048 log rows.

### Button to open the manager and companion info

Always check `rkk_is_companion_available()` before showing a manager button in your UI. It returns `True` only when `hook.ini` exists and the manager executable path is valid (always `False` on macOS).

```renpy
# Inside your screens file (screens.rpy)
screen my_mod_toolbar():
    if rkk_is_companion_available():
        textbutton _("Open RKK Project 410"):
            action Function(rkk_open_manager)
```

When you call `rkk_open_manager()`, the hook first launches the manager (or wakes an existing tray instance) and waits about 1 second for confirmation. Only after that succeeds does it save `session.json` and exit via `renpy.quit()`. If launching fails, the game stays open, displays a `renpy.notify` message, and writes the error to `rkk/hook-launch.log`.

For technical metadata about the hook, call `rkk_companion_info()`. Without the manager it returns `{"available": False}`; with RKK Hook `1.6.0` it returns a 15-key dictionary.

:::details All 15 keys of rkk_companion_info()

| Key | Type | Description |
| :--- | :--- | :--- |
| `available` | `bool` | Whether manager integration is ready (`hook.ini` + valid binary) |
| `detect_crashes` | `bool` | Whether crash interception is enabled |
| `session_id` | `str` | Unique identifier of the current game session |
| `hook_version` | `int` | Numeric hook package version (currently `50`) |
| `hook_version_label` | `str` | Human-readable package version (currently `"1.6.0"`) |
| `event_bus` | `bool` | Whether the event bus is available (`True` in `1.6.0`) |
| `event_bus_memory` | `bool` | Whether persistent bus memory is available (`True` in `1.6.0`) |
| `devtools` | `bool` | Whether the `Shift+F8` DevTools overlay is available (`True` in `1.6.0`) |
| `achievements` | `bool` | Whether the achievement SDK is available (`True` in `1.6.0`) |
| `contact_site` | `str` | Developer website (`"http://rkk-union.com"`) |
| `contact_email` | `str` | Contact email (`"team@rkk-union.com"`) |
| `copyright` | `str` | Copyright holder (`"RKK UNION"`) |
| `vfs` | `bool` | Whether the RKK Bridge VFS loader is active |
| `vfs_source` | `str` | VFS info source (`"live"`, `"disk"`, or `""`) |
| `vfs_mod_count` | `int` | Number of mods mounted via VFS |

:::

### Checking sibling mods

`rkk_get_active_mods()` returns `{mod_label: version}` for every mod that called `rkk_report_mod_version` during this session. If you call it during init, use `init 20:` (after `init 10:` where mods report their versions), or call it inside a story label:

```renpy
# Inside a story label (or init 20 python:)
label my_mod_compat_check:
    $ active_versions = rkk_get_active_mods()
    if "busy_patch" in active_versions:
        $ rkk_note("Detected busy_patch %s" % active_versions["busy_patch"], tag="compat")
    return
```

If you need the full list of all installed or active mods (including mods that do not integrate RKK API), see [Advanced Mod API](#advanced-mod-api) and `rkk_list_mods()`.

## Advanced Mod API

The **`rkk-mod-api/1.0`** contract is built for authors of system mods, save managers, catalogs, and cross-mod UI utilities. It exposes the full mod catalog, label and file owner resolution across VFS, `.rpa`, and Workshop, save/load events, and manager navigation.

:::danger
**Never open `{game}/rkk/rkk.db` or internal files under `{game}/rkk/*` directly.** Reading `rkk.db` with `sqlite3` causes SQLite WAL lock contention on Windows, blocks schema migrations, and will break on future manager updates. Always use the **`rkk-mod-api/1.0`** Python facades below.
:::

### What not to do (save manager example)

Suppose you are building a save manager that groups saves by story mod and labels each slot with the mod's real title. Pulling that data straight from the manager's internal files is fragile and breaks easily:

- **Opening `{game}/rkk/rkk.db` with `sqlite3` (`SELECT ... FROM mods`):** table schemas and column names are private and can change in any release, while concurrent reads on Windows cause SQLite WAL lock issues. Call `list_mods()` and `get_mod_info(mod_id)` instead.
- **Parsing `rkk_modloader-load-order.json`, regex-matching `/workshop/content/...`, and scanning disk with `os.path.isfile`:** this misses files inside `.rpa` archives, virtual VFS paths, and local or AMRP mods. One call to `resolve_label_owner(label)` or `resolve_path_owner(filename)` resolves the owning `mod_id` across all of them.
- **Hardcoding localized strings like `"rkk companion"` to skip service mods:** breaks as soon as the player switches interface language or the label changes. Use `is_service_mod(mod_id)` instead.
- **Monkey-patching objects inside `store.rkk_store`:** hook internals change between releases and version-specific patches easily break startup.

### Direct calls without registration (from `init -995`)

The `rkk-mod-api/1.0` facades are installed at **`init -995`**, ahead of most third-party mods. For simple read-only lookups you can call them directly, subject to a rate limit of **600 calls per minute** per caller mod:

- `rkk_api_info()` → contract metadata (`api_contract`, `api_major`, `api_minor`, `available_scopes`).
- `rkk_is_service_mod(label_or_id)` → `True` for service mods (such as `RKKModManager`, `RKK Hook`, or localized "RKK Companion"). Do not hardcode service mod names.
- `rkk_resolve_label_owner(label)` → owning `mod_id` for a Ren'Py label (across Rust VFS `0.5`, Cython VFS `0.4`, `.rpa` archives, and Workshop/`game/mods/`), or `None` for vanilla game code.
- `rkk_resolve_path_owner(filename)` → owning `mod_id` for a logical or physical file path, or `None`.
- `rkk_list_mods(active_only=True)` → list of deep-copied public catalog dicts (`catalog.v1.json`).
- `rkk_get_mod_info(mod_id)` → single mod dict (matches `id`, `workshop_id`, or `amrp_uid`, case-insensitive), or `None`.

### Registered client `rkk_api_register` (recommended)

For utility mods, register a scoped client once inside **`init 100 python:`**. Every method returns fresh deep copies, catches exceptions internally, and enforces your declared `scopes`.

```renpy
# File: game/my_save_tool/rkk_integration.rpy
# Important: strictly in init 100 python:, NEVER via default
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
                # Opt-in scope: denied until the player enables it in RKK Manager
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
**Never store `RkkApiClient` in a `default` variable.** `RkkApiClient` inherits `NoRollback` and pickles to a dead stub so it never bloats save files. If you declare it with `default`, loading a save turns it into a dead client (`dead: True`), all methods return empty defaults, and `client.dead` is logged to the audit file. Store it in a normal variable inside `init 100 python:` or in your own [store (RU)](/docs/stores).
:::

### Permissions (11 scopes) and security

Players can inspect every registered client, its verified owner, and the audit log (`{game}/rkk/api-audit.ndjson`) in **Settings → Game → Mod API Access & Audit**.

RKK Hook inspects the caller script path to compute `verified_owner`. If a mod impersonates another `mod_id` (`owner_mismatch: True`), all **Opt-in** scopes are strictly blocked. Calling any method whose scope was not declared in `scopes=(...)` is also denied (`undeclared_scope`).

| Scope | Tier | Default | `RkkApiClient` methods | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `catalog.read` | **Auto** | ON | `list_mods(active_only=True)`, `get_mod_info(mod_id)`, `has_mod(mod_id, active_only=True)`, `is_service_mod(label_or_id)` | Strictly public fields only (no user notes, `user_tag`, or OS paths) |
| `owner.resolve` | **Auto** | ON | `resolve_label_owner(label)`, `resolve_path_owner(filename)` | Cached lookup across Rust/Cython VFS, `.rpa`, and Workshop |
| `runtime.read` | **Auto** | ON | `get_environment()` | Hook version, VFS backend, Ren'Py version, Steam Deck, language, IPC state |
| `events.read` | **Auto** | ON | `on(event, fn)`, `off(event=None, fn=None)` | Allowed events: `rkk.label`, `rkk.save`, `rkk.load`, `rkk.exit` |
| `telemetry.write` | **Auto** | ON | `note(text, tag=None)`, `set_context(key, value)`, `report_version(version, mod_label=None)`, `report_title(title, mod_label=None)` | Attributed to the client's `mod_id` |
| `achievements` | **Auto** | ON | `unlock_achievement(...)`, `has_achievement(...)`, `register_achievement(...)` | `mod_label` defaults to the client's `mod_id` |
| `bus` | **Auto** | ON | `emit(...)`, `subscribe(...)`, `unsubscribe(...)`, `bus_get(...)`, `bus_history(...)` | Cross-mod event bus (`rkk.*` reserved) |
| `collections.read` | **Opt-in** | **OFF** | `list_collections()` | `public/collections.v1.json` is not written until the player grants access |
| `updates.read` | **Opt-in** | **OFF** | `get_update_status(mod_id)`, `list_updates()` | `public/updates.v1.json` is written only when granted |
| `manager.navigate` | **Opt-in** | **OFF** | `open_manager(screen=None, mod_id=None)`, `open_workshop_item(workshop_id)` | Screens: `""`, `"mods"`, `"workshop"`, `"settings"`; numeric `workshop_id`; 1 per 3s; requires running manager (`proto 2`) |
| `manager.notify` | **Opt-in** | **OFF** | `notify(title, message, level="info")` | `level`: `"info"`/`"warn"`, `title` ≤ 80, `message` ≤ 240; 1 per 10s, max 5 per session; requires `proto 2` |

`client.info()` requires no scope and always returns the client status (`api_contract`, `api_version`, `api_major`, `api_minor`, `mod_id`, `dead`, `owner_mismatch`, `granted_scopes`, `denied_scopes`, `available_scopes`).

:::details RkkApiClient data shapes (catalog, updates, collections, environment)

**Catalog entry** (`list_mods` / `get_mod_info`):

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

**Update status** (`get_update_status(mod_id)`, scope `updates.read`):

```json
{
  "id": "331470001",
  "update_available": true,
  "source": "amrp",
  "observed_at": 1700123456,
  "detail": "v2.1\nBugfixes"
}
```

(`list_updates()` returns a list of `{mod_id, source, observed_at, detail}` objects.)

**Collection entry** (`list_collections()`, scope `collections.read`):

```json
{
  "id": 1,
  "name": "Favorites",
  "mod_ids": ["331470001", "331470002"],
  "is_active": true
}
```

**Environment** (`get_environment()`, scope `runtime.read`):

```json
{
  "hook_version": 50,
  "hook_version_label": "1.6.0",
  "vfs_backend": "rust-0.5",
  "renpy_version": "Ren'Py 7.4.11",
  "is_steam_deck": false,
  "manager_connected": true,
  "is_studio_attached": false,
  "language": "en"
}
```

:::

## Quick Reference and Safety Rules

### Public API Quick Reference

| Function | Section | Arguments and limits | Without manager | When to call |
| :--- | :--- | :--- | :--- | :--- |
| `rkk_report_mod_version(mod_label, version)` | Basic | ASCII only; `mod_label` ≤ 80, `version` ≤ 40 | `None` | `init 10:` |
| `rkk_report_mod_title(mod_label, title)` | Basic | `mod_label` ≤ 80, `title` ≤ 120 | `None` | `init 10:` |
| `rkk_set_context(key, value)` | Basic | ≤ 16 keys (FIFO); `key` ≤ 40, `value` ≤ 80; `None`/`""` clears | `None` | Story (`label`) |
| `rkk_get_context()` | Basic | no arguments | `{}` | Story / UI |
| `rkk_note(text, tag=None)` | Basic | `text` ≤ 160, `tag` ≤ 40; last 20 kept in crash dump | `None` | Key milestones |
| `rkk_unlock_achievement(mod_label, ach_id, title, desc=None, notify=True)` | Recipes | `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160; ≤ 512 unlocks | `False` | Story (`label`) |
| `rkk_has_achievement(mod_label, ach_id)` | Recipes | `mod_label` ≤ 80, `ach_id` ≤ 64 | `False` | Story / UI |
| `rkk_register_achievement(mod_label, ach_id, title, desc=None, hidden=False, rare=False, icon=None, titles=None, descs=None)` | Recipes | ≤ 256 entries; relative `icon` ≤ 180; locales `en/ru/de/es/es419` | `False` | `init 10:` |
| `rkk_emit(event, data=None)` | Recipes | `event` ≤ 80 (not `rkk.*`); `data` ≤ 200 or dict ≤ 8 keys | `False` | Story (`label`) |
| `rkk_subscribe(event, fn, owner=None, replay=False)` | Recipes | ≤ 64 names, ≤ 32 subs/name; `fn(event, data)` | `False` | `init 10 python:` |
| `rkk_unsubscribe(event=None, fn=None, owner=None)` | Recipes | filter by event, callback, and/or `owner` | `None` | Anywhere |
| `rkk_bus_get(event)` | Recipes | `event` ≤ 80 (reads `bus-memory.json`) | `None` | Story / `init 10:` |
| `rkk_bus_history(event=None, limit=None)` | Recipes | up to 2048 rows, oldest first | `[]` | Story / UI |
| `rkk_get_active_mods()` | Recipes | no arguments; mods that called `rkk_report_mod_version` | `{}` | Story / `init 20:` |
| `rkk_is_companion_available()` | Recipes | no arguments (`False` on macOS) | `False` | `screen` / `label` |
| `rkk_companion_info()` | Recipes | no arguments (15 keys when loaded) | `{"available": False}` | `screen` / `label` |
| `rkk_open_manager()` | Recipes | call only when `rkk_is_companion_available()` is `True` | `None` | `Function(...)` in `screen` |
| `rkk_api_register(mod_id, name=None, version=None, scopes=(), api_version="1.0")` | Mod API | returns `RkkApiClient` (`NoRollback`) or `None` | `None` | `init 100 python:` |
| `rkk_api_info()` | Mod API | no arguments | `{"api_contract": "rkk-mod-api/1.0", "api_major": 1, "api_minor": 0, "available_scopes": []}` | `init -994+` / runtime |
| `rkk_is_service_mod(label_or_id)` | Mod API | 600 calls/min per caller | `False` | `init -994+` / runtime |
| `rkk_resolve_label_owner(label)` | Mod API | 600 calls/min per caller | `None` | `init -994+` / runtime |
| `rkk_resolve_path_owner(filename)` | Mod API | 600 calls/min per caller | `None` | `init -994+` / runtime |
| `rkk_list_mods(active_only=True)` | Mod API | 600 calls/min per caller | `[]` | `init -994+` / runtime |
| `rkk_get_mod_info(mod_id)` | Mod API | matches `id`/`workshop_id`/`amrp_uid`; 600/min | `None` | `init -994+` / runtime |

### Full Shim Template

:::details Full canonical shim (copy-paste for all public functions)

Drop this block into a dedicated file in your mod (e.g. `game/my_mod/rkk_compat.rpy`). It is safe on both Ren'Py 7.4.11 (Python 2.7) and Ren'Py 8.x. When RKK Project 410 is installed, the real facades from `rkk_55_modapi.rpy` (`init -995`) and `rkk_50_api.rpy` (`init 0`) automatically override these fallbacks.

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

### Safety Rules for Developers and AI Assistants

Ten rules to follow when integrating the API manually or with an AI assistant:

1. **Python 2.7 syntax** (for Ren'Py 7.4.11): no f-strings (`f"..."`), `pathlib`, `nonlocal`, or type annotations. Use `"%s" % val` and standard library modules.
2. **Correct `init` priorities:** put shims in `init -1500 python:`; call `rkk_report_mod_version`, `rkk_report_mod_title`, `rkk_subscribe`, and `rkk_register_achievement` strictly in `init 10:` (never plain `init:`); call `rkk_api_register(...)` in `init 100 python:`.
3. **ASCII-only strings in `rkk_report_mod_version`:** keep `mod_label` and `version` (e.g. `"1.4.2"`) pure ASCII so Python 2.7 does not silently drop the call.
4. **Never store `RkkApiClient` in a `default` variable:** keep it in a plain variable created inside `init 100 python:`, otherwise loading a save turns it into `dead: True`.
5. **Declare every needed scope upfront:** any `RkkApiClient` method whose scope was not listed in `rkk_api_register(..., scopes=(...))` is silently denied.
6. **Never open `{game}/rkk/rkk.db` directly:** always use `rkk-mod-api/1.0` so you do not break SQLite WAL locking or database migrations.
7. **Never bundle `RKK Hook` files inside your mod:** the manager installs the companion itself; ship only your own scripts and the shim.
8. **Preserve Ren'Py callback chains:** never write `config.label_callbacks = []` (or clear `interact_callbacks` / `quit_callbacks`), always use `.append(...)`. When overriding `config.exception_handler` or `renpy.quit`, save and call the previous handler (see [Variable and File Conflicts (RU)](/docs/conflicts)).
9. **Do not confuse the Event Bus with save slots:** `rkk_emit` and `rkk_bus_get` write to the shared campaign file `rkk/bus-memory.json` and do not roll back on load.
10. **Do not spam `rkk_note` and always test standalone:** avoid calling `rkk_note` inside `interact`, and always verify your mod runs cleanly with `RKK Hook` disabled.

### How to verify your integration

1. **Standalone test (without the manager):** temporarily disable or remove `RKK Hook` and launch your mod. There should be no `NameError` and no broken manager buttons in your UI (see [Common Errors (RU)](/docs/errors) for path troubleshooting).
2. **In-game DevTools overlay:** press **`Shift+F8`** or **`F7`**. The panel shows your live `context`, recent `bus` events, and the hook self-test summary (`rkk/selftest/latest.json`).
3. **Check inside RKK Project 410:** after closing the game, open the **Reading** screen (session data and unlocked achievements) and **Settings → Game → Mod API Access & Audit** (registered client, granted/denied scopes, and `rkk/api-audit.ndjson`).
4. **Test crash (optional):** temporarily add `$ raise RuntimeError("test")` after your `rkk_set_context` and `rkk_note` calls, then confirm your mod version, context, and notes appear in the manager's crash report.

### Getting the `RKK API` badge in the manager library

Mods with working RKK Hook or `rkk-mod-api/1.0` integration can receive the green **`RKK API`** badge and the "RKK Ecosystem Support" card in RKK Project 410 via the compatibility registry (`supports_mod_api`). To request a listing, email the RKK UNION team at `team@rkk-union.com` or reach out via [rkk-union.com](http://rkk-union.com) with your Steam Workshop ID (or AMRP UID) and a brief note on which API features your mod uses.

### Under the Hood

:::details Which Ren'Py mechanisms RKK Hook hooks into

All RKK Hook `1.6.0` internals live in an isolated `rkk_store` module and a live singleton on `sys.modules["_rkk_runtime"]` (inheriting `NoRollback`, never pickled into saves). On startup, the hook attaches without wiping third-party handlers or stacking callbacks after `Shift+R`:

- `config.exception_handler`: captures crashes while always chaining the previous handler; supports both the classic 3-argument Ren'Py 7.3.5–8.3.x signature and the single-object Ren'Py 8.4+ signature.
- `os.startfile` and `webbrowser.open`: blocks automatic opening of `traceback.txt`, `errors.txt`, `error.txt`, and `mod-logging.log` so file explorer windows do not pop up on crash; all other paths and URLs pass through untouched.
- `renpy.quit`, `config.quit_callbacks`, `config.python_exit_callbacks`: flushes the final session report on every exit path.
- `config.label_callbacks` (or chained fallback `config.label_callback`), `config.interact_callbacks`: records timeline events, heartbeats, commands, and throttled positions (added via `.append`).
- `config.save_json_callbacks` and `config.after_load_callbacks`: emits `rkk.save` / `rkk.load` and restores the live hook reference after loading a save.
- `config.keymap`, `_default_keymap`, `config.underlay`, `config.overlay_screens`: binds DevTools hotkeys (`Shift+F8` and `F7`; moves stock `profile_once` from `K_F8` to `noshift_K_F8`).
- `config.periodic_callbacks`: pumps the Studio IPC channel only while Studio is open.
- Root Python `logging.Handler`: copies `INFO+` stdlib log lines into `{game}/rkk/mod-logging.log` (256 KiB cap) without muting existing handlers or `print`.

:::

:::details Internal helpers for tooling developers

Two extra utility functions exist in `store` that regular story and UI mods do not need (and should omit from their shim):

- `rkk_toggle_devtools()`: programmatically toggles the DevTools diagnostic overlay (same as `Shift+F8` / `F7`).
- `rkk_visual_poll_reload()`: internal hot-reload helper for Visual Author (`rkk/reload.request` with `session_id` validation plus legacy `.rkk_visual_reload` stamp). The hook calls it automatically inside `on_interact()`, so mod scripts do not need to invoke it manually.

:::
