---
marp: true
theme: redhat-dark
paginate: true
header: ""
footer: "Red Hat — Lean Agents"
---

<!-- _class: section-title -->

# Not All Agents Need a <span class="accent">Swiss Army Knife</span>

Why production agents don't need a Python runtime,
a shell, and the kitchen sink

Pavel Anni · Office of the CTO · Red Hat

<span class="tag">leanagents</span> <span class="tag">openshift</span> <span class="tag">go</span>

<!--
Swiss Army Knife = universal metaphor for "does everything."
Verbal option: mention MacGyver as a cultural reference if
the audience skews US/older — "your HR analyst doesn't need
to be MacGyver." Consider adding a MacGyver still image here.
Timing: ~45s
-->

---

# Everyone Is Building <span class="accent">Agents</span>

- The agentic AI wave is here — every team wants AI assistants
- Python and TypeScript frameworks dominate: LangChain, CrewAI, Claude Code, OpenAI Agents SDK
- Engineers design agents for **their own needs**: code generation, git, testing, debugging
- These agents are powerful — and that's the right choice for developers

<!--
Acknowledge the status quo without dismissing it.
The audience builds on these frameworks — don't alienate them.
Timing: ~60s
-->

---

<!-- _class: section-title -->

# <span class="accent">200–500 MiB</span> × 1,000 Agents = A Problem

A typical Python/TypeScript agent pod consumes 200–500 MiB
on a Kubernetes cluster. Now multiply by the number of
business users who need agents.

<!--
This is the first tension slide. Let the number do the work.
Source: measured on OpenShift — Claude Code ~500 MiB,
LangChain agent ~250 MiB, CrewAI ~300 MiB.
Timing: ~45s
-->

---

# Every Agent Is a <span class="accent">Full Dev Environment</span>

- Python runtime, pip, virtualenv — all installed in the container
- Node.js, npm, node_modules — same story for TypeScript agents
- A malicious skill can `import subprocess` and run anything
- The attack surface **scales linearly** with the agent count
- Business users don't need any of this, but they inherit all of it

<!--
Stress the security angle — this resonates with platform teams.
Expanded table (for verbal): Python → arbitrary code exec,
pip → supply chain attacks, Shell → command injection,
Git → credential exposure.
Timing: ~60s
-->

---

# "But Python Is <span class="accent">Faster</span> to Develop In"

- Python's advantage was always **development velocity**
- We accepted the performance penalty for faster iterations
- Now AI agents write applications in minutes — in **any language**
- Go, Rust, C++ — the barrier to compiled languages is gone
- The velocity argument no longer justifies the efficiency cost

<!--
This is the provocative turn. The audience will push back here —
that's the point. The claim is specific: AI-assisted development
erases the iteration speed gap between Python and compiled languages.
Don't overstate — say "the barrier is much lower" not "it's zero."
Timing: ~60s
-->

---

<!-- _class: section-title -->

# <span class="accent">~10 MiB</span> Per Agent Pod

One DocsClaw agent on OpenShift. Full agentic loop.
20–50× less memory than a Python equivalent.

<!--
The reveal moment. Let the number breathe.
Source: measured on OpenShift, demo-log-2026-05-12.md
Running pod: ~11 MiB, idle: ~9 MiB
Timing: ~30s — just the stat, no explanation yet
-->

---

# Two Classes of Agents, Not a <span class="accent">Replacement</span>

- **Developer agents** — full-featured, code execution, git, tests, IDE integration
- **Production agents** — lean, task-specific, no interpreter, no dev tools

| Task | Needs code execution? | Agent class |
|---|---|---|
| Resume screening | No | Production (lean) |
| Contract analysis | No | Production (lean) |
| Security triage | No | Production (lean) |

Match the agent to the task, not to the developer's IDE.

<!--
This is the key reframing — we're not replacing anything.
We're introducing a new class for workloads that don't need
a full dev environment. Platform teams should support both.
Timing: ~75s
-->

---

# Lean Doesn't Mean <span class="accent">Weak</span>

DocsClaw is a single Go binary with full agentic capabilities:

- **Agentic loop** — iterative tool-use, up to 10 rounds per task
- **MCP client** — connect to any Model Context Protocol server
- **Skills** — loadable SKILL.md modules, OCI-packaged for distribution
- **RAG search** — semantic search against Weaviate (or other vector DBs)
- **Chat interface** — Open WebUI, terminal TUI, or A2A protocol

