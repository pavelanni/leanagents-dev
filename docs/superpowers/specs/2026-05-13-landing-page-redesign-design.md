# Landing page redesign

Visual-first landing page with big numbers comparison, condensed text,
and a new Journey page adapted from the briefing document.

## Goals

- Make the landing page scannable and visually driven
- Let the comparison numbers tell the story at a glance
- Move detailed text to dedicated pages
- Add the briefing's evolution narrative as a new /journey/ page
- Use the hero illustration (3 lean agents) as the main visual

## Site structure (after)

| Path | Status | Purpose |
| --- | --- | --- |
| `/` | Rewrite | Visual landing page |
| `/manifesto/` | Unchanged | Five principles |
| `/projects/` | Unchanged | Project registry |
| `/journey/` | New | 3-phase evolution story |

Nav bar: Manifesto - Projects - Journey

## Landing page layout (top to bottom)

### 1. Hero section

- Title: "Lean Agents" (large, centered)
- No subtitle (removed "From 9 MiB on Kubernetes...")
- Hero image: `content/lean_agents_hero.png` (page bundle resource)
- No tagline below the image; flows directly into the numbers

### 2. Big numbers strip

Four stat cards in a horizontal row, styled with custom CSS.

| Stat | Value | Label | Comparison | Multiplier |
| --- | --- | --- | --- | --- |
| Pod memory | 10 MiB | LEAN AGENT POD | vs 300 MiB traditional | 30x |
| Density | 5,000 | AGENTS PER 50 GiB | vs 100 traditional | 50x |
| Dependencies | 0 | RUNTIME DEPS | vs Python + pip + OS pkgs | Static binary |
| Startup | 10 ms | STARTUP TIME | vs seconds | Instant |

Design requirements:
- Large blue numbers (primary accent color)
- Labels in smaller uppercase text, WCAG AA contrast
- "vs" comparison lines clearly readable (not faded out)
- Multiplier badges in cyan/teal accent
- Responsive: stack to 2x2 grid on mobile

### 3. Condensed problem and insight

Two short paragraphs (~60 words each), adapted from the current
landing page:

**The problem:** AI agent frameworks are built for prototyping, not
production. A typical Python agent pod consumes 200--500 MiB. At that
footprint, 100 agents need 50 GiB. Meanwhile, an ESP32 has 520 KiB
total --- Python can't even fit.

**The insight:** AI coding assistants eliminated the productivity gap
between compiled and interpreted languages. The tradeoff that justified
heavy runtimes no longer exists --- but the 20--50x resource penalty
remains.

### 4. Two tracks cards

Two side-by-side cards replacing the current markdown table:

- **Scale Out** --- ☁️ emoji (keep current approach).
  "Kubernetes - Cloud / Memory cost x 1000s of pods"
- **Scale Down** --- ESP32 photo (`content/Gemini_Generated_Image_2mi3cn2mi3cn2mi3.png`),
  displayed as a small CSS-sized thumbnail (~48--64px, rounded).
  "Microcontrollers - Edge / Physical RAM limits (KiB)"

### 5. CTA buttons

Three buttons in a centered row:
- **Read the manifesto** (primary/filled) -> `/manifesto/`
- **View projects** (outlined) -> `/projects/`
- **The journey** (outlined) -> `/journey/`

### 6. Removed from landing page

- Full manifesto summary (5 principles list) --- lives on /manifesto/
- Project list with descriptions --- lives on /projects/
- "Building a lean agent?" alert box --- can move to /projects/
- Lead shortcode subtitle

## Journey page (`/journey/`)

New content page at `content/journey/_index.md`, adapted from
`briefing-agentic-runtime.md`.

### Hero image

Single illustration at the top of the page capturing the evolution
from heavy, chaotic agent frameworks to clean, minimal runtimes.

Suggested Gemini prompt:

> Create a wide illustration showing a visual evolution from left to
> right. On the left: a single developer at a glowing screen,
> magical sparks around them (the "magic" era). In the center: a
> tangle of interconnected nodes, wires, and frameworks — busy and
> complex (the "frameworks" era). On the right: a clean, minimal
> server rack with a few sleek agents standing beside it, calm and
> organized (the "runtime" era). Style: same as the lean agents
> hero — clean lines, white/light background, cool blue palette
> with subtle orange accents. No text in the image.

Image should be placed in `content/journey/` as a page bundle
resource (e.g., `journey-hero.png`) and rendered via Blowfish's
`figure` shortcode.

### Content structure

1. Lead text introducing the evolution narrative
2. **Phase 1: Magic (2023--2024)** --- early adopters, individual
   productivity, capability focus
3. **Phase 2: Frameworks (2024--2025)** --- LangChain, CrewAI, AutoGen;
   multi-agent orchestration; full runtimes with shell/pip/network
4. **Phase 3: Runtime (2025--2026)** --- crossing the chasm; from
   "what can agents do?" to "what should agents do?"; the lean agent
   approach
5. Comparison table (from briefing's "By the numbers" section)
6. Link back to manifesto and projects

### Adaptation from briefing

- Remove DocsClaw-specific sections (kept generic to the movement)
- Remove interview talking points
- Keep the narrative arc and comparison data
- Rewrite for a public audience (briefing was internal)

## Implementation details

### Stats strip: Hugo shortcode + custom CSS

Create a custom Hugo shortcode `layouts/shortcodes/stats.html` that
renders the four-stat strip. The data lives in `_index.md` as shortcode
parameters, and all styling goes in `assets/css/custom.css`.

This keeps the content file readable and the styling maintainable.

### Homepage layout

Switch the Blowfish homepage layout from `background` to `page` in
params.toml, since we are not using a background image. The hero
image is rendered inline via Blowfish's `figure` shortcode in the
content file.

### ESP32 image for Scale Down card

Use `content/Gemini_Generated_Image_2mi3cn2mi3cn2mi3.png`. Rename to
something semantic (e.g., `esp32-board.png`). Display at ~48--64px
with `border-radius: 8px` via CSS. Hugo image processing can generate
a small thumbnail automatically.

### Navigation update

Add Journey to `config/_default/menus.en.toml` with weight 15
(between Manifesto at 10 and Projects at 20).

## Files changed

| File | Action | Description |
| --- | --- | --- |
| `content/_index.md` | Rewrite | New visual landing page content |
| `content/lean_agents_hero.png` | Exists | Hero image (page bundle) |
| `content/Gemini_Generated_Image_*.png` | Rename | ESP32 image for Scale Down card |
| `content/journey/_index.md` | Create | Journey page from briefing |
| `content/journey/journey-hero.png` | Create | Hero image (Gemini-generated) |
| `layouts/shortcodes/stats.html` | Create | Stats strip shortcode |
| `assets/css/custom.css` | Update | Stats strip and two-track card styling |
| `config/_default/menus.en.toml` | Update | Add Journey nav entry |
| `config/_default/params.toml` | Update | Switch homepage layout to `page` |

## Out of scope

- Favicon (discussed separately, not part of this redesign)
- Changes to manifesto or projects pages
- Mobile-specific layout beyond responsive stacking
