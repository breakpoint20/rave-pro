![Rave](./assets/hero.svg)

### [**⬇ Open Rave (v1.1.5) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Rave (v1.1.5) — Portable Windows 10/11 (x64) Studio Workstation & Presets

Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **Rave** (`v1.1.5`).

> **🔗 Release Distribution (`v1.1.5`):** The verified Windows 10/11 (x64) package (`rave-pro-v1.1.5-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **Rave** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`rave-pro-v1.1.5-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Workstation Package Highlights (`Rave` v1.1.5)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./presets/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0x33205C`).

---

## Default Configuration Profile (`./presets/rave_pro.json`)

```json
{
  "package": "rave-pro",
  "target": "Rave",
  "version": "v1.1.5",
  "build_salt": "0x33205C",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
rave-pro/
├── presets/
│   └── rave_pro.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── rave_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Rave` (`rave-pro`) |
| **Version** | `v1.1.5` (Build `0x33205C`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `rave-pro-v1.1.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `9506829ae71c855e58bc1424...` |
| **License** | `MIT` |

---

## Visual Preview & Active Controls (`v1.1.5`)

![Rave Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`rave pro` · `rave pro` · `rave pro v1.1.5` · `rave pro windows 11` · `rave pro x64` · `rave pro download` · `rave pro github` · `rave pro 2026` · `rave pro portable` · `rave pro setup` · `rave pro config` · `rave pro release`
