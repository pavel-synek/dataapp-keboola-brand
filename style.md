# Keboola CSS — inject once per app

Inject the block below **exactly once**, immediately after `st.set_page_config` and
`st.logo()`. Do not modify hex values inline — if a token needs to change, update
`tokens.json` and update this block to match.

## CSS block

```python
st.markdown("""
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

  /* ---------- base ---------- */
  html, body, [class*="css"] {
      font-family: 'Inter', system-ui, sans-serif;
      color: #111827;
      background: #FFFFFF;
  }
  a, a:visited { color: #228DFF; text-decoration: none; }
  a:hover      { color: #1B71CC; text-decoration: underline; }

  /* ---------- headers ---------- */
  .main-header   { font-size: 2rem; font-weight: 800; color: #111827; margin: 0.25rem 0 0; letter-spacing: -0.01em; }
  .app-description {
      font-size: 0.95rem; color: #6B7280; line-height: 1.6;
      margin: 0.5rem 0 1.5rem 0; max-width: 720px;
  }
  .sub-header    { font-size: 1rem; color: #6B7280; margin-bottom: 1.5rem; }
  .section-header{
      font-size: 1.15rem; font-weight: 600; color: #111827;
      margin: 1.5rem 0 0.75rem 0; padding-bottom: 0.4rem;
      border-bottom: 1px solid #E5E7EB;
  }

  /* ---------- metric card (left-accent style) ---------- */
  .metric-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-left: 4px solid #228DFF;      /* Keboola left-accent */
      border-radius: 12px;
      padding: 1.25rem 1.25rem 1rem;
      min-height: 120px;
      display: flex; flex-direction: column; justify-content: space-between;
      box-shadow: 0 1px 2px rgba(17,24,39,0.04);
  }
  .metric-card.success { border-left-color: #16A34A; }
  .metric-card.warning { border-left-color: #F59E0B; }
  .metric-card.danger  { border-left-color: #DC2626; }
  .metric-card.purple  { border-left-color: #7C3AED; }
  .metric-card.teal    { border-left-color: #14B8A6; }

  .metric-label { font-size: 0.8rem; color: #6B7280; text-transform: uppercase; letter-spacing: 0.03em; }
  .metric-value { font-size: 1.75rem; font-weight: 700; color: #111827; margin: 0.4rem 0; }
  .metric-delta { font-size: 0.85rem; color: #6B7280; min-height: 1.2em; }
  .metric-delta.up   { color: #16A34A; }
  .metric-delta.down { color: #DC2626; }

  /* ---------- surface card ---------- */
  .surface-card {
      background: #F7F9FC;
      border: 1px solid #E5E7EB;
      border-radius: 12px;
      padding: 1.25rem;
      margin-bottom: 1rem;
      box-shadow: 0 1px 2px rgba(17,24,39,0.04);
  }

  /* ---------- chart card (wraps a Plotly chart) ---------- */
  .chart-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 12px;
      padding: 1.25rem 1.25rem 0.75rem;
      margin-bottom: 1rem;
      box-shadow: 0 4px 6px rgba(17,24,39,0.06);
  }
  .chart-card-title {
      font-size: 0.95rem; font-weight: 600; color: #111827;
      margin-bottom: 0.75rem;
  }

  /* ---------- callouts ---------- */
  .callout { padding: 0.85rem 1rem; border-radius: 6px; margin: 0.5rem 0; border-left: 4px solid; }
  .callout.info    { background: #EFF6FF; border-color: #228DFF; color: #0F172A; }
  .callout.success { background: #ECFDF5; border-color: #16A34A; color: #064E3B; }
  .callout.warning { background: #FFFBEB; border-color: #F59E0B; color: #78350F; }
  .callout.danger  { background: #FEF2F2; border-color: #DC2626; color: #7F1D1D; }

  /* ---------- stat badges ---------- */
  .stat-badge { display: inline-block; padding: 0.2rem 0.6rem; border-radius: 6px; font-size: 0.75rem; font-weight: 500; }
  .stat-badge.success { background: #DCFCE7; color: #166534; }
  .stat-badge.warning { background: #FEF3C7; color: #92400E; }
  .stat-badge.danger  { background: #FEE2E2; color: #991B1B; }
  .stat-badge.info    { background: #DBEAFE; color: #1E40AF; }

  /* ---------- category dot ---------- */
  .cat-dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 6px; vertical-align: middle; }

  /* ---------- skeleton loading ---------- */
  @keyframes shimmer { 0% { background-position: -400px 0; } 100% { background-position: 400px 0; } }
  .skeleton {
      background: linear-gradient(90deg, #E5E7EB 25%, #F7F9FC 50%, #E5E7EB 75%);
      background-size: 400px 100%;
      animation: shimmer 1.4s infinite;
      border-radius: 6px;
  }
  .skeleton-text  { height: 1rem; margin-bottom: 0.5rem; }
  .skeleton-value { height: 2rem; width: 60%; }

  /* ---------- empty state ---------- */
  .empty-state {
      text-align: center; padding: 3rem 1rem;
      color: #6B7280; font-size: 0.95rem;
  }
  .empty-state-icon { font-size: 2.5rem; margin-bottom: 0.75rem; }
  .empty-state-title { font-weight: 600; color: #111827; font-size: 1rem; margin-bottom: 0.25rem; }

  /* ---------- app footer ---------- */
  .app-footer {
      margin-top: 3rem; padding: 1rem 0 0.5rem 0;
      border-top: 1px solid #E5E7EB;
      font-size: 0.75rem; color: #6B7280;
      display: flex; justify-content: space-between; align-items: center;
  }
  .app-footer a { color: #228DFF; }

  /* ---------- buttons ---------- */
  .stButton > button[kind="primary"] {
      background: #228DFF !important; border: 1px solid #228DFF !important;
      border-radius: 6px !important; font-weight: 500;
  }
  .stButton > button[kind="primary"]:hover {
      background: #1B71CC !important; border-color: #1B71CC !important;
  }
  .stButton > button[kind="secondary"] {
      background: #FFFFFF !important; color: #228DFF !important;
      border: 1px solid #228DFF !important; border-radius: 6px !important;
  }

  /* ---------- sidebar ---------- */
  section[data-testid="stSidebar"] {
      background: #F7F9FC;
      border-right: 1px solid #E5E7EB;
  }

  /* ---------- Streamlit chrome ---------- */
  #MainMenu { visibility: hidden; }
  footer    { visibility: hidden; }
</style>
""", unsafe_allow_html=True)
```

