# Release & Canonical Source Provenance (`RELEASE.md`)

This showcase repository aggregates stable snapshots under `BSL-1.1` (free for personal/academic/evaluation use; paid `.lic` key for commercial/production/multi-node/OEM use). The canonical engineering sources remain in their respective primary repositories below:

| Bundled Module | Canonical Repository | Branch | Canonical Commit SHA | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`torque-gateway-pro/`** & **`sqlite-wal-state/`** | `git@github.com:nasakib/loom-fabric.git` | `master` | `958535d9` | Upstream source for `loom/torque/`, `loom/gateway/`, and `loom/fabric/state_store.py` |
| **`loom-fabric-enterprise` (Flagship Commercial Extract)** | `git@github.com:nasakib/loom-fabric-enterprise.git` | `main` | `21a50b8` | Standalone downloadable app & installable PWA companion (`v1.4.0`), `/companion` mobile UI, zero-click LAN UDP + Tailscale auto-discovery, game-aware autopilot compute offloading (`detect_local_workload`), Privacy Airlock, HMAC-SHA256 metering, SHA-256 tamper-evident audit ledger, OpenAI + Anthropic proxy, installers, `BUSINESS_PLAN.md`, `FINANCIAL_PLAN.md`, `PRICING.md`, `THREAT_MODEL.md` |
| **`ujit-typemetric-sdk/universal-jit/`** | `git@github.com:nasakib/universal-jit.git` | `main` | `8adb80a` | Zero-dependency C99 JIT compiler engine |
| **`ujit-typemetric-sdk/typemetric-jit/`** | `git@github.com:nasakib/typemetric-jit.git` | `main` | `4cc719e` | Metric type-space optimization, Gonzalez bounds & harmonic LSH (`paper/` + `verification/`) |
| **`clothos-cad-engine/`** | `git@github.com:nasakib/loom-fabric.git` | `master` | `958535d9` | Extracted from `loom/clothos/art/cad_kernel.py` |
| **`kyber-sentinel-suite/`** | `git@github.com:nasakib/kyber-module-leviathan.git` + `loom-fabric` | `main` / `master` | `08a9c1a` / `958535d9` | **Identity note**: `kyber-module-leviathan` (`08a9c1a`) is currently an interactive React/Supabase mathematics curriculum frontend rather than an ML-KEM cryptographic library; paired here with hardware auto-discovery telemetry (`task_manager_telemetry.py`). |

See [UNIFIED_SYSTEMS_ARCHITECTURE.md](UNIFIED_SYSTEMS_ARCHITECTURE.md) for the complete public architecture and monetization boundary.
