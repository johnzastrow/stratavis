# StrataVis — Technical Architecture
**Version 0.2 | May 13, 2026**

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [System Components](#2-system-components)
3. [Data Model](#3-data-model)
4. [Data Dictionary](#4-data-dictionary)
5. [API Surface](#5-api-surface)
6. [Viewer Rendering Pipeline](#6-viewer-rendering-pipeline)
7. [Deployment Topology](#7-deployment-topology)
8. [Open Questions & Future Considerations](#8-open-questions--future-considerations)
9. [Technology Summary](#9-technology-summary)

---

## 1. Project Overview

StrataVis is a self-contained, multi-user web application for storing, editing, and visualizing
multi-dimensional event data. Events always carry a **time dimension** (resolution: year to second)
and optionally a **spatial dimension** (point, line, or polygon at any geographic scale from
global to building level).

The application renders events through pluggable **Viewer** types — initially a zoomable
**Timeline Viewer**, with a **Map Viewer** added in a later phase. Multiple viewers can be
active simultaneously, synchronized, filtered independently, and saved as shareable bookmarks.

### 1.1 Project Name & Rationale

**StrataVis** — from *strata* (layers of data across time and space) and *vis* (visualization).
The name reflects the layered, multi-dimensional nature of the data model and the viewer-based
display philosophy.

### 1.2 Design Principles

- **Self-contained:** no external service dependencies except optional basemap tile sources.
- **Scale-aware:** server simplifies and clusters data relative to client viewport and zoom level.
- **Viewer-agnostic:** new viewer types (map, 3D globe, network graph) can be added without core changes.
- **API-first:** all data operations flow through a documented REST API; UIs are consumers.
- **Portable:** runs locally, on a LAN, or on a VPS via Docker Compose with no code changes.

---

## 2. System Components

| Component | Technology | Role |
|---|---|---|
| API Server | Python / FastAPI | REST API, business logic, viewport queries, auth, slug generation |
| Geo Engine | Shapely / GDAL / Fiona / GeoPandas | Geometry simplification, reprojection, MVT tile generation, scale-aware basemap queries |
| Data Store | GeoPackage (OGC standard geometry) | Event data, place geometry, basemap layers, users, bookmarks — two `.gpkg` files |
| Frontend | React / D3.js or TimelineJS3 (https://github.com/johnzastrow/TimelineJS3/tree/master) | Public viewer, multi-viewer layout, Timeline Viewer, event detail panel |
| Admin UI | React (same app, role-gated) | Event/place CRUD, lookup table management, user management, tile source config |
| Map Viewer *(v1)* | MapLibre GL JS | Spatial viewer, MVT tile rendering, zoom from global to building |

> **Storage note:** GeoPackage uses the OGC standard geometry encoding (WKB-based, as defined
> in the GeoPackage 1.3 spec). This avoids a SpatiaLite dependency and keeps the `.gpkg` files
> fully portable across GDAL, QGIS, Fiona, and any OGC-compliant tool. Spatial indexing
> is provided by GeoPackage's built-in RTree extension tables (`gpkg_rtree_*`).

### 2.1 Component Interaction Diagram

```
+-------------------------------------------------------------+
|                       Browser Client                       |
|  +----------------+  +-----------------+  +-------------+  |
|  | Timeline Viewer|  | Map Viewer (v1) |  |  Admin UI   |  |
|  |   (D3.js)      |  | (MapLibre GL)   |  |  (React)    |  |
|  +-------+--------+  +--------+--------+  +------+------+  |
|          +---------------------+------------------+         |
|                         REST / JSON                         |
+------------------------------+------------------------------+
                               | HTTPS
+------------------------------v------------------------------+
|                    FastAPI API Server                      |
|  +---------------+  +------------------+  +------------+  |
|  | Auth / JWT    |  | Viewport Query   |  | CRUD Routes|  |
|  | Middleware    |  | Engine           |  | events,    |  |
|  +---------------+  | bbox+zoom+time   |  | places,    |  |
|                     +--------+---------+  | lookups    |  |
|                              |            +------------+  |
|  +----------------------------------------------------------+  |
|  |                 Geo Engine Layer                       |  |
|  |  Shapely / GDAL / Fiona / GeoPandas / mercantile       |  |
|  |  - Douglas-Peucker simplification per zoom tier        |  |
|  |  - Event clustering / time bucketing                   |  |
|  |  - MVT (vector tile) generation                        |  |
|  |  - Scale-dependent basemap feature selection           |  |
|  +-------------------------+------------------------------+  |
+----------------------------+--------------------------------+
                             | OGC GeoPackage geometry / SQL
+----------------------------v--------------------------------+
|                    GeoPackage Files                        |
|   basemap.gpkg                 |  events.gpkg             |
|   Natural Earth reference data |  events, places, users,  |
|   (relatively static)          |  bookmarks, media refs   |
+------------------------------------------------------------+
                             |
           (optional) External Tile Sources
           OpenStreetMap XYZ / WMS endpoints
```

---

## 3. Data Model

All tables reside in **`events.gpkg`** unless noted.
Geometry columns use **OGC GeoPackage geometry encoding** (ISO WKB, EPSG:4326)
as registered in `gpkg_geometry_columns`.

### 3.1 Entity Relationship Overview

```
users
  |-- creates --> events
  |                 |-- has many --> event_attributes
  |                 |-- has many --> event_media
  |                 |-- has many --> event_relationships --> relationship_types
  |                 |-- belongs to --> event_types (lookup)
  |                 +-- belongs to --> places (optional)
  |                                       |
  |                                       +-- geometry [POINT|LINESTRING|POLYGON]
  |                                              (OGC GeoPackage encoding)
  +-- owns --> bookmarks

basemap.gpkg:
  ne_countries_110m, ne_countries_50m, ne_countries_10m
  ne_states_10m, ne_rivers_10m, ne_lakes_10m, ne_populated_places
```

### 3.2 Table Schemas

#### `users`
```sql
CREATE TABLE users (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  username      TEXT    UNIQUE NOT NULL,
  password_hash TEXT    NOT NULL,
  role          TEXT    NOT NULL CHECK(role IN ('admin','editor','public')),
  created_at    TEXT    NOT NULL,
  updated_at    TEXT    NOT NULL
);
```

#### `event_types`
```sql
CREATE TABLE event_types (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  name       TEXT    UNIQUE NOT NULL,
  color      TEXT,
  icon       TEXT,
  created_by INTEGER REFERENCES users(id)
);
```

#### `relationship_types`
```sql
CREATE TABLE relationship_types (
  id       INTEGER PRIMARY KEY AUTOINCREMENT,
  name     TEXT    UNIQUE NOT NULL,
  directed BOOLEAN NOT NULL DEFAULT 1
);
```

#### `places`
```sql
CREATE TABLE places (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  name       TEXT,
  scale      TEXT CHECK(scale IN
               ('continent','country','state','county','town','feature','building')),
  created_by INTEGER REFERENCES users(id),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
-- Geometry column registered in gpkg_geometry_columns:
-- table=places, column=geometry, geometry_type=GEOMETRY, srs_id=4326
-- Spatial index: gpkg_rtree_places_geometry
```

#### `events`
```sql
CREATE TABLE events (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  title           TEXT    NOT NULL,
  description_md  TEXT,
  type_id         INTEGER REFERENCES event_types(id),
  place_id        INTEGER REFERENCES places(id),
  time_start      TEXT    NOT NULL,
  time_end        TEXT,
  time_resolution TEXT    NOT NULL
    CHECK(time_resolution IN ('year','month','day','hour','minute','second')),
  created_by      INTEGER REFERENCES users(id),
  created_at      TEXT    NOT NULL,
  updated_at      TEXT    NOT NULL
);
CREATE INDEX idx_events_time_start ON events(time_start);
CREATE INDEX idx_events_time_end   ON events(time_end);
CREATE INDEX idx_events_type       ON events(type_id);
CREATE INDEX idx_events_place      ON events(place_id);
```

#### `event_attributes`
```sql
CREATE TABLE event_attributes (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  event_id   INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  key        TEXT    NOT NULL,
  value      TEXT,
  value_type TEXT    CHECK(value_type IN ('string','number','date','url'))
);
CREATE INDEX idx_ea_event ON event_attributes(event_id);
```

#### `event_relationships`
```sql
CREATE TABLE event_relationships (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  source_event_id INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  target_event_id INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  rel_type_id     INTEGER NOT NULL REFERENCES relationship_types(id),
  notes           TEXT
);
CREATE INDEX idx_er_source ON event_relationships(source_event_id);
CREATE INDEX idx_er_target ON event_relationships(target_event_id);
```

#### `event_media`
```sql
CREATE TABLE event_media (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  event_id   INTEGER NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  media_type TEXT    NOT NULL CHECK(media_type IN ('image','document','link')),
  label      TEXT,
  url        TEXT,
  file_path  TEXT,
  created_at TEXT NOT NULL
);
```

#### `bookmarks`
```sql
CREATE TABLE bookmarks (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  slug       TEXT    UNIQUE NOT NULL,
  user_id    INTEGER REFERENCES users(id),
  name       TEXT,
  state_json TEXT    NOT NULL,
  is_public  BOOLEAN NOT NULL DEFAULT 0,
  created_at TEXT    NOT NULL
);
```

### 3.3 Basemap Tables (`basemap.gpkg` — Natural Earth)

| Table | Geometry Type | Scale | Description |
|---|---|---|---|
| `ne_countries_110m` | MultiPolygon | 1:110m | Simplified world countries |
| `ne_countries_50m` | MultiPolygon | 1:50m | Mid-detail countries |
| `ne_countries_10m` | MultiPolygon | 1:10m | Full-detail countries |
| `ne_states_10m` | MultiPolygon | 1:10m | States/provinces |
| `ne_rivers_10m` | MultiLineString | 1:10m | Major rivers |
| `ne_lakes_10m` | MultiPolygon | 1:10m | Lakes |
| `ne_populated_places` | Point | 1:10m | Cities and towns |

All geometry columns registered in `gpkg_geometry_columns` (EPSG:4326).
RTree spatial indexes created for each table via the GeoPackage RTree extension.

---

## 4. Data Dictionary

### 4.1 `users`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `username` | TEXT | No | Unique login name |
| `password_hash` | TEXT | No | bcrypt hash of user password |
| `role` | TEXT | No | `admin` = full control; `editor` = manage events/places; `public` = read-only |
| `created_at` | TEXT | No | ISO8601 timestamp of account creation |
| `updated_at` | TEXT | No | ISO8601 timestamp of last update |

### 4.2 `event_types`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `name` | TEXT | No | Unique display name (e.g. "Natural Disaster", "Political", "Financial") |
| `color` | TEXT | Yes | Hex color string for visual differentiation in viewers (e.g. `#FF5733`) |
| `icon` | TEXT | Yes | Key string referencing an icon in the frontend icon set |
| `created_by` | INTEGER | Yes | FK to `users.id` — user who created this type |

### 4.3 `relationship_types`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `name` | TEXT | No | Unique label (e.g. `caused_by`, `preceded`, `related_to`) |
| `directed` | BOOLEAN | No | `1` = directed (source to target has semantic meaning); `0` = undirected/symmetric |

### 4.4 `places`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `name` | TEXT | Yes | Human-readable place name |
| `scale` | TEXT | Yes | Hierarchical scale level: `continent`, `country`, `state`, `county`, `town`, `feature`, `building` |
| `geometry` | GEOMETRY | No | OGC GeoPackage geometry — Point, LineString, or Polygon — in EPSG:4326. Required when a place record exists. |
| `created_by` | INTEGER | Yes | FK to `users.id` |
| `created_at` | TEXT | No | ISO8601 creation timestamp |
| `updated_at` | TEXT | No | ISO8601 last-modified timestamp |

### 4.5 `events`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `title` | TEXT | No | Short display label for the event |
| `description_md` | TEXT | Yes | Long-form event description in Markdown |
| `type_id` | INTEGER | Yes | FK to `event_types.id` — classifies the event |
| `place_id` | INTEGER | Yes | FK to `places.id` — spatial association; null = no location |
| `time_start` | TEXT | No | ISO8601 string. Precision matches `time_resolution` (e.g. `2003` for year, `2003-07` for month) |
| `time_end` | TEXT | Yes | ISO8601 string. Null = point-in-time event. When present, event spans a duration. |
| `time_resolution` | TEXT | No | Coarsest meaningful time unit: `year`, `month`, `day`, `hour`, `minute`, `second` |
| `created_by` | INTEGER | Yes | FK to `users.id` |
| `created_at` | TEXT | No | ISO8601 record creation timestamp |
| `updated_at` | TEXT | No | ISO8601 last-modified timestamp |

> **Time encoding note:** ISO8601 strings are stored as TEXT to preserve variable-precision
> notation (e.g. `1945` vs `1945-08-06` vs `1945-08-06T08:15:00`). Range queries use
> string comparison on the indexed columns, which is valid for zero-padded ISO8601.
> `time_resolution` tells the UI how to format and bucket the display.

### 4.6 `event_attributes`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `event_id` | INTEGER | No | FK to `events.id`, cascade delete |
| `key` | TEXT | No | Attribute name (user-defined, free text) |
| `value` | TEXT | Yes | Attribute value as text |
| `value_type` | TEXT | Yes | Hint for display/parsing: `string`, `number`, `date`, `url` |

### 4.7 `event_relationships`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `source_event_id` | INTEGER | No | FK to `events.id` — origin of the relationship |
| `target_event_id` | INTEGER | No | FK to `events.id` — destination of the relationship |
| `rel_type_id` | INTEGER | No | FK to `relationship_types.id` |
| `notes` | TEXT | Yes | Free-text annotation on the relationship |

### 4.8 `event_media`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `event_id` | INTEGER | No | FK to `events.id`, cascade delete |
| `media_type` | TEXT | No | `image` = display inline; `document` = downloadable file; `link` = external URL |
| `label` | TEXT | Yes | Human-readable label for the attachment |
| `url` | TEXT | Yes | External URL (used for `link` type or hosted images) |
| `file_path` | TEXT | Yes | Server filesystem path (used when file was uploaded directly) |
| `created_at` | TEXT | No | ISO8601 timestamp |

### 4.9 `bookmarks`

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Auto-increment primary key |
| `slug` | TEXT | No | Short unique URL key, server-generated (e.g. `xK3mT`) |
| `user_id` | INTEGER | Yes | FK to `users.id` — owner; null = anonymous |
| `name` | TEXT | Yes | User-assigned label for the bookmark |
| `state_json` | TEXT | No | JSON blob: viewer layout, queries, zoom level, time range, link mode |
| `is_public` | BOOLEAN | No | `1` = accessible via slug without auth; `0` = owner only |
| `created_at` | TEXT | No | ISO8601 timestamp |

---

## 5. API Surface

All endpoints prefixed `/api/v1`. Auth via **JWT Bearer tokens**.
FastAPI auto-generates OpenAPI docs at `/api/docs`.

**Roles:** `A` = Admin | `E` = Editor | `P` = Public (no token required)

### 5.1 Auth

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/auth/login` | Any | Username + password -> JWT access + refresh token |
| POST | `/auth/refresh` | Any | Refresh token -> new access token |
| POST | `/auth/logout` | Any | Invalidate refresh token |

### 5.2 Events

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/events` | P | List/filter. Params: `type`, `time_start`, `time_end`, `place_id`, `bbox`, `q` |
| GET | `/events/{id}` | P | Single event with attributes, media, and relationships |
| POST | `/events` | E | Create event |
| PUT | `/events/{id}` | E | Full update |
| PATCH | `/events/{id}` | E | Partial update |
| DELETE | `/events/{id}` | E | Delete event |
| GET | `/events/{id}/relationships` | P | List relationships for an event |
| POST | `/events/{id}/relationships` | E | Add relationship |
| DELETE | `/events/relationships/{id}` | E | Remove relationship |

### 5.3 Viewport Query *(performance-critical)*

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/viewport/events` | P | Body: bbox, zoom_level, time_start, time_end, filters, simplify_tolerance. Returns GeoJSON FeatureCollection, clustered at low zoom. |
| GET | `/viewport/tiles/{z}/{x}/{y}.mvt` | P | MVT vector tile for basemap. Server selects Natural Earth scale tier by z. |

### 5.4 Places

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/places` | P | List/search by name, scale, bbox |
| GET | `/places/{id}` | P | Single place with geometry |
| POST | `/places` | E | Create (GeoJSON geometry required) |
| PUT | `/places/{id}` | E | Update |
| DELETE | `/places/{id}` | E | Delete (fails if events reference it) |

### 5.5 Lookups

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/lookups/event-types` | P | List event types |
| POST | `/lookups/event-types` | A | Create event type |
| PUT | `/lookups/event-types/{id}` | A | Update |
| DELETE | `/lookups/event-types/{id}` | A | Delete if unused |
| GET | `/lookups/relationship-types` | P | List relationship types |
| POST | `/lookups/relationship-types` | A | Create |

### 5.6 Media

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/events/{id}/media` | E | Upload file or attach URL |
| GET | `/media/{id}` | P | Retrieve media record |
| DELETE | `/media/{id}` | E | Remove attachment |

### 5.7 Bookmarks

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/bookmarks` | E | List current user's bookmarks |
| POST | `/bookmarks` | E | Save view state, returns slug |
| GET | `/bookmarks/{slug}` | P | Retrieve state by slug (if is_public=true) |
| DELETE | `/bookmarks/{slug}` | E | Delete bookmark |

### 5.8 Users *(Admin only)*

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/users` | A | List users |
| POST | `/users` | A | Create user |
| PUT | `/users/{id}` | A | Update role or reset password |
| DELETE | `/users/{id}` | A | Deactivate user |

---

## 6. Viewer Rendering Pipeline

### 6.1 Shared Viewport Query Lifecycle

```
1. User interaction (pan / zoom / filter change)
2. Client debounce (150ms)
3. Client computes: bbox, zoom_level, time_start, time_end, active filters
4. POST /viewport/events
5. Server: auth check
6. Server Viewport Query Engine:
   a. GeoPackage RTree spatial query (by bbox)
   b. Time range filter on indexed time_start / time_end
   c. Attribute filters (type, custom attributes)
   d. Compute simplify_tolerance from zoom_level
   e. zoom < cluster_threshold: aggregate into count clusters
   f. zoom >= threshold: fetch features + Shapely simplify(tolerance)
   g. Build GeoJSON FeatureCollection
7. Return GeoJSON to client
8. Client renderer updates display
```

### 6.2 Timeline Viewer Pipeline

| Step | Detail |
|---|---|
| Data fetch | POST `/viewport/events`. Time range = visible window. Zoom level maps to time resolution bucket (e.g. zoom 1 = decade buckets, zoom 10 = hour buckets). |
| Rendering | D3.js custom timeline. Events as rectangles (ranged) or circles (point-in-time) on horizontal lanes grouped by type or user-defined grouping. |
| Zoom / pan | D3 zoom behavior drives time range updates, triggering new viewport queries. Smooth zoom centuries to seconds. |
| Clustering | Server returns time-bucket aggregates at low zoom; D3 renders as stacked bar / density. Expands on zoom. |
| Relationship lines | SVG bezier curves between event markers. Toggle-able. Hidden below configurable zoom threshold. |
| Event detail | Modal panel. Fetches `GET /events/{id}`: Markdown, media, related events as links. |
| Parallel viewers | Multiple Timeline Viewers in horizontal rows. Each independently scrollable and filterable. |
| Linked mode | Shared ViewerSyncBus (Zustand) propagates time range changes across linked viewers. |

### 6.3 Map Viewer Pipeline *(v1 scope)*

| Step | Detail |
|---|---|
| Basemap tiles | MapLibre GL fetches MVT. Server selects Natural Earth tier: z<=3 = 110m, z4-6 = 50m, z>=7 = 10m. Optional external XYZ/WMS sources configurable per viewer. |
| Event layer | MapLibre GeoJSON source updated per viewport query response. |
| Clustering | Low zoom: server returns cluster GeoJSON (point + count). MapLibre renders circle + label. |
| Relationship lines | LineString features in separate GeoJSON layer. Toggle-able. Server omits when zoom < relationship_min_zoom. Not drawn when both endpoints are outside viewport. |
| Scale-dependent style | MapLibre style spec swaps label density, line weights, fill opacity at zoom breakpoints. Managed as versioned style.json. |
| Event detail | Same modal as Timeline Viewer. |

### 6.4 Linked Viewer Mode

When link mode is active, a shared ViewerSyncBus (Zustand store) propagates time range changes
across all linked viewers. Map panning does not force timeline changes (spatial and temporal
axes are independent). Time range changes update all linked viewers. Users can toggle link mode
per viewer pair, or collapse a dimension entirely.

### 6.5 Server-Side Simplification Reference

| Zoom Level | Spatial Context | Simplify Tolerance | Event Behavior |
|---|---|---|---|
| 0-2 | Global / continent | 0.5 deg | Cluster (100 km radius) |
| 3-5 | Country | 0.1 deg | Cluster (50 km radius) |
| 6-8 | State / region | 0.01 deg | Cluster (10 km radius) |
| 9-11 | County / metro | 0.001 deg | Individual events |
| 12-14 | Town / district | 0.0001 deg | Individual events + detail |
| 15+ | Building / street | None | Full geometry |

---

## 7. Deployment Topology

### 7.1 Local Development

```
Developer machine
├── /backend        uvicorn main:app --reload  (port 8000)
├── /frontend       vite dev                   (port 5173)
└── /data/
    ├── basemap.gpkg
    └── events.gpkg

CORS: FastAPI allows localhost:5173 in dev mode.
.env configures DB paths, JWT secret, media storage path.
```

### 7.2 Docker Compose

```yaml
services:
  api:
    build: ./backend
    environment:
      - EVENTS_DB=/data/events.gpkg
      - BASEMAP_DB=/data/basemap.gpkg
      - JWT_SECRET=<secret>
      - MEDIA_PATH=/data/media
    volumes:
      - stratavis_data:/data
    ports:
      - "8000:8000"

  frontend:
    build: ./frontend
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - api

volumes:
  stratavis_data:
```

### 7.3 Deployment Tiers

| Tier | Setup | Notes |
|---|---|---|
| Local (dev) | uvicorn + vite dev, no Docker | Fast iteration, hot reload, .env config |
| LAN (test) | Docker Compose, HTTP | Same images as prod, no SSL, internal network |
| VPS (prod) | Docker Compose + nginx + Certbot | SSL via Let's Encrypt, persistent data volume |

### 7.4 Data Portability

All persistent state lives in two `.gpkg` files and a `/media` directory.
Migrating = copying those three artifacts. No database server or cloud storage required.

---

## 8. Open Questions & Future Considerations

| Topic | Note |
|---|---|
| Full-text search | SQLite FTS5 can index event titles/descriptions without an external search engine. |
| Import / ingest | CSV, GeoJSON, KML import. Scope for v2. |
| Event versioning | Audit trail via append-only log or shadow table. |
| Additional viewers | 3D globe (CesiumJS), force-directed graph (D3), heatmap — addable via viewer plugin pattern. |
| Performance ceiling | GeoPackage RTree handles millions of features. If >10M events, consider DuckDB spatial as drop-in upgrade. |
| Offline PWA | Vite PWA plugin + service worker for offline read-only cached views. |
| Relationship viz (map) | Toggle-able. Min zoom threshold TBD in UI prototyping. Lines omitted when endpoints are outside viewport. |

---

## 9. Technology Summary

| Layer | Technology | Version Target | License |
|---|---|---|---|
| API Framework | FastAPI | 0.111+ | MIT |
| ASGI Server | Uvicorn | 0.30+ | BSD |
| Geo Engine | Shapely | 2.x | BSD |
| Geo I/O | Fiona / GDAL | 1.9+ / 3.x | MIT / MIT |
| Spatial DataFrames | GeoPandas | 0.14+ | BSD |
| Tile Math | mercantile | 1.2+ | BSD |
| Vector Tiles | mapbox-vector-tile | 2.x | MIT |
| Auth | PyJWT + bcrypt | 2.x | MIT |
| Database | GeoPackage (OGC 1.3) | spec 1.3 | Open Standard |
| Frontend Framework | React | 18+ | MIT |
| Map Renderer (v1) | MapLibre GL JS | 4.x | BSD |
| Timeline Renderer | D3.js | 7.x | ISC |
| State Management | Zustand | 4.x | MIT |
| Bundler | Vite | 5.x | MIT |
| Markdown | react-markdown | 9.x | MIT |
| Basemap Data | Natural Earth | 5.x | Public Domain |
| Containerization | Docker / Docker Compose | 25+ / 2.x | Apache 2 |
