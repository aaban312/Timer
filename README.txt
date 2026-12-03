Minimal Timer — PWA

Quick preview: open index.html in a modern browser. No internet or dependencies needed for the timer itself. On file://, installation and service-worker caching are not available, and localStorage persistence depends on the browser.

Install as PWA: publish all files in this folder together on any static HTTPS host. Open its URL in Chrome/Edge on Android or desktop and choose Install app / Add to Home screen; on iPhone, open in Safari and use Share > Add to Home Screen. After the first successful online load, the service worker caches the app for offline use.

Local development: from this directory run `python -m http.server 8000`, then open http://localhost:8000. Localhost is a secure-context exception; other LAN HTTP addresses are not.

Use Settings (gear) to set duration, change text sizes, colors, or test the alarm. Done applies duration and closes settings. Other appearance changes are saved immediately. Start increases count for a new countdown; Resume does not. Reset restores the countdown without clearing count; Reset count clears the counter only.

The countdown uses a timestamp deadline and recalculates on return. Audio requires user interaction. Screen wake lock is requested when supported; OS/browser restrictions can prevent audio while backgrounded or locked, so keep the app visible for reliable alerts. Settings and count are stored locally when storage is available. No server, tracking or external libraries.
