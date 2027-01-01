# PCSX-ReARMed Launcher for Scriptable

An experimental, open-source PlayStation emulation launcher and runtime integration for Scriptable on iOS, built as an optional companion to [Pocket Arcade](https://github.com/itsAdelS/PocketArcadeScriptable). It uses the existing [EmulatorJS 4.2.3](https://github.com/EmulatorJS/EmulatorJS/tree/4.2.3) frontend and [PCSX-ReARMed](https://github.com/EmulatorJS/pcsx_rearmed) emulation core; neither was developed by this project. No accounts, advertising, bundled games, or console firmware.

The project’s contribution is the Scriptable-specific launcher and integration layer: local runtime caching, file selection and persistent imports, chunked disc loading, controller mapping, save management, console timing, and optional Pocket Arcade integration. This is not a new emulation core or a claim of authorship over upstream emulator code.

This independent community integration is not affiliated with or endorsed by Sony, EmulatorJS, or the PCSX-ReARMed project. It was previously published as Pocket Station.

## Install
1. Install Scriptable for iOS.
2. Open [PocketStation.js](PocketStation.js), choose Raw, copy the complete source into a new Scriptable script named **PCSX-ReARMed Launcher**. Existing installations named **PocketStation** or **Pocket Station** can keep their script name and replace its contents with the latest source. The source filename remains unchanged for older installation links.
3. Run it. The first session downloads the pinned EmulatorJS 4.2.3 runtime assets and caches them locally.
4. Select your own lawfully obtained PS1 game and optional compatible 512 KiB BIOS from Files. Leave Remember picked files enabled for a local copy, or create a Scriptable File Bookmark called `PocketStation` pointing to your disc/BIOS folder for no-copy access.
5. Select a game, prepare it, and press Start Game when prompted. A compatible Bluetooth controller can be mapped; the menu button can be learned in the launcher.

The PS1 Launcher expansion in Pocket Arcade launches the separate Scriptable script, never a cartridge hosted in Arcade's shared WebView. The two have independent storage and versioning.

## Features
- Glacier edge-to-edge portrait controller (v0.1.15): original Pocket Arcade artwork, 15 mapped touch regions, multi-touch and diagonal input, pressed feedback and a no-disc input test. Landscape retains the classic controls; connecting a Bluetooth controller hides the touch panel. Choose classic from the system menu if preferred.
- WebGL 2 / WebAssembly PCSX-ReARMed, with a WebGL 1 compatibility option.
- Independent NTSC 60 Hz or PAL 50 Hz timing, and original/adaptive/fixed-frame-skip options. Device and game performance vary.
- PlayStation-style face buttons, Bluetooth mapping, persistent controller settings.
- Per-game automatic memory cards, save states, manual card backup and restoration.
- Remembered BIOS and game selection; persistent imports up to 300 MiB per file, chunked reads, and ZIP/7z/ECM and supported disc-image formats. Larger discs may use the one-time picker.

## Privacy and storage
All game files, user-selected firmware, controller mappings and save data stay on-device in Scriptable's local Library directory (PocketStation). This legacy storage identifier and the PocketStation bookmark name are deliberately retained so existing data stays accessible. Imported files take additional storage. The initial runtime download uses the official EmulatorJS CDN; the launcher does not provide ROMs or BIOS files. Arcade backup/restore does not manage launcher saves. Do not delete the PocketStation data folder to uninstall or update the script if you want to keep saves/imports.

## Development and licensing
The launcher is distributed under GPL-2.0-or-later; see [LICENSE](LICENSE). The embedded ECM decoding component is based on the ECM format and ECC/EDC algorithms documented by Neill Corlett (UNECM v1.0, copyright 2002, GPL-2.0-or-later); reference: https://github.com/37712/ECM-Tools/blob/master/unecm.c. The startup visual/audio assets are original Pocket Arcade assets included with the owner's permission.

The launcher downloads unmodified runtime assets from [EmulatorJS 4.2.3](https://github.com/EmulatorJS/EmulatorJS/tree/4.2.3) and its [PCSX-ReARMed core](https://github.com/EmulatorJS/pcsx_rearmed). These upstream components retain their own licenses and notices; their source is available in those repositories. No compiled core, BIOS, game files, save files or copyrighted game assets are included in this repository.

Experimental software. Full-speed operation and compatibility are not guaranteed on every device or game. Report issues with the launcher version, model/iOS version, and diagnostic log; omit game files, BIOS bytes and personal paths.