All of this in ~10 MiB. No Python. No Node.js. No interpreter.

<!--
Counter the "lean = toy" objection with a feature list.
These are real production capabilities, not a proof of concept.
Timing: ~75s
-->

---

# Python Agent vs <span class="accent">Lean</span> Agent

| | Python/TS agent | Lean agent (Go) |
|---|---|---|
| **Memory per pod** | 200–500 MiB | ~10 MiB |
| **Startup time** | 2–5 seconds | <100 ms |
| **Attack surface** | Python + pip + shell | Static binary only |
| **Container image** | 500 MiB–1.5 GiB | ~15 MiB (scratch) |

<!--
The comparison table is the most shareable slide in the deck.
Make sure the numbers are defensible — they come from
actual measurements on OpenShift.
Timing: ~60s
-->

---

# Same Binary, Different <span class="accent">ConfigMap</span>

No code changes, no rebuilds — just swap the ConfigMap.

- `system-prompt.txt` — agent personality and instructions
- `agent-config.yaml` — tools, RAG backend, loop settings
- `agent-card.json` — A2A protocol metadata

One binary → ConfigMap per persona → deploy as many agent types as you need.

<!--
The ConfigMap-driven approach is what makes this scalable.
Show that the same binary becomes an HR agent, a finance agent,
or a security agent just by changing the ConfigMap.
Timing: ~60s
-->

---

# 16 Agents, <span class="accent">Under 200 MiB</span> Total

Three parallel scenarios on OpenShift:

| Scenario | Agents | Task | Parallelism |
|---|---|---|---|
| **HR screening** | 10 | Score 100 resumes | 10 × 10 fan-out |
| **Finance audit** | 5 | Contracts vs invoices | 5 vendors |
| **Security triage** | 1 | CVEs + asset inventory | Multi-doc |

<!-- TODO: add screenshot of the batch demo dashboard -->

<!--
This is the proof slide. The demo is real and reproducible.
Source: demo/batch/, demo-log-2026-05-12.md
Timing: ~75s
-->

---

# Secure by Default on <span class="accent">OpenShift</span>

- **Non-root user** — no privilege escalation
- **Read-only root filesystem** — no writes outside workspace
- **Dropped ALL capabilities** — minimal kernel access
- **No Python, no pip, no shell scripting** — nothing to exploit
- **Health probes** — liveness and readiness on port 8100
- **Prometheus metrics** — token usage, latency, cache hits

<!--
Platform teams care deeply about security posture.
This slide shows that lean agents are OpenShift-native citizens,
not afterthoughts that need hardening.
Timing: ~60s
-->

---

# Three LLM Providers, <span class="accent">Zero Lock-In</span>

- **Anthropic** — Claude Sonnet, Claude Haiku
- **OpenAI** — GPT-4o, GPT-4o-mini
- **LiteLLM / MaaS** — Qwen, Llama, Mistral, any open-source model

Swap provider with a single env var — no code changes.

Run proprietary models for complex tasks, open-source for bulk processing.

<!--
Important for the platform audience — they need to support
multiple model providers and avoid vendor lock-in.
LiteLLM proxy enables running any model on their infra.
Timing: ~60s
-->

---

# Where Lean Agents Fit in <span class="accent">Your Platform</span>

- Developer agents and production agents **coexist**
- Claude Code, Copilot, Cursor — keep them for engineering teams
- Lean agents for **business automation at scale**
- Same LLM APIs, same MCP ecosystem, same skills format
- ConfigMap-driven: platform team controls what each agent can do

<!-- TODO: add architecture diagram showing both agent classes
     on the same platform -->

<!--
The closing argument: this isn't either/or.
Platform teams can offer both classes of agents from the
same infrastructure, with the same observability and governance.
Timing: ~60s
-->

---

<!-- _class: section-title -->

# What We Need From <span class="accent">You</span>

- **Try it** — deploy a lean agent alongside your existing stack
- **Tell us** what's missing — which integrations matter most?
- **Challenge us** — where does the lean approach fall short?

We want your feedback to make lean agents a first-class citizen
on your platform.

[DocsClaw](https://docsclaw.dev) · [Lean Agents](https://leanagents.dev)

<!--
End with a clear ask. The goal is engagement and feedback,
not a sales pitch.
Timing: ~45s
-->
