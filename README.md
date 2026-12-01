# Mahek Ara

I’m an AI engineer who builds tools for people working with AI agents.

Most of my recent work starts with the same question: how do you move work between agents, verify what they changed, and keep a person in control when it matters?

## Projects

### [Context Relay](https://github.com/mahekara28/context-relay)

I built Context Relay to move reviewed context between coding agents without copying entire chat histories. It is a local TypeScript/Node app with a CLI, SQLite storage, an MCP server, and adapters for Claude Code, Codex, OpenCode, and Goose.

Capture, review, and delivery are separate steps. The app checks source revisions, referenced files, and recipients before a handoff is accepted. Conflicting instructions have to be resolved explicitly. I’ve published a beta on [npm](https://www.npmjs.com/package/@mahekara28/context-relay), along with an [interactive walkthrough](https://mahekara28.github.io/context-relay/).

### [HandoffGuard](https://github.com/mahekara28/HandoffGuard)

HandoffGuard checks an agent handoff against its original source before another agent acts on it. Gemini produces a structured review, then the application verifies the quoted evidence locally. A person still approves the release, and changing a handoff invalidates its old approval.

The repository contains 32 offline tests and a [recorded five-step release check](https://github.com/mahekara28/HandoffGuard/blob/main/docs/assets/release-check.json). [Watch the workflow](https://mahekara28.github.io/HandoffGuard/).

### [REGRA](https://github.com/mahekara28/regra)

I built REGRA because a patch can fix one failing case and still break the behavior around it. It runs the original and repaired code against the same reviewed cases, stores the results locally, and makes them available through a Node library, CLI, MCP server, and dashboard.

It can also verify a full repository by running frozen tests in clean Git snapshots and recording a separate proof. Its 56-test suite passed locally while I was reviewing this profile. [Explore the demo](https://mahekara28.github.io/regra/).

[Portfolio](https://mahekara.vercel.app/)
