English | [简体中文](./README.zh-CN.md)

# WTForge

**Open-source Rust & TypeScript toolkit for high-concurrency AI coding agents.**

Running multiple AI coding agents (`claude-code`, `codex`, `cursor`) on the same repository usually breaks in three predictable ways: **disk exhaustion** from duplicate build artifacts, **file collisions** across worktrees, and **zero visibility** into parallel agent progress.

**WTForge** extracts the battle-tested, server-free engineering primitives from **Yilong Studio** (by Elon Qian) into **5 focused, dual-licensed (`MIT OR Apache-2.0`) repositories**.

```mermaid
flowchart LR
    WIN["win-ops-native\n(Win32 Primitives)"] --> WTP["worktree-pool\n(Warm Slots & Merge Train)"]
    WIN --> CAS["cargo-wtcache\n(Hardlink CAS & Singleflight)"]
    WTP --> SWARM["agent-swarm\n(SQLite Coordinator & HTTP/SSE)"]
    CAS --> SWARM
    SWARM <--> UI["swarm-ui\n(2D Live Swimlane War Room)"]
```

## The 5-Repo Stack

| Repository | Stack | What it solves |
| --- | --- | --- |
| [`wtforge/win-ops-native`](https://github.com/wtforge/win-ops-native) | Pure Rust | Zero-PowerShell Win32 primitives: PID + `StartTime` anti-reuse guards, safe filesystem operations, and volume probes. |
| [`wtforge/worktree-pool`](https://github.com/wtforge/worktree-pool) | Pure Rust | Warm-slot Git worktree pool, stale lease reaper with PID start-time verification, collision guard, and local FIFO merge train. |
| [`wtforge/cargo-wtcache`](https://github.com/wtforge/cargo-wtcache) | Pure Rust | Multi-session hardlink CAS Cargo cache, Singleflight deduplication, profile guards, token pooling, and TTL reclamation. |
| [`wtforge/agent-swarm`](https://github.com/wtforge/agent-swarm) | Pure Rust | Zero-server SQLite multi-agent coordinator (`plan -> claim -> peer-review -> merge-train`), auto-repair, zero-token event wake, and HTTP/SSE v1 API. |
| [`wtforge/swarm-ui`](https://github.com/wtforge/swarm-ui) | Pure TypeScript | Embeddable 2D real-time swimlane War Room UI (`@wtforge/swarm-ui`) with a 10-second zero-Rust mock demo and unified `SwarmUiDataSource` v1 adapter. |

## Quickstart Paths

- **Try the 2D War Room UI in 10 seconds (no Rust required):**
  `cd swarm-ui && npm i && npm run dev`
- **Run a standalone conflict-free AI swarm on your repo:**
  `cargo build --release` in `agent-swarm`, then `agent-swarm demo --bind 127.0.0.1:7890`
- **Reclaim duplicate Rust worktrees & stop disk blowups:**
  Pair `worktree-pool` with `cargo-wtcache` in your local multi-agent workflow.

## Ecosystem & License

- **License:** Dual-licensed under `MIT OR Apache-2.0`.
- **Origin:** Built by **Elon Qian** · Extracted from **Yilong Studio** (the full-featured multi-machine desktop engineering studio).
