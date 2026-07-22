# CloudTAK Plugin — Lightning Monitor

Live lightning strikes from the Blitzortung.org network, rendered directly on
the CloudTAK map. The user picks a center point (map click or manual lat/lon)
and a radius; strikes inside the fence appear as circles that fade from white
to dark red as they age, then drop off after the configured lifetime.

Based on the structure of
[dfpc-coe/CloudTAK-Plugin-Sample](https://github.com/dfpc-coe/CloudTAK-Plugin-Sample).

## Features

- **Center point picker** — "Pick Center on Map" (crosshair + single click) or manual lat/lon entry
- **Radius** — 5 to 200 mi slider; dashed yellow fence circle drawn on the map
- **Strike lifetime** — seconds before a strike ages off (default 120 s)
- Strikes colored by age (white → yellow → orange → dark red) with recent-strike list (time, distance, bearing)
- Bottom-bar bolt icon with live in-radius strike count
- Settings persisted in browser localStorage
- Clean teardown on plugin disable (layers, sources, websocket, timers)

## Install

CloudTAK glob-imports plugins from `api/web/plugins/*/index.ts` at build time.
The plugin source lives at the root of this repo, so installing is a clone (or
copy) into the plugins directory:

```bash
git clone https://github.com/cmlaird/CloudTAK-Plugin-Lightning \
    /path/to/CloudTAK/api/web/plugins/lightning
cd /path/to/CloudTAK/api/web
npm install
npm run build     # or your existing CloudTAK web build/deploy step
```

### Production CSP requirement

Deployed CloudTAK serves the SPA behind an nginx `Content-Security-Policy`
with `connect-src 'self'`, which blocks the browser's websocket to
Blitzortung. The deployment must authorize the feed origins, e.g. (with
[dfpc-coe/CloudTAK#1599](https://github.com/dfpc-coe/CloudTAK/pull/1599)):

```
CSP_CONNECT_SRC='wss://ws1.blitzortung.org wss://ws7.blitzortung.org wss://ws8.blitzortung.org'
```

Local dev builds that don't go through the nginx CSP are unaffected.

No extra npm dependencies are required — the plugin only uses `vue`,
`maplibre-gl`, and `@tak-ps/vue-tabler`, all already present in the CloudTAK
web build.

## How it works

- Connects from the **browser** to a Blitzortung websocket
  (`ws1|ws7|ws8.blitzortung.org`), sends the `{"a":111}` subscription
  handshake, and LZW-decodes each frame into strike JSON
  (`time` in ns, `lat`, `lon`, ...). Rotates servers and auto-reconnects
  with a 3 s backoff.
- Haversine-filters strikes to the configured radius, then renders them into a
  `plugin-lightning-strikes` GeoJSON source with an age-driven circle layer.
  A 1 Hz timer re-computes age fractions and prunes expired strikes.
- Nothing is sent to the TAK server — this is client-side situational
  awareness only. (Server-wide sharing is what the Node-RED → CoT bridge
  is for.)

## Caveats

- Blitzortung's websocket protocol is community-reverse-engineered and
  unversioned; if they change the handshake or compression, the feed part of
  this plugin will need an update.
- Data is by Blitzortung.org and contributors: non-commercial, entertainment
  use only, and explicitly **not** to be used to protect people or equipment.
- Strike display is per-browser. Two users get independent centers/radii.
