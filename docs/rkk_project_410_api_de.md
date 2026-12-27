# RKK Project 410 API für Mod-Autoren

:::info
**Andere Sprachen:** diese Seite gibt es auch auf [Russisch](/docs/rkk_project_410_api) und [Englisch](/docs/rkk_project_410_api_en).
:::

Gültig für: **RKK Hook `1.6.0` (pkg 50)** · **`rkk-mod-api/1.0`** · **Ren'Py 7.4.11 (Python 2.7) & 8.x** · **Windows & Linux**

## Wofür die API da ist und ob dein Mod sie braucht

Bei Fehlerberichten von Spielern fehlen meistens die wichtigsten Angaben: welche Version des Mods installiert war, auf welcher Route oder an welchem Tag das Spiel abstürzte und welche Szenen davor liefen. Ein weiteres häufiges Problem: Wird der Mod-Titel über `_()` oder eine Variable zusammengesetzt, kann der statische Parser des Managers ihn nicht aus den Dateien auslesen. Und wer einen Save-Manager oder ein UI-Tool schreibt, braucht die Liste der aktiven Mods und den Besitzer einer Szene, ohne in internen Dateien des Managers herumzusuchen.

Diese Aufgaben übernimmt **RKK Hook**, der eingebaute Begleiter des **RKK Project 410 Mod-Managers**. Der Manager installiert den Hook automatisch. Mit den Fallbacks unten läuft dein Mod auch bei Spielern ohne RKK Project 410 unverändert weiter.

