# Landing Page Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign the leanagents.dev landing page to be visual-first with a big numbers comparison strip, condensed text, and a new /journey/ page adapted from the briefing document.

**Architecture:** Hugo content pages with a custom stats shortcode, raw HTML blocks for the two-track cards, and Blowfish's built-in `figure` and `button` shortcodes. Custom CSS in `assets/css/custom.css` handles the stats strip and card styling. The Journey page is a standard Blowfish content page.

**Tech Stack:** Hugo, Blowfish theme v2.102.0, custom CSS, Hugo shortcodes

---

### Task 1: File housekeeping — rename and move images

**Files:**
- Move: `content/Gemini_Generated_ESP32.png` → `static/img/esp32-board.png`
- Move: `content/Gemini_Generated_Journey.png` → `content/journey/journey-hero.png`
- Delete: `content/vishnu-mohanan-yC_7U1g3Kvs-unsplash.jpg` (unused Raspberry Pi Pico image)

- [ ] **Step 1: Create the journey content directory**

Run:
```bash
mkdir -p content/journey
```

- [ ] **Step 2: Move the ESP32 image to static directory**

The ESP32 image is referenced via raw HTML (not a Hugo shortcode),
so it must be served as a static file rather than a page resource.

Run:
```bash
mkdir -p static/img
mv content/Gemini_Generated_ESP32.png static/img/esp32-board.png
```

- [ ] **Step 3: Move the Journey hero image**

Run:
```bash
mv content/Gemini_Generated_Journey.png content/journey/journey-hero.png
```

- [ ] **Step 4: Remove the unused Raspberry Pi Pico image**

Run:
```bash
rm content/vishnu-mohanan-yC_7U1g3Kvs-unsplash.jpg
```

- [ ] **Step 5: Verify file layout**

Run:
```bash
find content -maxdepth 2 -type f \( -name "*.png" -o -name "*.jpg" \) | sort
```

Expected output (content images only — ESP32 is now in static/img/):
```
content/journey/journey-hero.png
content/lean_agents_hero.png
content/projects/docsclaw/featured.png
content/projects/esp-claw/featured.jpg
content/projects/esp-claw/original-banner.jpg
content/projects/mimiclaw/featured.png
content/projects/mimiclaw/original-banner.png
content/projects/openfang/featured.png
content/projects/openfang/original-logo.png
content/projects/picoclaw/featured.jpg
content/projects/picoclaw/original-banner.jpg
content/projects/wireclaw/featured.png
content/projects/zeroclaw/featured.png
```

- [ ] **Step 6: Commit**

Run:
```bash
git add static/img/esp32-board.png content/journey/journey-hero.png
git rm content/Gemini_Generated_ESP32.png content/Gemini_Generated_Journey.png content/vishnu-mohanan-yC_7U1g3Kvs-unsplash.jpg
git commit -s -m "chore: rename and organize image assets for landing page redesign

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```

---

### Task 2: Create the stats strip shortcode and CSS

**Files:**
- Create: `layouts/shortcodes/stats.html`
- Modify: `assets/css/custom.css`

- [ ] **Step 1: Create the shortcodes directory**

Run:
```bash
mkdir -p layouts/shortcodes
```

- [ ] **Step 2: Create the stats shortcode**

Create `layouts/shortcodes/stats.html` with this content:

```html
<div class="stats-strip">
  {{ range .Params.items }}
  <div class="stats-card">
    <div class="stats-value">{{ .value }}</div>
    <div class="stats-label">{{ .label }}</div>
    <div class="stats-comparison">{{ .comparison }}</div>
    <div class="stats-multiplier">{{ .multiplier }}</div>
  </div>
  {{ end }}
</div>
```

- [ ] **Step 3: Add stats strip and two-track card CSS**

Replace the full contents of `assets/css/custom.css` with:

