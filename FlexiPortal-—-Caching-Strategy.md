<html><head></head><body><h1>Next.js + DHIS2 Visualizations — Caching Strategy Wiki</h1>
<blockquote>
<p><strong>Scope:</strong> Runtime caching for a pre-built Next.js Docker image that renders DHIS2 visualizations, sourced from the <strong>Visualizations</strong>, <strong>Analytics</strong>, and <strong>dataStore</strong> APIs.<br>
<strong>App Router assumed.</strong> All strategies are compatible with a container that is built once and configured at runtime.<br>
<strong>Next.js 16+</strong> — uses the stable <code>use cache</code> directive, <code>cacheTag</code>, and <code>cacheLife</code> APIs. <code>unstable_cache</code> still exists for legacy compatibility but the <code>use cache</code> directive is the recommended path.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#1-context--constraints">Context &amp; Constraints</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#2-caching-architecture-overview">Caching Architecture Overview</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#3-strategy-1--use-cache-directive-with-dhis2-query-engine">Strategy 1 — <code>use cache</code> Directive with DHIS2 Query Engine</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#4-strategy-2--react-cache-for-request-deduplication">Strategy 2 — React <code>cache()</code> for Request Deduplication</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#5-strategy-3--on-demand-revalidation-via-api-route">Strategy 3 — On-Demand Revalidation via API Route</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#6-strategy-4--draft-mode-for-instant-live-changes">Strategy 4 — Draft Mode for Instant Live Changes</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#7-strategy-5--redis-persistent-cache-handler">Strategy 5 — Redis Persistent Cache Handler</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#8-strategy-6--server-component-cache-boundaries">Strategy 6 — Server Component Cache Boundaries</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#9-combining-all-strategies--the-full-stack">Combining All Strategies — The Full Stack</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#10-environment-variables-reference">Environment Variables Reference</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#11-caching-strategy-comparison-table">Caching Strategy Comparison Table</a></li>
<li><a href="https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#12-implementation-plan">Implementation Plan</a></li>
</ol>
<hr>
<h2>1. Context &amp; Constraints</h2>

Constraint | Implication
-- | --
Pre-built Docker image | No getStaticProps at build time — cache must populate on first runtime request
DHIS2 as CMS for visualizations | Visualization configs (charts, maps, tables) change when editors update them in DHIS2
Analytics data is query-heavy | /analytics responses are expensive — caching is critical to avoid hammering DHIS2
dataStore holds app configuration | Dashboard layout, feature flags, and display settings live here and change infrequently
Draft/preview mode needed | Editors must be able to see config changes before they go live to all users
Container may restart | In-memory cache is volatile — persistent cache layer required for production
Multiple API shapes | Visualizations, analytics, and dataStore have different change frequencies and cache lifetimes


<hr>
<p><em>Last updated: 2026-03-06 | Stack: Next.js 16+ App Router, DHIS2 Query Engine as CMS, Docker</em></p></body></html># Next.js + DHIS2 Visualizations — Caching Strategy Wiki

> **Scope:** Runtime caching for a pre-built Next.js Docker image that renders DHIS2 visualizations, sourced from the **Visualizations**, **Analytics**, and **dataStore** APIs.  
> **App Router assumed.** All strategies are compatible with a container that is built once and configured at runtime.  
> **Next.js 16+** — uses the stable `use cache` directive, `cacheTag`, and `cacheLife` APIs. `unstable_cache` still exists for legacy compatibility but the `use cache` directive is the recommended path.

---

## Table of Contents

