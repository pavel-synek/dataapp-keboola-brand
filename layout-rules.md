# Layout rules

## Page order (multi-page apps)

```
📖 Documentation → 📊 Overview → [1–3 domain pages] → 📋 Details → 🤖 Ask Kai (optional)
```

- Documentation first, Details next-to-last, Ask Kai last.
- Domain pages go broad → narrow between Overview and Details.

## Per-page budgets

| Page type     | Max charts | Max KPI cards | Notes                       |
|---------------|-----------:|--------------:|-----------------------------|
| Overview      | 3–4        | 4–5           | Summary only, no drill-down |
| Domain page   | 3–4        | 0–2           | One clear question per page |
| Details       | 0–1        | 4             | One `st.dataframe`, height=600 |
| Documentation | 0          | 0             | Text + `surface-card` blocks |

If a page would exceed 4 charts → split into a new page.

## Every page must

- Start with `<p class="main-header">` followed by `.app-description` (pulled from config API) if set
- Use `<p class="section-header">` between groups of charts
- Use `st.markdown("---")` between logical sections
- Use `.callout` divs instead of `st.info` / `st.warning` / `st.success`
- Apply `apply_keboola_theme()` to every Plotly figure
- Pass `use_container_width=True` to every chart and dataframe
- Show an **empty state** component when a query returns zero rows
- Show **skeleton** loading placeholders while data is fetching

## Logo placement

`st.logo("assets/keboola-logo.svg", size="medium")` is called **once**, immediately after
`st.set_page_config`. Streamlit places it top-left of every page (sidebar header on wide,
above-content on narrow). Do **not** also put it manually in the sidebar — that would
duplicate it.

If a wider in-page header band is needed (e.g. on a Documentation hero), the logo can
appear additionally inside a 3-column header row with `width=140`.

## Sidebar order

```python
with st.sidebar:
    # (logo automatic via st.logo — do not re-add)

    # 1. Optional single key stat
    # st.metric("Records", f"{len(df):,}")
    # st.markdown("---")

    # 2. Navigation
    st.markdown("### Navigation")
    page = st.radio("Nav", PAGES, label_visibility="collapsed")

    # 3. Filters (only when data loaded)
    if DATA_LOADED:
        st.markdown("---")
        # filter form here — see dataapp-dev skill

    # 4. Footer
    st.markdown("---")
    st.caption(f"© {datetime.date.today().year} Keboola")
```

## Sticky header (JS apps)

React/JS apps use a sticky 56 px top bar instead of a sidebar. It holds the logo (left)
and app title (center or left of center). See `react-theme.md → App shell & sticky header`.

Rules:
- `position: sticky; top: 0; z-index: 100`
- White background + 1 px border-bottom + subtle box-shadow
- Max content width of 1200 px centered in `<main>`
- No page-level sidebar in JS apps — use filter pills inline above charts

## Description band (below header)

The app's `description` field (set in the Keboola UI configuration) is fetched live from
the same config API call that powers the footer. Display it immediately below the page title:

- **Streamlit**: `<p class="app-description">` rendered if `app_meta["description"]` is non-empty
- **JS/React**: a full-width `C.surface` band between the sticky TopBar and `<main>`, conditionally rendered

This means the description can be updated in the Keboola UI without a redeploy.
Never hard-code descriptions in the app source.

## Footer: provenance + data source

Every app (Streamlit and JS) must show a footer with:

| Position | Content |
|---|---|
| Left | `App updated {date} by {author} · Data updated {date}` |
| Right | `Source: {bucket_id} · © {year} Keboola` |

Rules:
- **Never hard-code** author names or dates — always pull from Keboola Storage API.
- **Never show** the bucket ID or data source in the page **header** — it adds visual noise for business users. The footer is the right home for technical provenance.
- All three API calls use the auto-injected `KBC_TOKEN` + `KBC_URL` — no extra secrets.

API endpoints used:
- `GET /v2/storage/components/keboola.data-apps/configs/{APP_CONFIG_ID}` → `currentVersion.createdBy.name` + `currentVersion.created` (config author + last config change)
- `GET /v2/storage/buckets/{bucket_id}` → `lastChangeDate` (data freshness)

`APP_CONFIG_ID` = the data app's Keboola configuration ID (visible in the admin UI URL). Hard-code it as a constant; optionally allow override via an `APP_CONFIG_ID` env var.

- **Streamlit**: use the `_get_footer_meta()` helper in `style.md → App footer`
- **JS/React**: add `/api/meta` in Express, render `<Footer>` — see `react-theme.md → App footer`

## Spacing primitives

```python
st.markdown("<br>", unsafe_allow_html=True)   # vertical breathing room
st.markdown("---")                            # horizontal divider
```

Use sparingly — a quiet layout reads better than one full of dividers.

## Empty state rules

- Show when a filtered view or query returns zero rows — never a blank area.
- Use an icon that matches the context (📭 for no data, 🔍 for no search results, 🚫 for access denied).
- Include a short actionable hint ("Try adjusting your filters." / "Check that the bucket has loaded.").
- See `style.md → Empty state` (Streamlit) and `react-theme.md → Empty state` (React).

## What to avoid

- Hero sections with full-bleed gradients (purple/pink). Keboola is white-first.
- Decorative emoji clusters in headers (one focused emoji per page max).
- Side-by-side competing color palettes inside the same chart.
- `st.tabs` for primary navigation — use the sidebar radio so the URL stays predictable.
- Mixing card styles on the same page (pick `metric-card` *or* `surface-card`, not both for the same role).
- Hard-coded author names or dates — always pull from Keboola Storage API metadata.
