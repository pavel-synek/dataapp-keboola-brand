# Keboola React / Recharts Design System

Use this file when building a **JavaScript / React** Keboola data app.
For Streamlit apps, use `style.md` and `plotly-theme.md` instead.

---

## Token constants

Copy this block into a top-level `constants/theme.js` (or inline in `App.jsx`):

```js
export const C = {
  primary:      '#228DFF',
  primaryHover: '#1B71CC',
  success:      '#16A34A',
  warning:      '#F59E0B',
  danger:       '#DC2626',
  purple:       '#7C3AED',
  cyan:         '#0EA5E9',
  pink:         '#DB2777',
  orange:       '#F97316',
  teal:         '#14B8A6',
  slate:        '#64748B',
  lime:         '#84CC16',
  text:         '#111827',
  muted:        '#6B7280',
  border:       '#E5E7EB',
  surface:      '#F7F9FC',
  bg:           '#FFFFFF',

  // ordered palette for sequential chart series
  palette: [
    '#228DFF','#16A34A','#F59E0B','#DC2626',
    '#7C3AED','#0EA5E9','#DB2777','#F97316',
    '#14B8A6','#64748B','#84CC16','#94A3B8',
  ],
}

export const CATEGORY_COLORS = {
  'AI Chat':           C.primary,
  'KAI Assistant':     C.purple,
  'Connection BI':     C.success,
  'Connection Events': C.cyan,
  'Job Queue':         C.warning,
  'Sandboxes':         C.pink,
  'Query History':     C.teal,
  'BI Features':       C.orange,
  'WAII Service':      C.slate,
  'Stack':             C.lime,
}
```

---

## Global CSS

In `index.css` or a `<style>` tag in `App.jsx`:

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  font-family: 'Inter', system-ui, sans-serif;
  font-size: 14px;
  color: #111827;
  background: #FFFFFF;
}

