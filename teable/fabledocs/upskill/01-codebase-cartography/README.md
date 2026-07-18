# 01 — Codebase Cartography

Before you can change a system safely you must know where things live, who owns what, and which paths carry the real traffic. This module builds that map.

| File | What you get | Time |
| --- | --- | --- |
| [01-system-map.md](01-system-map.md) | Monorepo shape, ownership map, public vs private surfaces | 45 min |
| [02-file-reading-order.md](02-file-reading-order.md) | 30 files in reading order, junior/mid/senior paths | 2–4 h |
| [03-domain-glossary.md](03-domain-glossary.md) | Space, Base, Table, Field, View, Record, Op… with code locations | 30 min |
| [04-runtime-and-tooling-map.md](04-runtime-and-tooling-map.md) | pnpm, Vitest, Docker, env boundaries | 30 min |
| [05-key-flows.md](05-key-flows.md) | 7 end-to-end traces — the backbone of the whole curriculum | 4–6 h |

**Transferable skill**: mapping an unfamiliar repo is itself an interview topic ("how do you approach a new codebase?"). The mid-level answer: find the entry points, find the contracts, trace one write path end to end, read the tests. This module is that answer, executed.
