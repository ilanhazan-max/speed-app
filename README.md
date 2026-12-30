# speed-app

Mobile web app (PWA) that shows real-time speed (GPS) inside a compass ring that stays parallel to the ground.

**Live app:** https://ilanhazan-max.github.io/speed-app/

Scan to open it on your phone:

<img src="app-qr.png" alt="QR code for https://ilanhazan-max.github.io/speed-app/" width="220">

- Open over HTTPS on a phone and tap the start button to grant location and motion access.
- Add `?demo` to the URL to see simulated data on a desktop.
- Tap the unit to switch between km/h and mph (altitude follows: meters or feet).
- Altitude is above mean sea level. Android reports height above the WGS84 ellipsoid, so `geoid.js` corrects it with a coarse EGM96 grid; iOS already reports sea level.