| Was für einen Mod du baust | Was du aus dieser Seite brauchst | Zeitaufwand |
| :--- | :--- | :--- |
| Normaler Story-Mod | [Schnellstart](#schnellstart): Mod-Version und Kontext für Absturzberichte | ~1 Minute |
| Großer Mod mit Routen, Übersetzungen und Erfolgen | [Praxis-Rezepte](#praxis-rezepte): Version, dynamischer Titel, Kontext, Notizen, Erfolge | ~5 Minuten |
| Utility, Save-Manager, UI-Mod oder Fortsetzungsreihe | [Praxis-Rezepte](#praxis-rezepte) (Event-Bus) und [Fortgeschrittene Mod API](#fortgeschrittene-mod-api) (`rkk-mod-api/1.0`) | ~15 Minuten |
| Kleiner Test-Mod oder bewusst ohne Integrationen | Nichts. Die API ist komplett optional | 0 Minuten |

:::attention
**Dein Mod muss auch ohne RKK Project 410 laufen.** Das Paket `RKK Hook` (11 `.rpy`-Dateien plus Icon) wird vom Manager selbst installiert. **Packe niemals Dateien von `RKK Hook` in deinen eigenen Mod.** Wenn ein Spieler den Manager nicht nutzt, fehlen die `rkk_*`-Funktionen und ein direkter Aufruf führt zu einem `NameError`. Mit der Shim-Datei unten bleibt dein Mod auch ohne Manager lauffähig.
:::

## Schnellstart

Lege in deinem Mod-Ordner eine eigene Datei an, zum Beispiel `rkk_compat.rpy`, und füge die Fallbacks ein. Der Code ist mit Ren'Py 7.4.11 (Python 2.7) und Ren'Py 8.x kompatibel:

```renpy
# Datei: game/my_mod/rkk_compat.rpy
# Priorität -1500 sorgt dafür, dass die Fallbacks vor RKK Hook (init -995 und init 0) laden.
# Ist der Manager installiert, überschreiben die echten Funktionen sie automatisch.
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

Melde in deiner Init-Datei die Version des Mods in einem `init 10:`-Block (mit demselben Schlüssel wie in `mods[...]`):

```renpy
# Datei: game/my_mod/init.rpy
init:
    $ mods["my_mod"] = "Meine Geschichte"

# Wichtig: unbedingt init 10:, NICHT einfach init:
init 10:
    $ rkk_report_mod_version("my_mod", "1.4.2")
```

Aktualisiere an wichtigen Stellen der Story (Routenstart, Tageswechsel, komplexe Szenen) den Kontext und setze Notizen:

```renpy
# Datei: game/my_mod/scenario.rpy
label my_mod_day3_cafeteria:
    $ rkk_set_context("route", "Ulyana")
    $ rkk_set_context("day", "3")
    $ rkk_note("Abendszene an der Kantine gestartet", tag="scene")

    scene cg_cafeteria_evening
    "Vor der Kantine war niemand mehr."
    return
```

**Warum genau `init 10:` statt einfach `init:`?** Der Hook legt die Basis-Funktionen `rkk_*` auf Priorität `init 0` an. Bei gleicher Priorität lädt Ren'Py Dateien alphabetisch nach Pfad. Steam-Workshop-Mods (Ordner wie `123456789/...`) und lokale Mods mit Anfangsbuchstaben `a–q` laufen deshalb vor `RKK Hook` und rufen deinen leeren Shim statt der echten Funktion auf. Mit `init 10:` ist der echte Hook garantiert schon aktiv. Mehr zu Init-Prioritäten findest du in [Initialisierung (RU)](/docs/init).

### Was sich im Absturzbericht ändert

Ohne API siehst du nur die nackte Fehlermeldung:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
```

Mit den Aufrufen oben hängt RKK Project 410 automatisch Mod-Version, aktuellen Zustand und die letzten Ereignisse an:

```text
IOError: Couldn't find file "cg/cafeteria_evening.png".
Mod: my_mod v1.4.2
Kontext: route=Ulyana, day=3
Letzte Notizen:
  [scene] Abendszene an der Kantine gestartet (label: my_mod_day3_cafeteria)
```

:::tip
**Wenn du nur einen einzelnen Aufruf ohne Shim-Datei brauchst**, prüfe die Funktion einfach mit `hasattr`:

```renpy
python:
    if hasattr(store, "rkk_note"):
        rkk_note("Geheime Galerie geöffnet")
```
:::

## Praxis-Rezepte

Die folgenden Beispiele setzen voraus, dass du die Fallbacks aus dem [Schnellstart](#schnellstart) oder den vollständigen Shim aus [Kurzreferenz und Sicherheitsregeln](#kurzreferenz-und-sicherheitsregeln) eingebunden hast.

### Mod-Version und dynamischer Titel

`rkk_report_mod_version(mod_label, version)` verknüpft deine Build-Version mit Absturzberichten und Sitzungsdaten. `rkk_report_mod_title(mod_label, title)` brauchst du, wenn der Name in `mods[...]` aus einer Variable oder über `_()` zusammengesetzt wird und der statische Parser des Managers ihn nicht lesen kann.

```renpy
# Init-Datei deines Mods (unbedingt init 10)
init 10 python:
    my_mod_title = _("Meine Geschichte")
    mods["my_mod"] = my_mod_title
    rkk_report_mod_version("my_mod", "1.4.2")
    rkk_report_mod_title("my_mod", my_mod_title)
```

- **Limits:** `mod_label` (derselbe Schlüssel wie in `mods[...]`) bis 80 Zeichen, `version` bis 40 Zeichen, `title` bis 120 Zeichen.
- **Hinweis für Ren'Py 7.4.11 (Python 2.7):** übergib an `rkk_report_mod_version` nur ASCII-Zeichen (Buchstaben, Ziffern, `_`, `.`, `-`), sonst wird der Aufruf unter Python 2.7 still ignoriert. `rkk_report_mod_title` unterstützt volles Unicode inklusive Umlaute.
- **Speicherort:** Titel werden in `{game}/rkk/mod-titles.json` gespeichert und in den Sitzungsexport übernommen.

### Sitzungs-Kontext und Notizen für Abstürze

Nutze `rkk_set_context(key, value)` für länger gültigen Zustand (Route, Tag, Kapitel, aktives Minispiel) und `rkk_note(text, tag=None)` für einzelne Ereignisse (Verzweigung betreten, komplexen Screen geöffnet, Minispiel gestartet).

```renpy
# In deinen Story-Labels
label my_mod_day4_cards:
    $ rkk_set_context("route", "Slavya")
    $ rkk_set_context("day", "4")
    $ rkk_set_context("minigame", "cards")
    $ rkk_note("Karten-Minispiel gestartet", tag="minigame")

    call my_mod_card_minigame

    # Nach dem Minispiel den temporären Schlüssel wieder entfernen (None oder "")
    $ rkk_set_context("minigame", None)
    return
```

Um den aktuellen Kontext im Skript wieder auszulesen, rufe `rkk_get_context()` auf.

- **Kontext-Limits:** maximal 16 aktive Schlüssel (ab dem 17. wird der älteste per FIFO entfernt), Schlüssel bis 40 Zeichen, Wert bis 80 Zeichen.
- **Notiz-Limits:** Text bis 160 Zeichen (längere Texte werden mit `…` gekürzt), Tag bis 40 Zeichen. Im Absturzbericht bleiben die letzten 20 Notizen erhalten. Jede Notiz wird zusätzlich als `rkk.note` über den Event-Bus gesendet.
- **Kein Spam:** rufe `rkk_note` nicht bei jeder Dialogzeile oder in `interact_callbacks` auf, sonst überschreibst du den 20er-Puffer sofort.

### Mod-Erfolge im „Lesen“-Bereich

Freigeschaltete Erfolge landen in `{game}/rkk/mod-achievements.json` und erscheinen im „Lesen“-Screen des Managers. Ein zweiter Aufruf für dasselbe Paar `(mod_label, ach_id)` tut nichts und gibt `False` zurück.

Für eine einfache Freischaltung reicht `rkk_unlock_achievement` allein aus. Wenn du ein Icon, Übersetzungen, versteckte/seltene Markierungen oder einen Eintrag im Katalog schon vor der Freischaltung willst, registriere die Metadaten vorab in `init 10` über `rkk_register_achievement`:

```renpy
# Optionale Katalog-Registrierung (init 10)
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
# Freischaltung und Prüfung im Skript
label my_mod_ending:
    # Standard-Freischaltung mit renpy.notify-Meldung:
    $ rkk_unlock_achievement("my_mod", "true_ending", "Wahres Ende", "Geheimes Ende erreicht")

    # Wenn dein Mod ein eigenes Popup zeigt, schalte die Standardmeldung ab:
    $ rkk_unlock_achievement("my_mod", "gallery_100", "Sammler", notify=False)

    # Prüfen, ob ein Erfolg bereits freigeschaltet ist:
    if rkk_has_achievement("my_mod", "true_ending"):
        "Der geheime Epilog ist freigeschaltet."
    return
```

- **Limits:** `mod_label` ≤ 80, `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160. Insgesamt bis zu 512 Freischaltungen und bis zu 256 Katalog-Einträge.
- **Icon und Sprachen:** `icon` muss ein relativer Pfad im Mod sein (≤ 180 Zeichen, kein `..`, kein führendes `/`, kein `http://`/`file:`). Unterstützte Sprachcodes in `titles` und `descs`: `en`, `ru`, `de`, `es`, `es419`.
- **Eigenes Popup:** bei jeder ersten Freischaltung sendet `rkk_unlock_achievement` das Event `rkk.achievement` (`{"mod", "id", "title", "desc"}`), auch bei `notify=False`. Du kannst es über den Event-Bus abonnieren und ein eigenes Overlay zeichnen.

### Events und mod-übergreifender Speicher (Event-Bus)

Über den Event-Bus können Mods ohne harte Abhängigkeiten Daten austauschen und Events über Neustarts hinweg merken. So erkennt Teil 2 einer Reihe, welches Ende der Spieler in Teil 1 erreicht hat, selbst wenn Teil 1 nicht mehr aktiviert ist.

In Teil 1 (Prequel) sendest du das Event beim Erreichen des Endes:

```renpy
# Im Skript des ersten Mods
label prequel_good_ending:
    $ rkk_emit("PrequelMod.ending", {"route": "ulyana", "outcome": "good"})
    return
```

In Teil 2 (Sequel) liest du den gespeicherten Wert direkt oder fragst den Verlauf ab:

```renpy
# Im Skript des zweiten Mods
label sequel_start:
    $ last_ending = rkk_bus_get("PrequelMod.ending")
    if last_ending and last_ending.get("outcome") == "good":
        "Sie hat dich sofort wiedererkannt."

    # Optional: chronologischen Verlauf früherer Events abrufen
    $ recent_choices = rkk_bus_history("PrequelMod.ending", limit=10)
    return
```

Wenn du live auf Events reagieren willst (etwa wenn zwei Mods gleichzeitig aktiv sind), abonniere sie in `init 10 python:` (Abos werden nach `Shift+R` automatisch wiederhergestellt):

```renpy
init 10 python:
    sequel_prequel_done = False

    def my_mod_on_prequel_done(event, data):
        global sequel_prequel_done
        sequel_prequel_done = True

    # replay=True ruft den Callback sofort mit dem zuletzt gespeicherten Wert auf
    rkk_subscribe("PrequelMod.ending", my_mod_on_prequel_done, owner="my_mod", replay=True)
```

Um alle Abonnements deines Mods zu entfernen, rufe `rkk_unsubscribe(owner="my_mod")` auf.

:::warning
**`rkk/bus-memory.json` ist ein globaler Kampagnen-Speicher, kein Save-Slot.** Daten auf dem Event-Bus überleben Spielneustarts und werden beim Laden eines alten Spielstands nicht zurückgesetzt. Nutze ihn für Prequel-zu-Sequel-Flags oder übergreifende Meilensteine, **niemals für normale Story-Variablen eines laufenden Durchgangs**. Dafür sind reguläre Ren'Py-Variablen da.
:::

- **Reservierte `rkk.*`-Events:** Mods können keine Namen mit `rkk.` senden (`rkk_emit` liefert `False`), sie aber abonnieren: `rkk.label`, `rkk.note`, `rkk.crash`, `rkk.exit`, `rkk.achievement`, `rkk.save`, `rkk.load`. Fehler in Callbacks werden abgefangen und bringen das Spiel nicht zum Absturz.
- **Limits:** Event-Name ≤ 80 Zeichen; bis zu 64 abonnierte Event-Namen und 32 Abonnenten pro Name; `data` akzeptiert `None`, einen Text bis 200 Zeichen oder ein Dict mit maximal 8 Schlüsseln (Key ≤ 40, Wert ≤ 80). Auf der Festplatte bleiben bis zu 2048 letzte Schlüssel und 2048 Verlaufseinträge gespeichert.

### Button zum Öffnen des Managers und Companion-Infos

Prüfe vor dem Anzeigen eines Manager-Buttons in deiner UI immer `rkk_is_companion_available()`. Die Funktion liefert nur `True`, wenn `hook.ini` vorhanden und der Manager-Pfad gültig ist (unter macOS immer `False`).

```renpy
# In deiner Screen-Datei (screens.rpy)
screen my_mod_toolbar():
    if rkk_is_companion_available():
        textbutton _("RKK Project 410 öffnen"):
            action Function(rkk_open_manager)
```

Beim Aufruf von `rkk_open_manager()` startet der Hook zuerst den Manager (oder holt eine laufende Tray-Instanz in den Vordergrund) und wartet etwa 1 Sekunde auf Bestätigung. Erst bei Erfolg speichert er `session.json` und beendet das Spiel über `renpy.quit()`. Schlägt der Start fehl, läuft das Spiel normal weiter, zeigt eine `renpy.notify`-Meldung und schreibt den Grund in `rkk/hook-launch.log`.

Für technische Metadaten zum Hook rufe `rkk_companion_info()` auf. Ohne Manager kommt `{"available": False}` zurück, mit RKK Hook `1.6.0` ein Dict mit 15 Schlüsseln.

:::details Alle 15 Schlüssel von rkk_companion_info()

| Schlüssel | Typ | Beschreibung |
| :--- | :--- | :--- |
| `available` | `bool` | Ob die Manager-Integration aktiv ist (`hook.ini` + gültige Datei) |
| `detect_crashes` | `bool` | Ob die Absturz-Erkennung eingeschaltet ist |
| `session_id` | `str` | Eindeutige ID der aktuellen Spielsitzung |
| `hook_version` | `int` | Numerische Paketversion des Hooks (aktuell `50`) |
| `hook_version_label` | `str` | Lesbare Paketversion (aktuell `"1.6.0"`) |
| `event_bus` | `bool` | Ob der Event-Bus verfügbar ist (`True` in `1.6.0`) |
| `event_bus_memory` | `bool` | Ob der dauerhafte Bus-Speicher verfügbar ist (`True` in `1.6.0`) |
| `devtools` | `bool` | Ob das `Shift+F8`-DevTools-Overlay verfügbar ist (`True` in `1.6.0`) |
| `achievements` | `bool` | Ob das Achievement-SDK verfügbar ist (`True` in `1.6.0`) |
| `contact_site` | `str` | Website der Entwickler (`"http://rkk-union.com"`) |
| `contact_email` | `str` | Kontakt-E-Mail (`"team@rkk-union.com"`) |
| `copyright` | `str` | Rechteinhaber (`"RKK UNION"`) |
| `vfs` | `bool` | Ob der RKK-Bridge-VFS-Loader aktiv ist |
| `vfs_source` | `str` | Quelle der VFS-Daten (`"live"`, `"disk"` oder `""`) |
| `vfs_mod_count` | `int` | Anzahl der über VFS eingebundenen Mods |

:::

### Andere Mods prüfen

`rkk_get_active_mods()` liefert `{mod_label: version}` für alle Mods, die in dieser Sitzung `rkk_report_mod_version` aufgerufen haben. Wenn du die Funktion beim Init aufrufst, nutze `init 20:` (nach `init 10:`, wo Mods ihre Version melden), oder rufe sie in einem Story-Label auf:

```renpy
# In einem Story-Label (oder in init 20 python:)
label my_mod_compat_check:
    $ active_versions = rkk_get_active_mods()
    if "busy_patch" in active_versions:
        $ rkk_note("busy_patch %s erkannt" % active_versions["busy_patch"], tag="compat")
    return
```

Wenn du die komplette Liste aller installierten oder aktiven Mods brauchst (auch solcher ohne RKK-API), schau in den Abschnitt [Fortgeschrittene Mod API](#fortgeschrittene-mod-api) bei `rkk_list_mods()`.

## Fortgeschrittene Mod API

Der Vertrag **`rkk-mod-api/1.0`** richtet sich an Entwickler von System-Mods, Save-Managern, Katalogen und UI-Tools. Er liefert Zugriff auf den vollständigen Mod-Katalog, die Zuordnung von Labels und Dateien über VFS, `.rpa` und Workshop, Speicher-Events sowie die Steuerung des Managers.

:::danger
**Öffne niemals `{game}/rkk/rkk.db` oder interne Dateien unter `{game}/rkk/*` direkt.** Direkte Zugriffe auf `rkk.db` per `sqlite3` stören SQLite-WAL-Sperren unter Windows, blockieren Schema-Migrationen und gehen beim nächsten Manager-Update kaputt. Nutze ausschließlich die **`rkk-mod-api/1.0`**-Fassaden unten.
:::

### Was du nicht tun solltest (Beispiel Save-Manager)

Angenommen, du baust einen Save-Manager, der Spielstände nach Story-Mod gruppiert und jeden Slot mit dem echten Mod-Namen beschriftet. Diese Daten direkt aus den internen Dateien des Managers zu holen, geht schnell schief:

- **`{game}/rkk/rkk.db` per `sqlite3` öffnen (`SELECT ... FROM mods`):** Tabellenstruktur und Spaltennamen sind intern und können sich mit jedem Update ändern; unter Windows führt gleichzeitiges Lesen außerdem zu SQLite-WAL-Konflikten. Nutze stattdessen `list_mods()` und `get_mod_info(mod_id)`.
- **`rkk_modloader-load-order.json` parsen, Regex auf `/workshop/content/...` anwenden und per `os.path.isfile` suchen:** übersieht Dateien in `.rpa`-Archiven, virtuelle VFS-Pfade sowie lokale und AMRP-Mods. Ein einziger Aufruf von `resolve_label_owner(label)` oder `resolve_path_owner(filename)` deckt alle Quellen ab.
- **Lokalisierte Namen wie `"rkk companion"` fest im Code prüfen, um Service-Mods auszufiltern:** bricht sofort, sobald der Spieler die Sprache wechselt oder sich der Titel ändert. Nutze stattdessen `is_service_mod(mod_id)`.
- **Objekte in `store.rkk_store` direkt patchen:** der interne Aufbau des Hooks ändert sich zwischen Versionen, sodass solche Workarounds leicht den Spielstart stören.

### Direkte Aufrufe ohne Registrierung (ab `init -995`)

Die `rkk-mod-api/1.0`-Fassaden stehen bereits ab **`init -995`** bereit, also vor den meisten fremden Mods. Für einfache Lesezugriffe kannst du sie direkt aufrufen. Es gilt ein Limit von **600 Aufrufen pro Minute** je Quell-Mod:

- `rkk_api_info()` → Vertrags-Metadaten (`api_contract`, `api_major`, `api_minor`, `available_scopes`).
- `rkk_is_service_mod(label_or_id)` → `True` für Service-Mods (z. B. `RKKModManager`, `RKK Hook` oder lokalisierter „RKK Companion“). Keine Namen fest einprogrammieren.
- `rkk_resolve_label_owner(label)` → `mod_id` des Besitzers eines Ren'Py-Labels (über Rust VFS `0.5`, Cython VFS `0.4`, `.rpa`-Archive und Workshop/`game/mods/`) oder `None` für das Hauptspiel.
- `rkk_resolve_path_owner(filename)` → `mod_id` des Besitzers eines logischen oder physischen Dateipfads, oder `None`.
- `rkk_list_mods(active_only=True)` → Liste tief kopierter Katalog-Einträge (`catalog.v1.json`).
- `rkk_get_mod_info(mod_id)` → einzelner Mod-Eintrag (sucht nach `id`, `workshop_id` oder `amrp_uid`, Groß-/Kleinschreibung egal) oder `None`.

### Registrierter Client `rkk_api_register` (empfohlen)

Für Utility-Mods registrierst du einmalig einen Client in **`init 100 python:`**. Alle Methoden liefern frische Kopien, fangen interne Fehler ab und prüfen deine angegebenen `scopes`.

```renpy
# Datei: game/my_save_tool/rkk_integration.rpy
# Wichtig: unbedingt in init 100 python:, NIEMALS über default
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
                # Opt-in-Scope: bleibt gesperrt, bis der Spieler ihn im Manager freigibt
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
**Speichere `RkkApiClient` niemals in einer `default`-Variable.** `RkkApiClient` erbt von `NoRollback` und schreibt keinen Live-Zustand in Spielstände. Wenn du den Client per `default` anlegst, wird er nach dem Laden eines Spielstands inaktiv (`dead: True`), jede Methode gibt leere Werte zurück und im Audit erscheint `client.dead`. Lege ihn als normale Variable in `init 100 python:` an oder in einem eigenen [Store (RU)](/docs/stores).
:::

### Berechtigungen (11 Scopes) und Sicherheit

Spieler sehen alle registrierten Clients, deren echten Skript-Besitzer und das Audit-Log (`{game}/rkk/api-audit.ndjson`) unter **Einstellungen → Spiel → Mod-API-Zugriff & Audit**.

RKK Hook prüft den Dateipfad des Aufrufers und ermittelt `verified_owner`. Gibt sich ein Mod als fremde `mod_id` aus (`owner_mismatch: True`), werden alle **Opt-in**-Scopes automatisch blockiert. Methoden, deren Scope nicht in `scopes=(...)` steht, werden ebenfalls abgewiesen (`undeclared_scope`).

| Scope | Stufe | Standard | `RkkApiClient`-Methoden | Hinweise |
| :--- | :--- | :--- | :--- | :--- |
| `catalog.read` | **Auto** | Ein | `list_mods(active_only=True)`, `get_mod_info(mod_id)`, `has_mod(mod_id, active_only=True)`, `is_service_mod(label_or_id)` | Nur öffentliche Felder (keine privaten Notizen, kein `user_tag`, keine OS-Pfade) |
| `owner.resolve` | **Auto** | Ein | `resolve_label_owner(label)`, `resolve_path_owner(filename)` | Gecachte Suche über Rust/Cython-VFS, `.rpa` und Workshop |
| `runtime.read` | **Auto** | Ein | `get_environment()` | Hook-Version, VFS-Backend, Ren'Py-Version, Steam Deck, Sprache, IPC-Status |
| `events.read` | **Auto** | Ein | `on(event, fn)`, `off(event=None, fn=None)` | Erlaubte Events: `rkk.label`, `rkk.save`, `rkk.load`, `rkk.exit` |
| `telemetry.write` | **Auto** | Ein | `note(text, tag=None)`, `set_context(key, value)`, `report_version(version, mod_label=None)`, `report_title(title, mod_label=None)` | Wird der `mod_id` des Clients zugeordnet |
| `achievements` | **Auto** | Ein | `unlock_achievement(...)`, `has_achievement(...)`, `register_achievement(...)` | `mod_label` nutzt standardmäßig die `mod_id` des Clients |
| `bus` | **Auto** | Ein | `emit(...)`, `subscribe(...)`, `unsubscribe(...)`, `bus_get(...)`, `bus_history(...)` | Mod-übergreifender Event-Bus (`rkk.*` reserviert) |
| `collections.read` | **Opt-in** | **Aus** | `list_collections()` | `public/collections.v1.json` wird erst geschrieben, wenn ein Spieler Zugriff erlaubt |
| `updates.read` | **Opt-in** | **Aus** | `get_update_status(mod_id)`, `list_updates()` | `public/updates.v1.json` wird nur bei erteilter Freigabe erzeugt |
| `manager.navigate` | **Opt-in** | **Aus** | `open_manager(screen=None, mod_id=None)`, `open_workshop_item(workshop_id)` | Screens: `""`, `"mods"`, `"workshop"`, `"settings"`; numerische `workshop_id`; 1× pro 3 s; braucht laufenden Manager (`proto 2`) |
| `manager.notify` | **Opt-in** | **Aus** | `notify(title, message, level="info")` | `level`: `"info"`/`"warn"`, `title` ≤ 80, `message` ≤ 240; 1× pro 10 s, max. 5 pro Sitzung; braucht `proto 2` |

`client.info()` braucht keinen Scope und liefert immer den Client-Status (`api_contract`, `api_version`, `api_major`, `api_minor`, `mod_id`, `dead`, `owner_mismatch`, `granted_scopes`, `denied_scopes`, `available_scopes`).

:::details Datenstrukturen von RkkApiClient (catalog, updates, collections, environment)

**Katalog-Eintrag** (`list_mods` / `get_mod_info`):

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

**Update-Status** (`get_update_status(mod_id)`, Scope `updates.read`):

```json
{
  "id": "331470001",
  "update_available": true,
  "source": "amrp",
  "observed_at": 1700123456,
  "detail": "v2.1\nBugfixes"
}
```

(`list_updates()` liefert eine Liste aus `{mod_id, source, observed_at, detail}`.)

**Sammlung** (`list_collections()`, Scope `collections.read`):

```json
{
  "id": 1,
  "name": "Favorites",
  "mod_ids": ["331470001", "331470002"],
  "is_active": true
}
```

**Umgebung** (`get_environment()`, Scope `runtime.read`):

```json
{
  "hook_version": 50,
  "hook_version_label": "1.6.0",
  "vfs_backend": "rust-0.5",
  "renpy_version": "Ren'Py 7.4.11",
  "is_steam_deck": false,
  "manager_connected": true,
  "is_studio_attached": false,
  "language": "de"
}
```

:::

## Kurzreferenz und Sicherheitsregeln

### Übersicht aller öffentlichen Funktionen

| Funktion | Bereich | Argumente und Limits | Ohne Manager | Wann aufrufen |
| :--- | :--- | :--- | :--- | :--- |
| `rkk_report_mod_version(mod_label, version)` | Basis | Nur ASCII; `mod_label` ≤ 80, `version` ≤ 40 | `None` | `init 10:` |
| `rkk_report_mod_title(mod_label, title)` | Basis | `mod_label` ≤ 80, `title` ≤ 120 | `None` | `init 10:` |
| `rkk_set_context(key, value)` | Basis | ≤ 16 Keys (FIFO); `key` ≤ 40, `value` ≤ 80; `None`/`""` löscht | `None` | Story (`label`) |
| `rkk_get_context()` | Basis | keine Argumente | `{}` | Story / UI |
| `rkk_note(text, tag=None)` | Basis | `text` ≤ 160, `tag` ≤ 40; letzte 20 im Absturzbericht | `None` | Wichtige Stellen |
| `rkk_unlock_achievement(mod_label, ach_id, title, desc=None, notify=True)` | Rezepte | `ach_id` ≤ 64, `title` ≤ 80, `desc` ≤ 160; ≤ 512 Unlocks | `False` | Story (`label`) |
| `rkk_has_achievement(mod_label, ach_id)` | Rezepte | `mod_label` ≤ 80, `ach_id` ≤ 64 | `False` | Story / UI |
| `rkk_register_achievement(mod_label, ach_id, title, desc=None, hidden=False, rare=False, icon=None, titles=None, descs=None)` | Rezepte | ≤ 256 Einträge; relativer `icon` ≤ 180; Locales `en/ru/de/es/es419` | `False` | `init 10:` |
| `rkk_emit(event, data=None)` | Rezepte | `event` ≤ 80 (nicht `rkk.*`); `data` ≤ 200 oder Dict ≤ 8 Keys | `False` | Story (`label`) |
| `rkk_subscribe(event, fn, owner=None, replay=False)` | Rezepte | ≤ 64 Namen, ≤ 32 Subs/Name; `fn(event, data)` | `False` | `init 10 python:` |
| `rkk_unsubscribe(event=None, fn=None, owner=None)` | Rezepte | Filter nach Name, Funktion und/oder `owner` | `None` | Überall |
| `rkk_bus_get(event)` | Rezepte | `event` ≤ 80 (liest `bus-memory.json`) | `None` | Story / `init 10:` |
| `rkk_bus_history(event=None, limit=None)` | Rezepte | bis 2048 Einträge, älteste zuerst | `[]` | Story / UI |
| `rkk_get_active_mods()` | Rezepte | keine Argumente; Mods mit `rkk_report_mod_version` | `{}` | Story / `init 20:` |
| `rkk_is_companion_available()` | Rezepte | keine Argumente (`False` unter macOS) | `False` | `screen` / `label` |
| `rkk_companion_info()` | Rezepte | keine Argumente (15 Keys bei aktivem Hook) | `{"available": False}` | `screen` / `label` |
| `rkk_open_manager()` | Rezepte | nur aufrufen, wenn `rkk_is_companion_available()` `True` ist | `None` | `Function(...)` im `screen` |
| `rkk_api_register(mod_id, name=None, version=None, scopes=(), api_version="1.0")` | Mod API | liefert `RkkApiClient` (`NoRollback`) oder `None` | `None` | `init 100 python:` |
| `rkk_api_info()` | Mod API | keine Argumente | `{"api_contract": "rkk-mod-api/1.0", "api_major": 1, "api_minor": 0, "available_scopes": []}` | `init -994+` / Laufzeit |
| `rkk_is_service_mod(label_or_id)` | Mod API | 600 Aufrufe/Min pro Quelle | `False` | `init -994+` / Laufzeit |
| `rkk_resolve_label_owner(label)` | Mod API | 600 Aufrufe/Min pro Quelle | `None` | `init -994+` / Laufzeit |
| `rkk_resolve_path_owner(filename)` | Mod API | 600 Aufrufe/Min pro Quelle | `None` | `init -994+` / Laufzeit |
| `rkk_list_mods(active_only=True)` | Mod API | 600 Aufrufe/Min pro Quelle | `[]` | `init -994+` / Laufzeit |
| `rkk_get_mod_info(mod_id)` | Mod API | sucht `id`/`workshop_id`/`amrp_uid`; 600/Min | `None` | `init -994+` / Laufzeit |

### Vollständige Shim-Vorlage

:::details Vollständiger kanonischer Shim (Copy-Paste für alle öffentlichen Funktionen)

Lege diesen Block in eine eigene Datei in deinem Mod (z. B. `game/my_mod/rkk_compat.rpy`). Er läuft sicher auf Ren'Py 7.4.11 (Python 2.7) und Ren'Py 8.x. Ist RKK Project 410 installiert, überschreiben die echten Funktionen aus `rkk_55_modapi.rpy` (`init -995`) und `rkk_50_api.rpy` (`init 0`) diese Fallbacks automatisch.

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

### Sicherheitsregeln für Entwickler und KI-Assistenten

Zehn Regeln, die bei der Integration von Hand oder mit einem KI-Assistenten gelten:

1. **Python-2.7-Syntax** (für Ren'Py 7.4.11): keine f-Strings (`f"..."`), kein `pathlib`, kein `nonlocal` und keine Type-Annotations. Nutze `"%s" % val` und Standardmodule.
2. **Richtige `init`-Prioritäten:** Shims in `init -1500 python:`; `rkk_report_mod_version`, `rkk_report_mod_title`, `rkk_subscribe` und `rkk_register_achievement` strikt in `init 10:` (nie in normalem `init:`); `rkk_api_register(...)` in `init 100 python:`.
3. **Nur ASCII in `rkk_report_mod_version`:** halte `mod_label` und `version` (z. B. `"1.4.2"`) rein in ASCII, damit Python 2.7 den Aufruf nicht still verwirft.
4. **Kein `RkkApiClient` in `default`-Variablen:** erstelle den Client als normale Variable in `init 100 python:`, sonst wird er beim Laden eines Spielstands `dead: True`.
5. **Alle benötigten `scopes` direkt anmelden:** jede `RkkApiClient`-Methode, deren Scope nicht in `rkk_api_register(..., scopes=(...))` steht, wird still blockiert.
6. **Niemals `{game}/rkk/rkk.db` direkt öffnen:** nutze immer `rkk-mod-api/1.0`, sonst zerstörst du SQLite-WAL-Sperren und Datenbank-Migrationen.
7. **Keine `RKK Hook`-Dateien mit deinem Mod ausliefern:** der Manager installiert den Begleiter selbst; in deinen Mod gehören nur dein Code und der Shim.
8. **Callback-Ketten von Ren'Py intakt lassen:** setze niemals `config.label_callbacks = []` (oder `interact_callbacks` / `quit_callbacks`), hänge eigene Handler immer mit `.append(...)` an. Wenn du `config.exception_handler` oder `renpy.quit` ersetzt, rufe unbedingt den vorherigen Handler auf (siehe [Variablen- und Dateikonflikte (RU)](/docs/conflicts)).
9. **Event-Bus nicht mit Save-Slots verwechseln:** `rkk_emit` und `rkk_bus_get` schreiben in die globale Kampagnendatei `rkk/bus-memory.json` und rollen beim Laden nicht zurück.
10. **Kein `rkk_note`-Spam und immer ohne Manager testen:** rufe `rkk_note` nicht bei jedem `interact` auf und prüfe deinen Mod unbedingt einmal ohne `RKK Hook`.

### So prüfst du deine Integration

1. **Standalone-Test ohne Manager:** deaktiviere oder entferne `RKK Hook` kurzzeitig und starte deinen Mod. Es darf kein `NameError` auftreten und in deiner UI dürfen keine toten Manager-Buttons erscheinen (bei Pfad-Problemen hilft [Häufige Fehler (RU)](/docs/errors)).
2. **DevTools-Overlay im Spiel:** drücke **`Shift+F8`** oder **`F7`**. Dort siehst du deinen aktuellen `context`, die letzten `bus`-Events und den Status des Selbsttests (`rkk/selftest/latest.json`).
3. **Prüfung in RKK Project 410:** öffne nach dem Beenden des Spiels den Bereich **„Lesen“** (Sitzung und freigeschaltete Erfolge) sowie **Einstellungen → Spiel → Mod-API-Zugriff & Audit** (registrierter Client, erlaubte/abgelehnte Scopes und Log `rkk/api-audit.ndjson`).
4. **Test-Absturz (optional):** füge kurz `$ raise RuntimeError("test")` nach deinen `rkk_set_context`- und `rkk_note`-Aufrufen ein und prüfe, ob Version, Kontext und Notizen im Absturzbericht erscheinen.

### So bekommst du das `RKK API`-Badge im Manager

Mods mit funktionierender RKK-Hook- oder `rkk-mod-api/1.0`-Integration können in der Bibliothek von RKK Project 410 das grüne Badge **`RKK API`** samt Hinweis „Unterstützung für das RKK-Ökosystem“ über die Kompatibilitätsliste (`supports_mod_api`) erhalten. Schreib dafür dem RKK-UNION-Team an `team@rkk-union.com` oder über [rkk-union.com](http://rkk-union.com) mit deiner Steam-Workshop-ID (oder AMRP-UID) und einer kurzen Info, welche API-Funktionen dein Mod nutzt.

### Unter der Haube

:::details Welche Ren'Py-Mechanismen RKK Hook nutzt

Die komplette Logik von RKK Hook `1.6.0` läuft isoliert im Modul `rkk_store` und einem Live-Singleton unter `sys.modules["_rkk_runtime"]` (erbt von `NoRollback`, landet nie in Spielständen). Beim Start klinkt sich der Hook ein, ohne fremde Handler zu löschen oder Callbacks nach `Shift+R` zu doppeln:

- `config.exception_handler`: fängt Abstürze ab und leitet immer an den vorherigen Handler weiter; unterstützt die klassische 3-Argument-Signatur (Ren'Py 7.3.5–8.3.x) und die 1-Objekt-Signatur ab Ren'Py 8.4+.
- `os.startfile` und `webbrowser.open`: blockieren nur das automatische Öffnen von `traceback.txt`, `errors.txt`, `error.txt` und `mod-logging.log`, damit bei Fehlern kein Explorer-Fenster aufspringt; alle anderen Pfade und URLs bleiben unberührt.
- `renpy.quit`, `config.quit_callbacks`, `config.python_exit_callbacks`: sichern die Sitzungsdaten auf jedem Beenden-Pfad.
- `config.label_callbacks` (oder gekettetes Fallback `config.label_callback`), `config.interact_callbacks`: zeichnen Timeline, Heartbeats, Kommandos und Positionen auf (immer per `.append`).
- `config.save_json_callbacks` und `config.after_load_callbacks`: senden `rkk.save` / `rkk.load` und stellen nach dem Laden eines Spielstands die Live-Referenz des Hooks wieder her.
- `config.keymap`, `_default_keymap`, `config.underlay`, `config.overlay_screens`: belegen die DevTools-Tasten (`Shift+F8` und `F7`; das Standard-`profile_once` wandert von `K_F8` auf `noshift_K_F8`).
- `config.periodic_callbacks`: pollt den Studio-IPC-Kanal nur, solange das Studio-Tool geöffnet ist.
- Root-`logging.Handler` aus Pythons `logging`-Modul: spiegelt `INFO+`-Zeilen in `{game}/rkk/mod-logging.log` (Limit 256 KiB), ohne bestehende Handler oder `print` stummzuschalten.

:::

:::details Interne Helfer für Tooling-Entwickler

Im `store` gibt es noch zwei Hilfsfunktionen, die normale Story- und UI-Mods nicht brauchen und deshalb nicht in den Shim aufnehmen sollten:

- `rkk_toggle_devtools()`: öffnet oder schließt das DevTools-Overlay per Code (wie `Shift+F8` / `F7`).
- `rkk_visual_poll_reload()`: interner Hot-Reload-Helfer für Visual Author (`rkk/reload.request` mit `session_id`-Prüfung sowie Legacy-Datei `.rkk_visual_reload`). Der Hook ruft das bereits automatisch in `on_interact()` auf, ein manueller Aufruf im Mod ist nicht nötig.

:::
