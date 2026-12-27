# GerakSempoi

Navigation and traffic-report web app for Malaysia. One HTML file, installable on a phone's home screen.

**Live app:** https://gerak-sempoi.web.app

## Features

- Turn-by-turn navigation with voice in English, Bahasa Melayu and Tamil
- Live-traffic routes (TomTom), with OSRM as the free fallback
- Speed-camera alerts and speed limits
- Shared reports: accident, jam, flood, pothole, roadblock, road closed
- Nearby petrol, surau, food, R&R, parking, workshop, EV, ATM, hospital, police
- JAKIM prayer times and qibla direction
- Street, Satellite, Dark and Classic maps

## Run it

Serve the folder with any web server:

```
python -m http.server 8000
```

Then open http://localhost:8000. With no keys it runs in DEMO mode: reports stay on that device.

## Your own keys

Private values are left empty in this copy. Set them in `index.html`:

| Setting | Purpose |
|---|---|
| `FIREBASE_CONFIG` | Shared reports and Google sign-in |
| `TOMTOM_KEY` | Live traffic and better search. Restrict the key to your domain. |
| `ADMIN_EMAIL` | Admin account. Use the same address in `firestore.rules`. |

## Data sources

Map data and speed cameras © OpenStreetMap contributors (ODbL). Map tiles by OpenFreeMap and Esri. Routing by TomTom and OSRM. Prayer times from the waktusolat.app API. Weather by Open-Meteo.

Camera and speed-limit data may be incomplete. Always follow the road signs.

## Copyright

© 2026 Veramuthutimrayan / KerjaSempoi · Hak cipta terpelihara.