```css
/* Preserve existing text alignment overrides */
.text-center > .prose p,
.text-center > .prose ul,
.text-center > .prose ol,
.text-center > .prose table,
.text-center > .prose blockquote,
.text-center > .prose .alert,
.text-center > .prose .github-card-container {
  text-align: left;
}

/* Stats strip */
.stats-strip {
  display: flex;
  gap: 0;
  margin: 1.5rem 0;
  border-radius: 0.75rem;
  overflow: hidden;
}

.stats-card {
  flex: 1;
  background: rgb(var(--color-neutral-800));
  padding: 1.5rem 0.75rem;
  text-align: center;
  border-right: 1px solid rgb(var(--color-neutral-700));
}

.stats-card:last-child {
  border-right: none;
}

.stats-value {
  font-size: 2.2em;
  font-weight: 800;
  color: rgb(var(--color-primary-400));
  line-height: 1;
}

.stats-label {
  color: rgb(var(--color-neutral-300));
  font-size: 0.8em;
  margin-top: 0.375rem;
  font-weight: 500;
  text-transform: uppercase;
}

.stats-comparison {
  color: rgb(var(--color-neutral-200));
  font-size: 0.85em;
  margin-top: 0.25rem;
}

.stats-multiplier {
  margin-top: 0.5rem;
  font-size: 0.85em;
  font-weight: 700;
  color: rgb(var(--color-secondary-400));
}

/* Responsive: stack to 2x2 on mobile */
@media (max-width: 640px) {
  .stats-strip {
    flex-wrap: wrap;
  }
  .stats-card {
    flex: 1 1 50%;
    border-bottom: 1px solid rgb(var(--color-neutral-700));
  }
  .stats-card:nth-child(2) {
    border-right: none;
  }
  .stats-card:nth-child(3),
  .stats-card:nth-child(4) {
    border-bottom: none;
  }
}

/* Two-track cards */
.two-tracks {
  display: flex;
  gap: 0.75rem;
  margin: 1.5rem 0;
}

.track-card {
  flex: 1;
  background: rgb(var(--color-neutral-800));
  border-radius: 0.5rem;
  padding: 1rem;
  text-align: center;
}

.track-icon {
  font-size: 1.4em;
  margin-bottom: 0.25rem;
}

.track-icon img {
  width: 48px;
  height: 48px;
  border-radius: 8px;
  object-fit: cover;
  display: inline-block;
}

.track-title {
  color: rgb(var(--color-neutral-100));
  font-weight: 600;
  font-size: 0.9em;
}

.track-desc {
  color: rgb(var(--color-neutral-300));
  font-size: 0.8em;
  margin-top: 0.25rem;
}

@media (max-width: 640px) {
  .two-tracks {
    flex-direction: column;
  }
}

/* CTA button row */
.cta-row {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  flex-wrap: wrap;
  margin: 1.5rem 0;
}
```

- [ ] **Step 4: Verify Hugo can find the shortcode**

Run:
```bash
ls layouts/shortcodes/stats.html
```

Expected: the file exists.

- [ ] **Step 5: Commit**

Run:
```bash
git add layouts/shortcodes/stats.html assets/css/custom.css
git commit -s -m "feat: add stats strip shortcode and landing page CSS

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```

---

### Task 3: Update site configuration

**Files:**
- Modify: `config/_default/params.toml` (line 17: change `layout = "background"` to `layout = "page"`)
- Modify: `config/_default/menus.en.toml` (add Journey nav entry)

- [ ] **Step 1: Switch homepage layout to `page`**

In `config/_default/params.toml`, change:

```toml
[homepage]
layout = "background"
```

to:

```toml
[homepage]
layout = "page"
```

- [ ] **Step 2: Add Journey to the navigation menu**

In `config/_default/menus.en.toml`, add a new entry between Manifesto (weight 10) and Projects (weight 20):

```toml
[[main]]
name = "Journey"
pageRef = "journey"
weight = 15
```

- [ ] **Step 3: Commit**

Run:
```bash
git add config/_default/params.toml config/_default/menus.en.toml
git commit -s -m "config: switch homepage layout to page, add Journey nav entry

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```

---

### Task 4: Rewrite the landing page content

**Files:**
- Rewrite: `content/_index.md`

- [ ] **Step 1: Rewrite the landing page**

Replace the full contents of `content/_index.md` with:

```markdown
---
title: "Lean Agents"
description: "Resource-efficient AI agent runtimes. From 9 MiB on Kubernetes to 180 KiB on an ESP32."
---

{{< figure src="lean_agents_hero.png" alt="Three lean agents collaborating — analyzing data, writing code, and designing architecture" class="mx-auto max-w-2xl" nozoom=true >}}

{{< stats items=`[
  {"value": "10 MiB", "label": "Lean Agent Pod", "comparison": "vs 300 MiB traditional", "multiplier": "30×"},
  {"value": "5,000", "label": "Agents per 50 GiB", "comparison": "vs 100 traditional", "multiplier": "50×"},
  {"value": "0", "label": "Runtime Deps", "comparison": "vs Python + pip + OS pkgs", "multiplier": "Static binary"},
  {"value": "10 ms", "label": "Startup Time", "comparison": "vs seconds", "multiplier": "Instant"}
]` >}}

## The problem

AI agent frameworks are built for prototyping, not production. A
typical Python agent pod consumes 200--500 MiB. At that footprint,
100 agents need 50 GiB. Meanwhile, an ESP32 has 520 KiB total ---
Python can't even fit.

## The insight

AI coding assistants eliminated the productivity gap between compiled
and interpreted languages. The tradeoff that justified heavy runtimes
no longer exists --- but the 20--50× resource penalty remains.

<div class="two-tracks">
  <div class="track-card">
    <div class="track-icon">☁️</div>
    <div class="track-title">Scale Out</div>
    <div class="track-desc">Kubernetes · Cloud<br>Memory cost × 1000s of pods</div>
  </div>
  <div class="track-card">
    <div class="track-icon">
      <img src="/img/esp32-board.png" alt="ESP32 microcontroller board">
    </div>
    <div class="track-title">Scale Down</div>
    <div class="track-desc">Microcontrollers · Edge<br>Physical RAM limits (KiB)</div>
  </div>
</div>

<div class="cta-row">

{{< button href="/manifesto/" >}}
Read the manifesto
{{< /button >}}

{{< button href="/projects/" >}}
View projects
{{< /button >}}

{{< button href="/journey/" >}}
The journey
{{< /button >}}

</div>
```

- [ ] **Step 2: Verify Hugo builds without errors**

Run:
```bash
hugo --gc 2>&1 | tail -5
```

Expected: build succeeds with no errors. Warnings about missing pages are fine at this point (journey page not created yet).

- [ ] **Step 3: Commit**

Run:
```bash
git add content/_index.md
git commit -s -m "feat: rewrite landing page with visual-first design

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```

---

### Task 5: Create the Journey page

**Files:**
- Create: `content/journey/_index.md`
- Exists: `content/journey/journey-hero.png` (moved in Task 1)

The Journey page is adapted from `briefing-agentic-runtime.md`. Remove
DocsClaw-specific sections and interview talking points. Keep the
narrative arc and comparison data. Rewrite for a public audience.

- [ ] **Step 1: Create the Journey page content**

Create `content/journey/_index.md` with:

