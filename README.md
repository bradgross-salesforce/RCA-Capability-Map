# RCA Capability Map

A single-file, zero-dependency HTML tool for tracking and visualising delivery status across a Salesforce Revenue Cloud Advanced (RCA) implementation programme. Built for governance leads and programme management to maintain a live, always-current view of capability coverage across release milestones — with built-in editing for adding and removing capabilities directly in the browser.

---

## Purpose

Enterprise RCA implementations typically run multiple parallel workstreams. Without a shared view of what each pod is building, when it is targeted, and whether it is on track, governance conversations happen without a common frame of reference.

This tool gives the governance body, stream leads, and client stakeholders a single artefact that answers three questions at a glance:

- **What are we building?** — The full capability hierarchy across all domains
- **When is it targeted?** — Release targeting per capability
- **How are we tracking?** — Delivery status with at-risk and behind items surfaced immediately
- **What's the detail?** — Description view surfaces capability definitions in a printable, screenshot-friendly format

The source of truth is a Google Sheet maintained by pod leads. The viewer reflects it instantly on refresh. No server, no database, no build step — the entire tool is one HTML file.

---

## How It Works

### Data Model

Capabilities are organised in a four-level hierarchy:

| Level | Label | Example |
|-------|-------|---------|
| L1 | Domain | Quoting |
| L2 | Functional Area | Base Pricing |
| L3 | Capability | Multi-Currency |
| L4 | Sub-Capability (Custom) | Cost + Margin (Calculated) |

Each row in the backing Google Sheet carries:

| Column | Purpose |
|--------|---------|
| `L1 - Domain` through `L4 - Custom` | Hierarchy labels |
| `Cap ID` | Unique identifier (e.g. `CapID36`) |
| `Reports To` | Parent Cap ID — drives the tree structure |
| `Level` | L0 through L4 |
| `Status` | Delivery status (see values below) |
| `Customization Level` | Low / Medium / High complexity indicator |
| `Pod` | Owning pod (e.g. Pod 1, DevOps/Integration) |
| `Release` | Target release (e.g. May 2026, Oct 2026) |
| `Definition/Description` | Optional tooltip text shown on hover |

### Status Values

| Value | Badge | Meaning |
|-------|-------|---------|
| `On Target` | `OT` green | Delivery on schedule |
| `At Risk` | `AR` amber | Risk identified, needs attention |
| `Behind` | `BE` red | Slipped — escalation warranted |
| `Complete` | `CP` blue | Delivered and accepted |
| `Not Started` | `—` grey | Not yet in flight |
| `Out of Scope` | `OS` purple | Explicitly descoped |

### Data Flow

```
Google Sheet (pod leads update)
        ↓  published as CSV (File → Share → Publish to web)
  URL bar in viewer → Refresh from Sheet
        ↓
  CSV parsed in-browser → hierarchy built in memory
        ↓
  Map rendered as DOM columns, filters applied
```

The viewer can also load a local CSV file via the **Load CSV** button, which is useful when network restrictions block the Google Sheets URL fetch.

### Hierarchy Resolution

The JavaScript parser reads all rows, indexes every `Cap ID`, then walks the `Reports To` column to assemble parent-child relationships. Any row whose `Reports To` value does not match an existing `Cap ID` is flagged as an **orphan** — a yellow warning banner lists affected rows so data issues surface immediately rather than silently hiding rows.

### Filtering

Four independent filters can be combined:

- **Status** — isolate a specific delivery state
- **Release** — show only May 2026 or Oct 2026 items
- **Domain** — focus on a single L1 column
- **Complexity** — filter by Low / Medium / High customisation level

Filters apply to both the Map view and the Description view.

### Three Views

A view toggle in the toolbar switches between three modes:

| View | Purpose |
|------|---------|
| **Map** | The default column-based capability map — one column per domain, grouped by functional area |
| **Descriptions** | A flat, printable table showing only capabilities that have descriptions, grouped by domain and functional area. Designed for screenshots and PDF export. Respects Status, Release, and Domain filters. |
| **Edit** | An editable hierarchy view where users can add new L3 capabilities and L4 sub-capabilities, or delete existing ones. Changes live in memory until exported via **Export CSV**. |

### Stats Bar

The header displays a live count of capabilities by status, calculated from the currently loaded data. This gives a programme-level health summary without needing to scroll the map.

---

## Using the Tool

### For Governance / Programme Management

1. Open the HTML file in any modern browser
2. Paste the published Google Sheet CSV URL into the URL bar
3. Click **Refresh from Sheet**
4. Use filters to scope the view for meeting context (e.g. filter Status to "At Risk" for escalation reviews)
5. Switch to **Descriptions** view for a printable summary of capability definitions
6. Use **Export CSV** to snapshot the current data for records

### For Pod Leads — Updating Status

1. Open the shared Google Sheet
2. Filter the `Pod` column to your pod name
3. Update the `Status` column using the exact values listed above
4. Optionally add a short note in `Definition/Description` — it appears as a hover tooltip
5. Save — changes are live for anyone who refreshes the viewer

### For Adding New Capabilities

Capabilities can be added in two ways:

**Via the Edit view (recommended for quick adds):**

1. Switch to the **Edit** view using the toggle in the toolbar
2. Find the functional area where the capability belongs
3. Click **+ Capability** (for L3) or **+ Sub-Capability** (for L4)
4. Fill in the name, status, complexity, release, and description
5. Click **Add** — the capability is immediately reflected in the Map and Description views
6. Click **Export CSV** to save your changes as a file
7. Upload the exported CSV back to Google Sheets to make changes permanent

