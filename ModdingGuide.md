# Probably Stolen: Modding Guide

中文版本：[ModdingGuide.zh-CN.md](ModdingGuide.zh-CN.md)

This guide covers advanced topics for mod development and assumes you have already read the [README.md](README.md) quick start. For modding community rules, see [CodeOfConduct.md](CodeOfConduct.md). Updating a mod after a game update? Check [APIChanges.md](APIChanges.md) for what changed in the modding API.

> **Disclaimer.** This guide was written with AI assistance and reviewed by the developers. Code snippets and API names were checked against the game's source, but mistakes can slip through. If something here does not match what the game does, trust the game and report the discrepancy through the community channels so the guide can be fixed.

## Table of Contents
- [Probably Stolen: Modding Guide](#probably-stolen-modding-guide)
  - [Table of Contents](#table-of-contents)
  - [Example Projects](#example-projects)
  - [Logging with ModLog](#logging-with-modlog)
  - [Dev Tools](#dev-tools)
    - [Turning the tools on with dev.txt](#turning-the-tools-on-with-devtxt)
    - [Debug Console (F8)](#debug-console-f8)
    - [Dev Menu (F9)](#dev-menu-f9)
    - [Adding your own debug buttons](#adding-your-own-debug-buttons)
  - [Save File Responsibility](#save-file-responsibility)
  - [Supported \& Unsupported Modding Features](#supported--unsupported-modding-features)
    - [✅ Natively supported](#-natively-supported)
    - [❌ Not supported](#-not-supported)
  - [Mod Assets](#mod-assets)
    - [Item sprites](#item-sprites)
    - [Sounds](#sounds)
    - [Other textures](#other-textures)
    - [Paper textures](#paper-textures)
    - [Localization](#localization)
    - [Knowing when your assets are ready](#knowing-when-your-assets-are-ready)
  - [Hook Points](#hook-points)
    - [Subscribing to a hook](#subscribing-to-a-hook)
    - [Adding items through the item directory hook](#adding-items-through-the-item-directory-hook)
    - [Available hooks](#available-hooks)
  - [Loot Tables](#loot-tables)
    - [Weights](#weights)
    - [Editing tables from code](#editing-tables-from-code)
    - [Editing tables with JSON files](#editing-tables-with-json-files)
    - [Reacting to rolls](#reacting-to-rolls)
    - [Inspecting tables in the console](#inspecting-tables-in-the-console)
  - [Saving Mod Data](#saving-mod-data)
    - [When the game saves](#when-the-game-saves)
  - [Custom UI](#custom-ui)
  - [Paper Books](#paper-books)
    - [Making a book with the editor](#making-a-book-with-the-editor)
    - [The book file](#the-book-file)
    - [Binding code to a book](#binding-code-to-a-book)
    - [Books in code](#books-in-code)
    - [Vanilla art and your own](#vanilla-art-and-your-own)
  - [Machine Windows](#machine-windows)
  - [Game Options](#game-options)
  - [Network Upgrades](#network-upgrades)
  - [Starting Scenarios](#starting-scenarios)
  - [Starting Perks](#starting-perks)
  - [Difficulties](#difficulties)
  - [Afterhour Locations](#afterhour-locations)
  - [Appraisal Items](#appraisal-items)
  - [Game Endings](#game-endings)
  - [Guns and Gun Mods](#guns-and-gun-mods)
    - [A gun mod](#a-gun-mod)
    - [A gun](#a-gun)
    - [Placing gun mods with the editor](#placing-gun-mods-with-the-editor)
    - [The placement file](#the-placement-file)
    - [Placements from code](#placements-from-code)
    - [Which mods fit which gun](#which-mods-fit-which-gun)
    - [Gun orders and the screwdriver](#gun-orders-and-the-screwdriver)
    - [Things to know](#things-to-know)
  - [Window and Monitors](#window-and-monitors)
  - [Mod Configuration](#mod-configuration)
  - [Game Versions](#game-versions)
  - [Version Builds](#version-builds)
    - [Declaring a build](#declaring-a-build)
    - [Data files of a build](#data-files-of-a-build)
    - [The scanner and the player](#the-scanner-and-the-player)
    - [Before you rely on it](#before-you-rely-on-it)
  - [Capabilities and the Scanner](#capabilities-and-the-scanner)
    - [Declaring capabilities](#declaring-capabilities)
    - [Hard refusals](#hard-refusals)
    - [Checking before you publish](#checking-before-you-publish)
    - [What players see](#what-players-see)
    - [Developer mode](#developer-mode)
    - [Reading and writing files without the capability](#reading-and-writing-files-without-the-capability)
    - [Proving the player's Steam identity to your server](#proving-the-players-steam-identity-to-your-server)
  - [Steam Workshop](#steam-workshop)
    - [Publishing with steamcmd](#publishing-with-steamcmd)
  - [Harmony Patches](#harmony-patches)
    - [Patches are applied automatically](#patches-are-applied-automatically)
    - [Postfix: run code after the original](#postfix-run-code-after-the-original)
    - [Prefix: run code before the original](#prefix-run-code-before-the-original)
    - [Finalizer: run code even when the original throws](#finalizer-run-code-even-when-the-original-throws)
    - [Transpiler: rewrite the original method's IL (advanced)](#transpiler-rewrite-the-original-methods-il-advanced)
  - [Reflection](#reflection)
  - [Depending on another mod](#depending-on-another-mod)
  - [Background work](#background-work)
  - [Troubleshooting](#troubleshooting)

---

## Example Projects

📁 Full example mod projects are included in this repository alongside the guide. They are complete, buildable mods you can open, study, and adapt. Use them as a reference whenever a snippet here doesn't give you enough context to see how the pieces fit together as a whole project.

🛠️ To start a mod of your own, run `create-mod.bat` from this repository in the game folder (next to `Probably Stolen.exe`). It asks for the id, names, author, version, description and target game version, then writes a project with a correct `manifest.xml` (including the required `<Assemblies>` and `<Capabilities />` elements), an `IMod` entry class, the asset folders and a build step that installs the mod into `Mods\` on every build. Windows only; the [README](README.md) has the manual steps.

---

## Logging with ModLog

Use `ModLog` instead of `Debug.Log` so your messages are automatically prefixed with your mod's name. This makes it easy for players and other mod authors to tell which mod a log line came from when reading the console.

Construct one `ModLog` from the `ModManifest` your mod receives in `Init`, and reuse it:

```csharp
using UnityEngine;

namespace MyMod
{
    public class MyMod : IMod
    {
        private ModLog log;

        public void Init(ModManifest manifest)
        {
            log = new ModLog(manifest);

            log.Log("Mod initialized");           // [My Mod]: Mod initialized
            log.Warning("Something looks odd");   // [My Mod]: Something looks odd  (warning)
            log.Error("Something went wrong");    // [My Mod]: Something went wrong (error)
        }

        public void OnEnable() { }
        public void OnDisable() { }
    }
}
```

The bracketed prefix in console output comes from your manifest's `<Name>`. If you need your mod's ID, version, or other metadata elsewhere in your code, store the `manifest` reference from `Init` and read it from there.

---

## Dev Tools

Probably Stolen ships with two in-game tools that are essential while developing and testing mods:

- 🐛 **Debug Console (`F8`)**: a command console (Quantum Console) that also shows the log. Use it to verify your mod loaded, watch hook points fire, read stack traces, and run the game's test commands.
- 🛠️ **Dev Menu (`F9`)**: a panel of buttons for spawning items, triggering events and changing game state, so you can reproduce an edge case without playing through to it. Your mod can add its own buttons.

### Turning the tools on with dev.txt

Both tools are switched off in the shipped game so that players never open them by accident. Pressing F8 or F9 does nothing until you turn them on:

1. Open the game folder, the one that holds `Probably Stolen.exe` and `Mods/`. In Steam: right-click the game, **Manage > Browse local files**.
2. Create an empty file named `dev.txt` there. Windows hides known extensions by default, so check that the file is not `dev.txt.txt` (turn on **View > File name extensions** in Explorer).
3. Start the game. The file is checked once at launch: after creating or deleting it, restart the game.

Delete the file to play normally again. Nothing else changes: your saves, your mods and the game's behavior are the same with or without it, and players of your mod never need it. Don't ship a `dev.txt` with your mod.

At launch the log gets a `[DevTools]` line: "Developer tools enabled" when the file was found, or "Developer tools disabled" with the full path the game looked at. If F8 does nothing, the console is off, so read that line in `Player.log` (`%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\Player.log`) and compare the path with where you put the file.

### Debug Console (F8)

Press `F8` to open or close the console. It shows all log output: messages from `ModLog` and `Debug.Log`, warnings, and errors with their stack traces. Your mod's own lines and the mod loader's lines always show. The game's own info lines are hidden unless you turn on **F9 > Command > Toggle Verbose Log**; warnings and errors always show. When a mod from the `Mods/` folder fails to load, the console opens on its own at launch.

Type a command and press `Enter`. `Tab` cycles through the suggestions while you type, and the arrow keys recall earlier commands. While the console has focus, the game's keyboard shortcuts are ignored.

| Command | What it does |
|---|---|
| `help` | Basic help for the console itself |
| `man <command>` | The description and parameters of one command |
| `user-commands` | Every command the game adds (the ones below and a few more) |
| `all-commands` | Everything, including the engine-level commands that come with Quantum Console |
| `clear` | Clears the console |
| `mod-scan <id or folder>` | What the scanner finds in a mod's DLLs, and the version's fingerprint ([details](#checking-before-you-publish)) |
| `mod-trust [id]`, `mod-trust-list`, `mod-trust-list-fetch` | The approvals on this computer and the developers' remote list |
| `loot-list [id]`, `loot-roll <id> [count]` | Loot tables with their effective odds, and test rolls ([details](#inspecting-tables-in-the-console)) |
| `paper-list`, `paper-open <id>`, `paper-close [id]`, `paper-reload`, `paper-edit [id]`, `paper-item <id>` | Paper books ([details](#paper-books)) |
| `afterhour-events`, `afterhour-event-start <id> [days]`, `afterhour-event-end <id>` | Afterhour location events ([details](#afterhour-locations)) |
| `loc-plural-test <table> <key>`, `loc-smart-list` | Check a localized entry with a range of numbers, and list the entries that use plural formatting |

Run `man <command>` for the exact parameters of any of them. The engine-level commands from `all-commands` (destroying objects, calling methods by name...) act on the running game directly: use them on a test save.

### Dev Menu (F9)

Press `F9` during a run (it does nothing on the main menu). The main panel has four columns, **Store**, **Command**, **Spawn** and **Special**, with a search bar above them that filters every button by name. Useful ones while testing a mod:

- **Command > Toggle Verbose Log** shows the game's own info lines in the F8 console.
- **Special > Modding Panel** opens a separate window with the modding tools: the paper editor, **Reload Mod Books**, the paper sprite picker, the asset viewers (see [Paper Books](#paper-books)) and the **Gun Mod Editor** (see [Guns and Gun Mods](#guns-and-gun-mods)).

Many buttons change the current save for good (money, reputation, unlocks, spawned items). Test on a save you don't mind breaking.

### Adding your own debug buttons

Your mod can put its own buttons on the F9 menu, next to the built-in ones. Register them from `OnEnable`; the menu picks them up when it opens (or rebuilds itself if it is already open). Each button shows your mod id as a tooltip so testers know where it came from.

```csharp
public void OnEnable()
{
    ModHelper.AddDebugFunction("my_mod_id", ModHelper.DEBUG_CATEGORY_SPAWN, "Spawn My Widget", () =>
    {
        ModHelper.MoveItemToInventory(ModHelper.SpawnItem("my_mod_id.widget"));
    });

    // tall: true gives the button twice the normal height, for the one you press most.
    ModHelper.AddDebugFunction("my_mod_id", ModHelper.DEBUG_CATEGORY_COMMAND, "Reset My Mod State", ResetState, tall: true);
}

public void OnDisable()
{
    ModHelper.RemoveDebugFunctions("my_mod_id");
}
```

- `AddDebugFunction(modId, category, name, action, tall = false)`: `category` is one of `ModHelper.DEBUG_CATEGORY_STORE / COMMAND / SPAWN / SPECIAL / MODDING / MARKETING` (anything else lands in Special with a warning). The first four are columns of the main F9 panel; `MODDING` is a separate window, opened from the main panel's Special column ("Modding Panel"). `MARKETING` is kept for compatibility and lands in Special: the Marketing Panel is a developer-only window. Keep `name` to three or four words; longer names shrink to fit the button.
- `RemoveDebugFunctions(modId)` drops every button your mod registered and returns how many.
- Exceptions thrown by your action are caught and logged to the F8 console, so a broken button never takes the menu down with it.

**A panel of your own.** A mod with more buttons than a shared column should hold can register its own window, like the Modding Panel: one column per category, opened from a button the main panel gets for it.

```csharp
public void OnEnable()
{
    ModHelper.AddDebugPanel("my_mod_id", "tools", "My Mod Tools", new[] { "Spawn", "Quests", "State" });

    ModHelper.AddDebugFunction("my_mod_id", "Quests", "Complete Current Quest", CompleteQuest);
    ModHelper.AddDebugFunction("my_mod_id", "State", "Reset My Mod State", ResetState, tall: true);
}

public void OnDisable()
{
    ModHelper.RemoveDebugFunctions("my_mod_id");   // buttons and panels
}
```

- `AddDebugPanel(modId, id, title, categories, searchable = true)`: the main panel's Special column gets a button named after `title` at its top, and your panel's first column starts with "Back to Debug Panel"; you register neither. `searchable` puts the main panel's search bar above your columns. Returns false, with the reason in the log, when nothing was registered.
- Fill the columns with `AddDebugFunction`, passing one of the category names you gave the panel. Register the panel first: a name that is not one of yours (or a built-in column) lands in Special with a warning, as before.
- The panel id and the category names are your own: they are stored under your mod id, so another mod may use the same ones. The names of the built-in columns (`Store`, `Command`, `Spawn`, `Special`, `Modding`, `Marketing` and the other columns of the game's own panels) are skipped with a warning, because `AddDebugFunction` with such a name means the built-in column. At most six columns; a name used twice counts once.
- Registering the same id again replaces the panel and keeps the buttons of the columns that are still there. `RemoveDebugPanel(modId, id)` removes one panel with its columns and the buttons in them; `RemoveDebugFunctions(modId)` removes all of your panels with your buttons.
- `OpenDebugPanel(modId, id)` shows the panel from a hotkey or a button of your own (store scene, dev tools on). It returns false otherwise, so it never opens for a player without `dev.txt`.

---

## Save File Responsibility

Player saves are permanent and belong to the player. As a mod author, you are responsible for how your mod interacts with them.

**Never:**
- Delete save files
- Corrupt saves silently (e.g. writing invalid data that breaks loading)

**If your mod affects saves:**
- Warn players clearly in your mod's description before they install it
- Provide a safe uninstall path: document what the player needs to do before disabling your mod to avoid losing progress

**Rule of thumb:** A player should be able to disable your mod without losing progress unless this is clearly stated upfront.

---

## Supported & Unsupported Modding Features

"Supported" below means the game has an API meant for it, documented in this guide, that we keep working across updates. Everything else is still reachable through Harmony, but on your own: a game update can break it without notice, and nothing in this guide will help you with it.

### ✅ Natively supported

- **Modded items with custom sprites**: add new items to the game, including their artwork ([Hook Points](#adding-items-through-the-item-directory-hook), [Mod Assets](#mod-assets))
- **Customer generation**: alter a customer as it is generated through the `OnGenerateCustomer*` hooks, which hand you the `StoreClientManager` ([Hook Points](#available-hooks))
- **Loot table edits**: put your items into the game's drop tables, change or remove existing drops, or add whole new tables, from code or from a JSON file ([Loot Tables](#loot-tables))
- **Custom UI**: build your own windows and panels (settings, inspectors, counters) from code, using the game's widgets ([Custom UI](#custom-ui))
- **Paper books**: guides, cards and sheets in the game's paper look, laid out with the in-game editor and saved as JSON, with an item that opens them ([Paper Books](#paper-books))
- **Guns and gun mods**: new guns and gun mods, and how every gun mod is drawn on every gun (sprite, position, layer, added cells, compatibility), placed with the in-game editor and saved as JSON ([Guns and Gun Mods](#guns-and-gun-mods))
- **Machine windows**, **game options**, **Wild's Network upgrades**, **starting scenarios and perks**, **difficulties**, **afterhour locations and events**, **appraisal items**, **game endings**, **window and monitor control**: each has its own section below
- **Debug buttons and panels**: your own buttons on the F9 dev menu, or a whole panel of your own ([Dev Tools](#adding-your-own-debug-buttons))
- **Mod configuration and mod data**: typed settings with a generated panel, a per-run key/value store, and files in your own folders ([Mod Configuration](#mod-configuration), [Saving Mod Data](#saving-mod-data))

### ❌ Not supported

- **New customer sprites and new client factions**: there is no API to register them; the generation hooks only change what the game generated
- **Changing existing UI**: restructuring or replacing built-in screens; add your own windows instead
- **Changing the store's layout or core loop**: counters, the day cycle, negotiation
- **Overhaul-style mods**: sweeping reworks that touch many systems at once

- **Modded deals for the Underground Exchange**: adding new deals to the Underground Exchange
- **Inspectable items**: there is no API to register new ones (appraisal items have one, see [Appraisal Items](#appraisal-items))

Unsupported features may become supported in a later update. Anything in this list can still be attempted with Harmony patches. Expect to maintain it yourself after each game update, and keep the [capability rules](#capabilities-and-the-scanner) in mind: patches on game code and reflection on game types are free, reflection into engine or system types is not (see [Reflection](#reflection)).

---

## Mod Assets

Drop image and audio files into named subfolders of your mod folder and the loader picks them up automatically at startup; you don't write any code to load them. Each asset is keyed by its **file name without the extension** (e.g. `health_pack.png` → key `health_pack`).

```
Mods/
└── MyMod/
    ├── manifest.xml
    ├── MyMod.dll
    ├── preview.png             → optional, shown in the Mods menu when your mod is selected (Workshop items show their Workshop preview image instead)
    ├── Textures/
    │   ├── banner.png          → general texture, key "banner"
    │   ├── Items/
    │   │   └── health_pack.png → item sprite, key "health_pack"
    │   └── Paper/
    │       └── my_page.png     → paper book art (backgrounds, illustrations), key "my_page"
    ├── Sounds/
    │   └── ding.wav            → sound, key "ding"
    ├── Localization/
    │   ├── en.csv              → strings for the "en" locale
    │   └── fr.csv              → strings for the "fr" locale
    ├── LootTables/
    │   └── drops.json          → loot table edits, see Loot Tables
    ├── Books/
    │   └── fuel_guide.json     → a paper book, see Paper Books
    └── GunMods/
        └── placements.json     → how gun mods are drawn on guns, see Guns and Gun Mods
```

> ⚠️ **Every mod needs a DLL, and the manifest lists it.** Besides `manifest.xml`, the folder must contain at least one DLL (in the mod folder or an `Assemblies/` subfolder) with a class implementing `IMod`, and every DLL to load must appear under `<Assemblies>` in the manifest; DLLs that are not listed are never loaded. Assets alone do not make a mod: a folder without such a DLL is not listed in the Mods menu, and the console logs `[Your Mod Name] Error: ...` instead. The manifest also needs a `<Capabilities>` element, see [Capabilities and the Scanner](#capabilities-and-the-scanner).

> ⚠️ **The folder names are exact, and scanning is not recursive.** Item sprites must sit *directly* in `Textures/Items/`; paper art *directly* in `Textures/Paper/`; sounds *directly* in `Sounds/`; localization files *directly* in `Localization/`; loot files *directly* in `LootTables/`; books *directly* in `Books/`. A PNG in `Textures/Sprites/` or any nested subfolder is silently ignored. Supported image formats: `.png`, `.jpg`. Supported audio: `.wav`, `.ogg`, `.mp3`. Localization: `.csv`. Loot tables and books: `.json`.

Each mod logs what it loaded, so you can confirm in the F8 console:

```
[ModLoader] My Mod: 1 texture(s), 1 item sprite(s), 1 paper sprite(s) loaded
[ModLoader] My Mod: 2 locale(s), 34 localization entries loaded
[PaperUI] My Mod: 1 book(s) loaded
[ModLoader] My Mod: 1 sound(s) loaded
```

### Item sprites

Item artwork goes in `Textures/Items/` and is imported as pixel art (point filtering, no mip-maps). Bind one to an item with `SetSpriteAndShapeFromMod`, passing your **mod `<ID>`** and the **file-name key**:

```csharp
GameItem item = ItemDirectory.CreateEmptyItem("health_pack");
item.name = "Health Pack";
item.shortDescription = "Restores a bit of health.";
item.SetSpriteAndShapeFromMod("my_mod_id", "health_pack");  // (modId, spriteKey)
```

`SetSpriteAndShapeFromMod` does two things: it sets the item's sprite, and it derives the item's **grid shape** (the cells it occupies in an inventory) from the non-transparent pixels of the image. Transparent areas become empty cells, so an L-shaped drawing yields an L-shaped item. Each inventory cell is `gridSize` pixels square, so size your artwork to the grid (e.g. a 2×1 item at a 64 px grid is a 128×64 image).

> The mod ID is the `<ID>` from your `manifest.xml`, **not** your mod folder name. If the sprite can't be found, you get a console warning and the item falls back to the "unknown" placeholder.

### Sounds

Every file in `Sounds/` is automatically registered with the game's audio system under the identifier **`<modId>:<key>`**, e.g. `ding.wav` in the mod `my_mod_id` becomes `my_mod_id:ding`. Because your sounds go through the game's own audio channels, they respect the player's volume settings and pause state. Never play them through your own `AudioSource`.

Large `.ogg` and `.mp3` files, 1 MB or more (about a minute of audio, which is to say music), are kept compressed in memory and decoded while they play, so a folder of music tracks loads without stalling the start and costs a few megabytes instead of hundreds. Smaller `.ogg` and `.mp3` files (sound effects) and every `.wav` are decoded when they load, as they always were. The load line in the console says how many of your sounds were kept compressed.

The one thing a compressed clip cannot do is `AudioClip.GetData`: Unity returns false and leaves your buffer silent. When you need the samples of a sound (a waveform, beat detection, a clip you cut from it), ask the game for them instead; it works for every sound, compressed or not:

```csharp
// From ModHook.OnModAssetsLoaded or later. The callback runs on the main thread.
ModHelper.LoadSoundSamples("my_mod_id", "night_theme", samples =>
{
    if (samples == null) return;                       // too long or unreadable, the console says why
    float[] data = samples.Samples;                    // interleaved by channel, -1 to 1
    log.Log($"{samples.Length:0.0} s, {samples.Channels} channel(s) at {samples.Frequency} Hz");
});
bool compressed = ModHelper.IsSoundCompressed("my_mod_id", "night_theme");
```

Decoding a music track freezes the game for about half a second and its samples take about 20 MB per minute of stereo, so ask once, at a loading moment, and keep what you computed rather than the samples. A sound of more than about 12 minutes of stereo is refused (null). You name a sound of your own by its key, never a path, so it needs no capability; `LoadSoundSamples` returns false when the sound is not loaded yet.

Play a sound at any moment (a hook handler, a Harmony patch, your item's logic):

```csharp
ModHelper.PlaySound("my_mod_id", "ding");   // general SFX channel
ModHelper.PlaySound2("my_mod_id", "ding");  // secondary channel (used by verbs like pouring water)
ModHelper.PlaySound3("my_mod_id", "ding");  // third channel (used by gun sounds; stoppable via AudioManager.Instance.StopPlay3())
```

All three return `false` and log a console warning if the sound isn't found. Each channel plays one sound at a time: starting a new sound on a channel cuts off whatever that channel was playing, so use different channels for sounds that may overlap.

You can also give your items their own audio identity. Items carry their sounds as identifier fields (`soundDragStart`, `soundDragEnd`, `soundSelect`, `soundUse`, `soundActivate`, `soundContainerOpen`, `soundContainerClose`, `soundToggle`), and these accept mod identifiers like any built-in one:

```csharp
item.soundDragStart = ModHelper.GetSoundIdentifier("my_mod_id", "leather_drag");
item.soundUse       = ModHelper.GetSoundIdentifier("my_mod_id", "potion_gulp");
```

(To reuse built-in game sounds instead, assign the constants from `AudioHelper`, e.g. `item.soundUse = AudioHelper.EAT`.)

### Other textures

General textures (`Textures/`, outside `Items/`) are loaded into memory, but the game has **no built-in API to display them for you**; they exist for your own code to use. Reach them through `ModLoader.Mods`:

```csharp
var mod = ModLoader.Mods.Find(m => m.Manifest.ID == "my_mod_id");
Texture2D tex = mod.Textures["banner"];
// draw `tex` yourself
```

(The raw `AudioClip`s are also reachable there via `mod.Sounds`, but prefer `ModHelper.PlaySound` so the player's audio settings apply.)

To trigger one at a specific game moment, combine this with a [hook point](#hook-points) or a [Harmony patch](#harmony-patches).

### Paper textures

Art for [paper books](#paper-books) goes in `Textures/Paper/`: backgrounds, illustrations, button icons. Files are loaded as smooth UI sprites (bilinear filtering, no mip-maps, 100 pixels per unit like the vanilla paper art) and keyed by file name, so a book of your mod names them directly (`"background": "my_page"`, `"sprite": "cartridge_clean"`) and a book of another mod as `"my_mod_id:my_page"`. The same keys work in the Custom UI builder (`AddImage("my_mod_id:my_page")`). A 9-slice border for a stretched background is declared in the book file, not on the image. Draw the art at half the size you want on screen: paper books show their art at 2x by default, like the vanilla guides.

### Localization

Localization is **opt-in**. If your mod is English-only, you can skip this section entirely and assign plain strings (`item.name = "Health Pack";`). A good middle ground: ship just an `en.csv` and use `ModHelper.GetLocalized` anyway; your mod behaves identically, but text tweaks don't need a rebuild and anyone can later contribute a translation by adding one CSV file, with no code changes.

Ship translations as one CSV file per language in `Localization/`, named by **locale code** (`en.csv`, `fr.csv`, ...). The game currently supports these languages, and file names must use these exact codes:

| Language | Code |
|---|---|
| English | `en` |
| French | `fr` |
| German | `de` |
| Russian | `ru` |
| Chinese | `zh` |
| Japanese | `ja` |
| Spanish | `es` |
| Portuguese (Brazil) | `ptBR` |
| Korean | `ko` |
| Italian | `it` |
| Polish | `pl` |

(A file with any other name is loaded but never resolves. If in doubt, print the current locale code with `ModHelper.GetCurrentLocale().Identifier.Code`.)

Each line is one entry: the key, a comma, then the text. UTF-8, no header row. Blank lines and lines starting with `#` are ignored.

```csv
# en.csv
health_pack_name,Health Pack
health_pack_desc,"Restores health, cures bleeding, and smells faintly of mint."
merchant_line,"She said ""no refunds"" and meant it."
days_left,Expires in {0} day(s)
trade_offer,"{0} offers {1} credits for it."
multi_line,First line\nSecond line
```

Format rules:

- Everything after the **first comma** belongs to the text, so unquoted commas in the text still work. Keys therefore cannot contain commas; stick to letters, digits, and underscores.
- Optionally wrap the text in double quotes (spreadsheet exports do this automatically). Inside quotes, write `""` for a literal `"`.
- Write `\n` for a line break. One entry per line; real line breaks inside a value are not supported.

Read entries with `ModHelper.GetLocalized`. It resolves the current locale first, falls back to `en`, and finally returns the key itself (with a one-time console warning) so a missing translation never crashes or shows blank text:

```csharp
item.name = ModHelper.GetLocalized("my_mod_id", "health_pack_name");
item.shortDescription = ModHelper.GetLocalized("my_mod_id", "health_pack_desc");

// extra arguments are inserted with string.Format: {0} is the first argument, {1} the second, ...
string label = ModHelper.GetLocalized("my_mod_id", "days_left", 3);
// -> "Expires in 3 day(s)"

string offer = ModHelper.GetLocalized("my_mod_id", "trade_offer", clientName, price);
// -> "Vera offers 250 credits for it."
```

> Only numbered `string.Format` placeholders (`{0}`, `{1}`, ...) are supported. Unity's **Smart Strings** (named placeholders, plural rules, `choose()`) are a feature of the game's built-in string tables and are **not** available for mod entries. For plural forms, use separate keys (e.g. `days_left_one` / `days_left_many`) and pick one in code.

Localization files load with the other assets, after `Init`/`OnEnable`. By the time any [hook](#hook-points) fires they are ready, so resolving strings inside your item factories or hook handlers is always safe; calling `GetLocalized` inside `Init`/`OnEnable` is not.

### Knowing when your assets are ready

Assets finish loading **after** `Init`/`OnEnable` run: textures and localization load right after all mods are initialized, and sounds load asynchronously over the following frames. So `mod.Sounds["ding"]` inside `OnEnable` will come up empty. If you need your assets at startup (rather than lazily during gameplay), subscribe to `ModHook.OnModAssetsLoaded`. It fires once per enabled mod when *all* of that mod's textures, item sprites, sounds, and localization entries are in memory:

```csharp
public void OnEnable()  => ModHook.OnModAssetsLoaded += OnAssetsLoaded;
public void OnDisable() => ModHook.OnModAssetsLoaded -= OnAssetsLoaded;

void OnAssetsLoaded(LoadedMod mod)
{
    if (mod.Manifest.ID != "my_mod_id") return; // it fires for every mod, check it's yours
    log.Log($"All assets ready: {mod.Sounds.Count} sound(s), {mod.Sprites.Count} sprite(s)");
}
```

You don't need this for item sprites bound with `SetSpriteAndShapeFromMod` inside `OnModItemDirectoryInit`; sprite lookups there happen during gameplay, long after loading completes.

---

## Hook Points

Hook points are events the game fires at fixed moments: a save loads, a customer is generated, the shutter opens, a tooltip is built, and so on. Subscribing to one lets your code run at that moment **without patching anything**. This is the preferred way to extend the game: it is faster than Harmony and far less likely to break when the game updates. Reach for [Harmony](#harmony-patches) only when no hook covers what you need.

All hooks are C# events on the static `ModHook` class.

### Subscribing to a hook

Subscribe in `OnEnable` and unsubscribe in `OnDisable`. Each handler's signature matches the hook; some pass an argument, some are parameterless:

```csharp
public class MyMod : IMod
{
    private ModLog log;

    public void Init(ModManifest manifest) => log = new ModLog(manifest);

    public void OnEnable()
    {
        ModHook.OnGameLoadedNormal  += OnGameLoaded;
        ModHook.OnShutterOpenedEarly += OnShutterOpened;
    }

    public void OnDisable()
    {
        ModHook.OnGameLoadedNormal  -= OnGameLoaded;
        ModHook.OnShutterOpenedEarly -= OnShutterOpened;
    }

    void OnGameLoaded()    => log.Log("A save just finished loading.");
    void OnShutterOpened() => log.Log("The store just opened.");
}
```

> Unlike `Init`/`OnEnable` (which run at the main menu), hooks fire **during gameplay**: by the time one runs, the game's systems exist, so it is safe to spawn items, read save state, and touch managers.

**Exceptions are isolated.** Each subscriber runs inside its own try/catch: if your handler throws, the error is logged to the console with your mod's name, and other mods' handlers (and the game itself) continue unaffected. This is a safety net, not a license; a logged exception still means your mod is broken, so watch the F8 console for `[ModHook]` errors while developing.

**Ordering tiers.** Many hooks come in tiers so multiple mods can position themselves relative to one another. Pick the tier matching how early or late you need to run:

- Customer generation: `VeryEarly → Early → Normal → Late → VeryLate`
- Game loaded: `Init → Early → Normal → Late`
- Most others: `Early → Late`

If ordering relative to other mods doesn't matter to you, use the `Normal` (or `Early`) tier.

### Adding items through the item directory hook

`OnModItemDirectoryInit` is how you register new items so they can be spawned by ID. It hands you the mod item directory; call `Add(id, factory)` with a function that builds your item:

```csharp
public void OnEnable()  => ModHook.OnModItemDirectoryInit += RegisterItems;
public void OnDisable() => ModHook.OnModItemDirectoryInit -= RegisterItems;

void RegisterItems(ModItemDirectory dir)
{
    dir.Add("health_pack", () =>
    {
        GameItem item = ItemDirectory.CreateEmptyItem("health_pack");
        item.name = "Health Pack";
        item.SetSpriteAndShapeFromMod("my_mod_id", "health_pack");
        return item;
    });
}
```

Once registered, spawn it anywhere with `ModHelper.SpawnItem("health_pack")`.

**Placing a spawned item.** `SpawnItem` returns a `GameItem` that exists nowhere yet; hand it to one of these, which put it into the store's containers the same way the game does (space permitting):

| Helper | Where the item goes |
|---|---|
| `ModHelper.MoveItemToInventory(item)` | the player's inventory |
| `ModHelper.MoveItemToFrontCounter(item)` / `MoveItemToBackCounter(item)` | the front or back counter |
| `ModHelper.MoveItemToDisplayCase(item)` | the display case |
| `ModHelper.MoveItemToTrash(item)` | the trash |
| `ModHelper.MoveItemToAfterhours(item)` | the afterhour bag (what the player brings back from a night out) |

`ModHelper.SetItemOwnerShip(item, isOwn)` marks the item as the player's (true) or a customer's (false) and returns it, so it chains: `ModHelper.MoveItemToFrontCounter(ModHelper.SetItemOwnerShip(ModHelper.SpawnItem("health_pack"), false))`. `ModHelper.SetSource(item, modId, modName)` stamps your mod id and name on the item as tags (`ModHelper.MOD_ID_TAG` / `MOD_NAME_TAG`), so your code, or another mod's, can tell where an item came from through `item.GetTagReadonly(ModHelper.MOD_ID_TAG).GetString()`. These helpers need a loaded run: the store's containers do not exist in the main menu, so calling them from `Init` or `OnEnable` throws a `NullReferenceException`. Call them from a hook such as `OnGameLoadedInit` or from your own UI.

**Players see where your content comes from.** Your mod's name (the manifest's `Name`, or its `ID` when there is no name) is the last line of the tooltip of every item you add, and the conversation recorder shows a "From Your Mod Name:" line before the first line of every customer you add. Players can turn either off in the options. You usually have nothing to do:

- **Items** registered with `Add` or `Set` on a directory are recognized by their factory: a factory written in one of your mod's DLLs makes the item yours, also when it replaces a vanilla id. An item whose factory lives elsewhere (in a shared library mod, for example) needs `ModHelper.SetSource`, which also wins over the factory check. The items made from your paper books carry the tags already.
- **Customers** you add to the client stack (`manager.AddClient(client)`) from an `OnGenerateCustomer*` hook are marked as yours. For a customer you add any other way (another hook, a Harmony patch, a factory of yours in one of the game's random client lists), call `ModHelper.SetClientSource(client, modId)` before it reaches the counter. To queue a vanilla customer from a hook without your name on it, call `ModHelper.SetClientSource(client, null)`. The line is written with the customer's opening dialogue, so a customer without one gets none.

### Available hooks

Replace `*` with a tier name, e.g. `ModHook.OnGenerateCustomerVeryEarly`, `ModHook.OnShutterClosedLate`.

| Hook | Tiers | Fires when | Handler receives |
|---|---|---|---|
| `OnModItemDirectoryInit` | none | Item directories initialize (register items here) | `ModItemDirectory` |
| `OnGenerateCustomer*` | VeryEarly … VeryLate | A store customer is being generated | `StoreClientManager` |
| `OnGameLoaded*` | Init … Late | A save file finished loading | none |
| `OnGameSaving` / `OnGameSaved` | none | The game is about to save, before anything is encoded / the save is over. Fires for every save: the night's and the autosaves made during the day (see [When the game saves](#when-the-game-saves)) | none |
| `OnShutterOpened*` / `OnShutterClosed*` | Early, Late | The store shutter opens / closes | none |
| `OnGoingSleep*` / `OnWakingUp*` | Early, Late | The player goes to sleep / wakes up | none |
| `OnLeavingStore*` / `OnReturningStore*` | Early, Late | The player leaves / returns to the storefront | none |
| `OnHandlingNightlyServices*` | Early, Late | Nightly upkeep is processed | none |
| `OnPlaceInventorInventoryItem*` | Early, Late | Dr. Jackson (the inventor) stocks his sale table for a visit (Early: before the vanilla stock, Late: after it); add to it with `PlayerStore.Instance.AddDirectSellingItemToTable(itemId)` | `List<GameItem>` (the items the player owns, which the stock is chosen against) |
| `OnCreateTooltip*` / `OnCreateDevTooltip*` | Early, Late | An item tooltip is being built (append your own lines) | `RichTextBuilder`, `GameItem` |
| `OnModAssetsLoaded` | none | A mod's assets (textures, item sprites, sounds, localization) have all finished loading (fires once per enabled mod; check the mod is yours) | `LoadedMod` |
| `OnLootTablesLoaded` | none | The loot tables have loaded and every mod edit has been applied (once per scene load) | none |
| `OnLootRolled` | none | A loot table was rolled; set `context.itemId` to override the result ([details](#reacting-to-rolls)) | `LootRollContext` |
| `OnModConfigApplied` | none | The player pressed Apply in a mod's configuration panel and something changed ([details](#mod-configuration)); check the id is yours | `string` (mod id) |
| `OnNetworkUpgradeUnlocked` | none | A Wild's Network upgrade was bought (or a repeatable one used), after its effect ran ([details](#network-upgrades)) | `string` (upgrade id) |
| `OnNewGameStarted` | none | A new run began: the chosen scenario's starting items and the starting perks are placed ([details](#starting-scenarios)); not fired when a save is loaded | `string` (scenario id) |
| `OnDifficultyApplied` | none | A run started or a save loaded with a difficulty; apply a difficulty's custom effects here ([details](#difficulties)) | `string` (difficulty id) |
| `OnGameOver` | none | The run ended, with a vanilla or a mod ending, right before the game over screen shows ([details](#game-endings)) | `string` (ending id) |
| `OnAfterhourArrive*` / `OnAfterhourLeave*` | Early, Late | The player arrives at / leaves an afterhour location, vanilla or mod ([details](#afterhour-locations)) | `string` (location id) |
| `OnAfterhourEventStarted` / `OnAfterhourEventEnded` | none | A temporary event on an afterhour location started / ended | `string` (location id), `string` (event id) |
| `OnPaperOpened` | none | A paper book's panel was built: on its first open and after every reload or rebuild; bind actions and element handles here ([details](#paper-books)). `ModHelper.OnPaperOpened(modId, bookId, callback)` is the per-book form | `string` ("modId:bookId"), `PaperUI` |

---

## Loot Tables

Random drops (scavenging finds, supplier stock, what some customers bring in) are rolled from named **loot tables**: weighted lists of item IDs. **Table groups** are weighted lists of loot tables; rolling a group first picks a table, then rolls it. Mods can add items to existing tables, change or remove entries, and register new tables and groups, either from code or from a JSON file with no code at all.

Edits are stored separately from the game's data and re-applied every time the tables load, so they survive scene changes, never modify game files, and can be made at any time, including from `OnEnable` before any table exists.

Vanilla IDs (the live list, including other mods' additions, is one `loot-list` away in the [console](#inspecting-tables-in-the-console)):

| Loot table | What it feeds |
|---|---|
| `junkTable` | Scrap and junk finds |
| `materialTable` | Crafting materials |
| `packedFoodTable` | Cheap packaged food (supplier stock, food customers, stocked fridges) |
| `householdTable` | Household goods |
| `medicalTable`, `dumpingGroundMedical` | Medical supplies |
| `toolTable` | Tools |
| `makeshiftWeaponTable` | Improvised weapons |
| `t1moduleTable`, `t2moduleTable`, `allModuleTable` | Modules by tier |
| `accessCardTable` | Access cards |
| `POI_dumpingGround` | Expedition points of interest (IDs are POIs, not items) |

| Table group | What it feeds |
|---|---|
| `dumpingGroundTG` | Scavenging at the dumping grounds |
| `dumpingGroundFreshTG` | Fresh dumping-ground scavenging |

### Weights

Every entry has a weight, and an entry's chance is its weight divided by the total weight of its table. Vanilla tables are scaled so their entries **sum to 1000**, which makes weights easy to read:

| Weight | Chance in an untouched vanilla table |
|---|---|
| `100` | about 10% |
| `10` | about 1% |
| `1` | about 0.1% |
| `0.5` | about 0.05% |

Weights are relative, so adding entries dilutes the others: adding weight `10` to a vanilla table gives your item 10 / 1010, or 0.99%, and shrinks everything else by the same 1%. Decimals are fine. Weight `0` keeps an entry in the table but it never rolls; adding an entry with a weight of 0 or less is rejected.

### Editing tables from code

Call from `OnEnable`; there is nothing to wait for. Pass your manifest `<ID>` as the first argument so the console can show which mod made each edit.

```csharp
public void OnEnable()
{
    // Put your item in the junk pile at about 1% of rolls
    ModHelper.AddLootEntry("my_mod_id", "junkTable", "my_item", 10);

    // Make an existing drop rarer, or remove it entirely
    ModHelper.SetLootWeight("my_mod_id", "packedFoodTable", "cup_noodle", 20);
    ModHelper.RemoveLootEntry("my_mod_id", "packedFoodTable", "zerochew");

    // A new table, then give it a share of dumping-ground scavenging
    ModHelper.RegisterLootTable("my_mod_id", "my_table", ("my_item", 700), ("my_rare_item", 300));
    ModHelper.AddLootGroupEntry("my_mod_id", "dumpingGroundTG", "my_table", 50);
}
```

Rules:

- `AddLootEntry` for an item that is already in the table **replaces its weight** rather than adding a duplicate.
- `RegisterLootTable` fails (with a console warning) if the ID already exists. To rebuild a vanilla table from scratch, call `ClearLootTable` and then add entries.
- Table groups have the same set of calls with `Group` in the name: `RegisterLootGroup`, `AddLootGroupEntry`, `RemoveLootGroupEntry`, `SetLootGroupWeight`, `ClearLootGroup`. Their entries are loot table IDs.
- Item IDs are not checked when you add them. Register your items through [`OnModItemDirectoryInit`](#adding-items-through-the-item-directory-hook); an unknown ID rolls the "unknown" placeholder item.
- Every warning about a bad edit starts with `[LootRegistry]` and names your mod.

To roll or inspect a table yourself: `ModHelper.RollLootTable(id)` returns an item ID, `ModHelper.SpawnFromLootTable(id)` spawns it, and `ModHelper.GetLootEntries(id)` returns a snapshot of the entries with their weights and the mod that added each (`sourceModId` is `null` for vanilla entries). Group versions: `RollLootGroup`, `SpawnFromLootGroup`, `GetLootGroupEntries`.

### Editing tables with JSON files

The same edits can ship as data. Drop one or more `.json` files directly in a `LootTables/` folder in your mod folder; they load with your other assets and every edit is attributed to your mod. Any of the three top-level lists can be left out.

```json
{
  "tables": [
    { "id": "my_table", "entries": [ { "id": "my_item", "weight": 700 }, { "id": "my_rare_item", "weight": 300 } ] }
  ],
  "groups": [
    { "id": "my_group", "entries": [ { "id": "my_table", "weight": 800 }, { "id": "junkTable", "weight": 200 } ] }
  ],
  "patches": [
    {
      "table": "junkTable",
      "add": [ { "id": "my_item", "weight": 10 } ],
      "remove": [ "rusty_can" ],
      "setWeight": [ { "id": "cup_noodle", "weight": 20 } ]
    },
    { "group": "dumpingGroundTG", "add": [ { "id": "my_table", "weight": 50 } ] },
    { "table": "accessCardTable", "clear": true, "add": [ { "id": "my_card", "weight": 1000 } ] }
  ]
}
```

- `tables` and `groups` create new lists; `patches` edit existing ones (vanilla or from any mod, including your own `tables`).
- A patch names exactly one of `table` or `group`. Inside a patch, `clear` runs first, then `add`, `remove`, `setWeight`.
- Within a file the order is tables, then groups, then patches; several files apply in alphabetical order. Register a table before patching or grouping it.
- The loader logs `[ModLoader] My Mod: 1 loot file(s): 1 table(s), 1 group(s), 3 patch(es) loaded`; an unreadable file is skipped with an error naming it.

### Reacting to rolls

`ModHook.OnLootTablesLoaded` fires once the tables exist and every mod edit is in, so it is the moment to read the final state of a table with `GetLootEntries`.

`ModHook.OnLootRolled` fires after every roll, from any table, with a `LootRollContext`: `tableId`, `groupId` (the group that picked the table, or `null` for a direct roll), and `itemId`. Assign `itemId` to replace the result:

```csharp
public void OnEnable()  => ModHook.OnLootRolled += OnLootRolled;
public void OnDisable() => ModHook.OnLootRolled -= OnLootRolled;

void OnLootRolled(LootRollContext context)
{
    // one scavenging find in twenty becomes your item, whatever table it came from
    if (context.groupId == "dumpingGroundTG" && UnityEngine.Random.value < 0.05f)
        context.itemId = "my_item";
}
```

Prefer weights over this hook for ordinary drop changes; it runs on every roll and later mods see the value you set.

### Inspecting tables in the console

The F8 console has two commands. `loot-list` prints every table and group; `loot-list <id>` prints one with its effective percentages and which mod added or changed each entry; `loot-roll <id> [count]` rolls it and tallies the results.

```
> loot-list junkTable
Loot table 'junkTable': 9 entries, total weight 1010 (vanilla tables sum to 1000)
  rusty_can                        weight   250.000   24.752%
  ...
  my_item                          weight    10.000    0.990%  (added by my_mod_id)

> loot-roll junkTable 1000
Loot table 'junkTable', 1000 roll(s):
  rusty_can                            244   24.40%
  ...
```

If your item is missing from `loot-list`, the table ID is wrong or the edit was rejected; look for a `[LootRegistry]` warning in the console.

---

## Saving Mod Data

Mods often need to remember something that is not tied to an item: a quest step, a counter, a flag, a small settings blob. `ModHelper` gives every mod a key/value store that is saved with the player's run.

```csharp
// Write. Keys are namespaced by your mod id, so use whatever names you like.
ModHelper.SetModDataInt("my_mod_id", "deliveries", 3);
ModHelper.SetModDataFloat("my_mod_id", "reputation", 0.75f);
ModHelper.SetModDataBool("my_mod_id", "met_courier", true);
ModHelper.SetModData("my_mod_id", "route", JsonUtility.ToJson(routeState));

// Read, with a fallback for when the key was never written.
int deliveries = ModHelper.GetModDataInt("my_mod_id", "deliveries", 0);
float reputation = ModHelper.GetModDataFloat("my_mod_id", "reputation", 0f);
bool met = ModHelper.GetModDataBool("my_mod_id", "met_courier");
RouteState route = JsonUtility.FromJson<RouteState>(ModHelper.GetModData("my_mod_id", "route", "{}"));

// Housekeeping
ModHelper.HasModData("my_mod_id", "route");
ModHelper.RemoveModData("my_mod_id", "route");
ModHelper.GetModDataKeys("my_mod_id");   // every key you have stored, without the prefix
ModHelper.ClearModData("my_mod_id");     // wipe everything your mod stored in this run
```

Rules:

- **It is per run.** The data is part of the save slot: written every time the game saves, restored on load, and empty on a new game. The game saves every night and also during the day (see [When the game saves](#when-the-game-saves)), so write a value when it changes instead of waiting for the night. A write after a save has run is kept in memory and lands in the next one.
- **Available while a run is loaded.** Read from `ModHook.OnGameLoadedInit` onward. Calls made in the main menu, or before a run is loaded, do nothing and return the fallback, with a warning for writes.
- **Values are strings.** The game never has to know your types, so the save stays loadable even if your mod is updated or removed. For structured data, serialise to JSON yourself; `JsonUtility` is the easiest. The `Int`, `Float` and `Bool` helpers format and parse for you, culture-invariant.
- **Disabled mods keep their data.** Nothing is pruned when a mod is turned off, so re-enabling restores its state. If your mod wants a clean slate, call `ClearModData` yourself.
- **Keep it small.** The store is written with every save. Kilobytes are fine; do not stash large blobs or per-frame data in it.
- **It is not for items.** Anything that belongs to a specific item goes on that item's tags (`item.ModifyTag` / `GetTagReadonly`), which are saved with the item and travel with it.

### When the game saves

The game saves every night, when the player goes to sleep. It also saves by itself during the day (an autosave) when the player has gone a while without a save (the interval is their choice in the options) and the store is in a quiet moment:

- the morning, before the shutter is opened;
- the store open, with the line finished and nobody at the counter;
- the evening, with the shutter closed and the player in the store.

No autosave is made while a customer is at the counter or waiting in the line, during a conversation or a phone call, or while the player is away from the store. The player can also switch the autosave off in the options (`EmporiumOption.AutosaveEnabled` is then false), which leaves the night's save and the saves they make by hand.

What this means for your mod:

- **A save can be loaded in the evening or with the store open**, not only in the morning. `OnGameLoaded*` fires as usual; read `PlayerStore.Instance.storeState` (`MORNING`, `OPEN` or `CLOSED`) if your mod sets something up for a part of the day. After a load with the store open, `OnShutterOpened*` and `OnGenerateCustomer*` do not fire again for that day, because the opening happened before the save was made.
- **What your mod keeps in memory for the day is lost by such a load.** Keep it in mod data or on item tags as it changes, or write it in `ModHook.OnGameSaving`, which fires at the start of every save, before anything is encoded. `PlayerStore.Instance.IsAutosaving` is true there for an autosave and false for the night's save. `ModHook.OnGameSaved` fires when the save is over.
- **Hold the autosave back while your mod cannot be saved** (a scene of your own in progress, a window that holds items outside the store's inventories): call `ModHelper.BlockAutosave("my_mod_id", "delivery scene running")`, then `ModHelper.UnblockAutosave("my_mod_id")` when it is over. The block lasts until you lift it or your mod is stopped, and the night's save is never blocked.
- **Customers you add to the line need nothing.** No autosave is made while anyone waits or stands at the counter.
- **Actions queued in `PlayerStore.Instance.nightlyAction` hold the autosave back** until they have run, because they are code and a save cannot carry them.
- A patch on `PlayerStore.SaveGame` runs for both kinds of save.
- **The pause menu's Save Game button makes the same save as the autosave**, when the player asks for it. `IsAutosaving` is true for it, and everything above that holds the autosave back, `BlockAutosave` included, greys the button out. The save key (`KeyBindHelper.SAVE_GAME`, F5 by default) makes that save without opening the menu, and is refused in the same moments.

In the F8 console, `autosave-status` shows the time since the last save and what keeps an autosave away right now, and `autosave-now` makes one.

**Files.** For data that is not per run (a cache, an export, something the player edits by hand) `ModHelper` has file helpers that need no `files` capability: `ReadModFileText` / `ReadModFileBytes` / `ModFileExists` read from your mod folder (`GetModFolder` tells you where it is), `LoadModAssetBundle` loads an asset bundle from it, `SetModVideoFile` points a `VideoPlayer` at a video file in it, and `GetModDataFolder`, `ModDataFileExists`, `ReadModDataFileText` / `Bytes`, `WriteModDataFileText` / `Bytes`, `DeleteModDataFile` and `ListModDataFiles` read and write a folder of your own in the save location. Relative paths only. You may read another mod's data folder by passing its id, but only your own id writes or deletes. The sample and the rules are in [Reading and writing files without the capability](#reading-and-writing-files-without-the-capability).

---

## Custom UI

Mods can build their own windows at runtime (settings panels, inspectors, counters...) through `CustomUIManager`, a fluent C# builder over the game's UI prefabs. No Unity project, prefabs, or editor work is needed on the mod side; the game supplies the widgets and you compose them from code.

```csharp
CustomUIManager.Window("my_mod_id.settings", "My Mod Settings", CustomUIManager.LAYER_PAPER)
    .SetSize(400, 300)
    .SetDraggable(true)
    .AddLabel("General")
    .AddToggle("Enable feature", true, v => featureOn = v, id: "feature")
    .AddSlider(0f, 100f, 50f, v => amount = v, wholeNumbers: true, id: "amount")
    .AddInput("Enter a name...", "", v => name = v)
    .AddDropdown(new[] { "Low", "Medium", "High" }, 1, i => quality = i)
    .AddProgressBar(0.3f, id: "progress")
    .AddImage("my_mod_id:health_pack")   // an item sprite from Textures/Items
    .BeginRow()
        .AddFlexibleSpace()
        .AddButton("Apply", Apply).WithTooltip("Saves the settings")
        .AddButton("Close", () => CustomUIManager.Instance.CloseWindow("my_mod_id.settings"))
    .End()
    .Show();
```

- `CustomUIManager.Window(id, title, layer)` starts a window and replaces any existing window with the same id. Prefix ids with your mod id to avoid collisions with other mods. `Show()` finishes the chain and returns a `CustomUIWindow`; `GetWindow()` returns it hidden instead.
- Widgets: `AddLabel`, `AddHeader`, `AddWarning`, `AddSeparator`, `AddButton`, `AddCloseButton`, `AddIconButton(sprite, size, onClick)`, `AddImage`, `AddToggle`, `AddSlider`, `AddInput`, `AddDropdown`, `AddProgressBar`, `AddSpace`, `AddFlexibleSpace`. Pass an `id` to any widget you want to update later. `AddInput` calls `onChanged` on enter or focus loss; pass `onTyping` for a per-keystroke callback. To filter a list live, do not recreate the window from that callback (it drops focus from the field): grab `builder.CurrentContainer` after the `Begin` call that made the list host, then `CustomUIBuilder.ClearContainer(host)` and refill it with `new CustomUIBuilder(CustomUIManager.Instance, window, host)`.
- Layout: `BeginRow` / `BeginColumn` / `BeginPanel(width, height)` (a framed box) / `BeginGrid(columns, cellWidth, cellHeight)` / `BeginScroll(height)` / `BeginScrollFlexible(minHeight)` (takes the height left in a fixed-height container), each closed with `End()`. `BeginRow(spacing, alignment)` and `BeginColumn(spacing, alignment)` accept a `TextAnchor` for their children (default `UpperLeft`; `UpperCenter` centers an icon over its label). Tabs: `BeginTabs()`, then one `BeginTab("Name") ... End()` per tab, then `EndTabs()`.
- Window options: `SetSize`, `SetPosition`, `Center`, `SetDraggable`, `SetCloseOnEscape`, `OnClose(callback)`. `WithTooltip(text)` attaches a hover tooltip to the last added element. Looks: the in-game widgets on the scene layers and the dark options look on the meta and menu layers are picked automatically (`UseMetaPrefabs` forces the latter); `UseMachineryStyle()` on the builder, or `CustomUIManager.Instance.CreateWindow(id, title, layer, null, CustomUIManager.Style.Machinery)`, gives a window the Machinery content-window look of the machines.
- Layers decide which canvas hosts the window: `LAYER_PAPER` (books and documents, most normal UI), `LAYER_FRONT`, `LAYER_REAR`, `LAYER_META` (options and escape menu) in the game scene, `LAYER_MENU` in the main menu, and `LAYER_OVERLAY`, the manager's own canvas that survives scene changes. Windows on a scene layer are destroyed with the scene, so rebuild them when needed, for example from `ModHook.OnGameLoadedNormal`. Targeting a layer that does not exist in the current scene falls back to the overlay with a warning.

Update a window later through the handles:

```csharp
CustomUIWindow window = CustomUIManager.Instance.GetWindow("my_mod_id.settings");
window.Get("progress").SetProgress(0.7f, "70%");
window.Get("feature").SetBool(false);      // silent; pass notify: true to fire the callback
bool on = window.Get("feature").GetBool();
window.Hide(); window.Show(); window.Close(); // Close destroys and unregisters the window
```

Element setters are null-safe: calling a slider method on a label logs a warning and does nothing, so a wrong id never throws into the game's UI loop. `AddImage("key")` and `SetSprite("key")` accept the game's own sprite keys and your mod's item sprites in the `"modId:spriteName"` form (the sprite key is the file name from `Textures/Items/`, see [Item sprites](#item-sprites)).

Rules of thumb:

- Guard with `CustomUIManager.Instance != null` before building.
- Build UI that uses your mod's sprites no earlier than [`ModHook.OnModAssetsLoaded`](#knowing-when-your-assets-are-ready).
- `SetCloseOnEscape` is opt-in because the game also handles Escape globally in the store scene; test for conflicts with your window open.

---

## Paper Books

Paper books are the game's paper-style panels: the appraisal guides, cards and sheets you open from the inventory. A book is a fixed background with texts, images and buttons placed exactly where you want them, one or more pages, and the vanilla paper chrome (close and zoom buttons, page flip buttons, page indicator, paper sounds). Your mod adds books as JSON files in `Books/`, made with the in-game paper editor; code is only needed for behavior (a button that does something, a value filled at runtime). A book can declare the document item that opens it, so a pure guide mod needs no item code at all.

### Making a book with the editor

1. Start the game with your mod enabled (a local folder under `Mods/` with its `manifest.xml` and DLL) and load a save: paper books live on the store scene.
2. Press `F9`, **Modding Panel** in the Special column, then **Paper Editor**. In the **Book** tab, under *New book*, pick your mod, type an id (letters, digits, underscores), choose a starter (blank notebook, appraisal guide, tutorial sheet or business card) and, if you want your own art, pick a background from `Textures/Paper/` of your mod. **Create and edit** writes `Mods/<yourMod>/Books/<id>.json` and opens it.
3. Build the pages. **Palette** adds texts in every vanilla text style, images from any sprite (the picker lists the vanilla paper art and your own), text and icon buttons, flow regions that stack their children, and chrome parts. On the book itself: click selects, drag moves, the corner and edge handles resize, drag on empty paper draws a marquee, Shift adds to the selection, arrows nudge (Shift for 10), Alt-drag moves the panel. Elements snap to the grid, to other elements' edges and centers and to the page center (hold Ctrl to skip). **Inspector** edits the selected element's fields; **Elements** lists them in draw order with lock and visibility toggles; **Tools** has align, distribute, match size, z-order, undo and redo, zoom, a language preview and the shortcut list.
4. Every change is saved into the JSON file within a second and the panel updates at once. Editing the file in a text editor works the same way: the game picks up the change and rebuilds the open book. The **Check** tab lists problems (missing sprites, overflowing texts, duplicate ids...), **Screenshot page** saves a PNG next to the file for your Workshop preview.
5. **Pages** adds and reorders pages, and manages templates: a shared layout with named slots that each page fills (title, body, an illustration). The starters ship with the vanilla guide, tutorial sheet and business card layouts as built-in templates; *Create from the selected page elements* makes your own.
6. To reuse vanilla looks, switch on **Inspect mode** in the Palette, open any vanilla guide or card from your inventory, hover it: the editor names the sprite, the text style, the size and colour, and **Add like this** drops an equivalent element into your book.

Coordinates are *design units*: the pixels of the background image, origin at the top-left corner, y going down. Measure positions in your image editor and type them in, or just drag. The vanilla paper art is drawn at half size and shown at 2x on screen (the notebook background is 314x402 pixels shown at 628x804); your own backgrounds in `Textures/Paper/` default to the same 2x. Font sizes are design units too, so a body text is about 7.5.

### The book file

```json
{
  "id": "fuel_guide",
  "title": "Fuel Guide",
  "background": "notebook_manual",
  "width": 628, "height": 804,
  "chrome": [
    { "type": "button", "id": "close", "action": "close", "x": 297, "y": 2.5, "w": 14, "h": 15 },
    { "type": "button", "id": "flip_left", "action": "flip_left", "x": 124, "y": 380, "w": 16, "h": 16 },
    { "type": "button", "id": "flip_right", "action": "flip_right", "x": 176, "y": 380.5, "w": 14, "h": 15 },
    { "type": "text", "id": "page_indicator", "action": "page_indicator", "style": "page_number", "align": "center", "valign": "middle", "x": 140.5, "y": 374, "w": 33, "h": 25 }
  ],
  "pages": [
    {
      "name": "Page 1",
      "template": "guide_page",
      "slots": { "title": "Plasma Cartridge Appraisal Guide", "body": "Plasma cartridges are the standard fuel..." }
    },
    {
      "name": "Page 2",
      "elements": [
        { "type": "text", "x": 28, "y": 49, "w": 262, "h": 21, "text": "Cartridge Condition", "style": "title", "align": "center" },
        { "type": "image", "x": 80, "y": 90, "w": 160, "h": 62, "sprite": "my_mod_id:cartridge_clean" },
        { "type": "text", "id": "price", "x": 80, "y": 156, "w": 160, "h": 12, "text": "", "preview": "150 Credits", "style": "caption", "align": "center" },
        { "type": "button", "x": 120, "y": 340, "w": 80, "h": 18, "text": "Refresh", "action": "refresh" }
      ]
    }
  ],
  "item": { "id": "fuel_guide", "name": "Fuel Guide", "description": "How to price plasma cartridges.", "value": 50 }
}
```

Book fields: `id` (defaults to the file name), `title` (editor only), `background` (a vanilla sprite name such as `notebook_manual`, `guide_reworked`, `tutorial_sheet`, `business_card_template`, `exchange`, `test_strips`; a file name from your `Textures/Paper/`; or `"modId:name"`), `width`/`height` (displayed size; 0 keeps the vanilla size for a vanilla background), `designWidth`/`designHeight` (override the coordinate space; 0 means the background's pixels), `border` (`[left, bottom, right, top]` 9-slice for a stretched background), `posX`/`posY` (where the panel opens, offset from the screen center; the vanilla guides use -450, 0), `sounds`, `draggable`, `zoomable` (default true), `chrome` (elements drawn on every page), `templates`, `pages`, `item`.

Element fields: `type` (`text`, `image`, `button`, `flow`, `line`), `id`, `x`, `y`, `w`, `h`, `visible`, `locked` (editor only), `raycast` (texts and images let clicks through unless true). Text: `text` or `loc` (a key of your `Localization/*.csv`, wins over `text`), `translations` (text per locale code, `{"zh": "..."}`, used when that language is selected; handy for a few strings without csv files), `style`, `fontSize` (0 keeps the style's), `align` (`left`, `center`, `right`), `valign` (`top`, `middle`, `bottom`), `color` (`#rrggbb`), `wrap`, `autoHeight` (grows with the text), `preview` (editor-only sample for texts you fill from code). Image: `sprite`, `fit` (`stretch`, `fit`, `native`), `scale` (native fit: the pixel size times this; whole numbers keep pixel art crisp), `color` (a tint), `silhouette` (every opaque pixel painted in `color`, a flat shadow), `fill` (a `#rrggbb` for the clear pixels the sprite's outline encloses; the scenario icons are dark rings drawn for a teal disc, so they need one on a dark background). Line: from `x`, `y` to `x2`, `y2`, `thickness`, `arrow` (`none`, `end`, `start`, `both`), `arrowSize`, `color` (empty draws ink). Button: `action` (the name you bind in code; `close`, `zoom`, `flip_left`, `flip_right` are handled by the book), `text` for a text button (blue plate), `sprite` and optional `hoverSprite` for an icon button. Flow: `spacing`, `align`; children set `flow` to the flow's id and are stacked vertically (texts take their height from their content). Template elements may carry a `slot` name; a page's `slots` map fills them (text for texts, sprite key for images).

Item fields: `id` (the item identifier, spawn it with `ModHelper.SpawnItem`), `name`/`nameLoc`, `description`/`descriptionLoc`, `sprite` (`atlas/sprite` from the vanilla item atlases, default `items_misc/manual1`, or a file name from `Textures/Items/`), `value`, `important` (cannot be stolen, default true). The item is a document: reading it opens the book.

Text styles: `header` (the "Station Trade Commission" stamp, Tektur), `title` (Noto Sans Medium), `section` and `body` (Noto Serif), `caption` and `label` (Noto Sans Bold), `serif_title` (Noto Serif Bold), `handwritten` and `page_number` (Caveat), `stamp` (the red LCD look), `button` (text button labels), and the dark options look of the Meta panel: `meta_header` (bold), `meta_body`, `meta_warning`. Styles are font roles, so they switch fonts per language like the rest of the game.

### Binding code to a book

Layout in JSON, behavior in C#. The book is built when it is first opened and again after every reload, so bind in `OnPaperOpened`, not once at startup:

```csharp
public void OnEnable()
{
    ModHelper.OnPaperOpened("my_mod_id", "fuel_guide", ui =>
    {
        ui.OnAction("refresh", () => ui.SetText("price", $"{CurrentPrice()} Credits"));
        ui.OnPageShown((book, page) => { if (page == 1) book.SetText("price", $"{CurrentPrice()} Credits"); });
    });
}
```

- `ModHelper.OpenPaper(modId, bookId)` opens a book (or brings it to the front) and returns the `PaperUI`; `ClosePaper`, `IsPaperOpen`, `GetOpenPaper` do what they say. `ModHelper.SpawnPaperItem(modId, bookId)` spawns the declared item; `ModHelper.GetPaperBookIds(modId)` lists your books; `ModHelper.RemovePaperBooks(modId)` unregisters every book of your mod (open panels close) and returns how many.
- On the `PaperUI`: `OnAction(name, callback)` binds a button, `Get(id)` returns the element handle with the usual setters (`SetText`, `SetSprite`, `SetVisible`, `OnClick`...), `SetText(id, text)` and `SetSprite(id, key)` are shortcuts, `FlipTo(page)`, `CurrentPage`, `PageCount`, `Hide()`, `Close()`, and the events `PageShown`, `Closed`, `ActionFired`.
- `ModHook.OnPaperOpened(string fullId, PaperUI ui)` is the global form of the same signal ("modId:bookId").
- Books register with the mod's assets, after `OnEnable`, so `OnPaperOpened` is safe to call from `OnEnable` before the file is loaded.

### Books in code

A book can also be built entirely in code with the same fields, for pages generated at runtime:

```csharp
PaperUI ui = ModHelper.CreatePaper("my_mod_id", "recipes", "notebook_manual")
    .AddPage("Recipes", template: "guide_page")
        .SetSlot("title", "House Recipes")
        .SetSlot("body", "Mix two parts water with one part regret.")
    .AddPage("Notes")
        .AddText(28, 49, 262, 21, "Notes", PaperTextStyle.TITLE, align: "center")
        .AddTextBelow("A paragraph under the title, growing with its text.")
        .AddImage(80, 200, 160, 62, "my_mod_id:still", fit: "fit")
        .AddButton(120, 340, 80, 18, "Brew", Brew)
    .Show();
```

`CreatePaper` gives the book the vanilla chrome; `SetChrome(close, zoom, flip, pageIndicator)` changes it, `SetSize` and `SetPosition` place it. `ModHelper.RegisterPaperBook(modId, data)` registers data you parsed or built yourself (`ModHelper.ParsePaperBook(json)`), so it gets an id, an item and `OnPaperOpened` like a file book. The **Copy C#** button of the editor writes the fluent form of the current book to the clipboard.

### Vanilla art and your own

The sprite picker and `background` / `sprite` keys accept every sprite the vanilla paper panels use, by sprite name: backgrounds (`notebook_manual`, `guide_reworked`, `guide`, `tutorial_sheet`, `business_card_template`, `exchange`, `test_strips`, `mentors_notes`...), the chrome buttons (`paper_buttons_close1`, `paper_buttons_screen_0`, `paper_buttons_l_1`, `paper_buttons1`, `blue_button_2x`), the guide header (`guide_logo`) and the illustrations of the vanilla guides. **F9 > Special > Modding Panel > Paper Sprite Picker** browses them and copies a key. Your own art goes in `Textures/Paper/` of your mod (PNG or JPG, loaded as smooth UI sprites) and is named by file name, or `"my_mod_id:name"` from another mod's book. Item sprites from `Textures/Items/` work too. Two more families: the vanilla item sprites as `atlas/name` (`items_aquaculture/tilapia_large1`, `items_misc/manual1`; the palette's *Item sprite from the game atlases* button lists them) and the dark options chrome as `meta_` plus the sprite name (`meta_panel`, a sliced plate that also works as a background, `meta_seperator`, `meta_checkbox`...), plus the starting scenario icons by name (`icons_apprentice`, `icons_aquaculture`...).

Console commands (F8): `paper-list`, `paper-open <id>`, `paper-close [id]`, `paper-reload`, `paper-edit [id]`, `paper-item <id>`. The F9 Modding Panel has **Reload Mod Books** for files added or edited while the game runs.

---

## Machine Windows

The window that opens on an item with a content window (machines, containers, the crafting table) is built from code with the game's Machinery widgets: a row of labelled panels, each holding an inventory or a stack of controls. Your own machines use the same builder, so they look like the vanilla ones.

```csharp
GameSlotInventory battery = new GameSlotInventory();
GameGridInventory modules = new GameGridInventory(MachineHelper.DEFAULT_MODULE_BAY_CONFIG, MachineHelper.DEFAULT_MODULE_BAY_WIDTH);
GameGridInventory input   = new GameGridInventory(6, 4);

MachineryProgressBar progress = new MachineryProgressBar(0f);
MachineryText status = MachineryText.Status("status", "idle");
MachineryButton start = new MachineryButton("Start", () => { /* run the machine */ });

PixelWindow window = MachineHelper.CreateMachineryWindow(canMove: true,
    MachineHelper.PowerPanel(battery),                              // battery icon label, node 0
    MachineHelper.Panel("Modules", modules, "module"),              // text label, node 1
    MachineHelper.Panel("Input", input, "input"),
    MachineHelper.Panel("Control", MachineryStack.Vertical(start, progress, status), "control"));

item.SetContentWindow(window);
MachineHelper.SetupBatterySlot(battery, item);
```

- `MachineHelper.Panel(label, content, role)` puts an inventory (or a `GridPixelElement` of slots) in a sunken intake under a label plate; any other element (a stack, a button, tabs) is placed as is. `PowerPanel` and `NotePanel` use the design's battery and note icons; `IconPanel(sprite, content, role)` takes your own sprite (`"modId:spriteName"` keys work through `CustomUIManager.Instance.GetSprite`).
- Widgets: `MachineryButton` (text, icon, or both; `SetDescription` for a tooltip; `Enable` / `Disable` / `Hide`), `MachineryRadioButton` (a toggle; `MachineryRadioGroup` keeps one on; `MachineryRadioList(captions, selected, onChanged)` is a captioned column), `MachineryProgressBar` (`SetValue(0..1)`, `SetColor`), `MachinerySlider` (`SetRange(min, max, step)` or `SetSteps(n)` plus `GetInt`; `onChanged`, `onReleased`), `MachineryRangeSlider` (two thumbs for a minimum and a maximum on one track; `SetRange`, `GetLowInt` / `GetHighInt`, `onChanged`, `onReleased`), `MachineryTabs` (`AddTab(caption, page)`), `MachineryText` (one line, rich text allowed; `WithInfoLink(id, tooltipProvider)` appends the game's info icon with a hover tooltip).
- Layout: `MachineryStack.Vertical(...)` / `Horizontal(...)` stacks elements with a gap; a vertical stack stretches buttons, sliders, progress bars and texts to the panel width. `window.AddHeaderButton(new MachineryButton(icon, callback))` adds a button left of the close cross.
- Reading a machine's inventories later: `MachineHelper.GetBodyStorage(item, i)` is the i-th inventory or grid of the body, left to right (`GetBatterySlot`, `GetModuleInv` and `GetSlot` use it), or `((MachineryPanelRow)window.childElement).GetPanel("role")`.
- The panel order is the save order of the inventories. Once your mod has shipped, add new panels at the end and never reorder the existing ones, or saved items land in the wrong inventory. To show a shipped window's panels in another order, pass `displayOrder` (indices into `panels`) to `CreateMachineryWindow(canMove, displayOrder, panels)`: the panels are drawn in that order and keep their storage order.
- The classic window look is still available with `new PixelWindow(canMove)`; the Machinery style is `new PixelWindow(canMove, style: WindowStyle.Machinery)` with any element attached (a bare inventory gets one plate and intake drawn by the window).

---

## Game Options

Your mod can put its own settings into the game's Options window (Escape menu > Options in the store, Options in the main menu), next to the built-in ones. You register entries; the game draws them with its own widgets, fills them from your getter when the window opens, and calls your setter when the player presses Apply.

```csharp
public void OnEnable()
{
    // A section of your own (or use ModHelper.OPTION_SECTION_GAMEPLAY / AUDIO / DISPLAY / DIALOGUE / KEYBIND to join a built-in one).
    ModHelper.AddGameOptionSection("my_mod_id", "settings", () => "My Mod");

    ModHelper.AddGameOptionToggle("my_mod_id", "settings", "fast_courier",
        () => ModHelper.GetLocalized("my_mod_id", "option_fast_courier"),
        () => fastCourier,
        v => { fastCourier = v; PlayerPrefs.SetInt("my_mod_id.fast_courier", v ? 1 : 0); },
        tooltip: () => "Couriers arrive twice as fast.");

    // Whole-number sliders show their value next to the knob; other sliders show only what
    // valueText formats (nothing when it is left out).
    ModHelper.AddGameOptionSlider("my_mod_id", "settings", "spawn_rate",
        () => "Spawn rate", () => spawnRate, v => spawnRate = v, min: 0f, max: 2f,
        valueText: v => Mathf.RoundToInt(v * 100f) + "%");

    ModHelper.AddGameOptionDropdown("my_mod_id", "settings", "difficulty",
        () => "Difficulty", () => new[] { "Easy", "Normal", "Hard" }, () => difficulty, i => difficulty = i);

    // A key bind: a button showing the key; clicking it waits for the next key press (Escape cancels).
    // Put it in ModHelper.OPTION_SECTION_KEYBIND to sit with the game's own binds. Poll it with Input.GetKeyDown(hotkey).
    ModHelper.AddGameOptionKeyBind("my_mod_id", ModHelper.OPTION_SECTION_KEYBIND, "open_panel",
        () => "Open my panel", () => hotkey, k => { hotkey = k; PlayerPrefs.SetInt("my_mod_id.hotkey", (int)k); });
}

public void OnDisable()
{
    ModHelper.RemoveGameOptions("my_mod_id");
}
```

Rules:

- **You own the value.** The game only reads it through the getter and writes it through the setter, so store it where it belongs: `PlayerPrefs` or ES3 for a global preference, [mod data](#saving-mod-data) for something tied to the run. The getter runs every time the window opens; the setter runs on Apply only, never while the player is still dragging a slider.
- **Labels, tooltips and dropdown options are functions**, resolved every time the window opens, so `() => ModHelper.GetLocalized(...)` follows a language change. A tooltip adds the info icon next to the label.
- **Ids are namespaced.** `optionId` and your own section ids are prefixed with your mod id internally, so they cannot collide with another mod. Registering an id again replaces the earlier entry. `RemoveGameOption(modId, optionId)` and `RemoveGameOptions(modId)` take entries out again. `ModHelper.GameOptionId(modId, optionId)` returns the prefixed id (`"modId:optionId"`) the game uses internally, for the rare case where you need to match an entry by its full id.
- **Order** is registration order inside a section; your sections appear after the built-in ones.
- **Key binds** refuse Escape, the left mouse button and any key another bind row in the window already uses (the digit keys stay bindable); keyboard keys and the other mouse buttons can be captured. The right click and the wheel click are bindings themselves: read `KeyBindHelper.GetKeyDown(KeyBindHelper.SECONDARY_CLICK)` (item menu, cancelling a mode) and `KeyBindHelper.FLIP_ITEM_ALT` (flip the held item) instead of `Input.GetMouseButtonDown(1)` / `(2)`, so a remap reaches your mod. While the player is choosing a key, the game's own hotkeys stay quiet; yours should too: skip your poll while `KeyBindHelper.SuppressHotkeys` is true.
- Callable from `OnEnable`; the window is built fresh on every open.

Use this only for a setting that genuinely belongs among the game's own options. Settings about your mod itself go in your mod's configuration panel, below.

## Network Upgrades

Wild's Network is the upgrade shop the player buys perks from (new suppliers, services, permits). Your mod can add its own upgrades to it: you register a definition, and the window draws it in the right card and tab, handles the price, the favor and cash payment, prerequisites, cooldowns and the saved state. Nothing to lay out by hand.

```csharp
public void OnEnable()
{
    ModHelper.AddNetworkUpgrade("my_mod_id", "my_mod_id.COURIER",
        cost: 400,
        subtitle: "Supplier",                          // the card it sits in
        title: () => ModHelper.GetLocalized("my_mod_id", "network_courier_title"),
        description: () => ModHelper.GetLocalized("my_mod_id", "network_courier_desc"),
        onUnlock: () => courierUnlocked = true,
        iconKey: "my_mod_id:courier_icon",              // a sprite from your Textures/Items
        prerequisites: new[] { NetworkUpgrade.BUY_REFERAL });

    // A repeatable upgrade: usable again after the cooldown, like Evidence Removal.
    ModHelper.AddNetworkUpgrade("my_mod_id", "my_mod_id.BRIBE",
        cost: 250, subtitle: "Favor",
        title: () => "Bribe the inspector",
        description: () => "Skips the next inspection.",
        onUnlock: () => skipNextInspection = true,
        cooldownDays: 7,
        alreadyBought: () => "The inspector is already paid off.");

    // Upgrades on your own tab.
    ModHelper.SetNetworkTabLabel("my_mod", () => "My Mod");
    ModHelper.AddNetworkUpgrade("my_mod_id", "my_mod_id.DRONE", 800, "Logistics",
        () => "Delivery drone", () => "Deliveries arrive a day earlier.", () => droneUnlocked = true,
        tab: "my_mod");
}

public void OnDisable()
{
    ModHelper.RemoveNetworkUpgrades("my_mod_id");
}
```

How the window places things:

- **Tabs.** Leave `tab` empty for the first tab ("Basic", where every vanilla upgrade lives). Any other string makes a tab of that name, shared by every upgrade using the same string; `SetNetworkTabLabel` gives it a translated label, otherwise the raw string is shown.
- **Cards.** The `subtitle` names the card inside the tab. Reuse a vanilla subtitle (`Introduction`, `Favor`, `Informant`, `Referral`, `Service`, `Permit`, `Supplier`) to join that card, or use your own string for a new card; `subtitleLabel` translates a custom one. Cards are three slots wide and grow by rows when they fill up. `recommended: true` also shows a copy of the upgrade in the gold Recommended band at the top of its tab (the upgrade stays in its own card; both copies select and highlight together).
- **Chains.** A prerequisite on the same card is drawn as a connector between the two slots, left to right. Prerequisites on other cards work too, they are just listed in the description column instead.
- **Icons.** `iconKey` goes through the same lookup as `AddImage` (your `"modId:spriteName"` item sprites). Without one, the window looks for a vanilla icon named after the id, then falls back to the Referral icon. 72x72 pixels fills the slot.
- **Text providers** are resolved every time the window opens, so `() => ModHelper.GetLocalized(...)` follows the locale.

Rules:

- **Register in `Init` or `OnEnable`.** New games create the upgrade then, loaded saves receive it when they load. The upgrade's state (bought, cooldown, current cost) is saved with the run under its id, so keep ids stable and unique: prefix them with your mod id.
- **`onUnlock` runs once per purchase**, after the player paid (favor first, then cash). A repeatable upgrade (`cooldownDays` above zero) runs it on every use and re-arms after the cooldown. Hook `ModHook.OnNetworkUpgradeUnlocked(id)` to react to any upgrade, vanilla or mod, being bought.
- **Removing** (`RemoveNetworkUpgrades`) only takes the upgrades off the window; what the save remembers about them stays, so a mod re-enabled later finds its purchases intact.
- Read state with `ModHelper.IsNetworkUpgradeUnlocked(id)`, or `NetworkUpgrade.IsUnlocked(id)` for vanilla ids. `ModHelper.GetNetworkUpgrade(id)` returns the run's copy (state, current `cost`, cooldown); raise its `cost` from your `onUnlock` to make a repeatable upgrade dearer each time, as the vanilla favor upgrades do.
- A prerequisite id the run does not know (a typo, or an upgrade of a disabled mod) counts as not unlocked and is logged once; it never breaks the window.
- `ModHelper.OpenWildNetwork()` / `CloseWildNetwork()` open and close the window from your own code (store scene, run loaded), for example from a custom button or dialogue.

---

## Starting Scenarios

The "Specialization" step of a new game lists the starting scenarios (Apprentice, Fence, Gunsmith...) in an icon strip. Your mod can add its own: you register a definition, and the screen shows it after the vanilla ones with your icon, name, tag, description and "Start With" lines. When the player starts with it, your `onStart` runs in the store scene, at the moment the vanilla scenarios place their starting items.

```csharp
public void OnEnable()
{
    ModHelper.AddStartingScenario("my_mod_id", "my_mod_id.courier",
        title: () => ModHelper.GetLocalized("my_mod_id", "scenario_courier_title"),
        description: () => ModHelper.GetLocalized("my_mod_id", "scenario_courier_body"),
        startWith: new System.Func<string>[]
        {
            () => ModHelper.GetLocalized("my_mod_id", "scenario_courier_gear1"),
            () => "Stock of Parcels",
        },
        onStart: () =>
        {
            ModHelper.MoveItemToInventory(ModHelper.SpawnItem("satchel"));
            ModHelper.MoveItemToInventory(ModHelper.SpawnItem("my_mod_id.parcel"));
            ModHelper.AddCredit(-100, false);
        },
        iconKey: "my_mod_id:courier_icon",          // a sprite from your Textures/Items
        tag: () => "Advanced start",                // optional short line next to the name
        tagTone: StartingScenario.TagTone.Warning); // Positive (green), Warning (orange), Danger (red)
}

public void OnDisable()
{
    ModHelper.RemoveStartingScenarios("my_mod_id");
}
```

Rules:

- **Register in `Init` or `OnEnable`**, before the player opens New Game. The run saves the scenario by its id (`StartType.MODDED` plus the id), so keep ids stable and unique: prefix them with your mod id. A save started with a scenario whose mod is gone still loads; the load list names it "Corrupted Save" until the mod is back.
- **`onStart` runs once**, when the new run begins in the store scene: the base store exists, the starting perks' items come right after. Spawn and place items there (`SpawnItem`, `MoveItemToInventory`, `AddCredit`...). An exception is caught and logged. It does not run when a save is loaded; use `ModHook.OnGameLoaded*` for that.
- **Icon.** `iconKey` goes through the same lookup as `AddImage` (`"modId:spriteName"`). The vanilla icons are 19x19 sprites that include their round frame, drawn at 2x; any sprite is scaled to 38x38 in the slot. Without one the Apprentice icon is shown.
- **`skipIntro`** makes the scenario always skip the introduction (as Fence, Gunsmith, Chemist and Rock Bottom do). **`comingSoon`** shows it with Continue disabled.
- The "Start With" lines are plain text (the vanilla colour accents are not reproduced). Every text provider is resolved each time the screen opens, so `() => ModHelper.GetLocalized(...)` follows the locale.
- `ModHelper.GetStartingScenarioId()` / `IsStartingScenario(id)` tell which scenario the current run began with. Vanilla ids: `apprentice`, `water_merchant`, `junker`, `fence`, `hydroponic_farmer`, `gunsmith`, `chemist`, `organ_trader`, `rock_bottom`, `street_food_vendor`, `rancher`, `moonshiner`, `pharmacist`. `ModHook.OnNewGameStarted(id)` fires for every new run, vanilla or mod, after the starting items were placed.
- `ModHelper.OpenNewGameSpecialization()` / `CloseNewGameSpecialization()` open and close the window from your own code (main menu scene).

---

## Starting Perks

The "Perks" step of a new game lists the starting perks (Saving, Bad Lease, Sentinel...) the player can pick. Your mod can add its own: register a definition, and the screen lists it with the vanilla ones, sorted by cost, with your icon, name and description in the hover tooltip. The player's picks are saved with the run; your mod reads its perk back and applies the effect itself.

```csharp
public void OnEnable()
{
    ModHelper.AddStartingPerk("my_mod_id", "my_mod_id.night_owl",
        cost: 1,                                        // positive perks cost points
        type: StartingPerk.StartingPerkType.POSITIVE,
        name: () => ModHelper.GetLocalized("my_mod_id", "perk_night_owl_name"),
        description: () => ModHelper.GetLocalized("my_mod_id", "perk_night_owl_desc"),
        iconKey: "my_mod_id:night_owl_icon");           // a white 32x32 sprite, tinted by type

    ModHelper.AddStartingPerk("my_mod_id", "my_mod_id.clumsy",
        cost: -1,                                       // negative perks grant points
        type: StartingPerk.StartingPerkType.NEGATIVE,
        name: () => "Clumsy",
        description: () => "You drop things. Fragile items break more often.",
        incompatiblePerks: new[] { "my_mod_id.night_owl", StartingPerkList.ALERT });

    ModHook.OnNewGameStarted += scenarioId =>
    {
        if (ModHelper.IsStartingPerkActive("my_mod_id.clumsy")) clumsy = true;
    };
    ModHook.OnGameLoadedNormal += () => clumsy = ModHelper.IsStartingPerkActive("my_mod_id.clumsy");
}

public void OnDisable()
{
    ModHelper.RemoveStartingPerks("my_mod_id");
}
```

Rules:

- **Register in `Init` or `OnEnable`**, before the player opens New Game. Keep ids stable and unique (prefix them with your mod id): the pick is saved in the run under the id, and a save made with a perk whose mod is gone keeps the id without effect.
- **Cost.** The player has 3 points and 4 slots. A positive perk costs points (`cost` above zero), a negative one grants them (`cost` below zero), a neutral one is free (`cost` 0, `StartingPerkType.NEUTRAL`). `extraPerkSlots` adds slots when picked, like Colorful Character. `incompatiblePerks` lists perk ids that cannot be picked together with yours (vanilla ids are the `StartingPerkList` constants).
- **The effect is yours.** The game only records the pick. Read it with `ModHelper.IsStartingPerkActive(id)` (or `GetStartingPerkIds()`) from `ModHook.OnNewGameStarted` and `ModHook.OnGameLoaded*`, and apply whatever the perk does.
- **Icon.** `iconKey` goes through the same lookup as `AddImage` (`"modId:spriteName"`). The vanilla icons are white 32x32 glyphs; the screen draws them at 2x and tints them green (positive), red (negative) or amber (neutral). Without one the generic perk icon is shown. The same icon appears on the calendar's Status strip, in the run summary and in the Mind Reprogrammer window.
- `mindEditable: true` lets the Mind Reprogrammer add or remove the perk mid-run, like the vanilla perks of the mind.
- Text providers are resolved whenever the tooltip opens, so `() => ModHelper.GetLocalized(...)` follows the locale.
- `ModHelper.OpenNewGamePerks()` / `CloseNewGamePerks()` open and close the window from your own code (main menu scene, after a scenario was chosen).

---

## Difficulties

A difficulty is a set of rule values the game reads wherever the difficulty matters: rent increases, nightly service fees, Wild's favor, security pressure, the hand-holding switches. The vanilla ones are Price Gouge (`cozy`, order 100), Mark Up (`normal`, 200), Thin Margins (`hard`, 300) and Red Ink (`challenge`, 400). Your mod can add one or change an existing one; the selection screen lists them by order and describes each from the rules that differ from Normal.

```csharp
public void OnEnable()
{
    // A new difficulty between normal and hard, starting from Normal's values.
    ModHelper.AddDifficulty("my_mod_id", "my_mod_id.lean", order: 250,
        title: () => ModHelper.GetLocalized("my_mod_id", "difficulty_lean_title"),
        subtitle: () => "Lean Mode",
        configure: rules =>
        {
            rules.rentIncreaseMultiplier = 1.08f;
            rules.tradeFavorRate = 0.02f;
            rules.wildBailout = false;
        },
        notes: new System.Func<string>[] { () => "Suppliers restock a day later" }, // your own effect
        iconKey: "my_mod_id:lean_plate");                                           // the plate's 164x164 image (optional)

    // The effect behind the note, applied when a run starts or loads with that difficulty.
    ModHook.OnDifficultyApplied += id => slowRestock = id == "my_mod_id.lean";

    // Or tweak a vanilla difficulty.
    ModHelper.ModifyDifficulty(Difficulty.HARD, d => d.rules.vendorPermitFee = 1000);
}

public void OnDisable()
{
    ModHelper.RemoveDifficulties("my_mod_id");
}
```

Rules:

- **Register in `Init` or `OnEnable`.** Keep ids stable and unique (prefix them with your mod id): the run saves the id. A save started with a difficulty whose mod is gone plays as normal.
- **`configure` edits a copy** of the difficulty named by `basedOn` (`Difficulty.NORMAL` by default; `Difficulty.HARD` to start from hard). Every field of `DifficultyRules` is documented in `Difficulty.cs`: markup, rent increase, rent grace, service fee multipliers and first-night bumps, appraisal and permit prices, new customer discount, favor rates, security presence steps, the warning, the game over at full presence, the bailout, the reminders, the hints, and (newer, with Normal's value as their default) the contraband markup multiplier, the starting rent, the day the property price starts rising, the crime and evidence multipliers, the two bribe multipliers, the street dealer's discount, the favor gain multiplier and the service fee multiplier.
- **The plate.** The selection screen shows your `title` (28 px caps), the `subtitle` under it, the effect list and, with `iconKey`, a 164x164 image (a placeholder box without one).
- **The effect list is generated.** The screen lists one line per rule group that differs from Normal ("Higher nightly service fees", "No Wild's favor from trades"...). `notes` adds lines for effects the rules do not express; implement those yourself from `ModHook.OnDifficultyApplied(id)`, which fires when a run starts and when a save loads.
- `ModHelper.GetDifficultyId()`, `GetDifficultyRules()` and `IsDifficultyAtLeast(id)` (by order: `IsDifficultyAtLeast(Difficulty.HARD)` is true on hard and challenge) tell what the current run plays on. Skip intro and endless mode are separate toggles, not difficulties.
- **The Custom difficulty** (`Difficulty.CUSTOM`, "House Rules", order 500) is the player's own rule set: the values of one standard difficulty with the settings of its screen written over them, saved with the run. The setup is matched with the standard difficulties: when every setting is at least as hard as one of them, the run counts as the hardest such difficulty, shows its title with a `+` ("Red Ink+"), answers `IsDifficultyAtLeast` as that difficulty would and earns achievements; a setup identical to a standard difficulty starts as that difficulty under its own id. A setup that matches none is off the ladder (`IsDifficultyAtLeast` is true for `Difficulty.CUSTOM` only) and earns no achievements. Scale your own effects from the numbers of `GetDifficultyRules()` rather than from ids. `custom` is a vanilla id, so a mod cannot register a difficulty with that id.
- `ModifyDifficulty` works on the shared definition, so two mods changing the same rule see each other's value; the last one to run wins.

---

## Afterhour Locations

After the shutter closes the player picks a destination on the transit screen (the dumping ground, the commissary, Dr. Jackson's). Your mod can add its own place: register a location, and the screen lists it after the vanilla ones with your title and picture once `isDiscovered` says so. Travelling there runs the shared outing (the store is left, the afterhour bag is shown with the chosen backpack), then your `onArrive`, then your panel; the Return button on that panel brings the player back through your `onLeave`.

```csharp
public void OnEnable()
{
    var mine = ModHelper.AddAfterhourLocation("my_mod_id", "my_mod_id.black_dock",
        title: () => ModHelper.GetLocalized("my_mod_id", "black_dock_title"),
        imageKey: "my_mod_id:black_dock_card",        // a sprite from your Textures, shown on the card (296x168)
        backgroundKey: "my_mod_id:black_dock_scene",  // the scene behind the panel (960x540 like the vanilla ones)
        ambienceId: "my_mod_id.dock",                 // registered below once your sounds are loaded
        isDiscovered: () => ModHelper.GetModDataBool("my_mod_id", "dock_found"),
        onArrive: () => log.Log("welcome to the dock"),     // log: your ModLog from Init
        buildPanel: builder =>
        {
            builder.AddLabel("The dock is quiet tonight.");
            builder.AddButton("Search the crates", () =>
            {
                ModHelper.MoveItemToAfterhours(ModHelper.SpawnItem("scrap_metal"));
            });
        });

    mine.allowsHazardousWaste = true;                 // the bag accepts hazardous waste here
    mine.leaveWarning = () => "The dock workers keep what you leave behind.";

    ModHook.OnModAssetsLoaded += mod =>
    {
        if (mod.Manifest.ID != "my_mod_id") return;
        ModHelper.RegisterAfterhourAmbience("my_mod_id", "my_mod_id.dock", "dock_loop");  // Sounds/dock_loop.ogg
    };

    // A temporary event on your location (or a vanilla one). The card lists every running
    // event of a location: its title, its optional description and its effects as bullets;
    // an effect's modifier is read by the mechanics (the values of all running events add up).
    ModHelper.AddAfterhourEvent("my_mod_id", "my_mod_id.fresh_dump", AfterhourLocation.DUMPING_GROUND,
        title: () => "Fresh Dump", durationDays: 2,
        description: () => "A hauler just tipped a fresh load.",
        effects: new[]
        {
            ModHelper.AfterhourEffect(() => "Junk 50% less likely", "junk_chance", -50f, AfterhourEffectPolarity.Good),
            ModHelper.AfterhourEffect(() => "Injuries 25% more likely", "injury_chance", 25f, AfterhourEffectPolarity.Bad),
            ModHelper.AfterhourEffect(() => "Dock workers are watching"),   // text only, neutral
        },
        dailyChancePercent: 10f);
}

public void OnDisable()
{
    ModHelper.RemoveAfterhourLocations("my_mod_id");
    ModHelper.RemoveAfterhourEvents("my_mod_id");
}
```

Rules:

- **Register in `Init` or `OnEnable`.** Ids are saved (visits, counters, the running event live under them), so keep them stable and prefix them with your mod id. `AddAfterhourLocation` returns the `DelegateAfterhourLocation` it registered: every option a location has is a field on it (`backgroundSortingOrder`, `usesAfterhourBag`, `showsStoreCounters` with `frontCounterPosition` / `backCounterPosition`, `allowsHazardousWaste`, `countsDumpedWaste`, `onTick`, `panelTitle`, `leaveWarning`, `isAvailable`). You can also subclass `AfterhourLocation` yourself and pass it to `AddAfterhourLocation(location)`.
- **`onArrive` and `onLeave` run inside the black screen**, after the shared setup and before the shared return. Do not open or close the bag or the store windows yourself; spawn what the place offers with `SpawnItem` and `MoveItemToAfterhours`, open your own windows through `CustomUIManager` (they close on return with the rest). `onTick` runs every frame while the player is there.
- **The panel** is built from your `buildPanel(CustomUIBuilder)` (labels, buttons, toggles, sliders, images: see Custom UI) and gets the Return button after your controls. `ReturnFromAfterhour()` returns from your own control instead. A mod that builds its own panel GameObject sets `panelObject` and the game activates it instead of building one (then it needs its own Return control).
- **Pictures and the scene.** `imageKey` and `backgroundKey` go through the same lookup as `AddImage` (`"modId:spriteName"`). The card crops the picture to 296x168 keeping its aspect; the scene sprite is drawn at the origin with sorting order `backgroundSortingOrder` (20 by default; the vanilla art is 960x540). A mod that builds its own scene GameObject sets `stageObject` instead and the game activates it while the player is there. Without a picture the card shows a placeholder plate.
- **`isAvailable`** false shows the card greyed with "Unavailable" and refuses travel; `isDiscovered` false hides it. Both are asked every time the screen opens.
- **Where am I.** `ModHelper.IsOutsideStore()` and `GetCurrentAfterhourLocationId()`; `GetAfterhourLocation(id)` returns any location's definition (vanilla or mod), null for an unknown id; the hooks `ModHook.OnAfterhourArriveEarly / Late` and `OnAfterhourLeaveEarly / Late` fire with the location id for every location, vanilla ones included (`AfterhourLocation.DUMPING_GROUND`, `COMMISSARY`, `DR_JACKSON`).
- **State.** `GetAfterhourVisits(id)`, `GetAfterhourCounter(id, key)` / `SetAfterhourCounter(id, key, value)` are saved with the run under the location id.
- **Events.** Several events can run on one location at once. `AddAfterhourEvent` with a `dailyChancePercent` starts on its own at day start while it is not already running (cap a location with `maxConcurrentEvents`), or with `weekdays` (`AfterhourWeekday.Wednesday`...) on those days of the station week (day 1 is Monday; a day a scheduled event starts on has no random events); `closesLocation: true` makes the location unavailable while the event runs (greyed card, no travel, the event still listed); `StartAfterhourEvent(eventId, days)` adds one from code (a running one is extended), `EndAfterhourEvent(eventId)` ends one, `EndAllAfterhourEvents(locationId)` all; `IsAfterhourEventActive(eventId)`, `GetActiveAfterhourEventIds(locationId)` and `GetAfterhourModifier(locationId, key)` (the sum over the running events) read them; your own mechanics read your own modifier names. The vanilla modifiers are relative percentages on a chance the game already has (write the effect line as "X% more/less likely"): the dumping ground reads `injury_chance` (scales both wound chances), `junk_chance` (scales the junk table's weight in the loot roll, negative for less junk) and `loot_double_chance` (percentage points added to the scanner's double-loot chance); two are not chances: `injury_immunity` (above 0: no wounds at all) and `scav_attempts` (flat extra attempts per night). Dr. Jackson's reads `inventor_sell_price` (relative change of his shop prices) and the commissary `commissary_restock_percent_of_max` (a share of each item's max stock added at day start). The vanilla events (`fresh_dump`, `georgio_assistance`, `special_stock`, `jackson_discount`, `jackson_closed`, `commissary_burglary`, `fresh_restock`) use them. On the card the title is green when every effect is good, red when every one is bad and orange when mixed (pass `tone` to force one); the days left show after the description. `ModHook.OnAfterhourEventStarted / Ended` fire with the location id and the event id. The F9 console's `afterhour-events`, `afterhour-event-start` and `afterhour-event-end` test them.

---

## Appraisal Items

Appraisal customers bring items the player has to price: the Cybernetic Hand, the Packaged Rib Sandwich and the Plasma Cartridge. Each type unlocks at an Appraiser Board rank. A customer brings 2 to 4 items of one type, picked with equal odds among the unlocked types the player has not blocked (the certificate's Activate window). Your mod can add types, or move a vanilla type to another rank.

```csharp
private const string WATCH_VALUE_INT = "MY_MOD_WATCH_VALUE_INT";

public void OnEnable()
{
    ModHelper.AddAppraisalItem("my_mod_id", "my_mod_id.antique_watch",
        itemId: "my_mod_id.antique_watch",              // the item's directory id
        unlockRank: AppraisalRankHelper.RANK_SENIOR,    // unlocked by the promotion to Senior Appraiser
        createRandom: CreateRandomWatch,
        getCorrectValue: watch => watch.GetTagReadonly(WATCH_VALUE_INT).GetInt(),
        guideItemId: "my_mod_id.watch_guide");          // handed over with that promotion
}

private static GameItem CreateRandomWatch()
{
    GameItem watch = DirectoryMaster.Item("my_mod_id.antique_watch");
    int value = RNG.GetRandomInt(80, 400);
    watch.ModifyTag(WATCH_VALUE_INT, state => state.Enable().SetInt(value));
    AppraisalHelper.InitAppraisalItem(watch, 100);      // marks it as an appraisal item, 100 prefills the estimate
    return watch;
}

public void OnDisable()
{
    ModHelper.RemoveAppraisalItems("my_mod_id");
}
```

Rules:

- **Ranks.** `AppraisalRankHelper.RANK_JUNIOR` (0, Junior Appraiser), `RANK_APPRAISER` (1), `RANK_SENIOR` (2), `RANK_MASTER` (3). Several types can share a rank: the promotion unlocks all of them. Vanilla: `hand` at Junior, `ribwich` at Appraiser, `plasma_fuel` at Senior, nothing at Master. `ModHelper.GetAppraiserRank()` reads the player's rank.
- **Grading.** The estimate is graded against `getCorrectValue`: Perfect within 5%, Excellent within 10%, Good within 15%, Mediocre within 25%, Awful beyond. Below 50% or above 150% is always refused, and each rank refuses some of the poor grades. Compute the value from the item's own state so it does not change while the item is on the counter.
- **`isType`** tells the game an item belongs to your type. The default compares the item's identifier with `itemId`; pass your own when your variants use other identifiers.
- **Blocking.** Below Master the player can block the types unlocked before their newest qualification; the types of the newest rank stay in the pool. At Master every type can be blocked except the last allowed one, so the pool is never empty.
- **Replacing.** Registering `hand`, `ribwich` or `plasma_fuel` replaces the vanilla entry (for example to move it to another rank). `RemoveAppraisalItems(modId)` removes your entries, but a replaced vanilla entry only comes back after a restart.
- **`displayName`** is the name shown in the certificate tooltip and the Activate window; the default is the item's name from `itemId`.
- **`guideItemId`** is given when the player is promoted to `unlockRank`, unless they already own one. Junior types are unlocked at the join, so their guide is never handed over by a promotion.

---

## Game Endings

A run ends through one of the game's endings (unpaid rent, an arrest, the buyout...): the game over screen shows the ending's title, types out its description over the game over music, and Continue opens the run summary. Your mod can add its own ending and end the run with it from any of your code: a storyline's finale, a debt of your own, a victory of your own.

```csharp
public void OnEnable()
{
    ModHelper.AddEnding("my_mod_id", "my_mod_id.crowned",
        title: () => ModHelper.GetLocalized("my_mod_id", "ending_crowned_title"),
        description: () => ModHelper.GetLocalized("my_mod_id", "ending_crowned_body"),
        victory: true);                                   // offers Continue (keep playing), like the buyout

    ModHook.OnGameOver += endingId => log.Log("Run ended with " + endingId);
}

public void OnDisable()
{
    ModHelper.RemoveEndings("my_mod_id");
}

// later, from your own logic (the end of a client's dialogue, a night handler...)
if (crownAccepted) ModHelper.TriggerEnding("my_mod_id", "my_mod_id.crowned");
```

Rules:

- **Register in `Init` or `OnEnable`.** Keep ids stable and unique: prefix them with your mod id. A vanilla id is refused; registering an id twice replaces the first definition.
- **`TriggerEnding(modId, id)`** ends the current run at once, on the main thread, with any registered id: yours, or a vanilla one (`rent`, `arrest`, `execution`, `repo`, `mob`, `sec`, `hitman`, `sentinel`, `bombed`, `cartel_retired`, `aug`, `reactor`, and the wins `buyout` and `buyout_mortgage`). It returns false, and does nothing, when no run is loaded, the id is unknown, or an ending is already on screen. Nothing is locked or undone for you: the store stays as it is behind the black screen, so close your own windows and stop your own timers first, or in `onTriggered`.
- **`victory`** makes the game over screen and the run summary offer Continue, which returns to the run (the buyout endings do this). Without it the only way out is the main menu.
- **`onTriggered`** (optional) runs right before the screen appears, for a sound or a last state change. An exception is caught and logged.
- **The screen is text only**: a title and a typed-out description on a black backdrop. Both providers are resolved when the ending triggers, so `() => ModHelper.GetLocalized(...)` follows the locale. The run summary's header shows the title again.
- **`ModHook.OnGameOver(endingId)`** fires for every ending, vanilla or mod, right before the screen shows. `ModHelper.IsGameOver()` tells whether the game over screen or the run summary is open; `GetEndingIds()` lists every registered ending.
- **The save is not touched.** As with every vanilla ending, the morning's save stays loadable; what your ending means for the next load is up to your mod.

---

## Guns and Gun Mods

A gun in this game is a platform: it has a mod window with eight slots (stock, rail, magazine, underbarrel, barrel and three special slots), and each gun mod fitted in a slot changes the gun's stats, can draw a sprite on the gun and can add cells to the gun's shape. Your mod can add gun mods, guns, or both, and decide how every gun mod looks on every gun, yours and the vanilla ones.

The items are built in code, in your item factories. How a gun mod is drawn on a gun, and whether it fits, is data: the **placement table**. You fill it with an in-game editor, or from code.

### A gun mod

```csharp
void RegisterItems(ModItemDirectory dir)
{
    dir.Add("my_mod_id.long_scope", () =>
    {
        GameItem item = ItemDirectory.CreateEmptyItem("my_mod_id.long_scope");
        item.name = "Long Scope";
        item.SetSpriteAndShapeFromMod("my_mod_id", "long_scope_item");   // Textures/Items/long_scope_item.png
        item.unitValue = 90;

        GunModHelper.InitGunModRail(item);                               // the slot it goes in
        GunModHelper.InitGunMod(item, accuracy: 35, ergonomics: -10);    // percent of the gun's own stat
        GunModHelper.InitGunModBaseStats(item, accuracy: 10, ergonomics: -3); // flat points on top

        GunModHelper.UsePlacementTable(item, "my_mod_id.long_scope");    // last: the table decides the look and the fit
        return item;
    });
}
```

- **Slot.** `InitGunModRail`, `InitGunModUnderRail`, `InitGunModBarrel(item, isSuppressor)`, `InitGunModMagazine`, `InitGunModStock`, `InitGunModSpecial`. A gun takes one mod per slot, and three special mods.
- **Stats.** The six stats are firepower, style, reliability, recoil, ergonomics and accuracy. `InitGunMod` values are percentages of the gun's own stat (25 is +25%), `InitGunModBaseStats` values are flat points. Negative values are penalties.
- **`GunModHelper.AllowOnlyWeapon(ids, item)`** restricts the mod to the guns listed, when you would rather write the list in code. Call it before `UsePlacementTable`.
- **`GunModHelper.RegisterExclusiveGroup(group, ids...)`** keeps the mods of a group off the same gun.
- **`UsePlacementTable` goes last.** It wraps the hooks the item has at that moment; a hook you assign afterwards replaces it. The second argument is the id you register the item under.

### A gun

```csharp
dir.Add("my_mod_id.carbine", () =>
{
    GameItem item = ItemDirectory.CreateEmptyItem("my_mod_id.carbine");
    item.name = "Dockside Carbine";
    item.SetSpriteAndShapeFromMod("my_mod_id", "carbine");
    item.SetValue(260);

    item.SetGameItemType(TypeHelper.WEAPON);
    item.SetGameItemType(TypeHelper.FIREARM);
    ContrabandHelper.InitContrabandItem(item, 2);                        // contraband level, like the vanilla guns
    AudioHelper.InitGun(item);

    GunHelper.InitGun(item, firepower: 45, style: 40, reliability: 55, recoil: 30, ergonomics: 50, accuracy: 55,
        caliber: GunHelper.CALIBER_10MM, repairbility: 50);
    GunModHelper.SetupModSlots(item, AudioHelper.MOD_PISTOL_RELOAD);     // the mod window and its eight slots
    GunHelper.SetEquipmentCondition(item, ItemFeatureList.EquipmentCondition.Good);
    return item;
});
```

`SetupModSlots` gives the gun the same window and the same slot rules as the vanilla guns; call it once, after `InitGun`. A gun without it is a finished gun that takes no mods, like the revolver (pass `moddable: false` to `InitGun` then).

A new gun starts with no placements: the vanilla gun mods that fit every gun (sights, suppressors, lasers, the special mods) go into its slots and draw nothing until a row says where. Place them with the editor, or make the gun take listed mods only (below).

### Placing gun mods with the editor

1. Put your sprites in `Textures/Items/`: the item sprite of each gun and gun mod, and for each gun mod the sprite drawn on a gun (the vanilla ones are named `*_view`). A grid cell is 16 by 16 pixels.
2. Start the game with your mod active as a local folder under `Mods/`, load a save, press `F9`, **Modding Panel**, then **Gun Mod Editor**.
3. **Write to**: pick your mod. The editor writes `Mods/<yourMod>/GunMods/placements.json`, a second after each change.
4. Pick a **gun**, then click a **gun mod**: it is fitted on a real gun, shown in a small window, and drawn again zoomed in the editor.
5. On the zoomed picture, drag the sprite into place. Arrows move it by one pixel (Shift: 16), `R` turns it, `F` flips it, `PageUp` and `PageDown` change its layer. A layer below 0 draws the sprite under the gun, 0 or more over it.
6. **Sprite** names what is drawn: type a key or use **Pick**. `ModId:name` is a file of that mod's `Textures/Items`, a bare name such as `rds_view2` a sprite of the vanilla gun mod atlas.
7. **Cells** is the block of grid cells the mod adds to the gun (a stock makes the gun longer). W and H are its size, X and Y its position in cells from the gun's top-left cell; X can be negative. Tick **Drag the cells** to move it on the picture.
8. **Fits** and **Does not fit** write the compatibility of the pair. **Copy the placement from another gun** is the quickest start for a new gun. **Matrix** shows every gun against every gun mod.

The real gun next to the picture is what the game draws: when it looks right there, it is right.

### The placement file

```json
{
  "guns": [
    { "gun": "my_mod_id.carbine", "listedOnly": true }
  ],
  "placements": [
    { "gun": "my_mod_id.carbine", "mod": "rds", "sprite": "rds_view2", "x": 40, "y": 6 },
    { "gun": "my_mod_id.carbine", "mod": "my_mod_id.long_scope", "sprite": "long_scope_view", "spriteMod": "my_mod_id", "x": 34, "y": 9 },
    { "gun": "my_mod_id.carbine", "mod": "stock", "sprite": "stock_view", "x": -40, "y": -3, "layer": -1, "cellsW": 2, "cellsH": 2, "cellsX": -2, "cellsY": 0 },
    { "gun": "smg", "mod": "my_mod_id.long_scope", "sprite": "long_scope_view", "spriteMod": "my_mod_id", "x": 30, "y": 8 },
    { "gun": "shotgun", "mod": "my_mod_id.long_scope", "blocked": true }
  ]
}
```

| Field | Meaning |
|---|---|
| `gun`, `mod` | The two item ids. Any gun and any gun mod: yours, the game's, another mod's. |
| `blocked` | `true`: the mod does not fit this gun. |
| `sprite` | The sprite drawn on the gun. Left out: the mod fits and nothing is drawn. |
| `spriteMod` | The mod whose `Textures/Items` file it is. Left out: a sprite of the vanilla gun mod atlas (or of `atlas`, another vanilla atlas). |
| `x`, `y` | Pixels from the top-left corner of the gun sprite. y grows upward: below the gun's top edge is negative. |
| `orientation`, `flip` | Quarter turns (0 to 3) and mirroring. |
| `layer` | Below 0 under the gun, 0 or more over it. All the mods on a gun are ordered by it. |
| `cellsW`, `cellsH`, `cellsX`, `cellsY` | The cells added to the gun. |

Every `*.json` in `GunMods/` is read when the game starts, in alphabetical order. When two mods give a row for the same pair, the one later in the mod order wins.

### Placements from code

```csharp
public void OnEnable()
{
    ModHelper.AddGunModPlacement("my_mod_id", "smg", "my_mod_id.long_scope", "my_mod_id:long_scope_view", x: 30, y: 8);
    ModHelper.AddGunModPlacement("my_mod_id", "my_mod_id.carbine", "stock", "stock_view", x: -40, y: -3, layer: -1,
        footprintWidth: 2, footprintHeight: 2, footprintX: -2, footprintY: 0);
    ModHelper.SetGunModCompatibility("my_mod_id", "shotgun", "my_mod_id.long_scope", fits: false);
    ModHelper.SetGunListedModsOnly("my_mod_id", "my_mod_id.carbine");
}

public void OnDisable()
{
    ModHelper.RemoveGunModPlacements("my_mod_id");
}
```

Your rows from code apply after the rows of your files, so for the same pair the code wins.

### Which mods fit which gun

For a gun and a gun mod, in this order:

1. A row with `blocked: true` refuses it. A row without it lets it fit, also where the mod's `AllowOnlyWeapon` list says no (for a gun mod that reads the table: every vanilla one, and yours after `UsePlacementTable`).
2. No row, and the gun is marked `listedOnly`: refused.
3. No row otherwise: the mod's own rule decides (`AllowOnlyWeapon`, or free), then the slot (one mod per slot, the exclusive groups).

`listedOnly` is the tidy choice for a gun of yours: only the mods you placed go on it.

### Gun orders and the screwdriver

```csharp
ModHelper.AddGunOrderGun("my_mod_id", "my_mod_id.carbine", GunOrderData.TIER_MID, serviceWeight: 40);
GunHelper.DisassemblyYields["my_mod_id.carbine"] = new[] { ("gun_part", 3), ("scrap_metal", 1) };
```

- `AddGunOrderGun` puts the gun in a permit tier (`TIER_BASIC` 1, `TIER_MID` 2, `TIER_HIGH` 3): owning one counts as having a gun of that tier, and with a `serviceWeight` above 0 a service order customer of the tier may bring one to be worked on (the vanilla guns weigh 30 to 70). A normal gun order is filled by any gun that meets its lines, yours included, with no registration.
- `GunHelper.DisassemblyYields` is what the screwdriver gives back. Keep it under what the gun costs the player, or taking it apart creates value.
- A gun mod that fires its own ammunition adds its caliber to `GunHelper.ModCalibers`.

### Things to know

- **Hooks you wrote by hand still work.** A gun mod that sets `parentItemSpriteModifierForItemFunc` and `parentItemShapeModifierForItemFunc` itself, or a patch on a `GunModDirectory.Set...Mod` method, behaves as before. With `UsePlacementTable`, a row wins over your hook for its pair and your hook answers for every other gun.
- **Layers in your own hook.** `new ItemSpriteModifier(sprite, position).WithLayer(-1)` draws a sprite under the parent item.
- **Cells and saves.** Changing the cells of a pair after players have used it can make a fitted gun overlap its neighbours in their saves. A blocked pair is only refused from then on: a gun that already carries the mod keeps it.
- **Rows added while the game runs** reach the items created afterwards. Register placements in `Init` or `OnEnable`, not later.
- **Not supported:** new slot kinds, and guns or gun mods declared without code.

---

## Window and Monitors

A mod that spans the game over a second monitor, docks a companion window next to the game or restores a layout needs the window and the monitors in one coordinate space. `Screen.GetDisplayLayout` has no positions, `Screen.MoveMainWindowTo` snaps to one display, and calling user32 yourself is `native` code, which is refused. So the game makes those calls, on its own window only:

```csharp
if (!ModHelper.IsWindowControlSupported()) return;   // Windows player builds only (Proton included); false in the editor and on Mac
foreach (ModMonitor m in ModHelper.GetMonitors())    // desktop pixels, one shared coordinate space, the primary first
    log.Log($"{m.Name} {m.Width}x{m.Height} at {m.X},{m.Y}, work area {m.WorkWidth}x{m.WorkHeight} at {m.WorkX},{m.WorkY}");
ModWindowRect? client = ModHelper.GetWindowClientRect();   // the client area (no title bar or border), desktop pixels; null when unknown
ModHelper.SetWindowClientRect(x, y, width, height);  // place the client area; false and a log line when refused
ModHelper.SetWindowClientPosition(x, y);             // move without resizing
ModHelper.ReleaseWindow();                           // put the window back where the player had it
```

Reading needs no capability. The three setters are the `window` capability (shown to the player as "Move and resize the game window on your monitors"), checked at run time against your manifest, and they move only the game's own window, with focus and stacking order untouched (no activation, never topmost, never hidden). A move is refused, with the reason in the log, when the game is not in windowed mode; when the client area would be smaller than 640 by 360 or larger than the desktop; when less than 200 by 100 pixels of it would lie on a monitor's work area (the title bar may sit above the screen, as a span over two monitors puts it); or when your mod already moved the window this frame. The first accepted move remembers where the window was. That rect comes back when you call `ReleaseWindow`, when your mod is stopped and when the game quits (centred on the primary monitor if its own monitor is gone). While a mod holds the window, the game's "restore display after focus" option leaves it alone. The player's resolution option still applies when they press Apply, so react to the size change and place the window again if your layout depends on it.

---

## Mod Configuration

Your mod gets its own settings panel and a saved settings file without writing any UI or file code. Define entries once, read their values at runtime, and the game does the rest: it saves them, restores them on the next start, and draws a configuration panel for them behind the gear button of your mod in the Mods menu.

```csharp
public class MyMod : IMod
{
    ConfigEntry<float>  courierSpeed;
    ConfigEntry<bool>   fastDelivery;
    ConfigEntry<string> theme;
    ConfigEntry<Difficulty> difficulty;

    public void Init(ModManifest manifest)
    {
        ModConfig config = ModHelper.GetConfig(manifest.ID);

        courierSpeed = config.Define("courier_speed", 1f, "General", () => "Courier speed",
            min: 0.1f, max: 3f, tooltip: () => "Multiplier on courier travel time.");
        fastDelivery = config.Define("fast_delivery", false, "General", () => "Fast delivery");
        theme        = config.Define("theme", "Classic", "Look", () => "Theme",
            choices: new[] { "Classic", "Neon", "Paper" });
        difficulty   = config.DefineEnum("difficulty", Difficulty.Normal, "Gameplay", () => "Difficulty",
            requiresRestart: true);

        courierSpeed.OnChanged += v => RecalculateRoutes();
    }

    void SomewhereLater()
    {
        float speed = courierSpeed.Value;   // always the current, saved value
        if (fastDelivery.Value) { ... }
    }
}
```

What each entry becomes in the panel:

| Definition | Control |
|---|---|
| `bool` | toggle |
| `int` / `float` with `min` and `max` | slider (whole numbers for `int`) |
| `int` / `float` without a range | text field, parsed on Apply |
| `string` with `choices` | dropdown |
| `string` without choices | text field |
| `DefineEnum<T>` | dropdown of the enum names |

Rules:

- **Define in `Init`** (or `OnEnable`). The saved value is already applied when `Define` returns, so `Value` is right from the first read. Keys are per mod; use whatever names you like.
- **Values live in one file per mod**: `<persistentDataPath>/ModConfigs/<your mod id>.json`, a readable list of key and value pairs. It survives Workshop updates and is shared by all save slots (per-run data belongs in [mod data](#saving-mod-data)). Players can edit or delete it; a missing key takes the default, a number outside its range is clamped, an unreadable value falls back to the default with a warning, and keys your mod no longer defines are kept.
- **Changes arrive through `OnChanged`**, fired when the player presses Apply in the panel (once per entry that actually changed), when your code calls `entry.Set(value)`, or on `config.ResetToDefaults()`. Never on load. `ModHook.OnModConfigApplied(modId)` fires once per Apply for mods that prefer a single refresh.
- **`requiresRestart: true`** marks a value you only read at startup; the panel tells the player to restart after applying it.
- **Labels and tooltips are functions**, resolved when the panel is built, so `() => ModHelper.GetLocalized(...)` follows the language. A tooltip adds the info icon next to the label. The section string is shown as the header as given.
- The panel has **Reset to Defaults** (puts the defaults into the controls; nothing changes until Apply) and **Apply**. It is reachable from the Mods menu in the main menu; there is no in-game entry point yet.
- Only an **active** mod runs `Init`, so the gear button is disabled for inactive mods.

---

## Game Versions

`<GameVersions>` in your manifest says which game versions your mod was made for. In the Mods menu each entry is coloured in the detail pane (green when it covers the running game, red when it does not), and the row gets a warning, "Not made for game version 1.0.0.14", when none of them does. That is all it does: a mod is never kept from loading because of its versions.

The game's version is four numbers, `major.minor.patch.revision`, read straight off the store label: `100-Rev14` is `1.0.0.14`. `mod-scan <id>` prints each of your entries with its verdict against the running version, and `ModHelper.GetGameVersion()` returns it.

| Entry | Covers |
|---|---|
| `1.0.0.14` | that revision only |
| `1.0.0` or `1.0.0.*` | every revision of 1.0.0 |
| `1.0`, `1`, `1.*` | everything under that prefix |
| `1.0.0.5 - 1.0.1` | a closed range: from 1.0.0.5 through the last revision of 1.0.1 |

```xml
<GameVersions>
  <Version>1.0.0</Version>
</GameVersions>
```

Rules:

- **Write `1.0.0` unless you have a reason not to.** Revisions are hotfixes and can come days apart; the first three numbers change with the larger updates. An entry pinned to one revision turns red at the next hotfix.
- **Several entries are fine**, and one that covers the game is enough. When you have tested on a new version, add it next to the old one.
- **Open-ended ranges are not accepted.** `*`, `1.0 - *` and `1.0+` are shown red, like a version that does not match. A mod cannot know that it works on versions that do not exist yet, and a field everybody fills with "anything" tells the player nothing.
- **Entries from before 1.0** (`0.46`, `0.46D`) are shown without a colour and never warn. Until 100-Rev14 the game reported `0.46D` whatever its real version was, so those entries say nothing either way. Replace them the next time you update.
- **No `<GameVersions>` at all** shows "-" and no warning.
- **In code**: `ModHelper.GetGameVersion()` returns the dotted version, `ModHelper.IsGameVersionAtLeast("1.0.1")` lets you branch on a newer game instead of probing for a class, and `ModHelper.GameVersionMatches("1.0.0.5 - 1.0.1")` is the test the menu makes. `Application.version` returns the same dotted version.

---

## Version Builds

A mod can ship two builds in one upload: the one for the game version players are on, and one for a newer game version, such as a beta branch. Each player gets the build made for their game from the same Workshop item, and when the newer version becomes the default one, players move to the new build without you uploading anything.

Use it when your mod has to change for an update that is still in beta. Without it you choose between updating early, which breaks the mod for everyone on the current version, and updating on release day, when every mod that depends on yours has to catch up at once.

### Declaring a build

```xml
<Assemblies>
  <Assembly>MyMod.dll</Assembly>             <!-- the build for the current game -->
</Assemblies>
<VersionBuilds>
  <Build>
    <MinGameVersion>1.0.2</MinGameVersion>   <!-- the first game version this build is for -->
    <Folder>1.0.2</Folder>                   <!-- a folder inside your mod, named as you like -->
    <Assemblies>
      <Assembly>MyMod.dll</Assembly>         <!-- relative to that folder -->
    </Assemblies>
  </Build>
</VersionBuilds>
```

```
MyMod/
├── manifest.xml
├── MyMod.dll          built against the current game
├── Textures/          shared by both builds
└── 1.0.2/
    ├── MyMod.dll      built against the newer game
    └── LootTables/    read only while this build is in use
```

- The game uses the build with the highest `<MinGameVersion>` it has reached. A game older than every build uses `<Assemblies>` and the mod folder, as it always did.
- `<MinGameVersion>` is a plain version of up to four numbers (`1.0.2`, `1.0.1.4`), without wildcard or range. A beta often differs from the default branch only by its revision, so the fourth number counts: `1.0.1.4` starts at 101-Rev4.
- A mod can have several builds. Each needs a folder of its own, and the DLLs of `<Assemblies>` stay outside those folders.
- Both builds can keep the same DLL name. Only one of them is ever loaded, under the same mod `<ID>` and with the same settings and saved data.
- A build without `<Assemblies>` keeps the mod's DLLs and only brings its data files.
- A build with DLLs of its own needs its class that implements `IMod`, as `<Assemblies>` does. The game checks every build when it reads the manifest, so a build with a wrong DLL list is reported on the day you make it and not on the day the game reaches it.
- In a mod with builds, every DLL inside a build's folder, or next to a listed DLL, has to be listed.
- `<ModVersion>`, `<Capabilities>`, `<Prerequisites>` and `<GameVersions>` are shared. Declare every capability that either build uses, and list both game versions in `<GameVersions>`.

### Data files of a build

The folder of the build in use is read like a second mod folder, after the mod's own: `Textures` (with `Items` and `Paper`), `Sounds`, `Localization`, `LootTables`, `Books` and `GunMods`.

- A file in the build's folder is added to the shared ones.
- A file that has the same name as a shared file replaces it: the shared file is not read at all. That is how a build changes a loot file or a book instead of adding to it. The extension may differ as long as the game reads both, so `pistol.jpg` replaces `pistol.png` and `shot.ogg` replaces `shot.wav`, while a `guns.txt` note leaves `guns.json` alone.
- Localization is the exception and merges line by line. The build's `en.csv` adds its keys to the shared `en.csv` and replaces the keys both have.
- Something only one build uses but that harms nobody, such as a sprite, can simply stay in the shared folders.
- The Gun Mod Editor only writes into the mod's own `GunMods` folder, and the Paper Editor creates new books in the mod's own `Books` folder. Move a file into a build's folder by hand. While the build in use ships its own `GunMods/placements.json`, the Gun Mod Editor does not offer the mod at all, because the file it would write is not the one that loads.

### The scanner and the player

- The scanner judges the build that runs, on the game it runs on. `mod-scan <id>` lists your builds and says which one it scanned, so run it once on each game version before you publish.
- The DLLs of the other builds must be .NET assemblies listed in their `<Build>`. They are part of the mod's fingerprint, and nothing loads them while their build is not in use. What their code calls is judged when their build runs, but what the file carries is checked right away: an embedded executable, an opaque data blob or a bundled copy of Harmony is refused in any build.
- A player approves the mod once. The first time their game moves to another build, that build is scanned: when it uses nothing they did not approve it loads without a question, and when it uses a new capability the mod waits for "Review and enable", as it does after one of your updates.
- The Mods menu shows which build is in use.

### Before you rely on it

- Version builds exist from game version 1.0.1.3 on. An older game refuses to activate a mod that carries a second build, and turns off an active mod that gains one, because it sees a DLL its manifest does not explain. Publish a mod with builds only once that update is on the default branch.
- When the newer version has been the default one for a while, drop the old build: move the new files into the mod folder, list the DLL under `<Assemblies>` and remove `<VersionBuilds>`.

---

## Capabilities and the Scanner

A mod DLL runs with the same rights as the game, so the game cannot make a mod safe. What it does instead is make the player's **Activate** click an informed decision and remember exactly what was approved. When a player activates your mod, the game reads your DLLs (without loading them) and checks, in this order, before it writes the approval:

1. that every DLL in your folder is listed in `<Assemblies>` (an unlisted one would be loaded by the runtime without a scan);
2. the developers' remote block list and emergency pause (a mod found to be malicious is refused on every player's machine within hours, no game update needed);
3. that every listed DLL exists and none carries the name of a game or framework assembly (`0Harmony`, `Assembly-CSharp`, `UnityEngine.*`, `Steamworks.NET`, `mscorlib`, ...);
4. that the code contains none of the [hard refusals](#hard-refusals) below;
5. that everything your code reaches is covered by the `<Capabilities>` element of your manifest.

The approval records the hashes of your manifest and listed DLLs. From then on the mod loads at every start as long as the files still match, or changed without gaining a capability. When a game update tightens the scanner's rules, approved mods are scanned again once at the next start, even with unchanged files.

The other files in your folder are checked too: executables and scripts (`.exe`, `.bat`, `.ps1`, `.js`, `.lnk`, a DLL that is not listed, ...) under any name, and files of an unknown format that look encrypted or compressed. Images, sounds (including FLAC), video (MP4, WebM), text of any kind, fonts, PDB debug symbols and Unity asset bundles are fine, and there is no size limit (a folder of more than 50,000 files is refused, so the check cannot take minutes). In a local mod folder, folders whose name starts with a dot (`.git`, `.vs`, `.idea`) are skipped, so keeping a repository in your working copy is fine; a Workshop item is checked whole, so do not upload them. Leave zip archives, installers and source art files (`.psd`, `.aseprite`) out of the published folder.

### Declaring capabilities

`<Capabilities>` is required and, for most mods, empty: `<Capabilities />`. Items, machines, hooks, Harmony patches on game code, configuration, mod data, sprites, sounds, localization, loot files, books, custom UI: none of it needs a capability. Declare one only when your code uses what the table lists.

| Capability | What triggers it | Capability-free alternative |
|---|---|---|
| `files` | `System.IO.File`, `FileStream`, `Directory`, `FileInfo`, `DirectoryInfo` (as calls, as `typeof(...)` tokens and as generic arguments: `Activator.CreateInstance(typeof(FileStream), ...)` counts), `StreamReader` / `StreamWriter` opened on a path, `XDocument` / `XmlDocument` / `XmlReader` / `XmlWriter` given a path, `new XmlTextReader(url)`, `new XPathDocument(uri)` and `new XmlTextWriter(path, encoding)`, `XStreamingElement.Save(path)`, `XmlSchemaSet.Add(namespace, uri)`, `ReadXml` / `WriteXml` / `ReadXmlSchema` / `WriteXmlSchema` of `DataSet` and `DataTable` given a path, `XmlUrlResolver`, `XmlSecureResolver`, `XslCompiledTransform` and `XslTransform` (they open a URL as well as a file), `System.Drawing.Image` / `Bitmap` / `Icon`, `ZipFile`, memory-mapped files, the Windows `Registry`, `ScreenCapture`, `AssetBundle.LoadFromFile` / `LoadFromFileAsync` / `RecompressAssetBundleAsync` (the rest of `AssetBundle`, including `LoadFromMemory` and `LoadAsset`, is free), `UnityEngine.Windows.File`; Easy Save: `ES3File`, `ES3Writer`, `ES3Reader`, `ES3Directory`, `ES3` methods that take a path or two strings (key and file), `new ES3Settings(path)` and `settings.path =` (keyed `ES3.Save(key, value)` is free) | `ModHelper.GetConfig` for settings, `SetModData` for run data, `ReadModFile*` and `*ModDataFile*` for files, `LoadModAssetBundle` for an asset bundle in your folder (see below) |
| `network` | `System.Net.*` (`HttpClient`, `WebClient`, sockets; not `WebUtility` or `IPAddress`), `UnityWebRequest`, `WWW`, `Ping`, Steam HTTP and networking APIs, the database clients of `System.Data` (`SqlClient`, `Odbc`, `OleDb`, and `DbConnection` / `DbCommand` / `DbDataAdapter` / `DbProviderFactory` with their interfaces; `DataTable`, `DataSet` and the data readers are free, apart from their XML file methods, which are `files`), `UnityEngine.Networking.NetworkTransport` and `Match`, setting `VideoPlayer.url` from a later update (`mod-scan` lists it already; `ModHelper.SetModVideoFile` and `VideoPlayer.clip` are free), and in Addressables what loads from an address you choose: `LoadContentCatalogAsync`, `InternalIdTransformFunc`, `WebRequestOverride`, `AddResourceLocator`, `ResourceLocationBase`, `TextDataProvider`, `JsonAssetProvider`, `AssetBundleProvider`, and a class of your own implementing `IResourceLocation`, `IResourceLocator` or `IResourceProvider` (loading the game's assets by key is free) | none, declare it |
| `process` | `Application.OpenURL` with a literal `http://` or `https://` address (a link to your mod's page or documentation). Starting programs is never allowed, see below | `SteamFriends.ActivateGameOverlayToWebPage` under `steam` opens the link in the overlay instead |
| `steam` | Any Steamworks.NET API call through the player's Steam session: `SteamUserStats`, `SteamFriends`, `SteamUtils`, `SteamApps`, `SteamUser.GetSteamID`, Workshop queries on `SteamUGC`, `Callback<T>` / `CallResult<T>`. Structs and enums such as `CSteamID` or `PublishedFileId_t` are free. Workshop writes, account tokens and chat are never allowed (see below) | `ModWorkshop` and the Mods menu for what the game already does with the Workshop; none otherwise, declare it |
| `steam-auth` | `ModHelper.RequestSteamAuthTicket` and `CancelSteamAuthTicket`: a Steam auth session ticket the game issues for a server of your own, so it can confirm with Steam who the player is and that they own the game (see [Proving the player's Steam identity to your server](#proving-the-players-steam-identity-to-your-server)). Not part of `steam`, and `steam` is not part of it | none, declare it |
| `window` | `ModHelper.SetWindowClientRect`, `SetWindowClientPosition` and `ReleaseWindow`: move and resize the game's own window in desktop pixels, for a span over a second monitor or a docked layout (see [Window and Monitors](#window-and-monitors)). Reading the monitors and the window rect is free | none, declare it |

Declaring more than you use is allowed; the player simply sees the longer list. Using more than you declare refuses the activation, with the list of what was found.

### Hard refusals

Some patterns refuse the activation whatever the manifest says, because no legitimate mod needs them:

- starting another program: `System.Diagnostics.Process` and `ProcessStartInfo` anywhere in your code, and `Application.OpenURL` with anything but a literal web address (a computed string, a file path, another scheme). The game also blocks `Process.Start` from mod code while it runs: a mod caught doing it is stopped, deactivated, and that version can no longer be activated on that computer. A patch on one of the game's own URL-opening methods (they are marked `[ModRestricted]`) is judged like calling `Application.OpenURL` with the rewritten argument. No capability prompt can make that safe, so the call is simply refused;
- an embedded resource that is an executable, or any resource that looks encrypted (high entropy and not a known image, sound, text or `.resources` format);
- string constants pointing at browser profiles, Steam login files, Discord data or crypto wallets;
- a string constant of 1024 or more base64 characters (a hidden payload);
- `Harmony.UnpatchAll()` with a literal `null` id, or any `Unpatch*` call with the id `"*"` (they remove every mod's patches, the game's own fixes included). Note that `harmony.Unpatch(original, HarmonyPatchType.All)` uses `"*"` by default: pass your own id, `harmony.Unpatch(original, HarmonyPatchType.All, harmony.Id)`. An id starting with `dse.` (the game's own patches) is refused as well;
- Harmony patches or reflection aimed at the game's mod loader or trust code: `ModLoader`, `ModTrust`, `ModTrustRecord`, `ModFingerprint`, `ModTrustList`, `ModScanner`, `ModCapability`, `ModSecurityDebug`, `ModSteamRules`, `ModSteamGuard`, `ModSteamAuth`, `ModWorkshop`, `SteamManager`, `PaperBookRegistry`, `ModReflect`, `ModWindowControl`, `GunModPlacements`, `ModUIManager`, `ModEnablePromptUI`, `ModWarningUI` (the Mods menu and the dialogs that ask the player; a prefix, postfix or finalizer on `ModUIManager.ShowMod`, written `[HarmonyPatch(typeof(ModUIManager), "ShowMod")]`, is allowed), or at the Steamworks types `SteamUGC`, `SteamRemoteStorage`, `SteamUser`, `SteamFriends`, `SteamMatchmaking`, `SteamAPI`, `SteamClient`, `SteamGameServer*` and the bindings behind them;
- a call to, or a field access on, a member of one of those types that is not public (only a DLL built against a publicized copy of the game holds one), and a class that derives from one of them;
- `ES3` writes on the keys that hold the player's approvals and mod order (`modTrustStore`, `modTrust`, `modTrustMac`, `modOrder`, `workshopOwners`, the disclaimer key); reading them is fine;
- calling the trust layer's own writes: `ModLoader.SetModEnabled`, `ReorderMods`, `ForgetMod`, `ApproveAndEnable`, `SetDeveloperMode`, `ModTrust.Approve`, `Refresh`, `Revoke`, `MarkStopped`, `SetDeveloperMode`, `StoreFolderHash`, `ModTrustList.LoadUnsigned`, `TryFetchBlocking`, `ModWorkshop.Unsubscribe`. Those belong to the player's clicks and the game; the game also refuses them at run time when a mod is on the call stack. Reading the loader (`ModLoader.Mods`, `IsModEnabled`, `ModTrust.Get`, `ModTrustList.Check`) is free, and `ModLoader.Mods` is a copy: adding or removing entries changes nothing;
- every `reflection-external`, `native`, `dynamic-code` and `threads` finding. Until the December 10, 2026 update these were capabilities a manifest could declare; what the scanner cannot see through, or cannot stop, is no longer something a player can approve, and a manifest that still declares one is refused too. [The table below](#the-four-retired-capabilities) lists what counts and what to use instead. That includes naming code in data and running it: COM activation (`Type.GetTypeFromProgID`, `GetTypeFromCLSID`, `Marshal.GetActiveObject`, `BindToMoniker`: a `WScript.Shell` starts programs without `Process` ever appearing in your code, counted as `reflection-external`) and Newtonsoft's `TypeNameHandling` set to anything but `None`, in settings or in a `[JsonProperty]` / `[JsonObject]` attribute (the deserialiser then instantiates whatever type the JSON names, counted as `dynamic-code`);
- publishing or changing Steam Workshop items or Steam Cloud files from the game: every `SteamUGC` method that creates, updates, deletes, subscribes, downloads or unsubscribes an item (`CreateItem`, `StartItemUpdate`, `SetItem*`, `SubmitItemUpdate`, ...), and every `SteamRemoteStorage` write. Mods are published by their authors with steamcmd, never by the game on a player's account;
- account access: `SteamUser` authentication and encrypted app tickets, store sign-in URLs and voice, `SteamFriends` and `SteamMatchmaking` chat messages and invites, `SteamAPI` (except `IsSteamRunning`), `SteamClient`, the game server APIs, a `DllImport` into a Steam library, and string constants naming Steam's native library files (`steam_api64.dll`) or their exported functions. The game also blocks these calls while it runs: a mod caught making one is stopped, deactivated, and that version can no longer be activated on that computer. The one exception is the auth session ticket the game issues itself for your own server through `ModHelper.RequestSteamAuthTicket`, under the `steam-auth` capability (see [below](#proving-the-players-steam-identity-to-your-server));
- shipping your own `0Harmony`, MonoMod or Cecil, or any DLL named like a game assembly (including libraries the game already ships, such as `Newtonsoft.Json`). Reference the game's copies instead;
- a DLL in your folder that `<Assemblies>` does not list, or a listed DLL that references an assembly which is neither the game's, nor listed, nor a listed assembly of an installed mod named in your `<Prerequisites>`. The runtime would load such a file from your folder without the scan, so the whole mod is refused until the manifest lists it;
- a DLL the scanner cannot read: a method body or a `[HarmonyPatch]` attribute it cannot decode refuses the mod rather than being skipped;
- the tool libraries the game ships for its own use, which do on the caller's behalf what the rules above refuse or charge for: any call into the developer console's assemblies (`QFSW.QC*`: `InvokeCommand` runs a string, and its stock commands call any method by name, so it counts as `reflection-external`), except showing the console and writing to it (`QuantumConsole.Instance`, `Activate`, `Deactivate`, `Toggle`, `LogToConsole`, `ClearConsole`); declaring your own commands with `[Command]` stays free, and the game also refuses, while it runs, a console command started from mod code (the mod is stopped, as for `Process.Start`). And three file helpers, counted as `files`: every call into `DseCecil` (it reads and writes assembly files), `CsvExport.ExportToFile`, and `JsonUtils` of `StarphaseTools.Core`;
- game methods marked `[ModRestricted]`, which do on the caller's behalf what the rules above refuse or charge for, whether you call them or patch them (a prefix that rewrites the path argument of a save method is the same act as calling it): every method of `SaveFiles` (the player's save folder: counted as `files`), `PaperEditorFiles.OpenFolder` / `OpenFile` and `ModUIManager.OpenModFolder` (a folder or file opened with the shell: refused like `Process`). The mark names the rule; `mod-scan` shows the reason. The list grows as such helpers are added to the game.

Third-party libraries you bundle are scanned like your own code and must be listed. Many of them use reflection, `Reflection.Emit` or pointers internally, which refuses the mod; prefer libraries the game already ships (they are not scanned). Embedded resources that are images, sounds, JSON, XML or `.resources` files are fine.

#### The four retired capabilities

`reflection-external`, `native`, `dynamic-code` and `threads` were capabilities until the December 10, 2026 update. They can no longer be declared: each finding refuses the mod.

| Refused | What triggers it | What to use instead |
|---|---|---|
| `reflection-external` | `Type.GetType`, `GetMethod` / `GetField` / `GetProperty` / `InvokeMember`, `Assembly.GetType` / `GetTypes`, `AccessTools` or `Traverse` with a **computed** name or type (`someObject.GetType()`, a string built at runtime), or with a literal type under `System.`, `UnityEngine.`, `HarmonyLib.`, `Steamworks.`, `ES3` whose member name is not a literal either (the UI namespaces `UnityEngine.UI`, `TMPro` and `UnityEngine.EventSystems` are free; a literal type with a literal member, `typeof(List<GameItem>).GetConstructor(...)` or `AccessTools.Method(typeof(string), "Concat")`, is judged like a direct call to that member: free unless the member is one the rules refuse or charge for, so transpilers can fetch the BCL members they need; `System.Type`, `System.Reflection.*` and Harmony's own helpers stay reflection-external); the C# `dynamic` keyword (it compiles to the runtime binder). The scanner cannot read what such code reaches | `typeof(GameItem)` or a literal game type name is free; for everything else see [Reflection](#reflection) (`ModReflect`) and [Depending on another mod](#depending-on-another-mod) |
| `native` | `DllImport`, `unsafe` code and pointers, `calli`, `Marshal`, `UnsafeUtility`. A native call can do anything without a name the scanner can check | none: a game mod does not need native code. If a game feature is only reachable natively, ask for a `ModHelper` entry point (the window and monitor calls a second-screen mod needs already have one, see [Window and Monitors](#window-and-monitors)) |
| `dynamic-code` | `Assembly.Load*`, `AppDomain.Load`, `Reflection.Emit`, `Activator.CreateInstanceFrom`, `Activator.CreateInstance(assemblyName, ...)`, compiling expression trees (`Expression.Compile()`), `BinaryFormatter` and the other `Formatters` deserialisers, `CSharpCodeProvider`, the MEF catalogs of `System.ComponentModel.Composition.Hosting`. Not counted: the `OpCode` / `OpCodes`, `Label`, `LocalBuilder` and `ILGenerator` a Harmony transpiler handles (they generate nothing without a `DynamicMethod` or `TypeBuilder`), so ordinary transpilers need no capability. Code that arrives at runtime is code the scanner never saw | compiled expression trees for speed: `ModReflect.Method<TDelegate>` (a bound delegate, looked up once); `Newtonsoft.Json` and `JsonUtility` without `TypeNameHandling` were always free; a scripting or plugin framework cannot ship on the Workshop |
| `threads` | Code that would keep running after the game switches your mod off: `new Thread` / `Thread.Start`, `ThreadPool.QueueUserWorkItem`, `System.Threading.Timer`, `System.Timers.Timer`, `Task.Run`, `new Task`, `Task.Start`, `Task.Delay`, `ContinueWith`, `Task.Factory.StartNew`, `Parallel.*`, and `StartCoroutine` / `Invoke` / `InvokeRepeating` on a MonoBehaviour that is not your own (`this` inside your component is fine). A blocked mod must stop within the frame, and nothing can stop a thread it started | `ModHelper.StartCoroutine`, `Delay` and `RunInBackground`, which the loader cancels when it stops the mod (see [Background work](#background-work)) |

Only the game's own types (`Assembly-CSharp`), your own, your prerequisites', the UI namespaces above and two presentation libraries the game ships are free for reflection and for patches: Febucci Text Animator (`Febucci.*`, the typewriter and text effects, which a translation mod may need to hook) and DOTween (`DG.Tweening.*`, `DG.DemiLib.*`). The other libraries in the game's `Managed` folder (`Newtonsoft.Json`, the developer console `QFSW.QC`, `RNGNeeds`, ...) are not the game's own code: calling their public API is as free as ever, but a patch on one of them, or reflection that names no member, counts as `reflection-external` like a patch on a system type. The scanner follows the IL back to the instruction that produced the type or the name, through a local assigned once (`Type t = typeof(X); t.GetMethod(...)`) and through the stack copies the compiler makes; when it cannot tell (the value came through a method call, a parameter, a `PropertyType`, a local assigned in several places, a branch), it counts as computed, so prefer `AccessTools.Method(typeof(PlayerStore), "ModCash")` over `AccessTools.Method("PlayerStore:ModCash")` built from strings, and `typeof(X)` over `someObject.GetType()`. `typeof(GameType).Assembly.GetType("OtherGameType")` followed by a lookup on the result is read through the literal and is free, like `Type.GetType("literal")`; a `Type` from a `PropertyType`, a parameter or a local assigned in several places is not, and `ModReflect` is the way to use it. `AccessTools.TypeByName("Name")` with a bare name is free only when the game or your mod has a type of that name (Harmony finds `System` types by bare name too, so an unknown bare name is treated as computed); use the namespaced name for anything else. When the type really is only known at runtime, use [`ModReflect`](#reflection): the game does the lookup and checks the target for you.

### Checking before you publish

Open the console (F8) and run `mod-scan <your_mod_id>` (any listed mod, active or not) or `mod-scan <path to a folder>`. It prints the manifest's author, how each `<GameVersions>` entry stands against the running game (`game versions`, see [Game Versions](#game-versions)), the listed assemblies, DLLs in the folder that are not listed, how many methods were scanned, the capabilities your manifest declares (`declared`), the capabilities the scanner detected (`detected`), an `announced, counted by a later update` list of what only starts to count with a later update (nothing in it refuses or charges anything today), each finding as `capability: Type.Method -> what it referenced`, any hard flag, an `ERROR:` line when a DLL could not be read, and a `fingerprint:` line, the hash of this exact version that approvals and the developers' lists refer to, followed by the hash of each listed DLL. Fix the manifest until `declared` covers `detected` and there are no hard flags. If a finding surprises you, the method name tells you where to look; most `reflection-external` findings go away by switching to `typeof(...)`.

Two more commands help while testing as a player would: `mod-trust` lists the approvals recorded on this computer (hashes, capabilities, developer mode, and for Workshop mods the item and publisher ids) and the trust state of every mod this session; `mod-trust-list` shows the state of the developers' remote list. The F8 console is Quantum Console: `user-commands` lists the game's own commands (`loot-list`, `mod-scan`, ...) and `all-commands` everything, including the engine-level ones.

**Before a release**, run through this once: `mod-scan` clean, `<Capabilities>` not larger than it needs to be, every DLL listed in `<Assemblies>`, no bundled library the game already ships, `<ModVersion>` bumped. A player's approval records the hashes of your files: an update that adds no capability keeps loading, an update that adds one waits for every player to review it, so decide your capabilities before the first release rather than after.

### What players see

- **Activating** a mod with an empty `<Capabilities>` just works. A mod with declared capabilities shows the player a confirmation listing them in plain words ("Access the internet", "Open web links in your browser", ...) and warning that such a mod can do anything they can; a version the developers have put on their verified list skips that prompt. A refused mod shows why.
- The detail pane shows your capabilities and the approval state: approved on this date, updated without new capabilities, verified by the developers, or why it was not loaded.
- **Updating**: identical files load. Changed files that gain no capability load, and the pane notes the update. Changed files that gain a capability, or a new version that fails the scan, do not load; the row shows a warning and the pane offers **Review and enable**, which runs the activation checks again. Plan your capabilities before the first release: adding one later interrupts every player. The approval covers every file in the folder, not only the DLLs: an update that only swaps data files or textures is checked again too (the folder scan, nothing else), so a payload cannot arrive next to an approved DLL.
- **Deactivating** withdraws the approval; the next activation goes through the checks again.
- A mod on the remote **block list** cannot be activated, and on the machines where it is active it is stopped at once and switched off for the next start, with the reason shown. Stopping means: its Harmony patches are removed, its hook subscriptions dropped, the MonoBehaviours of its own types destroyed, its `ModHelper` coroutines and background work cancelled, what it exposed to other mods forgotten. Only game delegates the mod assigned by hand (an item's `onActivateSlotItemFunc`) still point at its code. In an emergency the developers can pause all mod loading until a fix ships; the Mods menu says so and the pane reads "Not loaded: mod loading is paused by the developers".
- The first time the Mods menu opens, the game still tells the player that mods can contain code.

### Developer mode

While you work on a local mod (in `Mods/`), every rebuild changes the hashes. Once the mod has been activated once, the detail pane shows a **Developer mode** button for local mods: turn it on and every rebuild of that folder loads at start without a new approval, even when the new build uses capabilities you have not declared yet (the console only warns when the scan refused it outright). Two things it does not cover: a DLL in the folder that `<Assemblies>` does not list still stops the mod, and the next **Activate** or **Review and enable** still applies the full rules, so run `mod-scan` before you publish. It is per mod, per computer, and off by default. Workshop copies never have it, and a local folder taking over the id of a subscribed item has to be approved once as a local mod before the button appears.

### Reading and writing files without the capability

`ModHelper` has helpers that stay inside two folders, so a mod using only them has nothing to declare:

```csharp
// Read-only: your mod folder (Mods/<folder> or the Workshop item). Relative paths only.
string notes = ModHelper.ReadModFileText("my_mod_id", "Data/notes.txt");      // null when missing
byte[] blob  = ModHelper.ReadModFileBytes("my_mod_id", "Data/table.bin");
bool has     = ModHelper.ModFileExists("my_mod_id", "Data/notes.txt");
AssetBundle bundle = ModHelper.LoadModAssetBundle("my_mod_id", "Bundles/props"); // null when missing

// Read and write: a folder of your own in the save location (persistentDataPath/ModData/my_mod_id/).
ModHelper.WriteModDataFileText("my_mod_id", "cache/prices.json", json);
string cached = ModHelper.ReadModDataFileText("my_mod_id", "cache/prices.json");
ModHelper.DeleteModDataFile("my_mod_id", "cache/prices.json");
List<string> files = ModHelper.ListModDataFiles("my_mod_id");
string folder = ModHelper.GetModDataFolder("my_mod_id");                      // the folder itself, if you need to show it
```

A path that is absolute, empty or escapes the folder (`../`) throws `ArgumentException`. Do not write into your mod folder: Steam overwrites Workshop folders on every update.

`LoadModAssetBundle` replaces `AssetBundle.LoadFromFile`, which counts as the `files` capability. Unity returns null for a bundle that is already loaded, so keep the one you got and call `bundle.Unload(...)` when you are done with it.

`ModHelper.SetModVideoFile(player, "my_mod_id", "Videos/intro.mp4")` replaces setting `VideoPlayer.url` yourself, which a later update counts as `network`. It returns false when the file does not exist.

Another mod's data folder is read-only: pass its id to `ReadModDataFileText` / `Bytes`, `ModDataFileExists` or `ListModDataFiles` to read what it shares, but `WriteModDataFileText` / `Bytes` and `DeleteModDataFile` throw `UnauthorizedAccessException` when the id names another installed mod's folder. Your own id in any spelling that lands on your folder (`"coolmod"` for `CoolMod`), and ids no installed mod uses, can be written. The folder name turns dots into underscores and ignores case, so when two installed mods' ids land on the same folder (`my.mod` and `my_mod`), only the id spelled exactly like the folder name may write there.

For values tied to a run, `SetModData` is still the right tool (see [Saving Mod Data](#saving-mod-data)); for settings, [Mod Configuration](#mod-configuration).

### Proving the player's Steam identity to your server

A mod with an online service of its own (a multiplayer server, a leaderboard) may need to know that the player connecting is a real Steam user who owns the game: pirated and emulated clients cannot produce a ticket Steam accepts. Calling `SteamUser.GetAuthSessionTicket` yourself is refused (account access, see above). Instead the game issues the ticket for you, under the `steam-auth` capability, which the player sees as "Prove that you own the game to this mod's online service". It is not part of `steam`, and `steam` is not part of it; a mod that only talks to its own server declares `steam-auth` and `network`.

```csharp
// Manifest: <Capability>steam-auth</Capability> (plus network for the connection itself)
// The identity your server told you on connect: its Steam ID ("steamid:90071992547409920")
// or its public address ("ip:203.0.113.5:27015").
bool issued = ModHelper.RequestSteamAuthTicket("steamid:" + serverSteamId, ticket =>
{
    if (ticket == null) { /* Steam refused, or did not answer within 20 seconds (offline?) */ return; }
    SendToServer(ticket);   // raw bytes; the server passes them to BeginAuthSession
});
// When you disconnect, or before asking for a ticket for another server:
ModHelper.CancelSteamAuthTicket();
```

What to know:

- `RequestSteamAuthTicket` returns `false` and logs the reason when the capability is not declared, Steam is not running, the identity does not parse, or the call is not on the main thread. `true` means Steam is preparing the ticket; the callback runs later on the main thread with the ticket bytes, or with `null` when Steam refused or 20 seconds passed.
- The ticket is bound to the identity you pass, so send the one your server gave you: a ticket issued for another identity fails on the server. Two forms are accepted, `steamid:<64-bit id>` (the server's own Steam ID, which an anonymous game server learns when it logs on) and `ip:<address>:<port>`.
- One ticket per mod: asking again drops the previous one (its callback no longer runs, and the server receives a cancelled result for it), so request a ticket per connection, not per message. The game cancels it when the mod is stopped or the game quits.
- On your server, validate with `ISteamGameServer::BeginAuthSession` (a headless Steam game server running under the game's App ID; anonymous logon needs no key from anyone) and call `EndAuthSession` when the player leaves. `k_EAuthSessionResponseOK` means a real Steam client on an account that owns the game; `k_EAuthSessionResponseNoLicenseOrExpired` is a pirated copy or a lapsed free weekend; with Family Sharing the response's owner Steam ID differs from the player's. Later changes (the ticket cancelled, the account logged in elsewhere, a VAC ban) reach your server as further responses for the same session.
- Treat it as the only identity token you need: the ticket proves the Steam ID to your server, so do not accept a Steam ID the client merely claims.

---

## Steam Workshop

Players can get mods from the game's Steam Workshop page as well as from the `Mods/` folder. A Workshop item is simply a mod folder, exactly as described in [Mod Assets](#mod-assets), with `manifest.xml` at its root; the game loads it from Steam's install location with the same loader as local mods. Nothing in your code changes.

What players see:

- Subscribed items appear in the Mods menu with a Steam icon and start **inactive**. The player activates them like any other mod, and the game must restart for that to take effect. An item subscribed while the game is running shows up after the next start.
- The Mods menu shows the item's Workshop preview image (the `previewfile` you upload, see below). A `preview.png` in the item's folder is only used when Steam has no preview or is offline. Mods without any image show no banner at all.
- **Unsubscribe Selected** in the Mods menu removes a Workshop mod: its row disappears and it is deactivated right away, and Steam deletes its files. If it was running, it keeps running until the game restarts. The Steam button next to Activate opens the item's Workshop page (in the Steam overlay, or in the browser when the overlay is turned off).
- Items that were subscribed but not yet downloaded when the game started download in the background; the Mods menu shows how many are still downloading, and they appear after the next restart.
- If a local folder in `Mods/` has the same `<ID>` as a subscribed item, the local copy is used and the Workshop copy is ignored. That is how you test a new version of your own mod without unsubscribing. The first start with the local copy shows it as "Not loaded: changed since you approved it (it now comes from a different place than the approved copy)": use **Review and enable** once, after which the **Developer mode** button appears for it. The Mods menu notes it on the local mod, and that mod's Steam button and Unsubscribe act on the Workshop item (unsubscribing keeps the local copy).
- The first time the Mods menu opens, the game tells the player that mods can contain code. Keep that in mind: a mod that behaves badly hurts every modder's reputation.

Workshop is available on the main game.

### Publishing with steamcmd

The game has no upload button. Items are published with Valve's `steamcmd` tool, using a Steam account that owns the game:

1. Install [steamcmd](https://developer.valvesoftware.com/wiki/SteamCMD) and make sure your mod folder has `manifest.xml` at its root and, ideally, a `preview.png` under 1 MB.
2. Write an item description file, for example `my_mod.vdf`:

```
"workshopitem"
{
    "appid"            "4348910"
    "publishedfileid"  "0"
    "contentfolder"    "C:\\Games\\ProbablyStolen\\Mods\\MyMod"
    "previewfile"      "C:\\Games\\ProbablyStolen\\Mods\\MyMod\\preview.png"
    "visibility"       "0"
    "title"            "My Mod"
    "description"      "What the mod does."
    "changenote"       "First release"
}
```

`publishedfileid` `0` creates a new item. `visibility` is `0` public, `1` friends only, `2` hidden (use hidden for a first test).

3. Run:

```
steamcmd +login <your_steam_account> +workshop_build_item "C:\path\to\my_mod.vdf" +quit
```

steamcmd prints the new item's id and writes it back into the `.vdf`. Keep that file: running the same command again with the id filled in **updates** the existing item, and subscribers receive the new version automatically. The first upload also requires accepting the Workshop legal agreement once, on the Steam website.

Tips: the manifest's `<GameVersions>` are what the Mods menu uses to colour compatibility, so keep them current when you update (see [Game Versions](#game-versions)); list other mods your mod needs in `<Prerequisites>`, and mention them in the Workshop description too, since Steam does not subscribe to them automatically.

---

## Harmony Patches

> ⚠️ **Prefer native hooks when they exist.** Harmony has measurable runtime overhead and is more sensitive to game updates than the native modding API. If a [hook point](#hook-points) covers what you need, use that instead. Reach for Harmony only when no hook exposes the moment you want to act on; that's exactly what it's for.

Harmony is a runtime patching library that lets you inject code before, after, or in place of any method in the game. The `0Harmony.dll` reference is already included in the `.csproj` from the [README.md](README.md) quick start.

### Patches are applied automatically

You do not need to call `Harmony.PatchAll()` yourself. The game scans each loaded mod assembly and applies every `[HarmonyPatch]` class it finds. Just declare your patch classes (see below) and they will be active as soon as the mod is enabled.

> ⚠️ **What the mod scanner thinks of patches.** Patching game code needs no declared capability. A patch target outside the game is judged like a reflection target: `[HarmonyPatch(typeof(System.IO.File), "WriteAllBytes")]`, `[HarmonyPatch("UnityEngine.Application", "OpenURL")]` or a target fetched with `AccessTools.Method(typeof(SomeSystemType), ...)` is `reflection-external`, which is refused; your own types, your prerequisites', the UI namespaces `UnityEngine.UI`, `TMPro`, `UnityEngine.EventSystems`, and the text animation and tween libraries the game ships (`Febucci.*`, `DG.Tweening.*`) are free; a patch on any other library in the game's `Managed` folder is `reflection-external` too. A transpiler is judged by what it names: `CodeInstruction.Call(typeof(X), "Y")`, `ldtoken`, `AccessTools` and `typeof(X).GetMethod` follow the same rules as everywhere else, so emitting a call to a system method is refused where that method is named, not at run time. At run time, code that executes inside a method your transpiler rewrote counts as your code: the game's tripwires and the `ModHelper` ownership checks attribute it to your mod, so a transpiled game method that starts a program stops your mod the same way a direct call would. Three things are refused outright when the player activates the mod: patches aimed at the loader or trust code (`ModLoader`, `ModTrust*`, `ModScanner` and the other types listed under [Hard refusals](#hard-refusals)), `Harmony.UnpatchAll()` called with a literal `null` id (it would remove every mod's patches), and shipping your own `0Harmony.dll`. Use the game's copy. The loader owns the `Harmony` instance that applied your patches (`ModLoader.Mods.Find(m => m.Manifest.ID == "my_mod_id").HarmonyInstance`, id `"mod.my_mod_id"`); if you create your own instance for patches applied by hand, unpatch with its own id, never with none. Reaching into Unity, .NET or Harmony internals through `AccessTools` or reflection, or building type and member names from strings at runtime, is `reflection-external`, which is refused; `typeof(GameType)` and literal game type names are free, and `ModReflect.Target(type, "Method")` gives you a patch target for a method whose name you only know at runtime. Details: [Capabilities and the Scanner](#capabilities-and-the-scanner) and [Reflection](#reflection).

### Postfix: run code after the original

A **Postfix** runs after the original method completes. Use it to observe results, or, when the method returns a value, to read or change it by adding a `ref` parameter named `__result`. (`GenerateClient` returns `void`, so the example below only observes.)

```csharp
[HarmonyPatch(typeof(StoreClientManager), nameof(StoreClientManager.GenerateClient))]
public static class PrintLog
{
    // Postfix runs AFTER the original method.
    static void Postfix()
    {
        Debug.Log("[TestMod] StoreClientManager.GenerateClient called.");
    }
}
```

### Prefix: run code before the original

A **Prefix** runs before the original method. Return `false` to skip the original entirely; return `true` (or `void`) to let it run normally.

```csharp
[HarmonyPatch(typeof(StoreClientManager), nameof(StoreClientManager.GenerateClient))]
public static class SkipClient
{
    static bool Prefix()
    {
        Debug.Log("[TestMod] Skipping client generation.");
        return false; // original method will NOT run
    }
}
```

### Finalizer: run code even when the original throws

A **Finalizer** runs after the original method, even if it throws an exception. Use it for cleanup, or to swallow or replace exceptions. Return `null` to swallow the exception; return an `Exception` instance to replace it.

```csharp
[HarmonyPatch(typeof(StoreClientManager), nameof(StoreClientManager.GenerateClient))]
public static class SwallowErrors
{
    static Exception Finalizer(Exception __exception)
    {
        if (__exception != null)
        {
            Debug.LogError($"[TestMod] GenerateClient threw: {__exception.Message}");
        }

        return null; // swallow the exception so the game keeps running
    }
}
```

### Transpiler: rewrite the original method's IL (advanced)

A **Transpiler** rewrites the original method's IL instructions before they run. This is the most powerful patch type, but also the most fragile; small game updates can break a transpiler that matches specific opcode patterns. Only use one when Prefix / Postfix / Finalizer can't express what you need.

```csharp
using System.Collections.Generic;
using HarmonyLib;

[HarmonyPatch(typeof(StoreClientManager), nameof(StoreClientManager.GenerateClient))]
public static class TweakClient
{
    static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
    {
        foreach (var instr in instructions)
        {
            // Inspect, replace, or insert IL here.
            // This pass-through returns the original IL unchanged.
            yield return instr;
        }
    }
}
```

See the [Harmony documentation](https://harmony.pardeike.net/) for the full reference, including injection parameter names (`__instance`, `__state`, `___privateField`, etc.).

---

## Reflection

Reflection on the game's types is free when the scanner can read the target: `typeof(PlayerStore).GetField("cash", ...)`, `AccessTools.Method(typeof(StoreClientManager), "GenerateClient")`, Harmony's `___privateField` injection, or a literal game type name. What the scanner cannot read, it cannot vouch for, so the rest is refused: a computed receiver (`someObject.GetType().GetField(...)`), a type or member name built at runtime, `Type.GetType` on anything under `System.`, `UnityEngine.` (the UI namespaces excepted), `HarmonyLib.`, `Steamworks.` or `ES3`, and the `dynamic` keyword. These are `reflection-external` findings, refused since the December 10, 2026 game update together with `native` and `dynamic-code`, the two other things the scanner cannot see through.

**`ModReflect`** is the replacement. You give it the object or the name, the game looks the member up and checks, at the moment of the call, that the member's declaring type is one your mod may reach:

- the game's own types, except the mod loader and trust types (`ModLoader`, `ModTrust*`, `ModScanner`, `ModSteam*`, `ModWorkshop`, `SteamManager`, `PaperBookRegistry`, `ModWindowControl`, `GunModPlacements`, `ModUIManager`, `ModEnablePromptUI`, `ModWarningUI`, `ModReflect` itself) and the Easy Save types;
- your own assemblies;
- the assemblies of the mods your manifest lists in `<Prerequisites>`, when they are running;
- the engine UI namespaces `UnityEngine.UI`, `TMPro` and `UnityEngine.EventSystems`, and the text animation and tween libraries the game ships (`Febucci.*`, `DG.Tweening.*`, `DG.DemiLib.*`).

The check follows base types: a private field that `MonoBehaviour` declares is out of reach even on a game subclass. Anything out of scope throws `ModReflectAccessException` (and logs one `[ModReflect]` warning per member), so does a member that does not exist, a read-only property on `Set`, or an ambiguous overload. Calls to `ModReflect` need no capability.

```csharp
// A private field of a game object, the object's exact type not known at compile time
int stock = ModReflect.Get<int>(machine, "stockCount");
ModReflect.Set(machine, "stockCount", stock + 1);

// A private method, the overload chosen by the argument types (pass Type[] when it is ambiguous)
ModReflect.Call(PlayerStore.Instance, "ModCash", 100, false);
object result = ModReflect.Call(client, "Evaluate", new[] { typeof(GameItem), typeof(bool) }, item, true);

// Static members, by type or by name
var client = ModReflect.Get<StoreClientInstance>(PlayerStore.Instance, "currentClientInstance");
bool inRun = ModReflect.GetStatic<bool>(typeof(PlayerStore), "HasInstance");
ModReflect.CallStatic("GeneralHelper", "SetItemOwned", item, true);

// A type named in your own config file (game, your mod, your prerequisites, the UI namespaces)
Type behaviour = ModReflect.FindType(config.behaviourTypeName);
object instance = ModReflect.New(behaviour, someArgument);

// A bound delegate for code that runs every frame (the lookup happens once)
var tick = ModReflect.Method<Action<float>>(machine, "Tick");
tick(Time.deltaTime);

// A Harmony target for a method you only know by name at runtime
MethodBase target = ModReflect.Target(typeof(StoreClientManager), "GenerateClient");
harmony.Patch(target, postfix: new HarmonyMethod(typeof(MyPatches), nameof(MyPatches.After)));
```

`Has(obj, "member")` tells you whether a field or property exists before you read it; `Types()` lists the game's types and `Types("other_mod")` a prerequisite's, for data-driven lookups. The generic overloads cast for you: `Get<T>` throws `ModReflectAccessException` when the value is not a `T`.

What `ModReflect` does not do: reach `System.*` or non-UI `UnityEngine.*` members (ask for a `ModHelper` entry point for the specific need), or reach another mod that is not a prerequisite (list it, or use the message channel below). The console command `mod-reflect` lists every lookup the game refused this session, with the reason.

## Depending on another mod

List the mods yours needs in `<Prerequisites>`. Three things follow from that:

- **You may reference their DLLs.** Add a `<Reference>` to the prerequisite's DLL in your `.csproj` and call its public API like any library. The scanner accepts the reference (it would otherwise be an `unlisted-reference` refusal), the loader loads prerequisites before the mods that name them, and your DLL's dependency resolves from the prerequisite's folder once that mod runs. Do not copy the prerequisite's DLL into your folder (an unlisted DLL refuses your mod, a listed copy is a second, unapproved version of their code).
- **`ModReflect` reaches their types.** `ModReflect.FindType`, `Types("their_id")`, `Get`, `Call` and the rest treat a running prerequisite's assemblies like your own.
- **The Mods menu shows the dependency** with a check or a cross, and the player sees a warning when a prerequisite is missing or inactive. A missing prerequisite is still a warning, not a refusal: a mod that only optionally integrates with another keeps loading, and a mod whose DLL actually needs the other's fails on its own with a load error naming the missing assembly.

For loose coupling, when a hard reference is more than you want, two channels in `ModHelper` need no reflection and no dependency on either side:

```csharp
// The providing mod exposes an object under a key (an interface its DLL defines, or a plain delegate)
ModHelper.Expose("provider_mod", "pricing", new PricingService());
ModHelper.Expose("provider_mod", "bonus", (Func<GameItem, int>)ComputeBonus);

// Another mod fetches it; null when the provider is not running or exposed nothing under the key
var bonus = ModHelper.Lookup<Func<GameItem, int>>("provider_mod", "bonus");
if (bonus != null) price += bonus(item);
bool present = ModHelper.IsModRunning("provider_mod");

// Fire-and-forget events on named channels: "senderId:channel"
ModHelper.OnMessage("listener_mod", "provider_mod:sold", (sender, payload) => OnSold((GameItem)payload));
ModHelper.SendMessage("provider_mod", "sold", item);   // only provider_mod may send on its own channels
ModHelper.OffMessage("listener_mod", "provider_mod:sold");   // stop listening (pass the handler to remove only that one)
```

A mod exposes only under its own id and sends only on its own channels (the mod on the call stack is checked, like the data folders); any mod may listen. `Lookup` has one rule: a service carries its provider's capabilities, so a mod gets a service only if its own manifest declares every capability the provider declares (a mod with no capabilities cannot borrow a file helper from a `files` mod; the refusal is logged once and `Lookup` returns null). A provider that wants to serve everyone exposes a service that needs no capability, or declares none itself. Handlers run inside their own try/catch like hook subscribers. When a mod is stopped by the loader, what it exposed and the handlers it registered are dropped, so a `Lookup` returns null from then on.

## Background work

When the developers block a mod, or pause all mods, the game stops it at once: patches, hooks, components, coroutines. A thread, timer or task the mod started itself cannot be stopped by anyone, which is why starting one is refused (`threads`). What you use instead runs on the game's behalf and ends with the mod:

```csharp
// A coroutine on the game's loader object; stopped when the mod is stopped. Each step runs in its own
// try/catch: an exception ends the coroutine and is logged with your mod's name.
Coroutine handle = ModHelper.StartCoroutine("my_mod", RefreshPrices());
ModHelper.StopCoroutine("my_mod", handle);
ModHelper.StopAllCoroutines("my_mod");

// A delayed action, unscaled seconds
ModHelper.Delay("my_mod", 2f, () => log.Log("two seconds later"));   // log: your ModLog from Init

// Work on the thread pool, then a callback on the main thread. The token is cancelled when the mod is
// stopped: check it in loops. The callback is dropped if the mod was stopped meanwhile.
ModHelper.RunInBackground("my_mod", token =>
{
    for (int i = 0; i < 1000 && !token.IsCancellationRequested; i++) Crunch(i);
}, onFinished: () => ApplyResults());

// From inside background work: hand something to the main thread
ModHelper.RunOnMainThread("my_mod", () => UpdateLabel());
```

Inside your own `MonoBehaviour` (a component you added to a game object), `this.StartCoroutine`, `Invoke` and `InvokeRepeating` stay free: the component is destroyed with the mod. The same calls on another object's MonoBehaviour (`ModLoader.Instance.StartCoroutine(...)`, a game manager) are `threads`, because that object outlives you. `async` methods are fine as long as they do not reach `Task.Run`, `Task.Delay` or `ContinueWith`; awaiting a `UnityWebRequest` under the `network` capability, for instance, needs none of them.

---

## Troubleshooting

Open the **F8 console** first: every mod logs its load result, asset counts, and how many Harmony methods it patched, all prefixed with `[ModLoader]` or your mod's name.

| Symptom | Likely cause |
|---|---|
| Mod doesn't appear in the mod menu | The manifest is missing or malformed and the loader skipped the folder: no `manifest.xml` in the mod's root, an empty or invalid `<ID>` (letters, digits, `_`, `-`, `.` only), no `<Assemblies>` or `<Capabilities>` element, an `<Assemblies>` with no `<Assembly>` child, an assembly path that is rooted, contains `..` or does not end in `.dll`, an unknown capability name (all logged as `[ModLoader] ...`), or a listed DLL that does not exist or no listed DLL with a class implementing `IMod` (logged as `[Your Mod Name] Error: ...`). The launch log names the exact problem. |
| Mod appears but nothing happens | The mod isn't enabled, or you didn't restart after enabling it. **Enabling, disabling, and reordering only take effect on the next launch.** |
| Mod is active but shows a warning icon and "Not loaded: ..." | The trust check kept it out this start. *Not yet approved on this computer*: select it and use **Review and enable**. *Changed since you approved it (reason)*: your files changed in a way that needs a fresh approval; the reason is one of "the new version asks for new capabilities", "the new version uses capabilities it does not declare", "the new version was refused by the mod scanner", "its folder contains DLLs the manifest does not list", "it now comes from a different place than the approved copy" or "it is a different Workshop item" (local copy versus subscription), or "its files could not be checked" (a DLL locked by your build or an antivirus). Fix what it says, then **Review and enable**. *Blocked by the developers*: the version is on the remote block list. *Mod loading is paused by the developers*: an emergency pause for everyone, nothing to do on your side. While developing a local mod, turn on **Developer mode** in the detail pane so rebuilds are trusted without this step. |
| Activation is refused: "uses capabilities its manifest does not declare" | Run `mod-scan <id>` in the F8 console: each finding names the method and the API it reaches. Either declare the capability in `<Capabilities>` or switch to a capability-free alternative (the table in [Declaring capabilities](#declaring-capabilities)). Most `reflection-external` findings disappear by using `typeof(GameType)` instead of a string, the rest by going through [`ModReflect`](#reflection). |
| My mod is refused for `reflection-external`, `native`, `dynamic-code` or `threads`, or it stopped loading with the December 10, 2026 update | These four are no longer capabilities: code that uses one refuses the mod, and so does a manifest that still declares one. `mod-scan` lists every site: replace computed receivers with `typeof(...)`, runtime names with [`ModReflect`](#reflection), reflection into another mod with a `<Prerequisites>` reference, compiled expression trees with `ModReflect.Method<TDelegate>`, patches on engine or system methods with patches on game code, threads, timers and tasks with [`ModHelper.StartCoroutine` / `RunInBackground`](#background-work), drop `DllImport` and `unsafe` code, then remove the capabilities from `<Capabilities>`. |
| Activation is refused: "declares capabilities mods can no longer use" | The game update that refuses `reflection-external`, `native`, `dynamic-code` and `threads` has landed and the manifest still declares one, or the code still uses one. Same fix as the row above. |
| `mod-scan` names a game method with "(... named by the caller)" or "(opens a ... with the shell)" | The method carries `[ModRestricted]`: it does on your behalf what the rules refuse or charge for. The finding counts as the rule it names (`files`, or a `process` refusal). Use the `ModData` helpers for files, and do not open folders or files with the shell. |
| `ModReflectAccessException: ... is out of reach` | The member's declaring type is outside your scope: an engine or system type (only `UnityEngine.UI`, `TMPro`, `UnityEngine.EventSystems` and the text animation and tween libraries `Febucci.*`, `DG.Tweening.*`, `DG.DemiLib.*` are reachable), a loader or Easy Save type, or another mod that is not in your `<Prerequisites>`. `mod-reflect` in the console lists the refusals with the reason. |
| Activation is refused: "refused by the mod scanner" or "DLLs in its folder that its manifest does not list" | A hard refusal: an unlisted DLL in the folder or a reference to an assembly that is neither the game's nor listed, an embedded executable or encrypted resource, suspicious string constants, `UnpatchAll()` without an id, a patch on the loader, or a bundled `0Harmony`. `mod-scan` names it. See [Hard refusals](#hard-refusals). |
| `[Your Mod Name] Error: ...` in the console, and a warning icon on your mod in the Mods menu | Your DLL failed to load (a library it references is missing, or it targets the wrong framework), a DLL carries the name of a game assembly, or `Init`, `OnEnable`, or a Harmony patch threw. The line names the exception and the full stack trace follows it. When a mod from the `Mods/` folder fails, the console opens on its own at launch (with `dev.txt` in place; Workshop mods only get the warning icon). The mod stays in the active list so you can deactivate it. |
| Code changes don't take effect | You copied an old DLL. Rebuild (`dotnet build -c Release`); a project made with `create-mod.bat` installs itself into `Mods\`, otherwise copy the fresh DLL from `bin/Release/netstandard2.1/` into the mod folder. Then check the Mods menu: a rebuild changes the hashes, so without **Developer mode** the mod may wait for **Review and enable**. |
| A library I bundle is refused or forces capabilities | Every DLL you ship must be listed in `<Assemblies>` and is scanned like your code. Libraries the game already ships (`0Harmony`, `Newtonsoft.Json`, Unity assemblies) must not be bundled at all; reference the game's copies. Other libraries that use `Reflection.Emit`, reflection by name or pointers internally refuse the mod: pick a library that does not, or ship the feature without it. |
| Item shows the "unknown" placeholder sprite | The `spriteKey` or mod ID passed to `SetSpriteAndShapeFromMod` doesn't match. The key is the **file name** (no extension, no folder); the ID is your manifest `<ID>`, **not** the folder name. Check the `item sprite(s) loaded` count in the console. |
| A sprite file is ignored entirely | It isn't *directly* inside `Textures/Items/` (subfolders aren't scanned), or it isn't a `.png`/`.jpg`. |
| `PlaySound` returns false / warning `Audio identifier ... was not found` | The mod ID or sound key doesn't match. The full identifier is `<manifest ID>:<file name without extension>`. Check the `sound(s) loaded` count in the console. Sounds also finish loading a few frames after startup ([wait for them](#knowing-when-your-assets-are-ready) if playing very early). |
| `GetLocalized` returns the key itself | No entry for that key in the current locale's CSV or in `en.csv`, or the file name doesn't match the game's locale code. Look for the one-time `[ModHelper]` warning and check the `localization entries loaded` count in the console. |
| The Mods menu shows "Not made for game version ..." on my mod, or an entry of `<GameVersions>` is red | No entry of your `<GameVersions>` covers the running game, or an entry is not a version the game understands (an open-ended range such as `1.0 - *`, or the store label `100-Rev14` instead of `1.0.0.14`). `mod-scan <id>` prints each entry with its verdict. Write `1.0.0` for every revision of 1.0.0. The mod still loads. See [Game Versions](#game-versions). |
| My mod has a `<VersionBuilds>` block and the wrong DLL loads, or a data file of the build is ignored | `mod-scan <id>` prints every build and marks the one in use. The game takes the build with the highest `<MinGameVersion>` it has reached, so check the number against the game's version (`101-Rev4` is `1.0.1.4`). Data files are read only from the folder of the build in use, in the same folder names as at the mod's root. See [Version Builds](#version-builds). |
| `requires '<id>' which is not loaded/enabled` warning | Your manifest lists a `<Prerequisites>` mod that isn't enabled. Enable it, or drop the dependency. |
| My mod references another mod's DLL and is refused with `unlisted-reference`, or fails to load with a missing assembly | The other mod must be listed in your `<Prerequisites>` and installed (the scanner accepts references to a prerequisite's listed DLLs only), and it must be active, since the loader resolves the DLL from the prerequisite's folder once that mod runs. Never copy its DLL into your folder. See [Depending on another mod](#depending-on-another-mod). |
| Harmony patch never runs | The target type/method name is wrong, or the mod is disabled; patches are only applied to **enabled** mods, at launch. |
| My item never drops | Run `loot-list <tableId>` in the console. If the entry is missing, the table ID is wrong or the edit was rejected (look for a `[LootRegistry]` warning naming your mod). If it is there, check the percentage: weight `10` in a vanilla table is about 1%. |
| `[LootRegistry] ... which does not exist` warning | The table or group ID in your edit or JSON file does not match any table. `loot-list` prints every ID. When registering your own table, register it before patching or grouping it. |
