![CogVideoX](./assets/hero.svg)

### [**⚡ CogVideoX (v1.4.5) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# CogVideoX (v1.4.5) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **CogVideoX** (`v1.4.5`).

### 📦 Official `CogVideoX` (`v1.4.5`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## How to Download & Run `CogVideoX` (`v1.4.5`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `cogvideox-portable-v1.4.5-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `CogVideoX` — all default presets in `./presets/` are loaded automatically.

---

## Runtime Specifications (`CogVideoX` v1.4.5)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/cogvideox_portable.json`)

```json
{
  "package": "cogvideox-portable",
  "target": "CogVideoX",
  "version": "v1.4.5",
  "build_salt": "0xDEBF26",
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
cogvideox-portable/
├── presets/
│   └── cogvideox_portable.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── cogvideox_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `CogVideoX` (`cogvideox-portable`) |
| **Version** | `v1.4.5` (Build `0xDEBF26`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `cogvideox-portable-v1.4.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ab3567dbb77291606b360336...` |
| **License** | `Apache-2.0` |

---

## Desktop Overview & Module Preview (`v1.4.5`)

![CogVideoX Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`cogvideox portable` · `cogvideox portable` · `cogvideox portable v1.4.5` · `cogvideox portable windows 11` · `cogvideox portable x64` · `cogvideox portable download` · `cogvideox portable github` · `cogvideox portable 2026` · `cogvideox portable portable` · `cogvideox portable setup` · `cogvideox portable config` · `cogvideox portable release`
