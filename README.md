# MasterStack Factory Kit (copy 1)

A Rust embedded "factory kit" (MasterStack Universal) targeting small devices — Cortex-M4, ESP32-C3, and MIPS routers, plus host builds — with signed over-the-air updates and an LLM-swarm configuration.

## What's inside

- `Cargo.toml`, `rust-toolchain.toml`, `.cargo/config.toml` — the Rust workspace and pinned toolchain.
- `justfile` — the task runner: `just flash-both SSID PASS` (flash devices), `just leader-watch` (mDNS + OTA + LLM swarm).
- `include/master_stack.h` — the generated C header (cbindgen, configured in `cbindgen.toml`).
- `config/llm_swarm.toml` — swarm configuration.
- `partitions_ota.csv` — the OTA partition layout.
- `ARCHITECTURE.pdf` — the architecture document.
- `.github/workflows/` — CI.

## Tech

Rust (embedded targets), just, cbindgen.

## Status

Factory-kit snapshot. See `ARCHITECTURE.pdf` before building.