a { color: #228DFF; text-decoration: none; }
a:hover { color: #1B71CC; text-decoration: underline; }
```

---

## App shell & sticky header

```jsx
// App.jsx structural skeleton
export default function App() {
  const [meta, setMeta] = useState({ description: '', configAuthor: '', configUpdated: '', dataUpdated: '', bucketId: '' })
  useEffect(() => {
    fetch('/api/meta').then(r => r.json()).then(setMeta).catch(() => {})
  }, [])

  return (
    <div style={{ minHeight: '100vh', background: C.bg }}>
      <TopBar title="My Dashboard" />

      {/* Description band — shown only when description is set in Keboola config */}
      {meta.description && (
        <div style={{
          background: C.surface, borderBottom: `1px solid ${C.border}`,
          padding: '12px 24px',
        }}>
          <p style={{
            maxWidth: 1200, margin: '0 auto',
            fontSize: '0.9rem', color: C.muted, lineHeight: 1.6,
          }}>
            {meta.description}
          </p>
        </div>
      )}

      <main style={{ maxWidth: 1200, margin: '0 auto', padding: '24px 16px' }}>
        {/* page content */}
      </main>
      <div style={{ maxWidth: 1200, margin: '0 auto', padding: '0 16px' }}>
        <Footer {...meta} />
      </div>
    </div>
  )
}

function TopBar({ title }) {
  return (
    <header style={{
      position: 'sticky', top: 0, zIndex: 100,
      height: 56,
      background: C.bg,
      borderBottom: `1px solid ${C.border}`,
      display: 'flex', alignItems: 'center',
      padding: '0 24px', gap: 16,
      boxShadow: '0 1px 2px rgba(17,24,39,0.04)',
    }}>
      <img src="/keboola-logo.svg" alt="Keboola" height={28} />
      <span style={{ flex: 1, fontWeight: 700, fontSize: '1rem', color: C.text }}>
        {title}
      </span>
    </header>
  )
}
```

---

## MetricCard component

```jsx
function MetricCard({ label, value, delta, deltaDir = 'neutral', accent = C.primary }) {
  const deltaColor = deltaDir === 'up' ? C.success : deltaDir === 'down' ? C.danger : C.muted
  const deltaArrow = deltaDir === 'up' ? '▲' : deltaDir === 'down' ? '▼' : ''

  return (
    <div style={{
      background: C.bg,
      border: `1px solid ${C.border}`,
      borderLeft: `4px solid ${accent}`,   /* left-accent — matches Keboola Connection UI */
      borderRadius: 12,
      padding: '20px',
      minHeight: 120,
      display: 'flex', flexDirection: 'column', justifyContent: 'space-between',
      boxShadow: '0 1px 2px rgba(17,24,39,0.04)',
    }}>
      <div style={{ fontSize: '0.75rem', color: C.muted, textTransform: 'uppercase', letterSpacing: '0.03em' }}>
        {label}
      </div>
      <div style={{ fontSize: '1.75rem', fontWeight: 700, color: C.text, margin: '8px 0' }}>
        {value}
      </div>
      {delta !== undefined && (
        <div style={{ fontSize: '0.85rem', color: deltaColor, minHeight: '1.2em' }}>
          {deltaArrow} {delta}
        </div>
      )}
    </div>
  )
}

// Usage
<MetricCard label="Total Tables"  value="42"      accent={C.primary} />
<MetricCard label="Total Rows"    value="1.2M"    accent={C.success} />
<MetricCard label="Storage"       value="3.4 GB"  accent={C.warning} />
<MetricCard label="Last Import"   value="Today"   accent={C.teal}    />
```

---

## SectionHeader component

```jsx
function SectionHeader({ title, subtitle }) {
  return (
    <div style={{ margin: '32px 0 16px' }}>
      <h2 style={{
        fontSize: '1.15rem', fontWeight: 600, color: C.text,
        margin: 0, paddingBottom: 10,
        borderBottom: `1px solid ${C.border}`,
      }}>
        {title}
      </h2>
      {subtitle && <p style={{ margin: '6px 0 0', fontSize: '0.875rem', color: C.muted }}>{subtitle}</p>}
    </div>
  )
}
```

---

## ChartCard component

Wraps Recharts charts in a white card with elevation:

```jsx
function ChartCard({ title, children }) {
  return (
    <div style={{
      background: C.bg,
      border: `1px solid ${C.border}`,
      borderRadius: 12,
      padding: '20px 20px 12px',
      marginBottom: 16,
      boxShadow: '0 4px 6px rgba(17,24,39,0.06)',
    }}>
      {title && (
        <div style={{ fontWeight: 600, fontSize: '0.95rem', marginBottom: 12, color: C.text }}>
          {title}
        </div>
      )}
      {children}
    </div>
  )
}
```

---

## Custom Recharts tooltip

```jsx
function ChartTooltip({ active, payload, label, formatter }) {
  if (!active || !payload?.length) return null
  return (
    <div style={{
      background: C.bg, border: `1px solid ${C.border}`,
      borderRadius: 8, padding: '10px 14px',
      boxShadow: '0 4px 6px rgba(17,24,39,0.06)',
      fontSize: 13, color: C.text,
    }}>
      <div style={{ fontWeight: 600, marginBottom: 4 }}>{label}</div>
      {payload.map((p, i) => (
        <div key={i} style={{ color: p.color || C.muted }}>
          {p.name}: {formatter ? formatter(p.value) : p.value}
        </div>
      ))}
    </div>
  )
}
```

---

## Filter pills (category toggles)

```jsx
function FilterPills({ options, active, onToggle, colorMap = {} }) {
  return (
    <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, marginBottom: 16 }}>
      {options.map(opt => {
        const isActive = active.includes(opt)
        const color    = colorMap[opt] || C.primary
        return (
          <button key={opt} onClick={() => onToggle(opt)} style={{
            padding: '4px 12px',
            borderRadius: 20,
            border: `1px solid ${isActive ? color : C.border}`,
            background: isActive ? color : C.bg,
            color: isActive ? '#fff' : C.muted,
            fontSize: 12, fontWeight: 500, cursor: 'pointer',
            transition: 'all 0.15s',
          }}>
            {isActive && (
              <span style={{
                display: 'inline-block', width: 8, height: 8,
                borderRadius: '50%', background: '#fff',
                marginRight: 6, verticalAlign: 'middle',
              }} />
            )}
            {opt}
          </button>
        )
      })}
    </div>
  )
}
```

---

## App footer with config author, last config update, data freshness, and source

The footer surfaces three pieces of provenance from the Keboola Storage API — all
fetched server-side by Express and served via `/api/meta` so the token stays hidden.

**Keboola API endpoints used:**

| Field | Endpoint | JSON path |
|---|---|---|
| App config author | `GET /v2/storage/components/keboola.data-apps/configs/{APP_CONFIG_ID}` | `currentVersion.createdBy.name` |
| App config updated | same | `currentVersion.created` (slice to date) |
| Data freshness | `GET /v2/storage/buckets/{BUCKET_ID}` | `lastChangeDate` (slice to date) |

`APP_CONFIG_ID` is the data app's own Keboola configuration ID. Hard-code it as a
constant in `server.js` and optionally allow override via an `APP_CONFIG_ID` env var.

**server.js `/api/meta` endpoint:**

```js
const APP_CONFIG_ID = process.env.APP_CONFIG_ID || 'your-config-id-here'

