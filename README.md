# Local_Pakad_Content

Public content delivery repository for **Local Pakad!** (लोकल पकड!) by **Koli Developers**.

This repository hosts **only approved, data-only downloadable mission releases and signed catalogues** distributed via **GitHub Releases**, plus the public privacy policy served via GitHub Pages at https://ashwinsapkale65.github.io/Local_Pakad_Content/.

## What belongs here

- `README.md`, `NOTICE.md`, and open-source/audio attribution notices.
- Optional static privacy policy HTML under `docs/index.html` (served via GitHub Pages once finalized).
- **GitHub Releases** for:
  - Immutable mission packages (`mission-NNN-vX.Y.Z`: `mission.json`, `SHA256SUMS.txt`, `<sha256>.<ext>` assets)
  - Immutable catalogue archives (`catalog-vN`, `catalog-staging-vN`)
  - Stable discovery pointers (`catalog-production`, `catalog-staging`: `catalog.sig` and `catalog.json`)

## What must NEVER be uploaded here

- Private game source code (`.gd`, scenes, shaders, project files).
- Private RSA signing keys (`.pem`), Android keystores (`.jks`), tokens, or credentials.
- Unapproved or `TEST ONLY` assets (including the `Creek Dash` fixture).
- Large binary media committed directly into Git history (always attach as Release assets).

## Attribution

See [NOTICE.md](NOTICE.md) and the bundled licence/credit files (`audio_credits.txt`, `Lilita-OFL.txt`, `Baloo2-OFL.txt`, `GODOT_NOTICES.txt`).
