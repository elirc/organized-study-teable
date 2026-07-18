# 03 — Architecture and Patterns

The judgment module. Cartography told you *where*; this tells you *why*, *what it costs*, and *when it fails*.

| File | Focus |
| --- | --- |
| [01-boundaries-and-layers.md](01-boundaries-and-layers.md) | Layer ownership, the v1/v2 split, good boundaries and leaks |
| [02-data-model-and-persistence.md](02-data-model-and-persistence.md) | Meta schema vs dynamic physical tables, transactions, migrations |
| [03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md) | The four validation layers; roles, shares, tokens, IDOR |
| [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md) | Outbox, retries, dead letters, post-commit hooks, queues |
| [05-pattern-catalog.md](05-pattern-catalog.md) | 16 pattern cards — recognition training |
| [06-architecture-critique.md](06-architecture-critique.md) | Strengths, risks, what I'd change — doubles as system-design interview prep |

Read with the code open and argue back. Half the value is discovering where you disagree and having to check.
