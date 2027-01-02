# TechDevangelist ArmadaStore

Custom Armada Store app catalogs and an Armada Emulation folder.

## Contents

```text
armada-store/
  catalog-v1.json
armada-emulation/
  eden/
    emulator.json
    settings.json
    layers/
      base.json
      home.json
      layout.json
      controls/
        steamos-handheld.json
    stock/
      .config/eden/qt-config.ini
.github/
  copilot-instructions.md
```

## Install

Armada loads custom catalogs from hidden folders in the user's home:

| Content | Destination |
| --- | --- |
| Store catalog | `~/.local/share/armada/store/` |
| Emulator folder | `~/.local/share/armada/emulation/` |

Armada watches these folders and updates their contents without a restart.

### Install the Store catalog

Copy the catalog:

```bash
mkdir -p ~/.local/share/armada/store
cp armada-store/catalog-v1.json ~/.local/share/armada/store/catalog-v1.json
```

The catalog contains ARM64 AppImage entries for Greenlight, LunaONE, and Peanuts Native.

### Install Eden

Copy the complete emulator folder:

```bash
mkdir -p ~/.local/share/armada/emulation
cp -a armada-emulation/eden ~/.local/share/armada/emulation/eden
```

The Eden entry tracks Eden's stable and nightly Forgejo feeds and offers separate ARM64/aarch64 PGO and Standard builds. The nightly PGO build is recommended.

It also includes:

- ES-DE discovery and launch rules for Nintendo Switch ROMs
- direct fullscreen game launch through ES-DE with `-f -g`
- disabled AppImage self-updates so Armada-managed versions remain stable
- Vulkan, shader-cache, async-shader, fullscreen, and handheld-mode defaults
- ARM64 `steamos-handheld` controller mappings
- Emulation-folder paths for NAND, SDMC, dumps, load data, TAS files, and screenshots
- UI settings for internal resolution, docked mode, GPU accuracy, and VSync
- unattended startup/exit defaults for handheld launching
- dedicated Switch save data and update/DLC content paths under Armada's Emulation folder
- a minimal stock config used by Armada reset/setup operations

The release patterns accept either Clang or GCC assets and tolerate optional commit/build prefixes. ES-DE uses the Armada-documented `~/Applications/Eden*.AppImage` wildcard so future Eden filenames and either selectable build work without updating the rule. Armada still requires a concrete local `filename`; this is only the canonical installed filename and is independent of the upstream release asset name.

Eden's Vulkan setup blacklists llvmpipe with `VK_LOADER_DRIVERS_DISABLE=*lvp*` on every build. It does not pin `vulkan_device`, select an ICD, or replace an existing Vulkan driver selection. Existing `VK_LOADER_DRIVERS_DISABLE` patterns are preserved and `*lvp*` is appended only if not already present. This keeps Turnip/Adreno available while allowing Eden or the loader to choose among the remaining physical devices.

## Eden configuration references

The custom Eden configuration is derived from these upstream references rather than from EmuDeck's x86 launcher installation flow. ArmadaOS currently has no shipped Eden definition to replace, so this folder uses Armada's documented paths and extension mechanism while adding Eden-specific defaults:

