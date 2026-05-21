# dataapp-keboola-brand — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that applies the **Keboola corporate visual identity** to Streamlit and React data apps.

## What it does

- White surfaces, no decorative gradients
- Keboola blue `#228DFF` as the only primary accent
- Inter typography throughout
- Keboola logo in the top-left of every page
- Themed Plotly and Recharts charts
- Component library: metric cards, callouts, stat badges, skeleton loaders, empty states, footers

This skill is **purely visual**. Architecture, data loading, filters, SQL, and deployment belong to separate skills (`dataapp-dev`, `dataapp-deployment`).

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Skill definition loaded by Claude Code |
| `tokens.json` | Single source of truth for colors, font, radius, spacing |
| `style.md` | Full CSS block + Streamlit HTML component snippets |
| `plotly-theme.md` | `apply_keboola_theme()` function + chart color sequence |
| `react-theme.md` | React/Recharts component library (MetricCard, ChartCard, Footer, etc.) |
| `layout-rules.md` | Page order, sidebar order, logo placement, per-page budgets |
| `assets/keboola-logo.svg` | Official Keboola wordmark (required) |

## Installation

Clone this repo directly into your Claude Code skills directory:

```bash
git clone https://github.com/pavel-synek/dataapp-keboola-brand \
  ~/.claude/skills/dataapp-keboola-brand
```

The skill is picked up automatically — no restart needed.

## Usage

Once installed, Claude Code activates this skill when you:

- Ask to build or restyle a Keboola data app UI
- Say "apply Keboola branding", "make it look like Keboola", "add the logo"
- Ask to theme Plotly/Recharts charts
- Ask to standardize metric cards, callouts, or headers

## Activation triggers (from `SKILL.md`)

> Applies Keboola corporate visual identity (white background, Keboola blue #228DFF, Inter font, Keboola logo top-left) to Streamlit data apps. Activates when building or restyling UI of a Keboola data app, applying brand colors, adding the Keboola logo, theming Plotly charts, or unifying the visual look.

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Streamlit ≥ 1.35 (for `st.logo()`) or a React/Express data app
- The `assets/keboola-logo.svg` file is included in this repo

## License

Keboola logo and brand assets are property of [Keboola](https://www.keboola.com). All other skill files are MIT licensed.
