# Tripster
A GPS mapping system for my way home

The app itself is called **Turnoff**. A mobile-friendly trip planner that lists every town, interstate exit and crossing highway along a driving route, in order, mile by mile. Pick the ones you want to turn off at and Turnoff shows the detour cost, then hands the route to Google Maps, Apple Maps or Waze.

## Features

- **Plan** — enter a start (or use your location) and a destination; the route draws on the map with every way off the road listed by mile marker.
- **Filter** — toggle cities, towns, villages, hamlets, exits and highways; limit towns to 1, 3, 5 or 10 miles from the route; search by name or road number.
- **Choose the route** — add stops to route through (type a town, or tap the map and choose *Route through here*). Add roads by number too: type `I-84`, `US 6`, `CT 8` or `Route 8` in a stop field, or tap a road on the map and choose *Take I-84*. The route joins that road where it makes sense and stays on it until it heads away from your destination. Drag a ◆ stop on the map to reshape the route; remove it with ×. Stops are kept for next time and included when you hand off to Google Maps.
- **Pick turnoffs** — tap any number; each is highlighted on the map and the bottom bar shows the added time and distance.
- **Navigate** — send the first turnoff to Google Maps, Apple Maps or Waze, or send all of them (up to 9) to Google Maps as stops.
- **Drive** — follow your position live; a banner shows the next turnoff and distance, with spoken warnings at ~2 mi and ½ mi.

## Running it

It's a single static page (`index.html`) with no build step. It must be served from a real web address (GPS and map data won't load from a local file).

**GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The site appears at `https://nevets007.github.io/Tripster/`. (Pages on a private repo needs a paid GitHub plan; on a free plan, make the repo public first.)

On iPhone, open the link in Safari and choose **Share → Add to Home Screen**.

## Data sources

All free, no API keys:

- Map tiles and place data: [OpenStreetMap](https://www.openstreetmap.org/) via [Overpass API](https://overpass-api.de/)
- Routing: [OSRM](https://project-osrm.org/)
- Address search: [Photon](https://photon.komoot.io/)

Long routes are split into sections that load in parallel, nearest first, so the list starts filling in within seconds. Each section is cached on the device for 30 days, so a repeat trip opens instantly. Live mode only runs while the page is open on screen.
