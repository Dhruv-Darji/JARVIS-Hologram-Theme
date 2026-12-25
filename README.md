# J.A.R.V.I.S. Hologram — Antigravity Theme

A sleek dark UI theme plugin for **Antigravity** inspired by the J.A.R.V.I.S. hologram aesthetic from *Avengers: Age of Ultron*.

## Features
- **Dark Stark-lab palette** (`#0a0e17` background, `#111827` cards, warm amber `#f59e0b` accents, champagne `#f5e8ce` body copy)
- **Coordinated syntax highlighting** tuned for readability and WCAG contrast
- **Animated SVG wallpapers (zero JS, pure CSS `@keyframes`)**:
  - **Home (`assets/jarvis-home.svg`):** Balanced glowing J.A.R.V.I.S. sphere with precision dial ticks, tilted 3D orbital ellipses, counter-rotating arcs, and node markers positioned cleanly above the greeting pill.
  - **Chat (`assets/jarvis-chat.svg`):** Sleek glass HUD with a single off-center sweeping arc on the right edge, minimal left telemetry rail, and a clean dark center so conversation text stays crisp.
- **Reduced-motion friendly:** Automatically pauses animations when `prefers-reduced-motion: reduce` is enabled.

## Installation
Clone this repository into your global Antigravity plugins folder:

### Windows (PowerShell)
```powershell
git clone <YOUR_REPO_URL> "$env:USERPROFILE\.gemini\config\plugins\jarvis-hologram"
```

### macOS / Linux
```bash
git clone <YOUR_REPO_URL> ~/.gemini/config/plugins/jarvis-hologram
```

Then in Antigravity:
1. Open **Settings > Appearance > Preset** (or the **Themes** section of the plugin card).
2. Select **J.A.R.V.I.S. Hologram** and click **Apply**.

## Customizing the Corner Labels
Edit the `<text>` elements near the bottom of `assets/jarvis-home.svg` and `assets/jarvis-chat.svg` to personalize the top-left title/subtitle and top-right HUD tag.

## Credits
Created by Dhruv (`MK-I // DHRUV HUD`).