app.get('/api/meta', async (req, res) => {
  if (!KBC_TOKEN || !KBC_URL) return res.json({ description: '', configAuthor: '', configUpdated: '', dataUpdated: '', bucketId: BUCKET_ID })
  try {
    const [bucket, config] = await Promise.all([
      axios.get(`${KBC_URL}/v2/storage/buckets/${BUCKET_ID}`,
        { headers: { 'X-StorageApi-Token': KBC_TOKEN }, timeout: 8_000 }),
      axios.get(`${KBC_URL}/v2/storage/components/keboola.data-apps/configs/${APP_CONFIG_ID}`,
        { headers: { 'X-StorageApi-Token': KBC_TOKEN }, timeout: 8_000 }),
    ])
    const cv = config.data?.currentVersion || {}
    res.json({
      description:   config.data?.description  || '',
      configAuthor:  cv.createdBy?.name  || cv.createdBy?.email || '',
      configUpdated: (cv.created         || '').slice(0, 10),
      dataUpdated:   (bucket.data?.lastChangeDate || '').slice(0, 10),
      bucketId:      BUCKET_ID,
    })
  } catch {
    res.json({ description: '', configAuthor: '', configUpdated: '', dataUpdated: '', bucketId: BUCKET_ID })
  }
})
```

**Footer component:**

```jsx
function Footer({ configAuthor, configUpdated, dataUpdated, bucketId }) {
  const year  = new Date().getFullYear()
  // Left: provenance (who changed the app, when, and when data was last refreshed)
  const left = [
    configUpdated && `App updated ${configUpdated}${configAuthor ? ` by ${configAuthor}` : ''}`,
    dataUpdated   && `Data updated ${dataUpdated}`,
  ].filter(Boolean).join(' · ')
  // Right: data source identifier + copyright (moved here from header)
  const right = [
    bucketId && `Source: ${bucketId}`,
    `© ${year} Keboola`,
  ].filter(Boolean).join(' · ')

  return (
    <footer style={{
      borderTop: `1px solid ${C.border}`,
      padding: '16px 0 8px',
      marginTop: 48,
      display: 'flex', justifyContent: 'space-between', alignItems: 'center',
      flexWrap: 'wrap', gap: 8,
      fontSize: 12, color: C.muted,
    }}>
      <span>{left}</span>
      <span style={{ textAlign: 'right' }}>{right}</span>
    </footer>
  )
}
```

**Usage in App:**

```jsx
const [meta, setMeta] = useState({ description: '', configAuthor: '', configUpdated: '', dataUpdated: '', bucketId: '' })

useEffect(() => {
  fetch('/api/meta').then(r => r.json()).then(setMeta).catch(() => {})
}, [])

// ... in JSX:
<Footer
  configAuthor={meta.configAuthor}
  configUpdated={meta.configUpdated}
  dataUpdated={meta.dataUpdated}
  bucketId={meta.bucketId}
/>
```

---

## Zebra table

```jsx
function DataTable({ columns, rows }) {
  return (
    <div style={{ overflowX: 'auto' }}>
      <table style={{ width: '100%', borderCollapse: 'collapse', fontSize: 13 }}>
        <thead>
          <tr style={{ borderBottom: `2px solid ${C.border}` }}>
            {columns.map(col => (
              <th key={col.key} style={{
                padding: '10px 12px', textAlign: col.align || 'left',
                fontWeight: 600, color: C.text, fontSize: '0.8rem',
                textTransform: 'uppercase', letterSpacing: '0.03em',
              }}>
                {col.label}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {rows.map((row, i) => (
            <tr key={i} style={{
              background: i % 2 === 0 ? C.bg : C.surface,
              borderBottom: `1px solid ${C.border}`,
            }}>
              {columns.map(col => (
                <td key={col.key} style={{
                  padding: '9px 12px', color: C.text,
                  textAlign: col.align || 'left',
                }}>
                  {col.render ? col.render(row[col.key], row) : row[col.key]}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  )
}
```

---

## Empty state

```jsx
function EmptyState({ icon = '📭', title = 'No data found', message = 'Try adjusting your filters.' }) {
  return (
    <div style={{
      textAlign: 'center', padding: '48px 16px',
      color: C.muted, fontSize: '0.95rem',
    }}>
      <div style={{ fontSize: '2.5rem', marginBottom: 12 }}>{icon}</div>
      <div style={{ fontWeight: 600, color: C.text, fontSize: '1rem', marginBottom: 4 }}>{title}</div>
      <div>{message}</div>
    </div>
  )
}
```

---

## CategoryDot + CategoryBadge

```jsx
function CategoryDot({ category }) {
  return (
    <span style={{
      display: 'inline-block', width: 10, height: 10,
      borderRadius: '50%',
      background: CATEGORY_COLORS[category] || C.muted,
      marginRight: 6, verticalAlign: 'middle',
    }} />
  )
}

function CategoryBadge({ category }) {
  const color = CATEGORY_COLORS[category] || C.muted
  return (
    <span style={{
      display: 'inline-flex', alignItems: 'center',
      padding: '3px 8px', borderRadius: 12,
      background: `${color}18`, color,
      fontSize: 12, fontWeight: 500,
    }}>
      <CategoryDot category={category} />
      {category}
    </span>
  )
}
```