- [Armada customizing custom catalogs and emulators](https://github.com/armada-os/armada/blob/main/decky/CUSTOMIZING.md)
- [Armada emulator config layers](https://github.com/armada-os/armada/blob/main/decky/armada-emulation/emulators/README.md)
- [Armada Emulation Folder layout](https://github.com/armada-os/armada/blob/main/decky/armada-emulation/EmulationFolder.md)
- [Armada ES-DE development and integration notes](https://github.com/armada-os/armada/blob/main/decky/armada-emulation/DEVELOPMENT.md#es-de)
- [EmuDeck Eden setup script](https://github.com/dragoonDorise/EmuDeck/blob/main/functions/EmuScripts/emuDeckEden.sh)
- [EmuDeck Eden `qt-config.ini`](https://github.com/dragoonDorise/EmuDeck/blob/main/configs/eden/config/qt-config.ini)
- [EmuDeck Eden controller profile](https://github.com/dragoonDorise/EmuDeck/blob/main/configs/eden/config/input/emudeck.ini)
- [EmuDeck EmulationStation configs](https://github.com/dragoonDorise/EmuDeck/tree/main/configs/emulationstation)

Armada owns how custom emulator folders, layers, stock config, controller mappings, and ES-DE rules are applied. EmuDeck provides useful Eden defaults and path names; those values are adapted into Armada's JSON layer format here.

## Store catalog format

Store catalogs use `schemaVersion: 1`, a `categories` array, and an `apps` array.

The shipped category `applications` can be used directly. A custom category can be added with an id and localized name:

```json
{
  "schemaVersion": 1,
  "categories": [
    {
      "id": "applications",
      "name": {
        "en": "Applications"
      },
      "icon": "layout-grid.svg"
    }
  ],
  "apps": []
}
```

Catalog files must be JSON, at most 1 MiB, and up to 64 catalog files may be loaded.

## Adding an AppImage entry

An AppImage entry contains an app id, display fields, category, icon, and install metadata:

```json
{
  "id": "example-app",
  "name": "Example App",
  "summary": "Short description",
  "category": "applications",
  "desktopCategory": "Game",
  "icon": "https://example.com/icon.png",
  "install": {
    "type": "appimage",
    "releases": "https://api.github.com/repos/OWNER/REPO/releases?per_page=20",
    "asset": "^Example-.+-arm64\\.AppImage$",
    "checksum": "^SHA256SUMS\\.txt$",
    "filename": "Example-arm64.AppImage"
  }
}
```

Required fields:

- `id`: unique, stable app identifier
- `name`: display name
- `summary`: short catalog description
- `category`: an existing or newly declared category id
- `desktopCategory`: menu section, such as `Game`, `Utility`, or `AudioVideo`
- `icon`: HTTPS icon URL
- `install.type`: `appimage`
- `install.releases`: GitHub, GitLab, or Forgejo releases feed
- `install.asset`: case-sensitive regular expression matching the complete asset filename
- `install.filename`: filename written to `~/Applications`
- `install.checksum`: optional regular expression selecting a checksum file

Always verify that the app has a native ARM64/aarch64 AppImage. A x86_64 AppImage and a compressed tool archive are not ARM64 AppImage install candidates.

To discover a release feed and exact asset names:

```bash
curl -fsSL 'https://api.github.com/repos/OWNER/REPO/releases/latest' |
  jq '{tag_name,assets:[.assets[].name]}'
```

For a release list rather than only the latest release:

```bash
curl -fsSL 'https://api.github.com/repos/OWNER/REPO/releases?per_page=20' |
  jq '[.[] | {tag_name,assets:[.assets[].name]}]'
```

The asset regex must not match `.zsync`, checksums, deb packages, archives, or x86_64 builds unless intentionally added as a separate app or architecture-specific entry.

## Adding an emulator

Add an emulator under `armada-emulation/<emulator-id>/`:

```text
armada-emulation/
  my-emulator/
    emulator.json
    settings.json
    layers/
      base.json
      layout.json
    stock/
      .config/my-emulator/config.ini
```

The folder name and `emulator.json.id` must match. A basic AppImage emulator definition is:

```json
{
  "id": "my-emulator",
  "name": "My Emulator",
  "system": "Example System",
  "shortSystem": "Example",
  "summary": "Example System emulator",
  "icon": "https://example.com/icon.png",
  "apps": [
    {
      "recommended": true,
      "install": {
        "type": "appimage",
        "releases": "https://api.github.com/repos/OWNER/REPO/releases?per_page=20",
        "asset": "^MyEmulator-.+-aarch64\\.AppImage$",
        "filename": "MyEmulator.AppImage"
      }
    }
  ],
  "configType": "ini",
  "home": {
    "roms": ["example"]
  },
  "paths": {
    "appimage": {
      "data": ".local/share/my-emulator",
      "primary": true
    }
  }
}
```

Keep emulator definitions complete: include `settings.json`, `layers/layout.json`, stock configuration, and any setup layers when the emulator has paths or settings to manage. A missing `layout.json` is not valid in an emulator folder.

For Eden changes, update the matching value in `layers/base.json`, `layers/home.json`, `layers/controls/steamos-handheld.json`, `settings.json`, or stock config as appropriate. Do not copy the EmuDeck launcher shell script into this repository; Armada installs and launches the declared AppImage itself.

## Steam artwork

`art` fields accept direct HTTPS PNG or JPEG URLs. Use each slot as appropriate:

| Slot | Recommended use |
| --- | --- |
| `capsule` | 600x900 portrait |
| `hero` | 1920x620 banner |
| `logo` | transparent PNG, about 640x360 |
| `wide` | 920x430 landscape |
| `icon` | 256x256 square |

Do not put a SteamGridDB page URL in the `art` object. Armada needs the direct image file URL.

Reference collections:

- [LunaONE grid](https://www.steamgriddb.com/grid/669348)
- [Amazon Games](https://www.steamgriddb.com/game/5255884)
- [Eden assets](https://www.steamgriddb.com/game/5277942)
- [Greenlight assets](https://www.steamgriddb.com/game/5437900)

The catalog and Eden emulator now also use verified direct HTTPS artwork:

- Greenlight: repository screenshots and 512px application/icon assets
- LunaONE: repository logo, wordmark, social preview, and application icon assets
- Eden: repository profile and 256px application icon assets
- Peanuts Native: its GitHub repository avatar as the application/icon art

## Validation

Validate JSON syntax:

```bash
python3 -m json.tool armada-store/catalog-v1.json >/dev/null
python3 -m json.tool armada-emulation/eden/emulator.json >/dev/null
python3 -m json.tool armada-emulation/eden/layers/layout.json >/dev/null
```

Validate release assets:

```bash
curl -fsSL 'https://api.github.com/repos/TechDevangelist/greenlight/releases/latest' |
  jq -r '.assets[].name'
curl -fsSL 'https://api.github.com/repos/TechDevangelist/LunaONE/releases/latest' |
  jq -r '.assets[].name'
curl -fsSL 'https://api.github.com/repos/LanMath1/peanuts-native-arm/releases/latest' |
  jq -r '.assets[].name'
curl -fsSL 'https://git.eden-emu.dev/api/v1/repos/eden-ci/nightly/releases?limit=10' |
  jq -r '.[].assets[].name'
```

For emulator folders, use Armada's upstream validator when it is available in an Armada source checkout:

```bash
python3 scripts/validate-emulators.py /path/to/emulator-folder
```

## Removal

Remove the copied file or folder from `~/.local/share/armada/store/` or `~/.local/share/armada/emulation/`. An app that was already installed remains listed until it is uninstalled.