<div align="left">

# oloStar1337

**GPU & Systems R&D** — DirectX 12 compatibility layers, 8 GB VRAM paging & RDNA 2 performance tuning.

![Rust · DirectX 12 · AMD RDNA 2 · Windows 11 · PowerShell](./badges.svg)

</div>

---

### Open-Source Highlights

| Project | Contribution | Impact |
| :--- | :--- | :--- |
| [**`oloStar1337/ant-manager`**](https://github.com/oloStar1337/ant-manager) | **Native Windows Manager (Rust / egui / GLSL)** · [v0.6.0](https://github.com/oloStar1337/ant-manager/releases/tag/v0.6.0) · MIT | Single ~8.3 MB native binary for Antigravity: multi-account switching, live Gemini & Claude/GPT quotas, configurable auto-switch, local HTTP/SOCKS5 auth proxy relay, built-in binary/JS patcher & watchdog, Win32 ClearType tray menu, and EN/RU Liquid Glass UI. |
| [**`iceboerg00/larp-amd`**](https://github.com/iceboerg00/larp-amd/releases/tag/amd-4.6) | **Map-Safe 8 GB Streaming Pager** · [`730235c`](https://github.com/iceboerg00/larp-amd/commit/730235c03a51c6844d3731f6a2d7a142a9b8b69c) · [#376](https://github.com/iceboerg00/larp-amd/issues/376#issuecomment-7479101132) · [PR #519](https://github.com/iceboerg00/larp-amd/pull/519) | Fixed world map & pause menu blue-screen softlocks on 8 GB GPUs by preserving small streaming categories (`<= 32 MiB`) and adding bounded pause-time budget lending (`+384 MiB`). Shipped in **`larp-amd 4.6`** (`Co-authored-by`). |
| [**`oloStar1337/larp-amd`**](https://github.com/oloStar1337/larp-amd) | **RX 6600 XT 8 GB R&D Fork** | Custom low-overhead build & telemetry suite targeting stable 1080p/30 FPS without Frame Generation, keeping 100% shader/pipeline cache compatibility. |

---

### Focus Areas

- **VRAM & Memory Management** — WDDM residency prioritization, streaming pool budgets, and 8 GB card stability under heavy D3D12 workloads.
- **CPU / Submission Bottlenecks** — Profiling draw-call overhead, lock-free command submission paths, and allocator contention.
- **Telemetry & Reproducible Benchmarks** — Automated frame-time, shared-VRAM spill, and log diagnostics for A/B testing engine patches.
- **Native Windows Tooling in Rust** — Zero-dependency desktop apps (`egui`, GLSL shaders, Win32 FFI, DPAPI encryption, local proxy relays, and binary patching).

---

### Hardware Test Bench

| Component | Spec |
| :--- | :--- |
| **CPU** | AMD Ryzen 7 7700 (8C / 16T) |
| **GPU** | MSI Radeon RX 6600 XT 8 GB (RDNA 2, PCIe 4.0 x8) |
| **RAM** | 32 GB DDR5-6000 |
| **OS** | Windows 11 Pro |
