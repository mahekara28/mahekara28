# Mahek Ara

> Reliable AI systems need more than a model call.

I’m an AI engineer building the control plane around agents: reviewed context, executable verification, revision-safe handoffs, and evidence that can be inspected—not just generated.

## Selected systems

### [Context Relay](https://github.com/mahekara28/context-relay)

A local-first system for carrying reviewed work between coding agents. It combines a TypeScript/Node CLI and service, SQLite workbench, MCP delivery, and native capture adapters for Claude Code, Codex, OpenCode, and Goose.

The workflow keeps capture, review, and delivery separate; records provenance; requires explicit conflict resolution; and rejects stale sources, changed files, and wrong recipients. A public beta is available on [npm](https://www.npmjs.com/package/@mahekara28/context-relay), with an [interactive architecture tour](https://mahekara28.github.io/context-relay/).

### [HandoffGuard](https://github.com/mahekara28/HandoffGuard)

A Python/SQLite review and release gate for agent-to-agent instructions. Gemini produces structured findings; exact-quote validation, human approval, and current-revision checks enforce the boundary. Editing a packet supersedes the prior revision, so an old approval cannot release changed instructions.

**Verified evidence:** 32 offline API/SDK tests and [5/5 recorded release-lifecycle checks](https://github.com/mahekara28/HandoffGuard/blob/main/docs/assets/release-check.json). [Watch the workflow](https://mahekara28.github.io/HandoffGuard/).

### [REGRA](https://github.com/mahekara28/regra)

Executable memory for AI code repairs: a Node library, CLI, MCP server, and local evidence dashboard. It reproduces a reviewed failure, checks the repair without sacrificing existing behavior, and stores replayable proof. Repository mode runs frozen tests against clean Git snapshots and fails closed on unstable or mutated evidence.

**Verified in this audit (2026-12-01):** 56/56 tests passed locally, and the TypeScript declarations typechecked. [Explore the demo](https://mahekara28.github.io/regra/).

---

The through-line: schemas over prose-only contracts, human review at release boundaries, local-first state, and tests at the real CLI, MCP, storage, and browser seams.

[Portfolio](https://mahekara.vercel.app/)
