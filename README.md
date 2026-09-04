<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="GottenZZP — AI agent systems, multi-agent simulation, and technical storytelling" />
</p>

<p align="center">
  <a href="https://space.bilibili.com/383863169">Bilibili</a>
  ·
  <a href="https://blog.csdn.net/SPAN_ZP">Writing</a>
</p>

<p align="center">
  <strong>I build AI systems that move from evidence to execution.</strong><br />
  Agent workflows · Multi-agent simulation · Developer tools · Visual technical education
</p>

## What I build

| AI systems | Simulation & evaluation | Technical storytelling |
| --- | --- | --- |
| Inspectable agent workflows with bounded tools, explicit state, and human approval gates. | Deterministic environments and reproducible evaluations for understanding what agents actually do. | Chinese technical explainers that turn difficult ML ideas into causal, visual stories. |

## 🏝️ Flagship project — AI Survival Island

<p align="center">
  <img src="./assets/ai-survival-island.png" width="100%" alt="Top-down view of the AI Survival Island simulation" />
</p>

An in-browser multi-agent survival and social simulation where eight AI-driven residents perceive a limited world, form high-level intentions, remember experiences, and act under real survival constraints.

`TypeScript` · `Phaser 3` · `Vite` · `Gemini / Vertex AI`

```text
local perception
      ↓
high-level AgentIntent
      ↓
World capability contract
      ↓
deterministic planner + validator
      ↓
EngineAction → receipt → memory
```

The design keeps **World authority** separate from model reasoning: an agent may choose motives, priorities, and language, but it cannot invent capabilities, coordinates, resources, or outcomes. The engine remains responsible for pathfinding, action validation, time, survival, persistence, and the final state transition.

Current engineering themes:

- bounded multi-agent decision scheduling and stale-response rejection;
- spatial perception, private memory, relationships, agendas, and social sessions;
- fixed-timestep simulation with seeded RuleBot regression paths;
- save recovery, debug tooling, failure cases, and evidence-backed acceptance tests.

> **Status:** active private development. A reproducible public-source edition and project README are being prepared before the repository is linked here.

## Now

- Building reliable AI-agent workflows that keep decisions traceable.
- Preparing AI Survival Island for a reproducible public release.
- Making Chinese videos about AI, deep learning, and the engineering behind them.

## How I work

`evidence before claims` · `source-preserving deliverables` · `human approval for consequential actions`

<p align="center">
  <sub>Build it. Test it. Explain it clearly.</sub>
</p>

<!--
PROFILE OWNER CHECKLIST BEFORE PUBLISHING

1. Keep the public GottenZZP/GottenZZP profile repository and its assets maintained.
2. Do not feature an old repository merely to fill space.
3. Link AISurlIsland only after its public edition passes FLAGSHIP_REPO_STANDARD.md.
4. Add concise descriptions, topics, licenses, and social-preview images to featured repos.
5. Pin the same repositories on the profile so the README and native GitHub cards agree.
-->
