# ⚡ RobRun-ShaderCacheOptimizer

<div align="center">

### A C++20 DirectX 12 & Vulkan shader pipeline cache expander and stale-blob cleaner designed to eliminate repeat shader stutters on Windows 10 & 11.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-ShaderCacheOptimizer" src="https://i.postimg.cc/MTVb5dWN/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-ShaderCache.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--SHADERCACHE.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-ShaderCache.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-ShaderCache.zip"><b>Direct Download: RobRun-ShaderCache.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** The #1 cause of sudden 1-second freezes after a ROB RUN latest update or GPU driver install is outdated compiled shader blobs. ShaderCacheOptimizer clears stale caches for smooth frame delivery. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **Default 4 GB driver shader caches constantly evict compiled pipelines when you play multiple titles.** Expands cache headroom to 100 GB and clears broken post-driver-update shader files cleanly.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | NVIDIA RTX/GTX or AMD Radeon | 8 GB+ VRAM on NVMe SSD |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 25 GB free on C: | 100 GB+ free on NVMe C: |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Purge stale shader caches immediately after updating GPU drivers.** Old driver bytecode left in `%LOCALAPPDATA%\NVIDIA\DXCache` or `AMD\DxCache` is a primary cause of micro-stutters.

## Quick start

1. **Grab** the newest `RobRun-ShaderCache.zip` from [Releases](../../releases/latest/download/RobRun-ShaderCache.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-ShaderCache`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-ShaderCache.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-ShaderCache.exe`.

```text
RobRun-ShaderCacheOptimizer/
├── RobRun-ShaderCache.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── shaders.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/shaders.toml`:

```toml
[cache]
target_cap_gb     = 100          # 4 | 10 | 100 | 0 (unlimited)
clean_nvidia_dx   = true
clean_amd_dx      = true
clean_win_d3ds    = true

[safety]
min_free_c_gb     = 25
backup_policy_reg = true

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-ShaderCache.zip`) before running `RobRun-ShaderCache.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-ShaderCache.exe` and apply your `config/profiles/shaders.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-ShaderCache.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    GPU[NVIDIA / AMD Driver Policy] --> CAP[100GB Cache Limit Writer]
    LOC[AppData DXCache / D3DSCache] --> SCAN[Stale Blob Size Auditor]
    SCAN --> PRG[Safe Cache Purge Engine]
    CAP --> RPT[Headroom & Reclaimed MB Report]
    PRG --> RPT
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 NVIDIA DXCache, AMD DxCache, and Windows D3DSCache scanner
- [x] RobRun `shaders.toml` 100 GB cache limit profile
- [x] Automatic `C:` drive free-space safety check
- [x] 1-click reset to driver default cache limits
- [ ] Per-game shader cache backup & export to archive
- [ ] Intel Arc shader cache path support

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-shader-v1.3`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/shaders.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Khronos Vulkan Pipeline Cache Docs](https://www.vulkan.org/)** — Pipeline cache persistence guidelines
- **[Microsoft Direct3D Shader Cache Docs](https://learn.microsoft.com/en-us/windows/win32/direct3d12/)** — D3D12 shader caching architecture

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
