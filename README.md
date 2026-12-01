<p align="center">
  <a href="https://mahekara.vercel.app/">
    <img src="./assets/hero.svg" width="100%" alt="Mahek Ara — AI engineer and software builder" />
  </a>
</p>

<p align="center">
  <a href="https://mahekara.vercel.app/">portfolio</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/mahekara28/context-relay">context relay</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/mahekara28/HandoffGuard">handoffguard</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/mahekara28/regra">regra</a>
</p>

## `~/about`

I’m an AI engineer interested in the parts around the model call: context, state, verification, and the point where a person should stay in control. I build local tools that make agent workflows easier to inspect and harder to accidentally misuse.

## `~/systems`

<a href="https://github.com/mahekara28/context-relay">
  <img src="./assets/context-relay.svg" width="100%" alt="Context Relay — reviewed context handoffs between coding agents" />
</a>

Move reviewed work between Claude Code, Codex, OpenCode, and Goose. Context Relay separates capture, review, and delivery, then checks the source revision, files, and recipient before a handoff is accepted. [npm beta](https://www.npmjs.com/package/@mahekara28/context-relay) · [walkthrough](https://mahekara28.github.io/context-relay/)

<a href="https://github.com/mahekara28/HandoffGuard">
  <img src="./assets/handoff-guard.svg" width="100%" alt="HandoffGuard — evidence and human approval before an agent handoff is released" />
</a>

Review an agent handoff against its source before another agent acts. HandoffGuard verifies cited evidence locally, keeps human approval in the release path, and invalidates approval when the handoff changes. [five-step release check](https://github.com/mahekara28/HandoffGuard/blob/main/docs/assets/release-check.json) · [demo](https://mahekara28.github.io/HandoffGuard/)

<a href="https://github.com/mahekara28/regra">
  <img src="./assets/regra.svg" width="100%" alt="REGRA — executable verification for AI code repairs" />
</a>

Test a repair without losing the behavior around it. REGRA runs reviewed cases against the original and repaired code, stores the proof locally, and can verify full repositories in clean Git snapshots. [demo](https://mahekara28.github.io/regra/)

## `~/build-notes`

I prefer small systems with visible state, explicit review steps, and tests that exercise the real CLI, MCP, storage, and browser boundaries.
