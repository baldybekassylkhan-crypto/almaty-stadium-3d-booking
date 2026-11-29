# Almaty Central Stadium — 3D Seat Booking (concept demo)

An interactive 3D seat-booking concept for Almaty Central Stadium. Pick a stand, then a sector, then a seat, and the camera takes you to that seat at eye height so you can see the pitch before checkout.

> **Unofficial concept demo.** Not affiliated with FC Kairat, FC Astana or Almaty Central Stadium. No tickets are sold and no payment details are collected.

## Features

- **The stadium in 3D:** one open, oval bowl with the blue athletics track, the steel canopy over the West stand, ҚАЗАҚСТАН spelled out in seats on the East stand, lattice floodlight masts, the colonnade entrance, the surrounding city and the mountains to the south.
- **Booking flow:** stand → sector (real numbering 1–60) → seat → seat view → demo checkout with e-tickets that show the view from your seat.
- **Prices** are the official ones for Kairat vs Astana, Qazaqstan Premier League round 26, 26 Oct 2025, as reported by [Kazinform](https://www.inform.kz/ru/otkrilas-prodazha-biletov-na-match-kayrat-astana-9ba1d7). The two-tickets-per-person limit is the club's rule.
- **Day / Sunset / Night switch:** physical sky, sky-based lighting, real floodlights with shadows, bloom, and lit windows at night.
- **Live match:** animated footballers in Kairat and Astana kits, goalkeepers, a referee and assistant referees, and about 12,000 seated fans who cheer.
- **Liquid-glass UI:** panels are drawn in WebGL as real glass that bends the scene behind it.
- **Several seats per order:** after adding a seat, press **+** in the seat view to pick another, in the same sector or anywhere else. Checkout stays reachable from every step. The club's limit of two tickets per person applies.
- **Three languages:** English, Русский and Қазақша, chosen from your browser language and switchable from the globe menu. Every label, stand name, ticket and number format is translated.
- **Phone-ready:** a lighter rendering tier, adaptive resolution, pinch to zoom and a collapsible bottom sheet.

## Run locally

It is one static file. Serve the folder with any static server, for example:

```bash
python -m http.server 5173
```

Then open http://localhost:5173. Opening the file directly may be blocked by the browser's module rules, so use a server.

## Notes

- Built with [three.js](https://threejs.org/), loaded from a CDN. There is no build step.
- Needs WebGL2 and a reasonably capable GPU. Night mode is the heaviest.
- The stadium geometry, the positions of Box D and the family box, and which seats are sold are approximations.
- Photo references: Wikimedia Commons. Facts: Wikipedia, Kazinform.
