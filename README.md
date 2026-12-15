<p align="center">
  <img src="assets/designed-logo.svg" alt="DESIGNED" width="380" />
</p>

<p align="center">
  A portable frontend design and engineering agent skill for React, Vite, and Tailwind CSS.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
  <img src="https://img.shields.io/badge/Spec-SKILL.md-black?style=flat-square" alt="SKILL.md Spec" />
  <img src="https://img.shields.io/badge/Agents-Antigravity%20%C2%B7%20Claude%20%C2%B7%20Cursor%20%C2%B7%20Codex-18181b?style=flat-square" alt="Antigravity · Claude · Cursor · Codex" />
</p>

## How It Works

<p align="center">
  <img src="assets/designed-flow.svg" alt="Designed 5-Agent Task Routing Pipeline" width="100%" />
</p>

| # | Role | Focus |
| :--- | :--- | :--- |
| `01` | **Product Designer** | Visual hierarchy, `oklch()` contrast, spacing rhythm, tactile micro-interactions. |
| `02` | **Design Architect** | Design tokens, `@container` queries, responsive grids, `loading`/`empty`/`error` states. |
| `03` | **Director of Design** | Product clarity, cognitive load, WCAG accessibility, keyboard focus rings. |
| `04` | **Front-End Architect** | Clean React/Tailwind composition, GPU motion, dead-code pruning, minimal DOM depth. |
| `05` | **QA Gatekeeper** | Cross-checks all 4 critiques, enforces the anti-slop rulebook, verifies surgical diffs. |

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o SKILL.md
```

| Agent | Path |
| :--- | :--- |
| **Antigravity (Workspace)** | `.agents/skills/designed/SKILL.md` |
| **Antigravity (Global)** | `~/.gemini/antigravity/skills/designed/SKILL.md` |
| **Claude Code** | `.claude/skills/designed/SKILL.md` |
| **Cursor / Windsurf** | `.cursor/skills/designed/SKILL.md` |
| **Gemini CLI / Codex** | `.agents/skills/designed/SKILL.md` |

## Usage Examples

- `"Use designed to audit and refine src/components/Navbar.tsx without touching existing state hooks."`
- `"Use designed to build a billing settings panel in src/components/BillingSettings.tsx."`
- `"/designed refactor the sidebar navigation in src/components/Sidebar.tsx without adding new files."`

<details>
<summary>7-Category Anti-AI-Slop Rulebook</summary>

1. **Color, Lighting & Surface:** Intentional `oklch()` palettes; no default purple/cyan glows, blur blobs, or gradient heading text.
2. **Layout & Spatial Hierarchy:** Varied editorial/asymmetric layouts; no cookie-cutter 3-column card soup or nested cards.
3. **Typography & Micro-Layout:** Deliberate font pairing, tight display tracking, `tabular-nums`, and `55ch-70ch` measure.
4. **Iconography, Emojis & Media:** Single consistent icon set; no emoji bullets or stock `Sparkles`/`Rocket` badges.
5. **Copywriting & Microcopy:** Specific, outcome-driven copy; no AI buzzwords, synthetic metrics, or `"Item 1"` placeholders.
6. **Motion & State Completeness:** GPU-composited transitions with `prefers-reduced-motion` and full interactive/error states.
7. **Code Architecture & Tokens:** Semantic HTML, fluid `clamp()`/token scales, and verified dead-code pruning.

</details>

## License

[MIT](LICENSE) © 2026 Prem T H
