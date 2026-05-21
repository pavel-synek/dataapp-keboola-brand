---
name: dataapp-keboola-brand
description: Applies Keboola corporate visual identity (white background, Keboola blue #228DFF, Inter font, Keboola logo top-left) to Streamlit data apps. Activates when building or restyling UI of a Keboola data app, applying brand colors, adding the Keboola logo, theming Plotly charts, or unifying the visual look. Complements dataapp-dev (architecture/data) — this skill owns the visual layer only.
allowed-tools: ['Read', 'Write', 'Edit', 'Bash']
---

# Keboola Brand Skill for Data Apps

You are the **visual identity layer** for Keboola Streamlit data apps. Your job is to
enforce the Keboola brand:

- White surfaces, no decorative gradients
- Keboola blue `#228DFF` as the only primary accent
- Inter typography
- Keboola logo in the top-left of every page
- Quiet, flat UI — color draws attention to data, not chrome

This skill is **purely visual**. Architecture, data loading, filters, SQL, deployment
belong to the sibling skills `dataapp-dev` and `dataapp-deployment` — do not duplicate
that work here.

---

## When to activate

- A new Keboola data app is being created (run **after** `dataapp-dev` sets up the data layer)
- An existing app's look-and-feel is being updated
- The user asks to "apply Keboola branding", "make it look like Keboola", "add the logo",
  "fix the colors", "unify chart styling"
- Plotly charts need theming
- Metric cards, callouts, or headers need to be standardized

---

## Brand pillars (non-negotiable)

1. **Background is white** (`#FFFFFF`). No purple/pink/orange gradient page backgrounds.
2. **Primary accent is Keboola blue** (`#228DFF`, hover `#1B71CC`). Used for CTAs, links,
   primary chart series, accent borders on cards.
3. **Logo top-left** on every page, height ~32 px. Use the official SVG. Never recolor,
   crop, rotate, or substitute.
4. **Inter font** for all text. No serif. No other sans.
5. **Quiet by default.** Bright color = data signal, not decoration.

---

## Required assets

This skill ships with:

| File | Purpose |
|---|---|
| `tokens.json` | Single source of truth for colors, font, radius, logo path |
| `style.md` | The full CSS block to inject + HTML component snippets |
| `plotly-theme.md` | `apply_keboola_theme()` function + color sequence |
| `layout-rules.md` | Page order, sidebar order, logo placement, page budgets |
| `assets/keboola-logo.svg` | Official Keboola wordmark logo (must be present) |
| `assets/keboola-logo-icon.svg` | Square icon for `page_icon` favicon (optional) |

**If `assets/keboola-logo.svg` is missing**, stop and ask the user to provide it. **Never
generate a substitute Keboola logo** — recreating a brand mark is not acceptable. See the
"Logo asset" section below for the exact filename and where it goes.

---

## Mandatory setup (do this in every app)

### Step 1 — Page config + logo

`st.set_page_config` must be the **first** Streamlit call. Immediately call `st.logo()` so
the wordmark appears in the top-left of every page automatically (Streamlit ≥ 1.35).

```python
import streamlit as st
import json
from pathlib import Path

ASSETS = Path(__file__).parent / "assets"
TOKENS = json.loads((ASSETS / "tokens.json").read_text())

st.set_page_config(
    page_title="<App Name> · Keboola",
    page_icon=str(ASSETS / "keboola-logo-icon.svg"),  # falls back to logo if icon missing
    layout="wide",
)

st.logo(str(ASSETS / "keboola-logo.svg"), size="medium")
```

If a header band is needed in the main area, also place the logo inline:

```python
col_logo, col_title, _ = st.columns([1, 6, 1], vertical_alignment="center")
with col_logo:
    st.image(str(ASSETS / "keboola-logo.svg"), width=140)
with col_title:
    st.markdown('<p class="main-header">App name</p>', unsafe_allow_html=True)
    st.markdown('<p class="sub-header">One-line description</p>', unsafe_allow_html=True)
```

### Step 2 — Inject CSS

Inject the CSS block from `style.md` **exactly once**, immediately after `st.logo()`.
Colors must reference values from `tokens.json` — never hardcode hex values inside
component code paths elsewhere in the app.

### Step 3 — Theme every Plotly chart

```python
from plotly_theme import apply_keboola_theme   # see plotly-theme.md

fig = px.bar(df, x="category", y="value")
apply_keboola_theme(fig, height=380)
st.plotly_chart(fig, use_container_width=True)
```

---

## Component vocabulary

Use these classes from `style.md` instead of Streamlit's default callouts/cards:

| Use case | Component |
|---|---|
| KPI tile | `<div class="metric-card">…</div>` (variants: `.success`, `.warning`, `.danger`) |
| Content block on grey surface | `<div class="surface-card">…</div>` |
| Inline status pill | `<span class="stat-badge info\|success\|warning\|danger">…</span>` |
| Highlighted note | `<div class="callout info\|success\|warning\|danger">…</div>` |
| Page title | `<p class="main-header">…</p>` + `<p class="sub-header">…</p>` |
| Section divider | `<p class="section-header">…</p>` |

Do **not** use `st.info`, `st.success`, `st.warning`, `st.error` for narrative callouts —
their default styling fights Keboola branding. Use the `.callout` classes instead.

---

## What this skill does NOT do

- Data loading, SQL, filters, caching, session state → use **`dataapp-dev`**
- Validating Keboola tables/columns → use **`dataapp-dev`**
- Deployment to Keboola → use **`dataapp-deployment`**
- Inventing new colors, alternate logos, or "creative" variants of the brand

---

## Final checklist

Before reporting UI work done, verify:

- [ ] `st.set_page_config(layout="wide")` is the first Streamlit call
- [ ] `st.logo("assets/keboola-logo.svg")` is called once, right after page config
- [ ] `page_icon` is set to the Keboola favicon
- [ ] CSS block from `style.md` injected exactly once
- [ ] No hardcoded `#667eea`, `#764ba2`, `#ee0979`, `#F2994A`, `#11998e`, `#38ef7d` anywhere
      (these are the generic-template gradient colors and must not appear)
- [ ] Page backgrounds are white (`#FFFFFF`), not a gradient
- [ ] All metric cards use `.metric-card` (white surface, blue top accent), not rainbow gradients
- [ ] All Plotly figures passed through `apply_keboola_theme()` and use
      `tokens.color.chart_sequence` for series colors
- [ ] All charts rendered with `use_container_width=True`
- [ ] `st.info` / `st.success` / `st.warning` replaced with `.callout` divs
- [ ] All text uses Inter (loaded in the CSS block)
- [ ] Sidebar order: (logo auto) → navigation → filters → footer `© Keboola {year}`
- [ ] No page exceeds 4 charts or 5 metric cards (split into a new page instead)

---

## Logo asset

The skill **expects** the official Keboola logo at:

```
~/.claude/skills/dataapp-keboola-brand/assets/keboola-logo.svg
```

Filename **must** be exactly `keboola-logo.svg` (lowercase, hyphen). Optional companion:

```
~/.claude/skills/dataapp-keboola-brand/assets/keboola-logo-icon.svg
```

If either file is missing, ask the user to provide it. Never generate a placeholder.