---

## Component snippets

### Page title + description

The page title is always static (the app's name). The description is pulled **live**
from the Keboola config API so it can be updated in the Keboola UI without redeploying.

```python
st.markdown('<p class="main-header">App or Page Title</p>', unsafe_allow_html=True)

# Description — live from Keboola config, only rendered when non-empty
app_meta = fetch_app_meta()   # see "App footer" section below for the helper
if app_meta.get("description"):
    st.markdown(
        f'<p class="app-description">{app_meta["description"]}</p>',
        unsafe_allow_html=True,
    )
```

Use `.sub-header` only for a short static tagline that will never change. For editable
descriptions, always prefer the API-driven `.app-description` pattern above.

### Section header

```python
st.markdown('<p class="section-header">Section</p>', unsafe_allow_html=True)
```

### Metric card (left-accent)

Always include label + value + delta. Use `&nbsp;` for delta when no comparison exists,
to keep heights aligned. Pick accent color by **meaning**, not for visual variety.

```python
c1, c2, c3, c4 = st.columns(4)

with c1:
    st.markdown(f"""
    <div class="metric-card">
        <div class="metric-label">Revenue</div>
        <div class="metric-value">${revenue:,.0f}</div>
        <div class="metric-delta {'up' if delta >= 0 else 'down'}">
            {'▲' if delta >= 0 else '▼'} {delta:+.1f}% vs last period
        </div>
    </div>""", unsafe_allow_html=True)

with c2:
    st.markdown(f"""
    <div class="metric-card success">
        <div class="metric-label">Active customers</div>
        <div class="metric-value">{customers:,}</div>
        <div class="metric-delta">&nbsp;</div>
    </div>""", unsafe_allow_html=True)
```

Variants: `metric-card`, `metric-card success`, `metric-card warning`, `metric-card danger`,
`metric-card purple`, `metric-card teal`.

### Chart card

Wrap every Plotly chart in a chart-card for visual grouping:

```python
st.markdown('<div class="chart-card"><div class="chart-card-title">Chart Title</div>', unsafe_allow_html=True)
st.plotly_chart(fig, use_container_width=True)
st.markdown('</div>', unsafe_allow_html=True)
```

### Surface card

```python
st.markdown("""
<div class="surface-card">
    <h4 style="margin:0 0 0.5rem 0;">Card title</h4>
    <p style="margin:0;">Card content.</p>
</div>
""", unsafe_allow_html=True)
```

### Callout (replaces st.info / st.success / st.warning / st.error)

```python
st.markdown('<div class="callout info">💡 <strong>Insight:</strong> text</div>', unsafe_allow_html=True)
st.markdown('<div class="callout success">✅ <strong>Result:</strong> text</div>', unsafe_allow_html=True)
st.markdown('<div class="callout warning">⚠️ <strong>Heads up:</strong> text</div>', unsafe_allow_html=True)
st.markdown('<div class="callout danger">⛔ <strong>Issue:</strong> text</div>', unsafe_allow_html=True)
```

### Stat badge

```python
st.markdown('<span class="stat-badge success">Active</span>', unsafe_allow_html=True)
st.markdown('<span class="stat-badge warning">Pending</span>', unsafe_allow_html=True)
st.markdown('<span class="stat-badge danger">Overdue</span>', unsafe_allow_html=True)
st.markdown('<span class="stat-badge info">New</span>', unsafe_allow_html=True)
```

### Skeleton loading

Show while data is loading:

```python
if not data_loaded:
    st.markdown("""
    <div class="metric-card">
        <div class="skeleton skeleton-text" style="width:40%"></div>
        <div class="skeleton skeleton-value"></div>
        <div class="skeleton skeleton-text" style="width:55%"></div>
    </div>""", unsafe_allow_html=True)
```

### Empty state

Show when a query returns zero rows:

```python
st.markdown("""
<div class="empty-state">
    <div class="empty-state-icon">📭</div>
    <div class="empty-state-title">No data found</div>
    <div>Try adjusting your filters or date range.</div>
</div>""", unsafe_allow_html=True)
```

### App footer with config author, last config update, data freshness, and source

The footer surfaces three pieces of provenance. All come from the Keboola Storage API
using the auto-injected `KBC_TOKEN` and `KBC_URL` — no extra secrets needed.

| Field | Endpoint | JSON path |
|---|---|---|
| App config author | `GET /v2/storage/components/keboola.data-apps/configs/{APP_CONFIG_ID}` | `currentVersion.createdBy.name` |
| App config updated | same endpoint | `currentVersion.created` |
| Data freshness | `GET /v2/storage/buckets/{BUCKET_ID}` | `lastChangeDate` |

The bucket ID and app config ID (`APP_CONFIG_ID`) are known constants — hard-code them
at the top of the app.

```python
import requests, os, datetime

BUCKET_ID     = "in.c-your-bucket"
APP_CONFIG_ID = "your-keboola-data-app-config-id"  # visible in the Keboola UI URL

@st.cache_data(ttl=300)
def _get_footer_meta() -> dict:
    token = os.environ.get("KBC_TOKEN", "")
    url   = os.environ.get("KBC_URL", "").rstrip("/")
    if not token or not url:
        return {}
    headers = {"X-StorageApi-Token": token}
    try:
        bucket = requests.get(f"{url}/v2/storage/buckets/{BUCKET_ID}", headers=headers, timeout=8).json()
        config = requests.get(
            f"{url}/v2/storage/components/keboola.data-apps/configs/{APP_CONFIG_ID}",
            headers=headers, timeout=8
        ).json()
        cv  = config.get("currentVersion", {})
        _by = cv.get("createdBy") or {}
        return {
            "config_author":  _by.get("name") or _by.get("email") or "",
            "config_updated": (cv.get("created") or "")[:10],
            "data_updated":   (bucket.get("lastChangeDate") or "")[:10],
        }
    except Exception:
        return {}

meta = _get_footer_meta()
left_parts = []
if meta.get("config_updated"):
    author = meta.get("config_author", "")
    suffix = f" by {author}" if author else ""
    left_parts.append(f"App updated {meta['config_updated']}{suffix}")
if meta.get("data_updated"):
    left_parts.append(f"Data updated {meta['data_updated']}")
left_str  = " · ".join(left_parts)
right_str = f"Source: {BUCKET_ID} &nbsp;·&nbsp; © {datetime.date.today().year} Keboola"

st.markdown(f"""
<div class="app-footer">
    <span>{left_str}</span>
    <span>{right_str}</span>
</div>""", unsafe_allow_html=True)
```
