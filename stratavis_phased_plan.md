# StrataVis — Phased Build Plan
**Version 0.1 | May 13, 2026**

---

## Overview

StrataVis is built in three phases. Each phase delivers a usable, tested increment.
Maps are intentionally deferred to Phase 2 so the data model, API, and admin tooling
can be validated through the simpler Timeline Viewer first.

| Phase | Name | Primary Deliverable | Maps? |
|---|---|---|---|
| MVP | Foundation + Timeline | Working timeline viewer, full data model, API, admin | No |
| v1 | Map Viewer | Map viewer, spatial data entry, basemap pipeline | Yes |
| v2 | Polish + Scale | Performance, import/ingest, PWA, additional viewer types | Yes |

---

## Phase MVP — Foundation & Timeline Viewer

**Goal:** A fully usable, deployed application that supports creating and visualizing
events on interactive timelines. No map viewer yet. Validates the core data model,
API, admin UI, and viewer framework before adding spatial complexity.

### MVP Scope

#### Data & Storage
- [ ] Initialize `events.gpkg` with all tables (users, events, event_types, event_attributes,
      event_relationships, relationship_types, event_media, bookmarks, places)
- [ ] OGC GeoPackage geometry columns registered (places table ready but not yet exposed in UI)
- [ ] Seed data: default admin user, starter event types (Natural Disaster, Political, Financial,
      Cultural, Scientific, Military, Economic), starter relationship types (caused_by, preceded,
      related_to)
- [ ] Index strategy applied (time_start, time_end, type, place foreign key)

#### Backend / API
- [ ] FastAPI project scaffold with `.env` config (DB paths, JWT secret, media path)
- [ ] Auth endpoints: login, refresh, logout (JWT, bcrypt passwords)
- [ ] Role middleware: admin, editor, public
- [ ] Events CRUD: GET list/filter, GET single, POST, PUT, PATCH, DELETE
- [ ] Event attributes CRUD (sub-resource on events)
- [ ] Event relationships CRUD (sub-resource on events)
- [ ] Event media: upload (image, document), attach URL, retrieve, delete
- [ ] Lookups CRUD: event types, relationship types (admin-gated write)
- [ ] Bookmarks: save state, retrieve by slug, list, delete
- [ ] Users CRUD (admin only)
- [ ] Viewport query endpoint: POST `/viewport/events`
      - Time range filter on indexed columns
      - Time-bucket aggregation (clustering) at low zoom
      - Returns GeoJSON FeatureCollection (geometry null for events without places)
- [ ] OpenAPI docs auto-generated at `/api/docs`

#### Frontend — Viewer App (Public)
- [ ] React + Vite scaffold
- [ ] Zustand state management (ViewerState, ViewerSyncBus)
- [ ] Multi-viewer layout: 1-N Timeline Viewers in horizontal rows
- [ ] Timeline Viewer (D3.js):
  - Smooth zoom: centuries to seconds
  - Events as rectangles (ranged) or circles (point-in-time)
  - Lane grouping by event type (default) or custom attribute
  - Time-bucket density chart at low zoom; expands to individual events on zoom-in
  - Relationship lines: SVG bezier curves between markers, toggle-able, hidden below zoom threshold
  - Pan and zoom behavior via D3 zoom
- [ ] Per-viewer filter panel: filter by event type, time range, free-text
- [ ] Linked viewer mode toggle: time range sync across viewers
- [ ] Collapse / close individual viewers
- [ ] Event detail modal: title, Markdown description, attributes, media (inline images,
      document links, external URLs), related events as clickable links
- [ ] Bookmark save/load: serializes viewer layout + queries + zoom + time range to slug

#### Frontend — Admin UI (Role-gated)
- [ ] Login / logout screen
- [ ] Events manager: create, edit, delete events; manage attributes and media
- [ ] Places manager: create/edit places with geometry (basic lat/lng point input for MVP;
      full geometry editor deferred to v1)
- [ ] Lookup table manager: event types (name, color, icon), relationship types
- [ ] User manager (admin only): create, edit role, deactivate
- [ ] Basic media upload interface

#### Deployment
- [ ] Docker Compose config (API container + frontend/nginx container, shared data volume)
- [ ] Local dev instructions (uvicorn + vite dev)
- [ ] `.env.example` with all required variables
- [ ] README with setup steps for local, LAN, and VPS

### MVP Out of Scope
- Map viewer (v1)
- Basemap data pipeline
- Spatial geometry editor in admin UI (point-only input is sufficient)
- Import/ingest (CSV, GeoJSON, KML)
- Full-text search (FTS5)
- PWA / offline mode
- Event versioning / audit trail

### MVP Success Criteria
- Admin can create event types, relationship types, and users
- Editor can create events with time, type, attributes, media, relationships, and optional point location
- Public user can open the viewer, add 1-3 Timeline Viewers, set filters per viewer, zoom from centuries to seconds, view event detail, and save/share a bookmark
- All API endpoints documented and tested
- Runs in Docker Compose on a VPS with HTTPS

---

## Phase v1 — Map Viewer

**Goal:** Add the spatial dimension. Users can switch any viewer from timeline to map,
view events on an interactive zoomable map, and manage full place geometry in the admin UI.

### v1 Scope

#### Basemap Pipeline
- [ ] Download and import Natural Earth data into `basemap.gpkg`:
      ne_countries (110m, 50m, 10m), ne_states_10m, ne_rivers_10m, ne_lakes_10m, ne_populated_places
