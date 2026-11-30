# Stylized AE2

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green)
![Pack Format](https://img.shields.io/badge/pack_format-15-blue)
![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%203.0-lightgrey)

**Stylized AE2** is a **Minecraft Java 1.20.1** resource pack that merges modern
AE2 textures from 4 community packs plus an Inscriber Fix.

## Features

- Modern AE2 texture backport for 1.20.1.
- **57 namespaces**: AE2 plus dozens of addons.
- Terminal, part, cable, controller, and inscriber GUIs.
- **Inscriber Fix** for the inscriber GUI.
- 5,800 zip entries, **0 duplicates**.
- OptiFine CIT support (when using OptiFine/Continuum).

## Installation

1. Download the zip from the **Releases** page of this repo.
2. Place it in `%appdata%\.minecraft\resourcepacks\`.
3. Open **Options → Resource Packs** and enable the pack.
4. Press **F3 + T** after updating.

This pack is visual only. To see the textures, install **Applied Energistics 2**
and the matching addons.

## Compatibility

Mod list, namespaces, and links: **[COMPATIBLE-MODS.md](COMPATIBLE-MODS.md)**.

## Texture sources & credits

Origins of every texture, authors, links, and license status:
**[TEXTURE-SOURCES.md](TEXTURE-SOURCES.md)**.

## Merge order (bottom → top)

| Priority | Pack | Role |
|---|---|---|
| 1 | AE2 Bright Assets & Redraws V1.1.5 | addon coverage + OptiFine CIT |
| 2 | AE2 Light Mode V1.0.6 | light GUI style |
| 3 | AE2 Modern Light v1.1.0 | modern light GUI style |
| 4 | AE2 Textures Backport 1.20-1.1 | base backport (wins conflicts) |
| 5 | AE2 Backport Inscriber Fix 2 | `inscriber.png` fix |

## Repository layout

```
.
├─ pack.mcmeta
├─ pack.png
├─ assets/
├─ COMPATIBLE-MODS.md
├─ TEXTURE-SOURCES.md
├─ LICENSE.md
├─ README.md
├─ CHANGELOG-AETexturesBackport.md
├─ MERGE-REPORT.md
├─ NOTICE-AE2Modern-Light.txt
├─ NOTICE-AETexturesBackport.txt
├─ .gitattributes
└─ .gitignore
```

## Building the zip

This repository is the pack itself; `pack.mcmeta` lives at the root. To build a zip:

```powershell
New-Item -ItemType Directory -Force .\dist | Out-Null
Compress-Archive -Path .\pack.mcmeta, .\pack.png, .\assets, `
  .\README.md, .\COMPATIBLE-MODS.md, .\TEXTURE-SOURCES.md, .\LICENSE.md, `
  .\NOTICE-AETexturesBackport.txt, .\NOTICE-AE2Modern-Light.txt `
  -DestinationPath .\dist\Stylized-AE2-1.20.1.zip -Force
```

Make sure `pack.mcmeta` is at the **root of the zip**, not inside a folder.

## License

- Assets originating from **AE2 Textures Backport** and **AE2 Modern Light**:
  **CC BY-NC-SA 3.0** — attribution, non-commercial, share-alike.
- **AE2 Bright Assets & Redraws**, **AE2 Light Mode**, and **Inscriber Fix**
  do not include a license file in their source zips. Written permission from
  the authors is required before public redistribution. Details:
  [TEXTURE-SOURCES.md](TEXTURE-SOURCES.md).
- Do not sell or monetize this pack.

## Disclaimer

This is a derivative/merged work, **not** an official release by Applied
Energistics 2 or the source pack authors. All asset rights remain with their
respective authors. If you are an author and want your assets removed or
credited differently, please open an issue.

## Status

There is no automated runtime test in this repo. Test in a clean 1.20.1
instance with AE2 + addons and report issues via the issue tracker.
