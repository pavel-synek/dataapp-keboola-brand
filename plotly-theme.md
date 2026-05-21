# Plotly — Keboola theme

Apply `apply_keboola_theme(fig)` to **every** Plotly figure and render with
`use_container_width=True`. Series colors come from `tokens.color.chart_sequence`.

## Helper

```python
import json
from pathlib import Path
import plotly.graph_objects as go

TOKENS = json.loads(Path(__file__).parent.joinpath("assets/tokens.json").read_text())

KEBOOLA_SEQUENCE = TOKENS["color"]["chart_sequence"]
# ["#228DFF", "#16A34A", "#F59E0B", "#DC2626", "#7C3AED", "#0EA5E9"]

KEBOOLA_PRIMARY = TOKENS["color"]["primary"]    # "#228DFF"


def apply_keboola_theme(fig: go.Figure, height: int = 380, legend: bool = True) -> go.Figure:
    """Apply Keboola visual identity to any Plotly figure."""
    fig.update_layout(
        height=height,
        plot_bgcolor="#FFFFFF",
        paper_bgcolor="#FFFFFF",
        font=dict(family="Inter, system-ui, sans-serif", color="#111827", size=13),
        colorway=KEBOOLA_SEQUENCE,
        margin=dict(l=12, r=12, t=40, b=12),
        legend=dict(orientation="h", y=1.04, x=0, bgcolor="rgba(0,0,0,0)") if legend else dict(),
        xaxis=dict(showgrid=False, zeroline=False, linecolor="#E5E7EB", tickfont=dict(color="#6B7280")),
        yaxis=dict(showgrid=True,  gridcolor="#F1F5F9", zeroline=False,
                   linecolor="#E5E7EB", tickfont=dict(color="#6B7280")),
        hoverlabel=dict(bgcolor="#111827", font=dict(color="#FFFFFF", family="Inter, system-ui, sans-serif")),
    )
    return fig
```

## Usage rules

- **Single series →** always `#228DFF` (Keboola blue).
- **Multi series →** use `KEBOOLA_SEQUENCE` in order (Plotly Express picks this up via `colorway`).
- **Categorical map →** define explicitly: `color_discrete_map={"NA": "#228DFF", "EMEA": "#16A34A"}`.
- **Diverging / sequential →** use Plotly's `Blues`, `RdBu`, or `RdYlGn` — never rainbow.
- **No 3D, no dark mode, no decorative backgrounds.**
- **Bar charts:** prefer horizontal for ≥ 6 categories; sort by value.
- **Line charts:** mark only meaningful points; no markers by default for >50 points.
- **Treemap / sunburst:** use `KEBOOLA_SEQUENCE` as `color_discrete_sequence`.

## Examples

```python
import plotly.express as px

# Bar — single series → blue
fig = px.bar(df, x="category", y="value")
fig.update_traces(marker_color=KEBOOLA_PRIMARY)
apply_keboola_theme(fig, height=380)
st.plotly_chart(fig, use_container_width=True)

# Line — multiple regions → sequence
fig = px.line(df, x="month", y="revenue", color="region",
              color_discrete_sequence=KEBOOLA_SEQUENCE)
apply_keboola_theme(fig)
st.plotly_chart(fig, use_container_width=True)

# Donut
fig = px.pie(df, names="segment", values="count", hole=0.55,
             color_discrete_sequence=KEBOOLA_SEQUENCE)
apply_keboola_theme(fig, height=320, legend=True)
st.plotly_chart(fig, use_container_width=True)
```
