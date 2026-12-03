# LowKeyboard

**English** · [Русский](README.ru.md)

### About

LowKeyboard is a lightweight multilingual on-screen keyboard (IME) for Android 4.0.4 – 7.1
(API 15–25). Pure Java and the Android SDK only: no third-party libraries, no `INTERNET` permission,
everything you type stays on the device. Package `com.m929.lowkeyboard`, `minSdk 15`,
`targetSdk 25`, Java 8 source level.

### Brief description

24 layouts out of the box — Cyrillic, Greek, Latin and right-to-left scripts — with long-press
accented characters, a number row, several themes (Holo, Material Light, Material Dark, MIUI 5,
Flyme, TouchWiz) and an adjustable key height. The whole keyboard is drawn on a single `Canvas`, and
layouts and themes are stored in code, so the APK stays small and works on old devices without
network access.

### Functionality

- **24 layouts out of the box**
  - Cyrillic: Russian, Ukrainian, Belarusian, Bulgarian, Serbian
  - Greek
  - Latin: English, German, French, Spanish, Portuguese, Italian, Polish, Czech, Turkish,
    Swedish/Finnish, Norwegian/Danish, Romanian, Hungarian, Indonesian, Vietnamese
  - Right-to-left: Arabic, Hebrew, Persian
- **Smart defaults** – English plus the system language; the keyboard starts in the system language.
  The set follows the system language until you choose languages yourself
  (a button in the settings restores the default).
- **Language switching** with a globe key that cycles through the enabled languages. The key is
  hidden when only one language is enabled. The current language name is shown on the space bar.
  The last used language is remembered.
- **Long-press the space bar** to open the system keyboard picker.
- **Long-press a letter** for accented and alternative characters (`a` → `à á â ä …`, `е` → `ё`, …).
  Long-press `.` / `,` / `-` for more punctuation, hold Delete to repeat.
- **Number row** – always visible by default. Optionally it can be shown only on the symbols layout
  (digits then appear as small hints on the top letter row; long-press to type a digit).
  In that mode the keyboard height never changes and symbols are split into two pages (`=\<` / `?123`).
- **Themes**: Holo, Material Light, Material Dark, MIUI 5, Flyme, TouchWiz.
- **Key click sound** – the system keyboard sound, can be switched off.
- **Key height** slider (30–60 dp).
- **Enter key** adapts to the editor action: magnifier (search), arrow (next/go), check mark (done).
- Shift with caps lock (double tap) and automatic capitalisation at the start of a sentence.
- **Hide the app icon** from the launcher (settings stay available in
  *Settings → Language & input → LowKeyboard*).
- The whole keyboard is drawn on a single `Canvas`; layouts and themes are stored in code, so
  the APK stays small.

### Usage

1. Install the APK (`adb install app-release.apk` or open it on the device).
2. Open **LowKeyboard** and tap **1. Enable the keyboard**, then **2. Select the keyboard**.
3. Pick languages, theme and key height in the app.

Settings are applied the next time the keyboard is shown.

Building the APK, preinstalling it into a system image and regenerating the sources are described in
[HOW_TO_BUILD.md](HOW_TO_BUILD.md).

### Additional notes

**Not included.** No suggestions, autocorrect or dictionaries, no clipboard manager or emoji panel,
and no languages that need composing input (Chinese, Japanese, Korean) or complex scripts
(Hindi, Thai, …).

**Adding a language.** Edit the table at the top of `tools/gen_layouts.py` (code, name, three letter
rows, long-press characters, extra symbols) and regenerate:

```
python3 tools/gen_layouts.py app/src/main/java/com/m929/lowkeyboard/Layouts.java
```

**Adding a theme.** Add an entry to `Theme.ALL` and a name to `Theme.NAMES` in `Theme.java`.

**Settings storage.** Preferences are kept in the `kb` SharedPreferences file: `mask2` (enabled
languages), `lang2` (current language), `theme`, `keyH` (key height, dp), `digSym` (number row on
symbols only), `sound` (key click sound).

### Credits and AI assistance

This project was created with the help of two AI assistants: **Claude** by Anthropic (the code itself)
and the **SourceCraft** assistant (review and the 1.1 changes).

- **Claude:** wrote the source code, resources, build configuration, helper scripts and this documentation
  from the author's requirements, and revised them step by step according to the author's feedback.
- **SourceCraft assistant:** reviewed the finished code, reported the bugs and implemented the 1.1 changes:
  mirrored right-to-left layouts, reliable Delete, auto-capitalisation when the cursor moves, the native
  `PreferenceActivity` settings screen, the key click sound and the TouchWiz theme.
- **The author:** wrote the specification, supplied the icon artwork (SVG), built the app, tested it on
  a real Android 4.0.4 device and decided what to change.

The code was not compiled or run by the assistant: builds and device testing were done by the author.
