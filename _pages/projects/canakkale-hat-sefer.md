---
title: 17HatSefer
layout: project
permalink: /projects/canakkale-hat-sefer/
use_mermaid: true
order: 3
card_description: >
  Çanakkale's buses have no official app, so I made one: live bus positions,
  a trip planner, every line's timetable in one place, and step-by-step
  guidance from your door to your stop.
header:
  overlay_image: /assets/images/canakkale-hat-sefer.webp
  actions:
    - label: "<i class='fab fa-github'></i> Source on GitHub"
      url: "https://github.com/GamehunterKaan/canakkale-hat-sefer/"
    - label: "<i class='fas fa-arrow-up-right-from-square'></i> Open the app"
      url: "https://17hatsefer.kaangultekin.net/"
excerpt: >
  A bus app for Çanakkale, the city I live in: live tracking, trip planning, timetables and step-by-step guidance, in Turkish and English. It's a static site — no app store, no accounts, no framework.
---

<figure>
  <video controls playsinline preload="none" width="1920" height="1080" poster="/assets/images/17hatsefer-film-poster.webp" aria-label="17HatSefer film, 60 seconds, with music and no speech: live buses, the timetables, the trip planner and step-by-step guidance, until your bus arrives">
    <source src="/assets/videos/17hatsefer-film.mp4" type="video/mp4">
    <a href="/assets/videos/17hatsefer-film.mp4">Watch the 17HatSefer film</a>
  </video>
  <figcaption>One minute, one bus (60 seconds, with sound). The map, lines and timetables are real; the 3D city was made for the film.</figcaption>
</figure>

## Introduction

Çanakkale's municipal bus system has no official app. The municipality's website has the timetables and a bus map, one line at a time, but nothing that says which bus to take between two points, or which one gets you there first.

**17HatSefer** solves that as a static site served from GitHub Pages. It reads the municipality's timetables automatically, shows where the buses are right now, plans trips door to door, and then guides you through the one you pick, step by step.

No app store, no native install, no user accounts. Everything runs in the browser; the only server-side piece is a small relay for the live bus positions.

---

## Features

### Seferler — Live Schedule

Every line's timetable, read from the municipality's line pages several times a day. A tab row has one tab per kind of day: weekday and weekend, plus line-specific ones such as Friday's, which replace those lines' weekday times on Fridays. The tab matching today is preselected.

Each tab shows all routes with departure times split by direction. On today's tab the next upcoming departure is highlighted and past times are greyed out; other tabs show their times plain for previewing future or past days. Each route card carries the line's colour badge and a **Canlı** button that opens the live tracker for that line. Once a line's last departure has left, its card says whether that bus is still on the road.

![Schedule tab](/assets/images/17hatsefer-seferler.webp)

---

### Rota & Harita — Trip Planner & Live Map

Tap the map (or use GPS) to pick a start and destination. The planner finds all direct routes **and one-transfer trips** connecting them and ranks results by **total ETA** — walk to stop + wait for next bus + ride + walk to destination.

- **One-transfer trips** — when no single bus connects the two points, or a transfer is faster, the planner assembles a two-leg trip with a walking transfer between lines. A transfer only outranks a direct bus when it genuinely saves time
- **Real walking distances** — walking segments use Valhalla pedestrian routing, so reachability and ETAs reflect actual on-foot distances that cross roads and follow footpaths, batched through Valhalla's distance-matrix API
- **Taxi alternative** — each result list ends with a 🚕 taxi card showing driving distance, time, and an approximate fare from the Çanakkale tariff; tap it to draw the cab's route on the map
- **Plan ahead** — leave in 30 minutes or an hour, or pick a time to leave at or arrive by
- **Live bus data** — when you're leaving now, a bus you can still catch shortens the wait if it's closer than the timetable says. The buses heading to your stop are drawn on the map and refreshed every 15 seconds
- **Schedule fallback** — live positions can only ever shorten a wait, so when there are none the timetable's answer simply stands. The planner always uses the timetable that applies that day, Friday's included
- **Stop browser** — tap any stop on the map to see which routes serve it and when the next bus comes
- **Place search** — reach a destination you can't point at by searching its name (see below)

<p>
  <img src="/assets/images/17hatsefer-planner.webp" width="49%" alt="Trip planner showing route options sorted by ETA">
  <img src="/assets/images/17hatsefer-one-transfer.webp" width="49%" alt="One transfer trip map view">
</p>

---

### Yer Ara — Place Search

