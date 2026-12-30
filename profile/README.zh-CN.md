[English](./README.md) | 简体中文

# WTForge

**面向高并发 AI 编程代理的开源 Rust & TypeScript 工程套件。**

在同一个代码仓里并发运行多个 AI 编程代理（`claude-code`、`codex`、`cursor`），往往会卡在三个共性痛点：**重复编译产物打爆磁盘**、**并行工作树改撞车**、**缺少实时可视化与互审护栏**。

**WTForge** 将来自 **一龙（Yilong Studio）**（by Elon Qian）经高强度实战验证的底层能力，提炼为 **5 个边界清晰、零中心服务器依赖、采用 `MIT OR Apache-2.0` 双许可协议的独立开源仓**。

```mermaid
flowchart LR
    WIN["win-ops-native\n(Win32 原生原语)"] --> WTP["worktree-pool\n(暖槽池与本地合并列车)"]
    WIN --> CAS["cargo-wtcache\n(硬链接 CAS 与防重编译)"]
    WTP --> SWARM["agent-swarm\n(SQLite 协调器与 HTTP/SSE)"]
    CAS --> SWARM
    SWARM <--> UI["swarm-ui\n(2D 实时泳道作战室)"]
```

## 5 仓全景矩阵

| 仓库 | 技术栈 | 核心价值 |
| --- | --- | --- |
| [`wtforge/win-ops-native`](https://github.com/wtforge/win-ops-native) | 纯 Rust | 零 PowerShell 的 Win32 原生原语：`(PID, StartTime)` 防复用校验、安全文件操作与磁盘卷探测。 |
| [`wtforge/worktree-pool`](https://github.com/wtforge/worktree-pool) | 纯 Rust | Git 工作树暖槽池、防 PID 复用陈旧租约回收器、并发路径冲突守卫与本地 FIFO 合并列车。 |
| [`wtforge/cargo-wtcache`](https://github.com/wtforge/cargo-wtcache) | 纯 Rust | 多会话并发硬链接 CAS 构建缓存、Singleflight 去重、配置指纹守卫、令牌池与 TTL 回收。 |
| [`wtforge/agent-swarm`](https://github.com/wtforge/agent-swarm) | 纯 Rust | 零外部数据库 SQLite 多代理协调器（`plan → claim → peer-review → merge-train`）、失败自动返修、零算力事件唤醒与 HTTP/SSE v1 接口。 |
| [`wtforge/swarm-ui`](https://github.com/wtforge/swarm-ui) | 纯 TypeScript | 可嵌入的 2D 实时泳道作战室 UI 壳（`@wtforge/swarm-ui`），内置 10 秒零 Rust Mock 演示与统一 `SwarmUiDataSource` v1 适配契约。 |

## 快速上手

- **10 秒纯前端体验 2D 作战室（无需 Rust）：**
  `cd swarm-ui && npm i && npm run dev`
- **单机零服务起跑 AI 工程军团：**
  在 `agent-swarm` 中执行 `cargo build --release`，然后运行 `agent-swarm demo --bind 127.0.0.1:7890`
- **告别多会话并发 Rust 爆盘：**
  将 `worktree-pool` 与 `cargo-wtcache` 组合接入你的本地工作流。

## 生态与协议

- **开源协议：** `MIT OR Apache-2.0` 双许可。
- **出品来源：** 由 **Elon Qian** 构建 · 核心工程能力提炼自全功能闭源工作台 **一龙（Yilong Studio）**。