```markdown
---
title: "The journey"
description: "How AI agents evolved from magic tricks to production infrastructure."
showDate: false
showReadingTime: true
showAuthor: false
showBreadcrumbs: true
showTableOfContents: true
---

{{< figure src="journey-hero.png" alt="The evolution of AI agents: from individual magic to framework complexity to lean runtimes" class="mx-auto max-w-3xl" nozoom=true >}}

{{< lead >}}
The conversation about AI agents has shifted three times in three
years --- from "what can they do?" to "how do we orchestrate them?"
to "how do we run them in production?"
{{< /lead >}}

## Phase 1: Magic (2023--2024)

Early adopters discovered that LLMs with tool access could do
remarkable things. Cursor, GitHub Copilot, ChatGPT plugins ---
individual developers experienced what felt like a productivity
superpower. One agent, one engineer, full machine access.

The conversation was about **capability**: what CAN agents do?

## Phase 2: Frameworks (2024--2025)

Teams started building with LangChain, CrewAI, AutoGen, and similar
frameworks. The focus shifted to multi-agent orchestration, RAG
pipelines, and complex workflows.

But each agent is a full Python or Node.js runtime --- pip install,
shell access, network reach. The agent can install packages, download
code, curl arbitrary endpoints. Fine for five agents in a lab.
Terrifying for 500 in production.

## Phase 3: Runtime (2025--2026)

The question shifts from "what can an agent do?" to "what SHOULD an
agent do?" This is the crossing-the-chasm moment.

Business users don't need agents that write code, install packages,
or browse the web. They need agents that summarize reports, review
documents, and answer domain questions --- with guardrails that an
admin controls.

## The problem with today's agents

Today's agentic frameworks are built for and by software engineers.
They assume the user is technical, full filesystem and network access
is acceptable, the agent should be maximally capable, and one or a
few agents serve the whole team.

This doesn't scale. When you want to deploy 100 or 1,000 agents
across an organization --- each serving different teams, different
roles, different compliance requirements --- you need a fundamentally
different approach.

**The attack surface problem.** A typical Python-based agent runtime
ships with curl, pip, a shell, and a full standard library. An
adversarial prompt can instruct the agent to install a package,
download a script, or exfiltrate data via HTTP. Guardrails are
prompt-level (easy to bypass), not infrastructure-level (hard to
bypass).

**The resource problem.** A Python or TypeScript-based agent pod on
Kubernetes consumes 200--500 MiB of memory. At that footprint,
running 100 agents costs 50 GiB of cluster memory. Running 1,000 is
impractical.

## By the numbers

| Metric | Traditional frameworks | Lean agents |
| --- | --- | --- |
| Pod memory | ~200--300 MiB | ~10 MiB |
| Agents per 50 GiB | ~100 | ~5,000 |
| Runtime deps | Python, pip, OS packages | None (static binary) |
| Startup time | Seconds | Milliseconds |
| Attack surface | Shell, network, filesystem | Configured tools only |
| Skill delivery | pip install, git clone | Signed OCI images |

## The key insight

> We're moving from agents-for-engineers to agents-for-everyone. That
> requires treating the agent runtime like infrastructure, not an
> application. Small, constrained, auditable, deployable at scale.

The agents we use today --- Claude Code, Cursor, Goose --- are
powerful precisely because they have full access to the developer's
machine. That power is the wrong model for business users. A document
summarization agent for the legal team should not be able to install
Python packages. An HR policy reviewer should not have shell access.

Lean agents invert the control model: instead of a powerful agent
that you try to constrain with prompts, you start with a minimal
agent and add only the capabilities it needs --- as auditable, signed
skill images.

---

{{< button href="/manifesto/" >}}
Read the manifesto
{{< /button >}}

{{< button href="/projects/" >}}
View projects
{{< /button >}}
```

- [ ] **Step 2: Verify Hugo builds successfully**

Run:
```bash
hugo --gc 2>&1 | tail -5
```

Expected: build succeeds with no errors.

- [ ] **Step 3: Commit**

Run:
```bash
git add content/journey/_index.md
git commit -s -m "feat: add Journey page with agent evolution narrative

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```

---

### Task 6: Visual verification

**Files:** None (read-only testing)

- [ ] **Step 1: Start the Hugo dev server**

Run:
```bash
hugo server -D
```

- [ ] **Step 2: Verify landing page in browser**

Open `http://localhost:1313/` and check:
- Title "Lean Agents" displays at the top
- Hero image (3 agents) renders below the title
- Stats strip shows 4 cards in a horizontal row with readable text
- "vs" comparison lines are clearly visible (WCAG AA contrast)
- Problem and insight sections appear as short paragraphs
- Two-track cards display side-by-side with ☁️ and ESP32 image
- Three CTA buttons are centered and functional
- Clicking each button navigates to the correct page

- [ ] **Step 3: Verify Journey page**

Open `http://localhost:1313/journey/` and check:
- Hero image (evolution illustration) renders at top
- Lead text displays below the image
- Three phases are readable with proper headings
- Comparison table renders correctly
- CTA buttons at bottom link to manifesto and projects
- "Journey" appears in the nav bar between Manifesto and Projects

- [ ] **Step 4: Verify responsive layout**

Resize the browser to mobile width (~375px) and check:
- Stats strip stacks to 2×2 grid
- Two-track cards stack vertically
- CTA buttons wrap properly

- [ ] **Step 5: Fix any issues found**

If any visual issues are found, fix them in the appropriate file
(likely `assets/css/custom.css` or content files) and verify again.

- [ ] **Step 6: Final commit (if any fixes were made)**

Run:
```bash
git add -A
git commit -s -m "fix: address visual issues found during verification

Assisted-By: Claude (Anthropic AI) <noreply@anthropic.com>"
```
