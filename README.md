# Bouncing Babies — Fire Rescue

A modernized 2D desktop recreation of the classic 1984 PC arcade game *Bouncing Babies* (inspired by Nintendo Game & Watch *Fire*) — built for nostalgia.

Catch babies leaping from the burning building windows and bounce them three times across the street into the waiting ambulance!

## Gameplay

[![Bouncing Babies Gameplay Preview](assets/bouncing-babies-preview.webp)](assets/bouncing-babies-demo.mp4)

*[Watch the full gameplay video with 1984 soundtrack & audio (MP4)](assets/bouncing-babies-demo.mp4)*

## Download & Install

Grab the archive for your platform from the **[Latest Release](https://github.com/programmingeveryday/bouncing-babies-releases/releases/latest)**.

### Linux (Arch / Omarchy / Ubuntu / Fedora / any XDG desktop)
```bash
tar -xzf bouncing-babies-v*-linux-x86_64.tar.gz
cd bouncing-babies-v*-linux-x86_64
./install.sh          # Installs to ~/.local (use --system for /usr/local)
```
To uninstall later: `./uninstall.sh` (add `--purge-data` to remove saved high scores).

### macOS (Apple Silicon)
```bash
tar -xzf bouncing-babies-v*-macos-arm64.tar.gz
cd bouncing-babies-v*-macos-arm64
./install.sh          # Installs Bouncing Babies.app to ~/Applications (--system for /Applications)
```
To uninstall later: `./uninstall.sh` (add `--purge-data` to remove saved high scores).
*(Running `./install.sh` clears macOS browser quarantine attributes and ad-hoc signs the bundle cleanly. If launching `Bouncing Babies.app` directly from Finder shows a Gatekeeper "damaged" warning because the app is not Apple-notarized, run `xattr -cr "Bouncing Babies.app"` once or use `./install.sh`.)*

### Windows (x86_64)
Extract `bouncing-babies-v*-windows-x86_64.zip` and run in PowerShell:
```powershell
.\install-windows.ps1     # Installs to %LOCALAPPDATA%\Programs\BouncingBabies + Start Menu shortcut (add -DesktopShortcut for Desktop icon)
```
To uninstall later: `.\uninstall-windows.ps1` (or remove **Bouncing Babies** from Windows Installed Apps).

> Each release includes `SHA256SUMS.txt` so you can verify archive integrity. Installed versions (`v0.1.1+`) also check this repository quietly in the background for newer releases and verify downloads against `SHA256SUMS.txt` before updating in-app.

## Controls

- **Move Left / Right:** `ArrowLeft` / `ArrowRight`, `A` / `D`, or move/click your **Mouse**
- **Direct Lane Snap:** `1`, `2`, `3`
- **Switch Control Mode:** `Tab` (*Modern Smooth* vs *Classic 3-Lane*)
- **Start / Restart:** `Space` or `Enter`
- **Pause / Resume:** `P` or `Esc`
- **Mute / Unmute All Audio:** `M`
- **Toggle 1984 Music (keep fire/siren ambience & SFX):** `B`
- **Help / About & Update Check:** `F1`

## Highlights

- **Two Control Modes (`Tab`):**
  - **Modern Smooth:** Glide freely along the street with dynamic drop target rings and `PERFECT!` dead-center catches.
  - **Classic 3-Lane:** Authentic 1984 3-pad stepping with `Left`/`Right`, `A`/`D`, or `1`/`2`/`3`.
- **5 Evolving Districts:** Advance through *Twilight Downtown*, *Midnight Storm* (rain & lightning), *Neon Harbor*, *Winter Snowfall* (aurora & snow), and *Golden Sunrise*.
- **Baby Archetypes & Twin Drops:** Watch out for high-arc *Bouncy* babies (Lv 2+), speedy goggles-wearing *Speedy* babies (Lv 3+), double-point *Golden* babies, and staggered *Twin Drops* (Lv 4+).
- **Super Net & Hot Cinders:** Catch parachuting *Super Net* crates to widen your trampoline, and dodge falling *Hot Cinders* that temporarily scorch the net.
- **Expressive Animations & Audio:** Firefighter celebrations, falling babies shedding big teardrops with crying sound effects, crackling fire ambience, distant echoing sirens, and five 1984-style arcade music tracks that change with each level.
- **Persistent High Scores:** Saves your top 5 runs locally.
