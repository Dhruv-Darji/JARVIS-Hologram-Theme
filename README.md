# J.A.R.V.I.S. Hologram — Antigravity Theme

![Antigravity Theme](https://img.shields.io/badge/Antigravity-UI%20Theme-f59e0b?style=flat-square)
![Mode](https://img.shields.io/badge/Mode-Dark-0a0e17?style=flat-square)
![Animation](https://img.shields.io/badge/Animation-Pure%20CSS%20SVG-fbbf24?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)

A sleek dark UI theme plugin for **Antigravity** inspired by the J.A.R.V.I.S. hologram aesthetic from *Avengers: Age of Ultron*. Built with pure CSS-animated SVG wallpapers—zero JavaScript, lightweight, and easy to customize.

> If you enjoy this theme, feel free to leave a **Star** so more people can discover it!

## Preview

### Home View
![J.A.R.V.I.S. Hologram Home Preview](assets/jarvis-home.svg)

### Chat View
![J.A.R.V.I.S. Hologram Chat Preview](assets/jarvis-chat.svg)

## Features
- **Dark Stark-lab palette** designed for comfortable long coding sessions and strong contrast
- **Coordinated syntax highlighting** tuned for code blocks and inline code
- **Two tailored animated SVG wallpapers:**
  - **Home (`assets/jarvis-home.svg`):** Balanced glowing J.A.R.V.I.S. sphere with precision dial ticks, tilted 3D orbital ellipses, counter-rotating arcs, and node markers positioned cleanly above the greeting pill.
  - **Chat (`assets/jarvis-chat.svg`):** Minimal glass HUD with a single off-center sweeping arc along the right edge, subtle left telemetry rail, and a clean dark center so conversation text stays crisp.
- **Reduced-motion friendly:** Animations automatically pause when `prefers-reduced-motion: reduce` is enabled.
- **Universal HUD labels:** Generic `J.A.R.V.I.S. // MIND MATRIX` and `MK-I // CORE HUD` labels ready for anyone to use or customize.

## Color Palette
| Token | Hex | Purpose |
| --- | --- | --- |
| `background` | `#0a0e17` | Main dark canvas |
| `sidebar` | `#070a12` | Navigation sidebar |
| `card` | `#111827` | Cards, composer & user prompts |
| `foreground` | `#f5e8ce` | Primary text |
| `primary` | `#f59e0b` | Amber-gold accent |
| `link` | `#fbbf24` | Links & highlights |
| `codeForeground` | `#fcd34d` | Inline code |

## Installation

Clone this repository directly into your global Antigravity plugins folder:

### Windows (PowerShell)
```powershell
git clone https://github.com/Dhruv-Darji/JARVIS-Hologram-Theme.git "$env:USERPROFILE\.gemini\config\plugins\jarvis-hologram"
```

### macOS / Linux
```bash
git clone https://github.com/Dhruv-Darji/JARVIS-Hologram-Theme.git ~/.gemini/config/plugins/jarvis-hologram
```

Then activate it in Antigravity:
1. Open **Settings > Appearance > Preset** (or the **Themes** card for the plugin).
2. Select **J.A.R.V.I.S. Hologram** and click **Apply**.
3. Open a **New chat** to view the Home sphere, or any conversation to see the Chat HUD.

## Customizing the Corner Labels
To personalize the HUD text with your own name, version, or status, edit the `<text>` tags near the bottom of:
- `assets/jarvis-home.svg`
- `assets/jarvis-chat.svg`

Changes refresh automatically in Antigravity.

## Contributing
Issues and pull requests are welcome! Feel free to fork, tweak the color palette or animations, and share your own variations.

## License
Released under the [MIT License](LICENSE).