- [ ] Register all geometry columns per GeoPackage spec (EPSG:4326)
- [ ] RTree spatial indexes for all basemap tables
- [ ] MVT tile endpoint: GET `/viewport/tiles/{z}/{x}/{y}.mvt`
      - Scale-tier selection: z<=3=110m, z4-6=50m, z>=7=10m
      - GeoPackage RTree bbox query per tile
      - mapbox-vector-tile encoding

#### Backend
- [ ] Viewport query: add spatial bbox filtering via GeoPackage RTree
- [ ] Geometry simplification: Shapely Douglas-Peucker per zoom tier (reference table in arch doc)
- [ ] Spatial clustering: aggregate events by bbox cell at low zoom
- [ ] Relationship line delivery: LineString features in viewport response,
      suppressed below `relationship_min_zoom`, omitted when endpoints are outside viewport
- [ ] Tile source config: admin-manageable list of external XYZ/WMS tile source URLs per viewer

#### Frontend — Map Viewer
- [ ] MapLibre GL JS integration
- [ ] Map Viewer component: mirrors Timeline Viewer in the multi-viewer layout
- [ ] Basemap tile rendering from MVT endpoint
- [ ] External tile source overlay (configurable per viewer)
- [ ] Event layer: GeoJSON source updated per viewport query
- [ ] Point / line / polygon rendering with event type colors
- [ ] Low-zoom cluster rendering (circle + count label)
- [ ] Relationship lines layer (toggle-able, zoom-gated)
- [ ] Scale-dependent style profile (zoom breakpoint style.json)
- [ ] Viewer type switcher: user can switch a viewer between Timeline and Map without losing its query
- [ ] Linked viewer mode: time range sync extended to Map Viewer; map pan does not force timeline sync

#### Admin UI
- [ ] Full geometry editor for places: point picker, line/polygon draw tool (Leaflet.js or MapLibre draw)
- [ ] Place search and reuse when creating events
- [ ] Tile source manager (admin): add/edit/remove external XYZ/WMS sources

### v1 Out of Scope
- Import/ingest
- Full-text search
- PWA
- Event versioning

### v1 Success Criteria
- Public user can switch any viewer to Map Viewer
- Map zooms smoothly from global to street level
- Events with place geometry appear on map with correct type styling
- Relationship lines drawn on map, toggle-able, gracefully absent at low zoom
- Linked timeline + map viewers synchronize on time range
- Admin can draw/edit full place geometry

---

## Phase v2 — Polish, Performance & Scale

**Goal:** Production-hardening, power-user features, and performance headroom for large datasets.

### v2 Scope

#### Performance & Scale
- [ ] SQLite FTS5: full-text index on event title and description_md; `/events?q=` uses FTS
- [ ] Query profiling and index review (EXPLAIN QUERY PLAN on all viewport queries)
- [ ] Evaluate DuckDB spatial as optional backend for datasets >10M events
- [ ] Viewport query caching layer (in-memory LRU, invalidated on write)

#### Import / Ingest
- [ ] CSV import: map columns to event fields in admin UI
- [ ] GeoJSON import: batch create events + places from FeatureCollection
- [ ] KML import: parse placemarks to events + places

#### User Experience
- [ ] Named query presets: save/load filter configurations per viewer
- [ ] Viewer layout presets: save/load multi-viewer arrangements
- [ ] Timeline theme options: color schemes, label density, zoom breakpoint customization
- [ ] Map style editor: customize zoom-breakpoint styles in UI (vs. raw style.json)
- [ ] Relationship graph viewer (D3 force layout) — third viewer type
- [ ] Event versioning: audit trail of edits (shadow table or append-only log)

#### Deployment & Ops
- [ ] PWA: Vite PWA plugin + service worker for offline read-only cached viewer states
- [ ] Automated `.gpkg` backup script (cron / systemd timer)
- [ ] Health check endpoint: GET `/api/health`
- [ ] Structured logging (JSON logs for production)
- [ ] Optional: LDAP/SSO auth integration

### v2 Success Criteria
- Full-text search returns results in <200ms on 1M+ events
- Import of 10,000 events from CSV completes in <30 seconds
- Application is usable offline for read-only viewing after first load
- All edits are auditable with who/what/when

---

## Summary Timeline (Indicative)

| Phase | Estimated Effort | Key Risk |
|---|---|---|
| MVP | 8-12 weeks (small team) | D3 timeline zoom/clustering complexity |
| v1 | 6-8 weeks | GeoPackage MVT pipeline, spatial editor in admin UI |
| v2 | 6-10 weeks | FTS performance tuning, import edge cases |

> Estimates assume a 2-person team (1 backend / 1 frontend). Adjust proportionally.
> Each phase ends with a deployment to VPS and a review before the next phase begins.

---

## Dependency Map

```
MVP
 +-- events.gpkg schema (all tables, indexes)
 +-- FastAPI + auth + CRUD endpoints
 +-- Viewport query (time only, no spatial)
 +-- D3 Timeline Viewer
 +-- Admin UI (events, lookups, users)
 +-- Docker Compose deploy
        |
        v
v1
 +-- basemap.gpkg + Natural Earth import
 +-- MVT tile endpoint
 +-- Spatial viewport query (bbox + RTree)
 +-- MapLibre Map Viewer
 +-- Geometry editor in admin UI
        |
        v
v2
 +-- FTS5 search
 +-- Import pipeline
 +-- PWA
 +-- Relationship graph viewer
 +-- Audit trail
```
