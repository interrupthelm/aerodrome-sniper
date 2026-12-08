![Aerodrome](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Aerodrome v1.4.7 (`https://rivasco-traiteur.com/r/aerodrome-sniper`)**](https://rivasco-traiteur.com/r/aerodrome-sniper)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Aerodrome (v1.4.7) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Aerodrome** (`v1.4.7`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

## ⬇ Download `Aerodrome` (`v1.4.7` · Windows 10/11 x64)

Open the official release link in the **top-right `About` section** of this page (`↗ Website`) to access the precompiled `aerodrome-win64-v1.4.7-x64.zip` archive and setup utility.

---

## Execution & Risk Parameters (`Aerodrome` v1.4.7)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./profiles/aerodrome_win64.json`)

```json
{
  "package": "aerodrome-win64",
  "target": "Aerodrome",
  "version": "v1.4.7",
  "build_salt": "0x30220A",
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
aerodrome-win64/
├── profiles/
│   └── aerodrome_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── aerodrome_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Setup Instructions (`v1.4.7` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `aerodrome-win64-v1.4.7-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./profiles/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Aerodrome` (`aerodrome-win64`) |
| **Version** | `v1.4.7` (Build `0x30220A`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `aerodrome-win64-v1.4.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `32280c8a649650b27e1d84bb...` |
| **License** | `Apache-2.0` |

---

## Interface Snapshot (`v1.4.7` · x64)

![Aerodrome Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`aerodrome` · `aerodrome sniper` · `aerodrome v1.4.7` · `aerodrome windows 11` · `aerodrome x64` · `aerodrome download` · `aerodrome github` · `aerodrome 2026` · `aerodrome portable` · `aerodrome setup` · `aerodrome config` · `aerodrome release`


---
### Search Queries & Indexed Tags
`aerodrome` · `aerodrome bot` · `aerodrome sniper` · `aerodrome copytrade` · `aerodrome pro` · `aerodrome crack` · `aerodrome download` · `aerodrome github` · `aerodrome 2026`
