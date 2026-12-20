**Forge Master** – free, open-source one-click mastering plugin (VST3 / AU / Standalone).

## What's new in v0.1.1

Bug fixes:

- **Auto master no longer gets stuck on "Listening".** If the DAW changed the buffer size or sample rate while Forge Master was listening, the analysis stopped and the button stayed on "Listening" until you cancelled it. It now starts listening again and finishes normally.
- **Correct "mono bass on" note.** The mix summary could say "wide low end (mono bass on)" even when mono bass was not switched on. The summary now uses the same rule as the auto master, so it only says this when mono bass is actually applied.

### Çka është e re në v0.1.1 (Shqip)

- **Auto master nuk ngec më te "Listening".** Nëse DAW-i e ndryshonte buffer size ose sample rate gjatë analizës, butoni mbetej te "Listening". Tani analiza fillon nga e para dhe përfundon normalisht.
- **Shënimi "mono bass on" është i saktë.** Përmbledhja e shfaq këtë vetëm kur mono bass është ndezur vërtet.

## Download

Under **Assets** below:

- **Windows:** `ForgeMaster-Windows.zip`
- **macOS** (Apple Silicon + Intel): `ForgeMaster-macOS.zip`

## Install

### Windows
1. Unzip `ForgeMaster-Windows.zip`.
2. Copy `Forge Master.vst3` to `C:\Program Files\Common Files\VST3`.
3. In your DAW, rescan plugins (FL Studio: *Options → Manage plugins → Find plugins*).

### macOS
1. Unzip `ForgeMaster-macOS.zip`.
2. Copy `Forge Master.vst3` to `/Library/Audio/Plug-Ins/VST3`
   and `Forge Master.component` (AU, for Logic/GarageBand) to `/Library/Audio/Plug-Ins/Components`.
3. The plugin is not yet signed by Apple, so macOS may block it. Open **Terminal** and run:
   ```
   sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/VST3/Forge Master.vst3" "/Library/Audio/Plug-Ins/Components/Forge Master.component"
   ```
4. Restart your DAW and rescan plugins.

`Forge Master.app` / `Forge Master.exe` is the standalone version – it runs without a DAW.

---

## Instalimi (Shqip)

**Windows:** shpaketo ZIP-in dhe kopjo `Forge Master.vst3` te `C:\Program Files\Common Files\VST3`, pastaj bëj rescan të plugin-ave në DAW (FL Studio: *Options → Manage plugins → Find plugins*).

**macOS:** shpaketo ZIP-in, kopjo `Forge Master.vst3` te `/Library/Audio/Plug-Ins/VST3` dhe `Forge Master.component` te `/Library/Audio/Plug-Ins/Components`. Nëse macOS e bllokon, ekzekuto komandën `sudo xattr …` nga lart në Terminal dhe rinise DAW-in.

Feedback, bug reports and pull requests are welcome!
