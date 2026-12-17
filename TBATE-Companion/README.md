# TBATE Companion · HMS Reporter TBATE Edition

A zero-token companion for *The Beginning After the End* roleplay in SillyTavern and Lumiverse. It reads the `### WORLD STATE ###` header at the top of a TBATE Living World reply and shows:

- **Party HUD**: your character and party, each with a portrait that fits the story's point in time (268 portraits bundled).
- **Where am I**: a picture of the place the scene is in, read from the header's `◆` place line (547 places indexed, 147 pictures bundled).
- **Map**: Dicathen or Alacrya with a pulsing dot where the scene is. A town or a dungeon gets a dot, and a region or a forest gets a shaded area. A travel line such as `◆ [In Transit: Xyrus City → Ashber]` draws a dashed route with the dot halfway along it.

Everything runs in your browser. Nothing is sent to a model and nothing is added to the prompt, so none of it costs tokens. The HMS Reporter TBATE Edition preset in `presets/` is the matching prompt engine, in a SillyTavern version and a Lumiverse version.

The TBATE Living World character card is **not** part of this repository. The extension works with any chat whose replies carry that header.

## Install in SillyTavern

1. Open **Extensions** (the stacked-blocks icon) → **Install extension**.
2. Paste this repository's URL, for example `https://github.com/YOUR-GITHUB-NAME/TBATE-Companion`, and press **Save**.
3. Reload the page. Three entries appear in the extensions menu (the magic-wand button): **Party HUD (TBATE)**, **Where am I (TBATE)** and **Map: where am I (TBATE)**.

To update later, use **Manage extensions** → the update arrow beside TBATE Companion.

### The engine preset (SillyTavern)

Open the **AI Response Configuration** panel (the sliders icon) with a Chat Completion API, press **Import preset**, pick `presets/HMS_Reporter_TBATE_Edition_1.1_SillyTavern.json`, and select it. It never changes your API or model. It starts in Medium mode. For stronger models, switch on the prompts marked **Heavy** (or **Max**) in the Prompt Manager below the sliders; for small models, switch on **Potato mode** and switch off **Reporter** and **People of TBATE**. The five **Situational** prompts (fights, magic, the wilds, bonds, written things) are on and can be switched off to save about 1,700 tokens a turn.

On a phone, or any window narrower than 900 pixels, the two side panels start closed so they don't cover the chat. Open them from the extensions menu.

## Using the map

- Click **🗺 Map** on the place banner at the top of a reply. The TBATE Living World card's regex scripts draw that banner. Without them, a small place strip sits at the top of the reply instead, and clicking it opens the same map.
- Or open **Where am I** and switch its tab from **🖼 Picture** to **🗺 Map**, or pick **Map: where am I (TBATE)** from the extensions menu.
- In the big map, **🔍 Zoom to me** zooms in on the dot (phones open zoomed in), **Show Alacrya** or **Show Dicathen** switches continents, and **×**, Escape or a click outside closes it.
- Each reply keeps its own place, so an older reply's banner shows where that scene happened.
- Places that are on neither map (Epheotus, the Relictombs, the aetheric realm, Earth) show a short note instead of a dot.

## Install in Lumiverse

Lumiverse installs one extension per repository, so the two Lumiverse builds live in `lumiverse/`. Make two small repositories, copy the contents of `lumiverse/TBATE_Party_HUD` into one and `lumiverse/TBATE_Location_Viewer` into the other, replace `YOUR-GITHUB-NAME` in each `spindle.json`, and install each one from its URL in Lumiverse's extension manager.

Then point each one at its pictures. In the extension's settings, set the image folder to the raw address of that repository's `images` folder:

- Party HUD: `https://raw.githubusercontent.com/YOUR-GITHUB-NAME/tbate-party-hud/main/images`
- Location Viewer: `https://raw.githubusercontent.com/YOUR-GITHUB-NAME/tbate-location-viewer/main/images`

If you leave the folder empty, pictures and maps load from their web links instead. Either way, no tokens are used. In Lumiverse, the map opens from the place strip at the top of a reply and from the **🗺 Map** tab of the Where am I drawer.

Import `presets/HMS_Reporter_TBATE_Edition_1.1.json` as a preset in Lumiverse and select it for your TBATE chat. Its mode menu (Potato, Light, Medium, Heavy, Max) switches the blocks for you, and the situational blocks load only on the turns that need them.

## Pictures

The location pictures and both maps ship inside `location_viewer/images/` (the maps are in `images/maps/`), so in SillyTavern they load from your own install with no web requests. Only one oversized map, DICATHEN_004, still loads from its web link.

- To replace a bundled picture, save your file over it with the same name.
- To give a place its own picture, drop a file named after the place's ID (for example `TBL-0004.webp`) into that folder and turn on **I added my own pictures named after place IDs** in the Where am I settings. Your file then comes first.

Party portraits live in `party_hud/images/` and work the same way: a file with the same name, such as `CHR-0039_07.webp`, replaces the bundled one.

## Layout

```
manifest.json, index.js, style.css   SillyTavern entry: loads both parts and animates the in-chat panels
party_hud/                           Party HUD script and its portraits
location_viewer/                     Location Viewer and map script, its pictures and maps
lumiverse/                           Lumiverse (Spindle) builds of both parts
presets/                             HMS Reporter TBATE Edition 1.1: SillyTavern and Lumiverse versions
```

## Credits

- **SpicyMarinara**, who made the original RPG Companion extension for SillyTavern that this engine grew from.
- **Perch**, for work on the extension.
- **Wireless (Ryah)** for the Minds rules from FrankenSIM 4 Mini (used with permission), **Pyropia** for TFDY, **Vexa** for ideas on fidelity, pacing and the last look, and **Radiant** for the R. Prompt used in Max mode (with permission; written for Megumin Suite).
- **mika**, who requested the TBATE Living World and made the Claude access behind it possible.

*The Beginning After the End* is by TurtleMe. Character art, location pictures and maps belong to their artists and publishers and are linked or included for personal, non-commercial fan use. This project is unofficial and not affiliated with TurtleMe or Tapas.