**Via the Google Sheet directly:**

1. Add a row at the bottom of the sheet
2. Assign a unique `Cap ID` continuing the existing sequence
3. Set `Reports To` to the `Cap ID` of the direct parent — **this must match exactly**
4. Fill L columns only down to the level of the capability; leave deeper columns blank
5. Set `Level` to L1, L2, L3, or L4
6. Fill `Pod` and `Release`

### For Deleting Capabilities

1. Switch to the **Edit** view
2. Click the **x** button next to the capability you want to remove
3. Confirm the deletion — sub-capabilities are also removed
4. Export CSV to persist the change

### Getting the Google Sheet CSV URL

In Google Sheets: **File → Share → Publish to web** → select your sheet tab → set format to **CSV** → click Publish. Copy that URL into the viewer's URL bar.

---

## Visual Design

The tool is styled to align with the **Salesforce Lightning Design System 2 (SLDS 2) / Cosmos theme** design language:

- Colour palette derived from SLDS 2 global styling hooks (`--slds-g-color-*`)
- Warm grey canvas (`#f3f2f2`), white card surfaces, true black nav bar
- Domain columns use SLDS semantic colours — brand blue, purple, teal, orange, red, green, gold, neutral
- Status badges use SLDS semantic status colours
- System font stack consistent with post-SLDS-2 Salesforce UI

No external CSS framework or CDN is required. All styles are self-contained in the `<style>` block.

---

## File Structure

The entire tool is a single HTML file with three logical sections:

```
rca_capability_map_v2.html
├── <style>          CSS — all visual styles, SLDS 2 design tokens as CSS custom properties
├── <body>           HTML — header, URL bar, filter bar, legend, map/desc/edit views, README modal
└── <script>         JavaScript — CSV parser, hierarchy builder, renderers, filter logic, CRUD, file I/O
    ├── CSV_DEFAULT       Embedded fallback data (current snapshot)
    ├── PALETTE           Domain → colour mapping
    ├── parseCSV()        Robust CSV parser handling quoted fields
    ├── buildHierarchy()  Assembles L1→L4 tree from flat rows, detects orphans
    ├── renderL1/L2/Item()  DOM string builders for map columns
    ├── setView()         3-way view toggle (map / descriptions / edit)
    ├── renderDescView()  Description table renderer, filter-aware
    ├── renderEditView()  Edit mode renderer with add/delete controls
    ├── saveNewCap()      Add capability with auto-generated Cap ID
    ├── deleteCapability() Remove capability with cascade delete
    ├── rebuildFromRows() Reconstruct CSV from in-memory data
    ├── applyFilters()    Live DOM filtering across four dimensions
    ├── buildStats()      Header stat chip calculation
    ├── loadSheet()       Google Sheets URL fetch with CORS proxy fallback
    └── dlCSV()           CSV export of currently loaded data
```

---

## Potential Improvements

### Data & Governance

- **Inline status editing** — allow users to update status, complexity, and release directly in the Edit view without re-adding the row
- **Change history / audit trail** — track who changed what status and when; currently the sheet has no versioning visible in the viewer
- **Baseline comparison** — load two CSV snapshots and highlight what changed between them; useful for sprint-to-sprint governance reviews
- **localStorage persistence** — auto-save edits to the browser so changes survive a page refresh without needing to export/re-import

### Viewer & UX

- **Collapsed domains** — allow L1 columns to be collapsed to save horizontal space; useful when presenting a subset of domains
- **Search / find** — a text search box to jump to a specific capability by name or Cap ID; becomes more valuable as the catalogue grows
- **Dark mode** — SLDS 2 Cosmos supports dark mode natively; the CSS variable structure is already in place to support a `prefers-color-scheme` media query
- **Responsive / mobile layout** — currently optimised for desktop; a stacked single-column layout for tablet use in client meetings would be useful
- **Pod views** — re-introduce pod-based filtering and views once multiple pods are actively using the tool

### Programme Metrics

- **Progress bars on L1 headers** — a thin completion bar on each domain column header showing the percentage of capabilities at `On Target` or `Complete`
- **Release burn-up chart** — a simple inline chart showing capabilities moving to Complete over time, built from dated CSV snapshots
- **Complexity-weighted completion** — weight progress by High/Medium/Low complexity rather than raw count, giving a more accurate delivery health signal
- **Risk summary panel** — a collapsible sidebar listing all At Risk and Behind items with their release, separate from the map view

### Infrastructure

- **GitHub Actions auto-publish** — on push to main, publish the HTML to GitHub Pages so the governance team always has a URL to share rather than passing a file around
- **CSV in the repo** — version-control the capability CSV alongside the viewer so the Git history becomes the audit trail
- **Automated data validation** — a simple CI check that parses the CSV and fails if any orphaned rows, missing Cap IDs, or invalid status values are present

---

## Requirements

- Any modern browser (Chrome, Edge, Firefox, Safari)
- No server, build tools, or dependencies
- Internet access required only for the Google Sheets URL fetch; local CSV load works fully offline

---

## Version History

| Version | Notes |
|---------|-------|
| v0.1 | Initial release — embedded CSV, Google Sheet live refresh, five-dimension filtering, preset views, orphan detection, print stylesheet |
| v0.2 | SLDS 2 / Cosmos theme, three-view toggle (Map / Descriptions / Edit), in-browser capability add/delete (CRUD), removed pod filtering and preset views, Salesforce logo, streamlined filter bar |

---

*Questions or updates — contact programme management.*
