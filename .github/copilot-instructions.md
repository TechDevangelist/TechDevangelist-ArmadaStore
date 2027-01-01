# Copilot instructions for this repository

This repository stores custom Armada Store catalog JSON and Armada Emulation emulator folders.

## Repository layout

- `armada-store/catalog-v1.json` is the store catalog.
- `armada-emulation/<id>/emulator.json` defines an emulator.
- Emulator setup belongs in `layers/`, `stock/`, and `settings.json`.
- Keep public example URLs and release feeds HTTPS.
- Do not commit secrets, tokens, private URLs, or downloaded AppImages.

## Store catalog rules

- Use `schemaVersion: 1`.
- Give every app a stable, unique `id`.
- Use a shipped category or declare categories in the same catalog.
- AppImage entries require `type`, `releases`, `asset`, and `filename`.
- `asset` must match the complete release asset filename.
- Escape dots and other regex punctuation in JSON strings.
- Use `checksum` only when a matching checksum asset exists.
- Prefer native ARM64/aarch64 AppImages for ArmadaOS.
- Do not confuse ARM64 architecture with ARM `.tar.zst`, `.zip`, `.deb`, `.rpm`, or x86_64 AppImage assets.
- Preserve existing app ids and filenames unless intentionally replacing an entry.

## Adding a store app

1. Inspect the latest or historical release feed.
2. Confirm the exact ARM64 AppImage and checksum asset names.
3. Build an anchored regex for the AppImage.
4. Build a separate anchored regex for the checksum file, if used.
5. Add an app object to `armada-store/catalog-v1.json`.
6. Validate JSON and check every regex against live asset names.

Example GitHub asset lookup:

```bash
curl -fsSL 'https://api.github.com/repos/OWNER/REPO/releases/latest' |
  jq -r '.assets[].name'
```

## Emulator rules

- The folder name must match `emulator.json.id`.
- Use lower-case letters, digits, dots, underscores, or dashes for emulator ids.
- Include `name`, `system`, `summary`, `icon`, `apps`, and `configType` when relevant.
- App entries in `emulator.json` need a valid AppImage `releases` and `asset`.
- Put setup layers under `layers/`.
- Put stock config files under `stock/`.
- Keep `layers/layout.json` valid and non-empty for folders that use layout setup.
- Use no symlinks and keep only repository-owned files.

## Steam art rules

- `art.capsule`, `art.hero`, `art.logo`, `art.wide`, and `art.icon` are optional.
- Values must be direct HTTPS PNG or JPEG links.
- Do not use SteamGridDB profile, game, grid, hero, logo, or icon page URLs as direct art fields.
- Each image should remain stable at its source URL.
- Maximum image size is 4 MiB.

## Validation

Before finishing a catalog or emulator change:

```bash
python3 -m json.tool armada-store/catalog-v1.json >/dev/null
python3 -m json.tool armada-emulation/eden/emulator.json >/dev/null
python3 -m json.tool armada-emulation/eden/layers/layout.json >/dev/null
git --no-pager diff --check
```

When an Armada checkout is available, validate emulator folders with:

```bash
python3 scripts/validate-emulators.py /path/to/emulator-folder
```

Also verify release feed assets with `curl` or `gh api` and confirm regex matches before considering the entry complete.
