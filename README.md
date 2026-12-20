<div align="left">

# oloStar1337

**GPU & Systems R&D** — DirectX 12 compatibility layers, 8 GB VRAM paging & RDNA 2 performance tuning.

![Rust · DirectX 12 · AMD RDNA 2 · Windows 11 · WebView2](./badges.svg)

</div>

---

### Open-Source Highlights

| Project | Contribution | Impact |
| :--- | :--- | :--- |
| [**`oloStar1337/vice8`**](https://github.com/oloStar1337/vice8) | **D3D12 Compatibility Layer & Native WebView2 Launcher (Rust / `tao` + `wry`)** · [v1.2.0](https://github.com/oloStar1337/vice8/releases/tag/v1.2.0) · GPL-3.0 | Standalone Zen 4 runner tuned for 8 GB RDNA 2 GPUs (`cardmem` pressure unwind, `exact_chain`, conservative `EARLY_DEPTH`, BLAS prefix indexing) paired with a `1.55 MB` frameless launcher featuring custom `VI` branding, 4 live themes synced to `F9`/`F10`, `RU`/`EN`, **Mod Browser** (12 curated mods + live GitHub search + 1-click install), **Save Manager** (ZIP backups & auto-backup restore), PC Check & GitHub updater. |
| [**`oloStar1337/ant-manager`**](https://github.com/oloStar1337/ant-manager) | **Native Windows Manager (Rust / egui / GLSL)** · [v0.6.1](https://github.com/oloStar1337/ant-manager/releases/tag/v0.6.1) · MIT | Single ~8.3 MB native binary for Antigravity: multi-account switching, live Gemini & Claude/GPT quotas, configurable auto-switch, local HTTP/SOCKS5 auth proxy relay, built-in binary/JS patcher & watchdog, Win32 ClearType tray menu, and EN/RU Liquid Glass UI. |

---

### Focus Areas

- **VRAM & Memory Management** — WDDM residency prioritization, streaming pool budgets, and 8 GB card stability under heavy D3D12 workloads.
- **CPU / Shader Bottlenecks** — Draw-call overhead profiling, lock-free submission paths, RDNA 2 Wave32 & `EARLY_DEPTH` shader passes.
- **Telemetry & Reproducible Benchmarks** — Automated frame-time, shared-VRAM spill, and log diagnostics for A/B testing engine patches.
- **Native Windows Tooling in Rust** — Ultra-compact desktop apps (`wry`/WebView2, `egui`, GLSL shaders, Win32 FFI, DPAPI encryption, local proxy relays).

---

### Hardware Test Bench

| Component | Spec |
| :--- | :--- |
| **CPU** | AMD Ryzen 7 7700 (8C / 16T) |
| **GPU** | MSI Radeon RX 6600 XT 8 GB (RDNA 2, PCIe 4.0 x8) |
| **RAM** | 32 GB DDR5-6000 |
| **OS** | Windows 11 Pro |