Picking a destination used to mean tapping it on the map, which only works if you already know where it is. A search bar over the map removes that limit: type a venue, a shop, a street or a stop — *Container Hall*, *Migros*, *Kordon* — and the map flies there and drops a pin. The card that opens names the nearest bus stop with its distance and hands the point straight to the planner as **Buradan başla** or **Buraya git**.

- **Two sources in one list** — saved places, bus stops and 6,800+ local businesses match instantly from a POI index bundled with the app, so this half works with **no network at all**; [Photon](https://photon.komoot.io/) adds the streets and addresses a POI extract has no concept of. Results are de-duplicated across the two, Turkish-folded so `kordon` finds *Kordon*, and ranked so a place actually named *Container Hall* beats a long company title that merely contains the word
- **Why bundle an index instead of just geocoding** — OpenStreetMap, which every free geocoder indexes, does not have most Turkish businesses. *Container Hall Çanakkale* — a real venue 164 m from a bus stop — has **zero** matches in raw OSM across the entire Çanakkale bounding box, while [Overture Maps](https://overturemaps.org/) carries it at 0.99 confidence, because Overture merges Meta, Microsoft, Foursquare and AllThePlaces listings on top of OSM
- **Kept honest** — crowd-sourced business data fails in two ways that need different answers. Listings nothing has confirmed in over a year are dropped automatically (3% of the extract, almost entirely Foursquare and Microsoft rows). Wrong coordinates on otherwise-current listings can't be filtered at all, so those are corrected by hand in a small overrides file that is re-applied on every monthly rebuild
- **Restricted to the map area** — anything outside the Çanakkale bounding box is unroutable by the planner anyway, so it never appears
- Google Places is deliberately not used: its terms tie results to a Google basemap, and a static site cannot hide an API key

<p>
  <img src="/assets/images/17hatsefer-search.webp" width="49%" alt="Search dropdown showing a matching stop above local places from the bundled index">
  <img src="/assets/images/17hatsefer-search-place.webp" width="49%" alt="A searched place pinned on the map with its nearest stop and the two planner actions">
</p>

---

### Live Bus Tracker

Draws the full route on the map with every active bus on it: a marker in the line's colour, an arrow for its heading, and its fleet number on a pill below. A list shows where each bus is and how many stops it has left, and buttons switch between the two directions. It refreshes every 15 seconds, and a position that has gone stale fades.

Open it from the **Canlı** button on any route card in the Seferler tab, or from a stop's page.

![Live tracker](/assets/images/17hatsefer-tracker.webp)

---

### Yola Çık — Guided Trip

Tap **Yola Çık** on any trip and the app takes you through it one step at a time: walk to the stop, wait, ride, change if you have to, walk to the door. The map shows only the part you're on. Steps move on by themselves as GPS sees you reach each stop, or you can tap through them.

The arrival time keeps adjusting on the way. While you wait it follows the live bus coming to your stop, and once you're on board it follows how fast the stops are actually going by. The phone vibrates when your bus arrives and when it's time to get off, and the screen stays on throughout.

![Trip detail with the Yola Çık button](/assets/images/17hatsefer-trip-detail.webp)

---

### Saved Locations & Quick Re-Pick

Bookmark home, work, or any frequent spot. Saved locations live under **Yerlerim** in the header, where a tap sets one as your start or destination without touching the map.

The planner also remembers your last 5 destinations as a chip row, and a swap button switches start and destination in place when both are set.

---

### Duraklar — Stop Hub

A dedicated tab for finding and managing stops without touching the map.

- **Search** by stop name with Turkish-folded matching, so `kepez` finds *Kepez* and `iskele` finds *İskele* regardless of dotted/dotless I and other Turkish letters
- **Favoriler** — star any stop to pin it to the top of the list, persisted across reloads
- **Son açılanlar** — the last 5 stops you opened
- **Yakındaki duraklar** — the 8 nearest stops when GPS is granted, each row showing its distance, with a graceful fallback when location is denied
- **Route chips** — every stop row carries the colour badges of the lines that serve it, so you can pick the right stop at a glance
- **Detail view** — tap a stop to see each line's next bus there, per direction and soonest first: a live one with its distance in stops and minutes, or the next scheduled departure
- **Haritada göster** drops a labelled pin for that exact stop on the planner map, and **Paylaş** generates a `?stop=<id>` deep-link via the native share sheet or clipboard so others can open the same stop directly

![Duraklar tab](/assets/images/17hatsefer-stops.webp)

---

### Offline Mode

After one visit, the app opens and plans without internet:

- App shell, schedule data, and stop data are served from the service worker cache
- Map tiles are kept as you browse, up to 3,000 of them, so places you've already looked at still render. Tiles you never opened aren't there: OpenStreetMap's tile policy rules out downloading the whole city up front
- Trip planning against the cached schedule, stop browsing, and route exploration all work without network
- Live bus positions, street addresses in search and real walking routes still need a connection. Without one, waits come from the timetable and walks from straight-line distance

---

### Settings

A gear icon in the header opens a settings screen with language (Turkish or English), theme (dark / light / follow system), walking radius and walking speed sliders that drive the ETA math, and data-management controls for saved locations, recent destinations, and the onboarding card.

---

## How It Works

### High-level runtime flow

1. **GitHub Actions** runs a builder several times a day (on an hourly schedule that GitHub often runs late), in plain Node.js with no dependencies. It reads the municipality's transit site: one network API with every line, stop and route shape, and one page per line with its timetables.
2. The builder checks that the pages look the way it expects, matches each timetable to the direction it belongs to, and writes `data/stops.json` and `data/schedule.json`. Files are only rewritten when their content changes.
3. **If a source fails, the last good data stays.** A line whose page breaks keeps its previous timetable while the others update, the app shows a warning, and a GitHub issue is opened for it.
4. **A separate monthly workflow** downloads an [Overture Maps](https://overturemaps.org/) POI extract clipped to the Çanakkale bounding box, filters it by confidence and freshness, applies hand corrections, and writes `data/places.json` — the index behind the map's place search. Monthly because Overture cuts one release a month.
5. All of these files are committed to the repository and served as static assets via GitHub Pages.
6. **The browser app** fetches the schedule and stop files on first load, and the POI index lazily on the first search. A service worker caches the app shell, the JSON data, and the map tiles you view so the app keeps working without network.
7. **Live bus positions** come from the municipality's vehicle API. It doesn't allow other sites to read it from a browser, so a small Cloudflare Worker relays that one endpoint and caches each line for 10 seconds. Everyone watching a line shares one request to the city's server.

---

### Sequence diagram — trip planning

<div class="mermaid">
sequenceDiagram
    participant User
    participant Browser as Browser (index.html)
    participant GHPages as GitHub Pages
    participant Valhalla as Valhalla
    participant Worker as Cloudflare Worker

    User->>Browser: Open app
    Browser->>GHPages: GET data/schedule.json
    GHPages-->>Browser: Timetables for every line
    Browser->>GHPages: GET data/stops.json
    GHPages-->>Browser: Routes, stop coords, path polylines

    User->>Browser: Tap map origin + destination
    Browser->>Valhalla: Pedestrian distance matrix (origin/dest ↔ nearby stops)
    Valhalla-->>Browser: Real on-foot walk distances
    Browser->>Browser: Build direct + 1-transfer trips from the timetable
    Browser->>Worker: Live buses for the candidate lines (one request)
    Worker-->>Browser: Bus positions
    Browser->>Browser: Shorten waits where a bus is closer, rank by ETA
    Browser->>Valhalla: Car route (taxi estimate)
    Valhalla-->>Browser: Distance + time
    Browser-->>User: Ranked trip list + taxi card
</div>

---

### Sequence diagram — live positions

<div class="mermaid">
sequenceDiagram
    participant Browser
    participant Worker as Cloudflare Worker
    participant City as Municipality's vehicle API

    loop Every 15 seconds, for the lines on screen
        Browser->>Worker: GET /api/araclar?hatlar=c1,c9
        alt Answer under 10 s old
            Worker-->>Browser: Cached positions
        else Older, or none (a copy under a minute old is sent meanwhile)
            Worker->>City: GET one line's vehicles
            Note over Worker,City: No answer in 1.5 s: ask again alongside
            City-->>Worker: Position, heading and direction of each bus
            Worker-->>Browser: Positions + when they were read
        end
        Browser->>Browser: Place each bus on its route, estimate minutes to your stop
    end
</div>

---

### Flow diagram — data pipeline (GitHub Actions)

<div class="mermaid">
flowchart TD
    A["Hourly cron<br/>(GitHub runs it every few hours)"] --> B["fetch-transit.mjs"]
    B --> C["Network API<br/>lines, stops, route shapes"]
    B --> D["One page per line<br/>its timetables"]
    C --> E{"Shape as expected?"}
    D --> E
    E -->|yes| F["Match each timetable to a direction<br/>by the stops its columns name"]
    E -->|no| G["Keep the last good data,<br/>warn in the app, open an issue"]
    F --> H["Estimate minutes between stops<br/>from the timed ones"]
    H --> K["data/schedule.json"]
    H --> P["data/stops.json"]
    G --> S1["data/schedule-status.json"]
    F --> S1

    K --> Q["git commit && git push<br/>only if something changed"]
    P --> Q
    S1 --> Q

    R["Monthly cron"] --> S["overturemaps download<br/>(bbox from core.js)"]
    S --> T["build-places.mjs"]
    T --> U["Drop below 0.5 confidence"]
    U --> V["Drop listings unconfirmed &gt; 1 year"]
    V --> W["Dedupe same name within 60 m"]
    W --> X["Apply data/places-overrides.json<br/>(drop / fix / add)"]
    X --> Y["data/places.json + deny rules"]
    Y --> Z["git commit && git push"]

    style A fill:#1a3a5c,stroke:#4a90d9,color:#fff
    style K fill:#166534,stroke:#4ade80,color:#fff
    style P fill:#166534,stroke:#4ade80,color:#fff
    style S1 fill:#166534,stroke:#4ade80,color:#fff
    style Q fill:#166534,stroke:#4ade80,color:#fff
    style G fill:#7f1d1d,stroke:#ef4444,color:#fff
    style R fill:#1a3a5c,stroke:#4a90d9,color:#fff
    style Y fill:#166534,stroke:#4ade80,color:#fff
    style Z fill:#166534,stroke:#4ade80,color:#fff
</div>

---

## Architecture

### Component overview

| Component | Where it runs | Purpose |
|-----------|--------------|---------|
| `index.html` | Browser | Markup and CSS — the app's shell |
| `ui.js` | Browser | DOM, Leaflet, localStorage, offline — everything that touches the browser |
| `core.js` | Browser / Node | Headless logic: trip planning, schedules, guided steps, taxi, i18n. No DOM, no Leaflet, so it is importable on its own and CI-enforced to stay that way |
| `sw.js` | Browser (Service Worker) | Offline cache (app shell, JSON, the OSM tiles you view) |
| `data/schedule.json` | GitHub Pages (static) | Timetables per kind of day, checked several times a day |
| `data/stops.json` | GitHub Pages (static) | Lines, stops and route shapes, checked several times a day |
| `data/schedule-status.json` | GitHub Pages (static) | What was checked, when, and what failed — drives the app's warning |
| `data/segment-times.json` | GitHub Pages (static) | Stop-to-stop travel times recorded from real buses until November 2026, by hour and kind of day |
| `data/places.json` | GitHub Pages (static) | POI index behind the map search — ~6,900 places plus geocoder deny rules, rebuilt monthly |
| `data/places-overrides.json` | Repository | Hand corrections (drop / fix / add) re-applied over the POI extract on every rebuild |
| `scripts/fetch-transit.mjs` | GitHub Actions (Node.js) | The municipality's network + line pages → schedule.json, stops.json |
| `scripts/build-places.mjs` | GitHub Actions (Node.js) | Overture extract → filtered, corrected places.json |
| `live-proxy/worker.js` | Cloudflare Workers | Relays the live bus positions, with a 10-second cache |

---

### Reading the timetables

The app used to parse the municipality's PDF timetables. The city's new transit site made that unnecessary: each line's page carries its timetables as data, though not in the shape a planner needs.

1. Each table times a few named stops, not all of them. It's matched to the route direction whose stops its columns follow, so a line's times always belong to the way it runs.
2. Trip notes such as "…'dan hareket: 07:20" or "… kadar gider" become trips that start or end partway along the line.
3. The stops between two timed ones get their share of the gap by distance. That gives every stop on the line an estimated arrival time.
4. Anything unexpected — an unknown kind of day, columns and times that don't line up, an impossible clock time — fails that line loudly instead of publishing an empty timetable.

---

### Key data structures

#### schedule.json

```json
{
  "schedules": [
    {
      "id": "weekday",
      "label": "Hafta İçi",
      "kind": "weekday",
      "dates": [],
      "effectiveFrom": null,
      "routes": {
        "Ç1": {
          "name": "Gazi Meclisi – Terzioğlu Kampüs",
          "slug": "c1",
          "dir0": { "label": "Hüseyin Elbi Yurt", "times": ["07:00", "07:40", "..."] },
          "dir1": { "label": "Gazi Meclisi",      "times": ["07:00", "07:30", "..."] }
        }
      }
    },
    {
      "id": "recurring-cuma",
      "label": "CUMA",
      "kind": "recurring",
      "weekdays": [5],
      "routes": { "...": "same shape as weekday.routes" }
    }
  ],
  "routes": [ { "displayRouteCode": "Ç1", "slug": "c1", "routeColor": "2563EB", "name": "..." } ],
  "fetchedAt": 1798486177375
}
```

The browser picks the timetable for the day from this array, on Çanakkale's clock. A `recurring` entry, such as Friday's, replaces the weekday times of the lines it lists; the other lines keep their weekday ones.

#### stops.json

```json
{
  "routes": [ { "displayRouteCode": "Ç1", "routeColor": "2563EB" } ],
  "paths": [
    {
      "path": {
        "displayRouteCode": "Ç1",
        "direction": "0",
        "headSign": "Elbi KYK → Gazimeclisi",
        "pointList": [ { "seq": "1", "lat": 40.11135, "lng": 26.43129 } ],
        "busStopList": [ { "seq": "1", "stopId": "449", "stopName": "Elbi KYK", "lat": 40.11127, "lng": 26.43102, "arrival_offset": 0 } ]
      },
      "route": { "displayRouteCode": "Ç1", "routeColor": "2563EB" }
    }
  ],
  "stops": [ ["449", { "stopId": "449", "stopName": "Elbi KYK", "lat": 40.11127, "lng": 26.43102 }] ],
  "stopToRoutes": [ ["449", [ { "routeCode": "Ç1", "direction": "0", "seq": 1 } ]] ],
  "fetchedAt": 1797800630769
}
```

---

### ETA calculation

```
direct   ETA = walkToBoard + wait + ride + walkToDest
transfer ETA = walkToBoard + wait1 + ride1 + transferWalk + wait2 + ride2 + walkToDest

walkToBoard / walkToDest = Valhalla pedestrian distance / walkingSpeed
wait                     = minutes until the next scheduled bus reaches the stop, counted from
                           when you get there — or less, if a live bus you can catch is closer
ride                     = sum of the stop-to-stop times between boarding and alighting
transferWalk             = straight-line distance between the two transfer stops / walkingSpeed
```

The stop-to-stop times come from real buses recorded until November 2026, adjusted for the hour and the kind of day, on the route directions where they beat the timetable. The rest use the times estimated from the timetable.

Walking distances come from Valhalla pedestrian routing — a stop counts as reachable only if its real on-foot distance fits your walking radius, computed in a couple of distance-matrix calls per plan. Direct and transfer trips are ranked together by ETA, with a small penalty on transfers so a change of bus has to genuinely save time to outrank a single bus. When nothing fits the walking radius, the planner falls back to longer-walk options, flagged as such. Each result list also carries a taxi estimate from Valhalla's shortest-path car route priced against the Çanakkale tariff.

---

## Tech

| Layer | Library / Service |
|-------|------------------|
| Maps | [Leaflet 1.9](https://leafletjs.com/) + OpenStreetMap tiles, canvas renderer |
| Routing | [Valhalla](https://valhalla.openstreetmap.org/) — pedestrian distance-matrix for trip walks, shortest-path car route for the taxi estimate |
| Timetables, lines and stops | [The municipality's transit site](https://ulasim.canakkale.bel.tr/hatlar), read by the scheduled builder |
| Live bus data | The municipality's vehicle API, relayed by [Cloudflare Workers](https://workers.cloudflare.com/) |
| Place search | [Overture Maps](https://overturemaps.org/) POI extract bundled as static JSON, plus [Photon](https://photon.komoot.io/) for live street/address geocoding |
| Offline | Service worker — precached app shell, stale-while-revalidate JSON, OSM tiles kept as you browse |
| CI/CD | GitHub Actions — scheduled builds, commits JSON to repo |
| Hosting | GitHub Pages |
| Runtime dependencies | **None** — no frameworks, no build step |

---

## Deployment

The app runs entirely on free tiers:

- **GitHub Pages** — hosts the static files including the pre-built JSON data
- **GitHub Actions** — checks the timetables and stops several times a day and commits only when something changed, and rebuilds the POI index monthly
- **Cloudflare Workers** — relays the live bus positions (free tier: 100k requests/day)

To deploy your own instance:

1. Fork the repository
2. Enable GitHub Pages (source: `main` branch, root)
3. For live buses, set your site in `ALLOWED_ORIGINS` and your own domain in `routes` (or remove that line) in `live-proxy/wrangler.toml`, then run `npx wrangler deploy` in that folder
4. Point `LIVE_API_BASE` in `core.js` at your worker, or set it to an empty string to run on timetables alone

The GitHub Actions workflow then runs on its own schedule and commits updated JSON files when the source has changed.
