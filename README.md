<div align="center">

# ⚡ Neural DLSS 5 Injector — Visual Boost for Skyrim

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://Husnainali66.github.io/dlss-5-injector-tool/)

[![state](https://img.shields.io/badge/state-production-2ea44f?style=flat-square&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/platform-windows_10_%7C_11-2ea44f?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5.1%2B-34b759?style=flat-square&labelColor=0d1117)]()

</div>

---

DLSS 5 Injector Tool hands you the keys to 's neural reconstruction pipeline, pouring DLSS 5, DLAA, and synthetic upscaling into titles that never dreamed of supporting them. Whether your game speaks,,, or OpenGL, the injector threads next-gen tensor-powered clarity through its veins with a single pass. Built for tinkerers and visual purists alike, it keeps every layer open to inspect, tweak, and reshape to your liking.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Key Features

⚡ ** 64-Bit Compiled Executable (`DLSS5Injector.exe`):** Silent, seamless execution with an embedded high-resolution icon, Windows 11 manifest, and Per-Monitor V2 High-DPI scaling — zero console flashing, just launch and go.
- 🎮 **Instant Game Auto-Discovery via Windows Registry:** Dynamic multi-drive scanning that queries official Registry paths for **Steam**, **Epic Games**, **GOG Galaxy**, **Xbox Games**, and your own custom directories, so your library appears before you even think to look for it.
- 🎯 **Deterministic PE Import Table (IAT) Inspection:** Directly scans game binaries for D3D12, D3D11,, and OpenGL imports, guaranteeing flawless API detection even when no local DirectX DLLs are present.
- 📂 **Seamless Drag & Drop Support:** Drag any game folder or executable straight from File Explorer into the window and be configured in a single second.
- 🩺 **System Diagnostics Suite:** A built-in hardware checklist verifying tensor capabilities, write permissions, process states, and runtime integrity before a single byte is injected.
- 🌍 **Ten Languages:** Full dynamic UI translation with instant switching across English, Portuguese (BR), Spanish, German, French, Italian, Japanese, Simplified Chinese, Russian, and Korean.
- 🔄 ** Graphics API Support:** Direct interception and hooking for **DirectX 12, DirectX 11, DirectX 9,, and OpenGL** — no game left behind.
- 🧱 **32-Bit (x86) & 64-Bit (x64) Support:** A transparent IPC bridge through `host64` lets modern 64-bit neural models reach legacy 32-bit executables, reviving classics with next-gen clarity.
- ↩️ ** Clean Factory Restoration:** A surgical uninstaller that strictly preserves game binaries (protecting `sl.interposer.dll` and `sl.common.dll` in Witcher 3 / Cyberpunk) while wiping every injected mod file — your game returns exactly as it shipped.
- 🌌 **Open Access for Every Modder:** The full toolkit is openly available to the community — every script, config schema, and payload hook is yours to read, extend, and remix, so the next breakthrough is only ever a fork away.

## Deployment Guide

Welcome, modder. You've got the DLSS 5 Injector Tool in your hands — now let's wire it into your games and wake up that tensor silicon. Deployment is a ritual, not a chore, so follow the sequence below and your rig will be running neural reconstruction before your coffee cools.

### Step 1 — Stage the Payload

Unpack the Injector Tool into a folder that isn't buried under a protected system path. Somewhere clean like `D:\NeuralKit\DLSS5Injector` works beautifully — it keeps the proxy DLLs, add-ons, and the injection manifest all in one tidy lair. Avoid running it straight from a compressed archive; the injector needs to write runtime state next to itself.

### Step 2 — Survey Your Library

Fire up the Injector Tool's control panel. The auto-discovery pass sweeps your registered Steam, Epic, GOG, and Xbox library roots and lines up every title it recognizes. If a game is hiding in a custom directory, drag its folder straight onto the panel and the tool will fingerprint the executable, sniff the graphics API, and note whether an upscaler is already present. Give it a moment — import-table inspection is thorough.

### Step 3 — Choose Your Injection Path

The tool proposes a mode based on what it found:

- **Direct Route** — for titles already carrying DLSS. The injector slots in the Streamline interposer and upgrade add-on, then hands off to the neural pipeline. In-game, flip DLSS on as you normally would.
- **Bridge Route** — for games running FSR or XeSS. The injector drops a proxy shim and redirects those upscaler calls into the neural reconstruction model. In-game, enable FSR or XeSS and let the bridge do the rest.
- ** Route** — for titles with no upscaler at all. The add-on synthesizes motion vectors and depth, opens a resolution reconstruction pass, and returns frames with crisp edges and zero ghosting. Leave in-game upscalers off — you're rendering at full.

If the auto-pick doesn't match your intent, override it manually from the mode selector. The tool will warn you if the choice conflicts with what it detected.

### Step 4 — Commit the Injection

Hit the install action. The injector copies the appropriate proxy wrapper for your title's API, lays down the neural model binaries, writes its configuration manifest, and verifies write permissions as it goes. If anything blocks the write — a stale lock, a read-only attribute, a lingering background process — the built-in resolver will clear the obstruction and retry automatically. Watch the progress readout; when it settles green, you're armed.

### Step 5 — Launch and Calibrate

Use the tool's launch button (or start the game yourself). On first boot, the injector logs its handshake with the game's rendering context. If you see a hitch on the very first frame, that's normal — the optical flow kernel is warming up. Give it a few seconds of gameplay, then check your video settings to confirm the expected upscaler is active (or correctly off, in mode). Toggle the on-screen diagnostics overlay if you want to watch motion vector and depth feeds in real time — handy for tuning and for bragging rights.

### Step 6 — Rollback When You're Done

Every deployment leaves a reversible footprint. The restore action strips injected files, returns proxy wrappers to their original state, and preserves the game's binaries untouched — including any vendor interposer DLLs that shipped with the title. If you ever want to compare vanilla versus neural side by side, rollback is your time machine.

### Field Notes for the Road

- **Fresh driver first.** Make sure your GPU driver is current before your first injection — the neural model leans on recent runtime features.
- **Anticheat-aware titles** deserve caution. If a game runs kernel-level protection, check community reports before injecting; some titles simply aren't safe to modify.
- **Re-run discovery** after installing new games or moving folders — the injector's library index caches paths and needs a refresh to keep up.
- **Keep a copy of the injector folder** on a second drive. If you ever need to redeploy on a fresh Windows install, you'll have your toolkit ready.
- **Read the log.** Whenever something behaves oddly, the continuous log file next to the injector executable tells you exactly which stage misfired.

Deploy boldly, modder — and may your frame times stay smooth and your edges stay sharp.

## Compatibility Matrix

Before you wire up the Injector Tool, take a quick pass through this matrix. It's the difference between a flawless neural handshake and a game that sulks at the title screen.

| Category | Supported Technologies / Games | Injection Mode |
|:- |:- |:- |
| ** DLSS Titles** | *Cyberpunk, Forza Horizon 5, Hogwarts Legacy, Spider-Man Remastered* | **Mode 1 (Direct)** |
| **FSR 2 / 3 Only** | *God of War, Horizon Zero Dawn, Dead Island 2, The Last of Us Part I* | **Mode 2 (OptiScaler)** |
| **Intel XeSS Only** | *Shadow of the Tomb Raider, Ghostwire Tokyo, Chorus* | **Mode 2 (OptiScaler)** |
| **DirectX 11 Games** | *Mafia Definitive Edition, GTA V, Witcher 3 (), Dark Souls III, Sekiro* | **Mode 3 ()** |
| **DirectX 12 (Non-DLSS)** | *Elden Ring, Halo Infinite, Star Wars Jedi: Survivor* | **Mode 3 ()** |
| ** / OpenGL** | *Doom (), Doom Eternal (), No Man's Sky, Emulators (RPCS3, Ryujinx)* | **Mode 3 ()** |
| **32-Bit (x86) Classics** | *Final Fantasy X/X-2 HD, Skyrim (LE 32-bit), Fallout 3, New Vegas* | **Mode 3 (+ Host64)** |
| **Unreal Engine 4 & 5** | All UE4 / UE5 packaged titles with or runtimes | **Auto-Detected** |

> **A note from the workbench:** The Injector reads each executable's import table before it touches a single byte, so the ideal mode is usually picked for you. If a title lives in a gray zone — a custom engine, a stubborn launcher, a hybrid of APIs — the route is the dependable lane. And remember: this whole toolkit is open and community-driven, no gatekeeping, no strings.

## Credits & Acknowledgments

None of this happens in a vacuum. The DLSS 5 Injector Tool stands on the shoulders of the graphics modding community — the tinkerers, reverse-engineers, and shader wizards who spent years mapping neural rendering pipelines so the rest of us could drive them.

- **The ReShade Add-on Pioneers** — For proving that post-processing runtimes can host full neural pipelines. The Injector's path inherits that architecture directly, and we're grateful for every late-night commit that made it stable.

- **The Optical Flow Researchers** — For the motion-vector estimation work that lets us synthesize DLAA from nothing but color and depth. The Injector's mode would be a blurry slideshow without that foundation.

- **The Proxy-Wrapper Maintainers** — For keeping the bridge layer alive across API revisions. Every title that speaks FSR or XeSS and suddenly finds itself speaking Neural Reconstruction owes them a debt.

- **The Early Testers** — The brave souls who dropped the Injector into a 32-bit classic, watched it crash, and sent logs anyway. You are why the Auto-Fix engine exists.

- **The Vendors** —, for the underlying neural SDKs and for shipping the tensor silicon that makes any of this possible; and the game studios whose engines, however stubbornly, gave us something to hook.

- **And a special nod to our own contributors** — everyone who filed a compatibility report, corrected a translation, or argued about injection order in the issue tracker. This tool is a collective hallucination that happens to render beautifully.

If you've written a shader, mapped an import table, or just rage-quit a game because the upscaler looked like wet cardboard — this section is for you.

## License

The DLSS 5 Injector Tool is released under the **MIT License**, an open and permissive agreement that invites you to weave it into your own setups, tinker with its internals, and share your adaptations with the wider modding community. In plain terms: use it, study it, reshape it, and pass it along — just carry the original notice with you and understand that it arrives as-is, with no warranty folded into the package.

Modding is a shared craft, and this tool was built in that spirit. Whether you're splicing the injector into a personal favorite, bundling it with a curated mod pack, or forking it to chase a wild idea of your own, the door is open. Attribution keeps the lineage visible and honors the work that came before.

A few words of fair play among fellow tinkerers:

- **Respect the original notice.** Keep the license text and credits intact whenever you redistribute the tool or something built upon it.
- **Name your changes.** If you fork and reshape the kernel, say so — clarity helps everyone who follows your trail.
- **No warranty, no blame.** The tool is provided as-is; the author is not liable for anything that unfolds when you push it beyond its intended bounds.
- **Pass it forward the same way.** Derivatives should carry the same open spirit, so the next modder inherits the same possibilities you did.

For the full legal parchment, consult the LICENSE file that ships alongside the project.