1. [[Context & Constraints](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#1-context--constraints)](#1-context--constraints)
2. [[Caching Architecture Overview](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#2-caching-architecture-overview)](#2-caching-architecture-overview)
3. [Strategy 1 — `use cache` Directive with DHIS2 Query Engine](#3-strategy-1--use-cache-directive-with-dhis2-query-engine)
4. [Strategy 2 — React `cache()` for Request Deduplication](#4-strategy-2--react-cache-for-request-deduplication)
5. [[Strategy 3 — On-Demand Revalidation via API Route](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#5-strategy-3--on-demand-revalidation-via-api-route)](#5-strategy-3--on-demand-revalidation-via-api-route)
6. [[Strategy 4 — Draft Mode for Instant Live Changes](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#6-strategy-4--draft-mode-for-instant-live-changes)](#6-strategy-4--draft-mode-for-instant-live-changes)
7. [[Strategy 5 — Redis Persistent Cache Handler](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#7-strategy-5--redis-persistent-cache-handler)](#7-strategy-5--redis-persistent-cache-handler)
8. [[Strategy 6 — Server Component Cache Boundaries](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#8-strategy-6--server-component-cache-boundaries)](#8-strategy-6--server-component-cache-boundaries)
9. [[Combining All Strategies — The Full Stack](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#9-combining-all-strategies--the-full-stack)](#9-combining-all-strategies--the-full-stack)
10. [[Environment Variables Reference](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#10-environment-variables-reference)](#10-environment-variables-reference)
11. [[Caching Strategy Comparison Table](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#11-caching-strategy-comparison-table)](#11-caching-strategy-comparison-table)
12. [[Implementation Plan](https://claude.ai/chat/7ef615b4-7419-499b-a0a6-018dd5c27efd#12-implementation-plan)](#12-implementation-plan)

---

## 1. Context & Constraints

| Constraint | Implication |
|---|---|
| Pre-built Docker image | No `getStaticProps` at build time — cache must populate on first runtime request |
| DHIS2 as CMS for visualizations | Visualization configs (charts, maps, tables) change when editors update them in DHIS2 |
| Analytics data is query-heavy | `/analytics` responses are expensive — caching is critical to avoid hammering DHIS2 |
| dataStore holds app configuration | Dashboard layout, feature flags, and display settings live here and change infrequently |
| Draft/preview mode needed | Editors must be able to see config changes before they go live to all users |
| Container may restart | In-memory cache is volatile — persistent cache layer required for production |
| Multiple API shapes | Visualizations, analytics, and dataStore have different change frequencies and cache lifetimes |

---

## 2. Caching Architecture Overview

The recommended architecture uses four complementary layers, each solving a different problem:

```
┌─────────────────────────────────────────────────────────────┐
│                        Incoming Request                      │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Layer 1: Draft Mode Check                                   │
│  → If enabled: skip ALL caches, fetch live from DHIS2        │
└─────────────────────────┬───────────────────────────────────┘
                          │ (draft off)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Layer 2: React cache() — Request-level Deduplication        │
│  → Prevents duplicate fetches within a single render pass    │
└─────────────────────────┬───────────────────────────────────┘
                          │ (cache miss)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: Next.js Data Cache (`use cache` / `cacheTag`)      │
│  → Persistent cache across requests, tagged for invalidation │
└─────────────────────────┬───────────────────────────────────┘
                          │ (cache miss)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Layer 4: Redis Cache Handler (optional, Docker-safe)        │
│  → Survives container restarts, shared across instances      │
└─────────────────────────┬───────────────────────────────────┘
                          │ (cache miss)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  DHIS2 API                                                   │
└─────────────────────────────────────────────────────────────┘
```

### On-Demand Invalidation Flow

```
Editor updates a visualization in DHIS2
        │
        ▼
POST /api/revalidate  ──►  revalidateTag('dhis2-visualization-abc123')
        │
        ▼
Next.js purges only that visualization's cache entry
        │                (dataStore and analytics caches untouched)
        ▼
Next request repopulates from DHIS2 Visualizations API
```

---

## 3. Strategy 1 — `use cache` Directive with DHIS2 Query Engine

In **Next.js 16**, `unstable_cache` has been superseded by the `use cache` directive — a compiler-level feature that caches the output of any async function or Server Component. Since you are using the DHIS2 query engine (SDK) rather than raw `fetch()`, `use cache` is the right tool: it works with any async data source, not just native `fetch()`.

> **Setup required:** Enable `cacheComponents` in `next.config.ts` to activate `use cache`, `cacheTag`, and `cacheLife`.

### next.config.ts — Enable cacheComponents and Define Profiles

The three DHIS2 APIs used in this app have very different change frequencies. Each gets its own cache life profile:

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,

  cacheLife: {
    // Visualization configs — updated by editors, moderate change frequency
    // Stale serves the cached chart/map/table definition while revalidation runs in background
    dhis2Visualization: {
      stale:      60 * 30,           // serve stale for 30 minutes
      revalidate: 60 * 30,           // background revalidate every 30 minutes
      expire:     60 * 60 * 12,      // hard expiry after 12 hours
    },

    // Analytics data — expensive queries, relatively stable within a reporting period
    // Long stale means users always get a fast response; on-demand revalidation handles urgent updates
    dhis2Analytics: {
      stale:      60 * 60,           // serve stale for 1 hour
      revalidate: 60 * 60,           // background revalidate hourly
      expire:     60 * 60 * 6,       // hard expiry after 6 hours
    },

    // dataStore — app configuration, feature flags, dashboard layout
    // Changes very infrequently; on-demand revalidation is the primary invalidation mechanism
    dhis2DataStore: {
      stale:      60 * 60 * 24,      // serve stale for 24 hours
      revalidate: 60 * 60 * 24,      // background revalidate daily
      expire:     60 * 60 * 24 * 7,  // hard expiry after 7 days
    },
  },
}

export default nextConfig
```

### Key Behavior

- Cache populates on the **first runtime request** — never at build time.
- `cacheTag()` attaches named tags for **surgical on-demand invalidation** — changing one chart does not bust analytics or dataStore caches.
- `cacheLife()` references the named profiles above — each API domain has appropriate TTLs.
- The compiler **auto-generates cache keys** from the function's arguments — no manual key management.
- `'use cache'` can be applied at the **function level**, **component level**, or **file level**.

---

### Visualizations API

Visualizations define how data is presented: chart type, dimensions, filters, display options. They are configuration objects that change when an editor updates a chart or table in DHIS2.

```ts
// lib/dhis2/visualizations.ts
import { cacheTag, cacheLife } from 'next/cache'
import { dhis2Client } from './client'

// Fetch all visualizations — used to build a dashboard index or navigation
export async function getVisualizations() {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations')
  cacheLife('dhis2Visualization')

  return dhis2Client.get('/visualizations.json', {
    fields: 'id,displayName,type,description,favorite',
    paging: false,
  })
}

// Fetch a single visualization config by ID
// Used to render the chart/map/table layout and pass dimensions to the analytics query
export async function getVisualizationById(id: string) {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations', `dhis2-visualization-${id}`)
  cacheLife('dhis2Visualization')

  return dhis2Client.get(`/visualizations/${id}.json`, {
    fields: [
      'id',
      'displayName',
      'type',                          // CHART, PIVOT_TABLE, MAP, etc.
      'columns[dimension,filter,items[id,displayName]]',
      'rows[dimension,filter,items[id,displayName]]',
      'filters[dimension,filter,items[id,displayName]]',
      'organisationUnits[id,displayName]',
      'periods[id,displayName]',
      'legendSet[id,displayName,legends[id,displayName,startValue,endValue,color]]',
      'showData',
      'noSpaceBetweenColumns',
      'regression',
      'cumulative',
      'sortOrder',
      'topLimit',
    ].join(','),
  })
}

// Fetch map-specific visualizations
export async function getMaps() {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations', 'dhis2-maps')
  cacheLife('dhis2Visualization')

  return dhis2Client.get('/maps.json', {
    fields: 'id,displayName,description,mapViews[id,layer,displayName]',
    paging: false,
  })
}
```

---

### Analytics API

The Analytics API executes the actual data queries — aggregate values, enrollment counts, event data. These are the most expensive calls in the stack and benefit the most from caching.

```ts
// lib/dhis2/analytics.ts
import { cacheTag, cacheLife } from 'next/cache'
import { dhis2Client } from './client'

// Run an analytics query derived from a visualization's dimension config
// This is the core expensive call — cache aggressively
export async function getAnalyticsForVisualization(
  visualizationId: string,
  dimensions: string[],   // e.g. ['dx:fbfJHSPpUQD', 'pe:LAST_12_MONTHS', 'ou:ImspTQPwCqd']
  filters: string[] = []
) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', `dhis2-analytics-${visualizationId}`)
  cacheLife('dhis2Analytics')

  return dhis2Client.get('/analytics.json', {
    dimension: dimensions,
    filter:    filters,
    displayProperty: 'SHORTNAME',
    outputIdScheme:  'ID',
    skipMeta:        false,
    skipData:        false,
  })
}

// Raw aggregate analytics — useful for KPI tiles and summary cards
export async function getAggregateAnalytics(
  dataElements: string[],   // e.g. ['fbfJHSPpUQD', 'cYeuwXTCPkU']
  periods: string[],        // e.g. ['202401', '202402', 'LAST_6_MONTHS']
  orgUnits: string[]        // e.g. ['ImspTQPwCqd', 'O6uvpzGd5pu']
) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', 'dhis2-analytics-aggregate')
  cacheLife('dhis2Analytics')

  const dx = `dx:${dataElements.join(';')}`
  const pe = `pe:${periods.join(';')}`
  const ou = `ou:${orgUnits.join(';')}`

  return dhis2Client.get('/analytics.json', {
    dimension: [dx, pe, ou],
    displayProperty: 'SHORTNAME',
  })
}

// Enrollment analytics — for tracker program dashboards
export async function getEnrollmentAnalytics(
  programId: string,
  dimensions: string[],
  startDate: string,   // e.g. '2024-01-01'
  endDate: string      // e.g. '2024-12-31'
) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', 'dhis2-analytics-enrollments', `dhis2-program-${programId}`)
  cacheLife('dhis2Analytics')

  return dhis2Client.get('/analytics/enrollments/query/' + programId + '.json', {
    dimension: dimensions,
    startDate,
    endDate,
    displayProperty: 'SHORTNAME',
  })
}

// Event analytics — for event program dashboards
export async function getEventAnalytics(
  programId: string,
  programStageId: string,
  dimensions: string[],
  orgUnit: string,
  period: string
) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', 'dhis2-analytics-events', `dhis2-program-${programId}`)
  cacheLife('dhis2Analytics')

  return dhis2Client.get(`/analytics/events/query/${programId}.json`, {
    stage: programStageId,
    dimension: dimensions,
    orgUnit,
    period,
    displayProperty: 'SHORTNAME',
  })
}
```

---

### dataStore API

The dataStore stores arbitrary key-value namespaces. In a visualization app, it typically holds the app's configuration: which dashboards to show, layout preferences, feature flags, display settings, and org unit/period defaults.

```ts
// lib/dhis2/datastore.ts
import { cacheTag, cacheLife } from 'next/cache'
import { dhis2Client } from './client'

// Fetch all keys in a namespace — used to enumerate app config entries
export async function getDataStoreKeys(namespace: string) {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', `dhis2-datastore-${namespace}`)
  cacheLife('dhis2DataStore')

  return dhis2Client.get(`/dataStore/${namespace}`)
}

// Fetch a specific key's value from the dataStore
// This is the primary way to load dashboard config, layout, and app settings
export async function getDataStoreValue(namespace: string, key: string) {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', `dhis2-datastore-${namespace}`, `dhis2-datastore-${namespace}-${key}`)
  cacheLife('dhis2DataStore')

  return dhis2Client.get(`/dataStore/${namespace}/${key}`)
}

// Fetch the full app configuration from dataStore
// Typically one key holds the entire dashboard/visualization layout config
export async function getAppConfig() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config')
  cacheLife('dhis2DataStore')

  return dhis2Client.get('/dataStore/my-viz-app/config')
}

// Fetch dashboard layout — which visualizations appear on each dashboard page
export async function getDashboardLayout() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config', 'dhis2-dashboard-layout')
  cacheLife('dhis2DataStore')

  return dhis2Client.get('/dataStore/my-viz-app/dashboardLayout')
}

// Fetch display settings — colors, themes, default periods, org unit selections
export async function getDisplaySettings() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config', 'dhis2-display-settings')
  cacheLife('dhis2DataStore')

  return dhis2Client.get('/dataStore/my-viz-app/displaySettings')
}
```

---

### Caching at the Component Level

You can apply `'use cache'` directly to a Server Component — the entire rendered output is cached. This is useful for self-contained visualization cards that manage their own data fetching:

```tsx
// components/VisualizationCard.tsx
import { cacheTag, cacheLife } from 'next/cache'
import { getVisualizationById } from '@/lib/dhis2/visualizations'
import { getAnalyticsForVisualization } from '@/lib/dhis2/analytics'
import { ChartRenderer } from './ChartRenderer'

interface Props {
  visualizationId: string
}

export async function VisualizationCard({ visualizationId }: Props) {
  'use cache'
  cacheTag('dhis2-visualizations', `dhis2-visualization-${visualizationId}`, 'dhis2-analytics')
  cacheLife('dhis2Analytics')   // Use the shorter of the two TTLs (analytics changes more often)

  const [config, data] = await Promise.all([
    getVisualizationById(visualizationId),
    getAnalyticsForVisualization(
      visualizationId,
      [`dx:${config.columns.map((c: any) => c.items.map((i: any) => i.id).join(';')).join(',')}`,
       `pe:${config.filters.find((f: any) => f.dimension === 'pe')?.items.map((i: any) => i.id).join(';') ?? 'LAST_12_MONTHS'}`,
       `ou:${config.organisationUnits.map((o: any) => o.id).join(';')}`]
    ),
  ])

  return (
    <div className="visualization-card">
      <h3>{config.displayName}</h3>
      <ChartRenderer type={config.type} config={config} data={data} />
    </div>
  )
}
```

---

### Conditional Cache Lifetimes

`cacheLife` supports conditional logic — useful for short-circuiting on empty analytics results:

```ts
export async function getAnalyticsForVisualization(
  visualizationId: string,
  dimensions: string[],
  filters: string[] = []
) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', `dhis2-analytics-${visualizationId}`)

  const result = await dhis2Client.get('/analytics.json', {
    dimension: dimensions,
    filter: filters,
  })

  if (!result?.rows?.length) {
    cacheLife('minutes')   // Empty result — retry soon in case data hasn't aggregated yet
    return result
  }

  cacheLife('dhis2Analytics')   // Normal result — cache for full duration
  return result
}
```

---

### Tag Naming Convention

| Tag | Scope |
|---|---|
| `dhis2` | All DHIS2 data — global bust |
| `dhis2-visualizations` | All visualization configs |
| `dhis2-visualization-{id}` | Single visualization by ID |
| `dhis2-maps` | Map-type visualizations |
| `dhis2-analytics` | All analytics query results |
| `dhis2-analytics-{visualizationId}` | Analytics results for a specific visualization |
| `dhis2-analytics-aggregate` | Raw aggregate analytics |
| `dhis2-analytics-enrollments` | Enrollment analytics results |
| `dhis2-analytics-events` | Event analytics results |
| `dhis2-datastore` | All dataStore entries |
| `dhis2-datastore-{namespace}` | All keys in a specific namespace |
| `dhis2-datastore-{namespace}-{key}` | Single dataStore key |
| `dhis2-app-config` | App configuration keys (layout, settings) |
| `dhis2-dashboard-layout` | Dashboard layout config |
| `dhis2-display-settings` | Display/theme settings |

### Legacy: `unstable_cache`

`unstable_cache` still exists in Next.js 16 for backwards compatibility but its `unstable_` prefix is unchanged. It is **not recommended** for new code. If you are upgrading an existing project, the official codemod will remove the `unstable_` prefix from `cacheTag` and `cacheLife` imports but `unstable_cache` the function wrapper remains as-is. Migrate to `'use cache'` when possible.

---

## 4. Strategy 2 — React `cache()` for Request Deduplication

`React.cache()` is a **request-scoped memoization** primitive. It does not persist across requests but prevents the same function from being called multiple times **within a single server render**.

### Problem It Solves

A dashboard page may render many components that all need the same data — the app config from dataStore, or the same visualization config referenced in multiple places:

```
DashboardPage renders:
  <DashboardHeader />       → calls getDashboardLayout()   ← fetch #1
  <DashboardSidebar />      → calls getDashboardLayout()   ← fetch #2  (redundant!)
  <DashboardGrid />         → calls getDashboardLayout()   ← fetch #3  (redundant!)
  <VisualizationCard id="A" /> → calls getVisualizationById('A')  ← fetch #4
  <VisualizationCard id="A" /> → calls getVisualizationById('A')  ← fetch #5  (redundant!)
```

With `React.cache()`, only fetch #1, #4 run. Everything else reuses the memoized result.

### Implementation

```ts
// lib/dhis2/programs.ts
import { cache } from 'react';
import { getPrograms as _getPrograms, getProgramById as _getProgramById } from './cached';

// Wrapping the already-cached functions with React.cache() adds
// request-level deduplication on top of the persistent use cache layer.
export const getPrograms = cache(_getPrograms);
export const getProgramById = cache(_getProgramById);
```

---

## 5. Strategy 3 — On-Demand Revalidation via API Route

Allows you to **bust the cache immediately** when DHIS2 configuration changes, without waiting for the `cacheLife` interval to expire. This is the primary mechanism for keeping visualization configs, analytics results, and dataStore values fresh after an editor makes changes.

### API Route

```ts
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const { tag, path, secret } = await req.json();

  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  if (tag) {
    revalidateTag(tag);
    return NextResponse.json({
      revalidated: true,
      type: 'tag',
      tag,
      at: new Date().toISOString(),
    });
  }

  if (path) {
    revalidatePath(path);
    return NextResponse.json({
      revalidated: true,
      type: 'path',
      path,
      at: new Date().toISOString(),
    });
  }

  return NextResponse.json({ error: 'No tag or path provided' }, { status: 400 });
}
```

### Usage by API Domain

**Visualizations — bust a single chart/table/map config:**
```bash
# A specific visualization was updated in DHIS2
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-visualization-abc123", "secret": "YOUR_SECRET"}'

# All visualization configs (e.g. after a bulk import)
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-visualizations", "secret": "YOUR_SECRET"}'
```

**Analytics — bust query results after a data aggregation run:**
```bash
# All analytics results (e.g. after a DHIS2 analytics export job completes)
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-analytics", "secret": "YOUR_SECRET"}'

# Analytics for a specific visualization only
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-analytics-abc123", "secret": "YOUR_SECRET"}'

# Enrollment analytics only
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-analytics-enrollments", "secret": "YOUR_SECRET"}'
```

**dataStore — bust app config after layout or settings change:**
```bash
# Dashboard layout was updated
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-dashboard-layout", "secret": "YOUR_SECRET"}'

# Display settings changed
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-display-settings", "secret": "YOUR_SECRET"}'

# All app config keys
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2-app-config", "secret": "YOUR_SECRET"}'

# Nuclear option — bust everything
curl -X POST https://your-app.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "dhis2", "secret": "YOUR_SECRET"}'
```

### Typical Revalidation Triggers

| Event in DHIS2 | Tag to Revalidate |
|---|---|
| Editor saves a visualization | `dhis2-visualization-{id}` |
| Bulk visualization import | `dhis2-visualizations` |
| Analytics export job completes | `dhis2-analytics` |
| Program enrollment data updated | `dhis2-analytics-enrollments` |
| Event program data updated | `dhis2-analytics-events` |
| Dashboard layout changed in dataStore | `dhis2-dashboard-layout` |
| App config / settings changed | `dhis2-app-config` |
| Any dataStore namespace updated | `dhis2-datastore-{namespace}` |

---

## 6. Strategy 4 — Draft Mode for Instant Live Changes

Draft Mode is a Next.js built-in feature that sets a secure bypass cookie on the user's session. When enabled, Server Components detect the cookie and can skip caching entirely — serving live DHIS2 data in real time. It is the standard approach for giving visualization editors a preview experience without affecting production responses for other users.

> **Next.js 15/16 change:** `draftMode()` is now **async** — you must `await` it everywhere. Calling it synchronously will throw an error.

### How It Works

```
Editor updates a visualization in DHIS2, wants to preview it immediately
        │
        ▼
Editor visits /api/draft/enable?secret=XXX&redirect=/dashboard/malaria
        │
        ▼
Route handler calls (await draftMode()).enable()
        │  Sets __prerender_bypass cookie on the session
        ▼
Editor is redirected to /dashboard/malaria — sees live DHIS2 data
        │  Visualization configs, analytics, and dataStore all bypass cache
        ▼
Other users (no cookie) continue seeing cached responses unaffected
```

### Enable / Disable Route Handlers

```ts
// app/api/draft/enable/route.ts
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'
import { NextRequest } from 'next/server'

export async function GET(req: NextRequest) {
  const { searchParams } = new URL(req.url)
  const secret = searchParams.get('secret')
  const redirectTo = searchParams.get('redirect') ?? '/'

  if (secret !== process.env.DRAFT_SECRET) {
    return new Response('Invalid draft token', { status: 401 })
  }

  // draftMode() is async in Next.js 15/16
  const draft = await draftMode()
  draft.enable()

  redirect(redirectTo)
}
```

```ts
// app/api/draft/disable/route.ts
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'

export async function GET() {
  const draft = await draftMode()
  draft.disable()
  redirect('/')
}
```

### Bypassing `use cache` in Draft Mode

Since `'use cache'` functions cannot directly call `draftMode()` inside the cached scope (dynamic APIs are not allowed inside cache boundaries), the pattern is to check draft mode **before** calling the cached function and route to a live fetch instead:

```ts
// lib/dhis2/visualizations.ts
import { draftMode } from 'next/headers'
import { cacheTag, cacheLife } from 'next/cache'
import { dhis2Client } from './client'

// ── Cached version ─────────────────────────────────────────────────────
async function getVisualizationByIdCached(id: string) {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations', `dhis2-visualization-${id}`)
  cacheLife('dhis2Visualization')
  return dhis2Client.get(`/visualizations/${id}.json`)
}

// ── Live version (draft mode) — no caching ─────────────────────────────
async function getVisualizationByIdLive(id: string) {
  return dhis2Client.get(`/visualizations/${id}.json`)
}

// ── Public entry point — draft-aware ──────────────────────────────────
export async function getVisualizationById(id: string) {
  const { isEnabled } = await draftMode()
  return isEnabled
    ? getVisualizationByIdLive(id)
    : getVisualizationByIdCached(id)
}
```

Apply the same pattern for analytics and dataStore:

```ts
// lib/dhis2/analytics.ts
async function getAnalyticsCached(visualizationId: string, dimensions: string[], filters: string[]) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', `dhis2-analytics-${visualizationId}`)
  cacheLife('dhis2Analytics')
  return dhis2Client.get('/analytics.json', { dimension: dimensions, filter: filters })
}

async function getAnalyticsLive(dimensions: string[], filters: string[]) {
  return dhis2Client.get('/analytics.json', { dimension: dimensions, filter: filters })
}

export async function getAnalyticsForVisualization(
  visualizationId: string,
  dimensions: string[],
  filters: string[] = []
) {
  const { isEnabled } = await draftMode()
  return isEnabled
    ? getAnalyticsLive(dimensions, filters)
    : getAnalyticsCached(visualizationId, dimensions, filters)
}
```

```ts
// lib/dhis2/datastore.ts
async function getAppConfigCached() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config')
  cacheLife('dhis2DataStore')
  return dhis2Client.get('/dataStore/my-viz-app/config')
}

async function getAppConfigLive() {
  return dhis2Client.get('/dataStore/my-viz-app/config')
}

export async function getAppConfig() {
  const { isEnabled } = await draftMode()
  return isEnabled ? getAppConfigLive() : getAppConfigCached()
}
```

### Using a Server Action to Disable Draft Mode

For a smoother UX, you can also disable draft mode via a **Server Action** rather than a redirect to a route handler — useful when building an exit button in the banner:

```ts
// app/actions/draft.ts
'use server'
import { draftMode } from 'next/headers'
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export async function disableDraftMode() {
  const draft = await draftMode()
  draft.disable()
  revalidatePath('/')
  redirect('/')
}
```

```tsx
// components/DraftModeBanner.tsx
import { draftMode } from 'next/headers'
import { disableDraftMode } from '@/app/actions/draft'

export async function DraftModeBanner() {
  const { isEnabled } = await draftMode()

  if (!isEnabled) return null

  return (
    <div style={{ background: '#f59e0b', padding: '8px 16px', textAlign: 'center', fontSize: 14 }}>
      ⚠️ <strong>Draft Mode Active</strong> — Viewing live DHIS2 data, bypassing all caches.{' '}
      <form action={disableDraftMode} style={{ display: 'inline' }}>
        <button type="submit" style={{ marginLeft: 8, textDecoration: 'underline', background: 'none', border: 'none', cursor: 'pointer' }}>
          Exit Draft Mode
        </button>
      </form>
    </div>
  )
}
```

Add the banner to your root layout so it appears on every page when active:

```tsx
// app/layout.tsx
import { DraftModeBanner } from '@/components/DraftModeBanner'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <DraftModeBanner />
        {children}
      </body>
    </html>
  )
}
```

### Enabling Draft Mode

Share this URL with content editors (keep `DRAFT_SECRET` private and out of version control):

```
https://your-app.com/api/draft/enable?secret=YOUR_DRAFT_SECRET&redirect=/dashboard
```

The `__prerender_bypass` cookie is scoped to the session and **regenerated on every `next build`**, so the URL is safe to share per-deploy without risk of permanent bypass.

### Important: `prefetch={false}` on Draft Links

If you link to the disable route using `<Link>`, Next.js will prefetch it on hover, accidentally clearing the draft cookie. Always pass `prefetch={false}`:

```tsx
import Link from 'next/link'

// ❌ Will prefetch and accidentally disable draft mode on hover
<Link href="/api/draft/disable">Exit</Link>

// ✅ Correct
<Link href="/api/draft/disable" prefetch={false}>Exit</Link>
```

The Server Action approach (`disableDraftMode`) avoids this issue entirely since it is triggered by form submission, not navigation.

---

## 7. Strategy 5 — Redis Persistent Cache Handler

By default, Next.js stores its data cache **in memory**. This means it is **lost on every container restart** — a critical concern in Docker deployments. The `@neshca/cache-handler` library replaces the default cache with Redis.

### Why This Matters in Docker

```
Container starts  →  cache is empty  →  cold DHIS2 requests on every deploy
Container restarts (OOM, update, crash)  →  same problem
Multiple replicas  →  each has its own cache, inconsistent responses
```

Redis solves all three.

### Installation

```bash
npm install @neshca/cache-handler redis
```

### Cache Handler

```ts
// cache-handler.ts  (root of project, next to next.config.js)
import { CacheHandler } from '@neshca/cache-handler';
import createRedisHandler from '@neshca/cache-handler/redis-strings';
import createLruHandler from '@neshca/cache-handler/local-lru';
import { createClient } from 'redis';

CacheHandler.onCreation(async () => {
  let redisHandler;

  try {
    const client = createClient({ url: process.env.REDIS_URL });

    client.on('error', (err) => {
      console.error('[Cache] Redis error:', err);
    });

    await client.connect();

    redisHandler = createRedisHandler({
      client,
      keyPrefix: 'nextjs:',
      timeoutMs: 1000,
    });
  } catch (err) {
    console.warn('[Cache] Redis unavailable, falling back to in-memory LRU:', err);
  }

  return {
    // Redis first, LRU as fallback
    handlers: [redisHandler, createLruHandler()].filter(Boolean),
  };
});

export default CacheHandler;
```

### next.config.js

```js
// next.config.js
module.exports = {
  cacheHandler:
    process.env.NODE_ENV === 'production'
      ? require.resolve('./cache-handler')
      : undefined,

  // Required when using custom cache handler
  cacheMaxMemorySize: 0,
};
```

### Docker Compose Example

```yaml
# docker-compose.yml
services:
  app:
    image: your-nextjs-app:latest
    environment:
      REDIS_URL: redis://cache:6379
      DHIS2_BASE_URL: https://your-dhis2.org
      DHIS2_AUTH: base64credentials
      REVALIDATION_SECRET: your-secret
      DRAFT_SECRET: your-draft-secret
    depends_on:
      - cache

  cache:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes   # Persist across Redis restarts too

volumes:
  redis_data:
```

---

## 8. Strategy 6 — Server Component Cache Boundaries

Structure your component tree so expensive DHIS2 fetches live **as high as possible**, and data is passed down as props. This avoids redundant fetches even without `React.cache()`.

### Anti-pattern — Each Visualization Fetches Its Own Config Independently

```tsx
// ❌ Each card fetches its own config and analytics independently
// → 6 separate DHIS2 API calls on a dashboard with 3 visualizations
export default async function DashboardPage() {
  const { layout } = await getDashboardLayout()

  return (
    <div>
      {layout.visualizationIds.map(id => (
        <VisualizationCard key={id} visualizationId={id} />
        // ^ each card independently calls getVisualizationById(id) AND getAnalytics(...)
      ))}
    </div>
  )
}
```

### Recommended Pattern — Fetch at Page Level, Pass Down as Props

```tsx
// ✅ All config fetched once at page level, analytics in parallel
export default async function DashboardPage() {
  // Step 1: Load the dashboard layout and app config from dataStore
  const [layout, displaySettings] = await Promise.all([
    getDashboardLayout(),
    getDisplaySettings(),
  ])

  // Step 2: Load all visualization configs in parallel
  const visualizations = await Promise.all(
    layout.visualizationIds.map(id => getVisualizationById(id))
  )

  // Step 3: Fire all analytics queries in parallel using configs already loaded
  const analyticsResults = await Promise.all(
    visualizations.map(viz =>
      getAnalyticsForVisualization(viz.id, buildDimensions(viz), buildFilters(viz))
    )
  )

  return (
    <div style={{ background: displaySettings.theme.backgroundColor }}>
      <DashboardHeader layout={layout} />
      <div className="viz-grid">
        {visualizations.map((viz, i) => (
          <VisualizationCard
            key={viz.id}
            config={viz}                   // pre-fetched config, no extra call
            data={analyticsResults[i]}     // pre-fetched analytics, no extra call
            settings={displaySettings}
          />
        ))}
      </div>
    </div>
  )
}
```

### Streaming with Suspense — Progressive Loading for Heavy Analytics

For dashboards with many visualizations, stream them in progressively so the page isn't blocked by the slowest analytics query:

```tsx
// app/dashboard/[dashboardId]/page.tsx
import { Suspense } from 'react'

export default async function DashboardPage({ params }: { params: Promise<{ dashboardId: string }> }) {
  const { dashboardId } = await params

  // Critical — loads first from dataStore cache, blocks the static shell
  const [layout, displaySettings, appConfig] = await Promise.all([
    getDashboardLayout(),
    getDisplaySettings(),
    getAppConfig(),
  ])

  return (
    <div>
      {/* Renders immediately — dataStore is fast and long-cached */}
      <DashboardHeader layout={layout} settings={displaySettings} />
      <DashboardSidebar config={appConfig} />

      {/* Each visualization streams in independently */}
      {/* A slow enrollment analytics query doesn't block a fast aggregate chart */}
      <div className="viz-grid">
        {layout.visualizationIds.map(id => (
          <Suspense key={id} fallback={<VisualizationSkeleton />}>
            <VisualizationCard visualizationId={id} settings={displaySettings} />
          </Suspense>
        ))}
      </div>
    </div>
  )
}
```

---

## 9. Combining All Strategies — The Full Stack

### Unified Data Fetching Layer

```ts
// lib/dhis2/index.ts
import { cache } from 'react'
import { cacheTag, cacheLife } from 'next/cache'
import { draftMode } from 'next/headers'
import { dhis2Client } from './client'

// ─── Helper: draft-aware router ──────────────────────────────────────────────
async function draftAware<T>(cached: () => Promise<T>, live: () => Promise<T>): Promise<T> {
  const { isEnabled } = await draftMode()
  return isEnabled ? live() : cached()
}

// ─── Visualizations ──────────────────────────────────────────────────────────

async function _getVisualizationsCached() {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations')
  cacheLife('dhis2Visualization')
  return dhis2Client.get('/visualizations.json', {
    fields: 'id,displayName,type,description',
    paging: false,
  })
}

async function _getVisualizationByIdCached(id: string) {
  'use cache'
  cacheTag('dhis2', 'dhis2-visualizations', `dhis2-visualization-${id}`)
  cacheLife('dhis2Visualization')
  return dhis2Client.get(`/visualizations/${id}.json`, {
    fields: 'id,displayName,type,columns[*],rows[*],filters[*],organisationUnits[*],periods[*],legendSet[*]',
  })
}

export const getVisualizations    = cache(() => draftAware(_getVisualizationsCached, () => dhis2Client.get('/visualizations.json', { paging: false })))
export const getVisualizationById = cache((id: string) => draftAware(() => _getVisualizationByIdCached(id), () => dhis2Client.get(`/visualizations/${id}.json`)))

// ─── Analytics ───────────────────────────────────────────────────────────────

async function _getAnalyticsCached(vizId: string, dimensions: string[], filters: string[]) {
  'use cache'
  cacheTag('dhis2', 'dhis2-analytics', `dhis2-analytics-${vizId}`)
  cacheLife('dhis2Analytics')

  const result = await dhis2Client.get('/analytics.json', { dimension: dimensions, filter: filters })
  if (!result?.rows?.length) {
    cacheLife('minutes')   // Empty result — retry soon, data may not have aggregated yet
    return result
  }
  return result
}

export const getAnalyticsForVisualization = cache(
  (vizId: string, dimensions: string[], filters: string[] = []) =>
    draftAware(
      () => _getAnalyticsCached(vizId, dimensions, filters),
      () => dhis2Client.get('/analytics.json', { dimension: dimensions, filter: filters })
    )
)

// ─── dataStore ───────────────────────────────────────────────────────────────

async function _getAppConfigCached() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config')
  cacheLife('dhis2DataStore')
  return dhis2Client.get('/dataStore/my-viz-app/config')
}

async function _getDashboardLayoutCached() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config', 'dhis2-dashboard-layout')
  cacheLife('dhis2DataStore')
  return dhis2Client.get('/dataStore/my-viz-app/dashboardLayout')
}

async function _getDisplaySettingsCached() {
  'use cache'
  cacheTag('dhis2', 'dhis2-datastore', 'dhis2-app-config', 'dhis2-display-settings')
  cacheLife('dhis2DataStore')
  return dhis2Client.get('/dataStore/my-viz-app/displaySettings')
}

export const getAppConfig       = cache(() => draftAware(_getAppConfigCached,       () => dhis2Client.get('/dataStore/my-viz-app/config')))
export const getDashboardLayout = cache(() => draftAware(_getDashboardLayoutCached, () => dhis2Client.get('/dataStore/my-viz-app/dashboardLayout')))
export const getDisplaySettings = cache(() => draftAware(_getDisplaySettingsCached, () => dhis2Client.get('/dataStore/my-viz-app/displaySettings')))
```

---

## 10. Environment Variables Reference

```env
# DHIS2 Connection
DHIS2_BASE_URL=https://your-dhis2-instance.org
DHIS2_AUTH=dXNlcm5hbWU6cGFzc3dvcmQ=    # base64(username:password)

# Cache Invalidation
REVALIDATION_SECRET=a-long-random-secret-string

# Draft Mode
DRAFT_SECRET=another-long-random-secret-string

# Redis (optional but recommended for Docker)
REDIS_URL=redis://cache:6379

# Next.js
NODE_ENV=production
```

> **Security note:** Never expose `REVALIDATION_SECRET` or `DRAFT_SECRET` in client-side code or public URLs. Both routes should be server-side only.

---

## 11. Caching Strategy Comparison Table

| Strategy | Cache Scope | Survives Restart | Draft Safe | Invalidation | Best For |
|---|---|---|---|---|---|
| `'use cache'` directive | Cross-request | ❌ (memory) | ✅ bypass wrapper | `revalidateTag()` | All DHIS2 SDK / query engine calls |
| `cacheTag` + `cacheLife` | Cross-request | ❌ (memory) | ✅ N/A | `revalidateTag()` | Granular tag & TTL control per resource |
| `React.cache()` | Single request | ❌ | ✅ always runs | N/A (per-request) | Deduplication across components in render |
| On-demand revalidation | All above | ✅ on demand | ✅ N/A | `revalidateTag()` | Triggered by DHIS2 config changes |
| Draft Mode | Session | ❌ | N/A (is draft) | `await draftMode().disable()` | Content preview / editing |
| Redis cache handler | Cross-request | ✅ | ✅ bypassed in draft | `revalidateTag()` | Docker / multi-replica persistence |
| Server Component props | Single render | ❌ | ✅ | N/A | Avoiding child re-fetches |

---

## 12. Implementation Plan

### Phase 1 — Foundation (Day 1–2)

**Goal:** Replace any ad-hoc DHIS2 fetching with a typed, cacheable data layer using `use cache`.

- [ ] Enable `cacheComponents: true` in `next.config.ts`
- [ ] Define custom `cacheLife` profiles (`dhis2Meta`, `dhis2Config`, `dhis2System`) in `next.config.ts`
- [ ] Create `lib/dhis2/client.ts` — DHIS2 query engine / SDK wrapper
- [ ] Create `lib/dhis2/index.ts` — typed exports using `'use cache'`, `cacheTag`, and `cacheLife` per resource
- [ ] Wrap all public functions with `React.cache()` for request deduplication
- [ ] Define and document tag naming convention for the project
- [ ] Add environment variable validation on startup (`DHIS2_BASE_URL`, `DHIS2_AUTH`)

**Deliverable:** All DHIS2 fetches go through a single, consistent layer.

---

### Phase 2 — On-Demand Revalidation (Day 2–3)

**Goal:** Allow cache to be cleared immediately when DHIS2 configuration changes.

- [ ] Create `app/api/revalidate/route.ts` with secret-key protection
- [ ] Test endpoint with `curl` for each tag type
- [ ] Document available tags for the team/ops to use
- [ ] (Optional) Create an admin UI button that triggers revalidation per resource
- [ ] (Optional) Configure DHIS2 webhook or trigger script to call the endpoint automatically

**Deliverable:** Any team member or automated process can bust the cache with a single API call.

---

### Phase 3 — Draft Mode (Day 3–4)

**Goal:** Allow editors to preview live DHIS2 data without affecting cached production responses.

- [ ] Create `app/api/draft/enable/route.ts` — uses `await draftMode()` (async API)
- [ ] Create `app/api/draft/disable/route.ts`
- [ ] Create `app/actions/draft.ts` — Server Action for banner exit button (avoids prefetch cookie issue)
- [ ] Add `DraftModeBanner` server component to root layout (also uses `await draftMode()`)
- [ ] Implement `draftAware()` helper in `lib/dhis2/index.ts` to route to live vs cached functions
- [ ] Ensure `<Link>` to disable route uses `prefetch={false}` if used anywhere
- [ ] Generate and securely share `DRAFT_SECRET` with content editors
- [ ] Document enable/disable URLs and Server Action for the team

**Deliverable:** Content editors can toggle a live preview mode without code deploys.

---

### Phase 4 — Redis Persistence (Day 4–5)

**Goal:** Ensure cache survives container restarts and is shared across replicas.

- [ ] Add `redis` and `@neshca/cache-handler` to `package.json`
- [ ] Create `cache-handler.ts` at project root with Redis + LRU fallback
- [ ] Update `next.config.js` with `cacheHandler` and `cacheMaxMemorySize: 0`
- [ ] Update `docker-compose.yml` (or Kubernetes manifests) to add Redis service
- [ ] Add `REDIS_URL` to production environment variables
- [ ] Test cache persistence across container restarts
- [ ] Test graceful fallback when Redis is unavailable

**Deliverable:** Cache is durable across deploys and shared across all app replicas.

---

### Phase 5 — Hardening & Observability (Day 5–6)

**Goal:** Make the caching system observable, resilient, and maintainable.

- [ ] Add error boundaries around DHIS2 fetches with fallback UI
- [ ] Add logging to the revalidation endpoint (what was busted and when)
- [ ] Add a health/status endpoint that reports DHIS2 connectivity and Redis status
- [ ] Set up cache hit/miss monitoring (via Redis `INFO stats` or custom middleware)
- [ ] Review and tune `cacheLife` profiles per API domain:
  - `dhis2Visualization` — `stale: 30m, revalidate: 30m, expire: 12h` (adjust to match editor workflow)
  - `dhis2Analytics` — `stale: 1h, revalidate: 1h, expire: 6h` (align with analytics export job schedule)
  - `dhis2DataStore` — `stale: 24h, revalidate: 24h, expire: 7d` (config changes rarely, on-demand busts handle urgent updates)
- [ ] Document runbook: what to do when cache is stale, Redis is down, draft mode is stuck

**Deliverable:** The caching layer is production-ready with visibility and documented ops procedures.

---

### Phase 6 — Component Tree Optimisation (Ongoing)

**Goal:** Ensure Server Components are structured to minimise redundant DHIS2 API calls per render.

- [ ] Audit dashboard pages — identify components that independently call `getVisualizationById` or `getAnalytics` for the same IDs
- [ ] Lift shared dataStore fetches (`getDashboardLayout`, `getDisplaySettings`) to page level and pass as props
- [ ] Add `Suspense` boundaries around each `VisualizationCard` so slow analytics queries stream independently
- [ ] Ensure enrollment/event analytics calls (slowest) are always behind `Suspense` and never block the page shell
- [ ] Replace any `useEffect`-based analytics fetching on the client with Server Component fetches where possible

**Deliverable:** Zero redundant DHIS2 requests per render, with progressive loading for heavy data.

---

### Summary Timeline

| Phase | Focus | Duration |
|---|---|---|
| 1 | Data layer foundation | Day 1–2 |
| 2 | On-demand revalidation | Day 2–3 |
| 3 | Draft mode | Day 3–4 |
| 4 | Redis persistence | Day 4–5 |
| 5 | Hardening & observability | Day 5–6 |
| 6 | Component optimisation | Ongoing |

---

*Last updated: 2026-03-06 | Stack: Next.js 16+ App Router, DHIS2 Query Engine as CMS, Docker*