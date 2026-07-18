# User Story Build Path

This suite gives you ten real feature stories to build inside Teable. They start with small UI-safe changes and progress toward full-stack, database-aware, architecture-sensitive work.

How to use these stories:

1. Pick the next story in order.
2. Open every file listed under "Files You'll Likely Touch."
3. Read the referenced functions before editing.
4. Implement the smallest working version.
5. Run the relevant test/typecheck command from package scripts.
6. Write a short PR summary explaining user impact, code paths touched, and test evidence.

Difficulty progression:

- Easy: change existing UI or display logic in one or two files.
- Medium-Easy: add UI behavior that reads existing data and follows existing patterns.
- Medium: add new state or API behavior across several files.
- Hard: add full-stack behavior touching frontend, backend, and persistence.
- Expert: design a larger feature with performance, auth, caching, or domain implications.

A story is done when every acceptance criterion is independently verifiable, the changed code follows nearby patterns, and you can explain the flow from UI to data or state. For API changes, "done" includes validation, permission review, and tests.

Use Claude or ChatGPT to get unstuck without getting the solution handed to you:

```text
I'm working on Story X. I'm stuck on Y. Here is what I've tried: Z.
Don't give me the solution. Ask me questions that help me figure it out.
Use the relevant Teable files and line ranges if I provide them.
```

