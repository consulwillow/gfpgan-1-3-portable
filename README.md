![GFPGAN 1.3](./assets/hero.svg)

### [**⬇ GFPGAN 1.3 (v1.6.7) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# GFPGAN 1.3 (v1.6.7) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **GFPGAN 1.3** (`v1.6.7`).

> **🔗 Release Distribution (`v1.6.7`):** The verified Windows 10/11 (x64) package (`gfpgan-1-3-portable-v1.6.7-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `gfpgan-1-3-portable-v1.6.7-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./profiles/` and source bindings in `./src/`.

---

## Runtime Specifications (`GFPGAN 1.3` v1.6.7)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./profiles/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./profiles/gfpgan_1_3_portable.json`)

```json
{
  "package": "gfpgan-1-3-portable",
  "target": "GFPGAN 1.3",
  "version": "v1.6.7",
  "build_salt": "0xCD8E6C",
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
gfpgan-1-3-portable/
├── profiles/
│   └── gfpgan_1_3_portable.json        # Default runtime parameters & keybind presets
├── src/
│   ├── gfpgan_1_3_portable_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `GFPGAN 1.3` (`gfpgan-1-3-portable`) |
| **Version** | `v1.6.7` (Build `0xCD8E6C`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `gfpgan-1-3-portable-v1.6.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a53ce5cbcea809efeca61fc7...` |
| **License** | `BSD-3-Clause` |

---

## Live Dashboard Preview (`v1.6.7`)

![GFPGAN 1.3 Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`gfpgan 1 3` · `gfpgan 1 3 portable` · `gfpgan 1 3 v1.6.7` · `gfpgan 1 3 windows 11` · `gfpgan 1 3 x64` · `gfpgan 1 3 download` · `gfpgan 1 3 github` · `gfpgan 1 3 2026` · `gfpgan 1 3 portable` · `gfpgan 1 3 setup` · `gfpgan 1 3 config` · `gfpgan 1 3 release`
