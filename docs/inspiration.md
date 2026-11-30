# Inspiration

digikal follows a pattern Wes Bos popularised in October 2026: take a cheap (~$50) Android photo frame, root it, replace the vendor app with a full-screen WebView kiosk, and point it at your own web dashboard.

## Sources

- Hunter (@huntsyea), [X post, 2026-10-12](https://x.com/huntsyea/status/2109813483378262360): "Took @wesbos' idea and ran with it. Built with @sveltejs and Todoist + iCloud." Code: [huntsyea/kitchen-frame](https://github.com/huntsyea/kitchen-frame) (MIT).
- Wes Bos, [X post, 2026-10-09](https://x.com/wesbos/status/2108550413599265045), [article](https://wesbos.com/hacking-smart-photo-frames), [video](https://youtu.be/ZLycoUMltNI), and [wesbos/photo-frame-dashboard](https://github.com/wesbos/photo-frame-dashboard): device guides, rooting notes, a kiosk app and a sample dashboard.

## What the reference builds do

**Hardware:** a 10.1"–15.6" Android frame (Frameo, BIUFRAME, Pastigio and others, 1280×800 to 1920×1080 touch screens), rooted over ADB, vendor app removed, modern Chrome WebView installed, USB power, motion sensor to dim the screen when nobody's around. Hunter's runs on a Pastigio FRAME156 (Android 8.1, WebView 106, 1920×1080).

**Kiosk:** a tiny Android app (one full-screen WebView, built without Gradle) that boots into the dashboard URL, with a hidden gesture for settings.

**Dashboard (Hunter's kitchen-frame):**
- Tabs: Home (clock, weather, today's events, tasks), Calendar (week and month), Groceries, Tasks, Recipes, Music.
- Idle clock and photo slideshow after 5 minutes untouched; theme follows sunrise and sunset.
- Svelte 5 front end; a Cloudflare Worker backend that merges iCal feeds (Google secret address, iCloud public `webcal://`), Open-Meteo weather, Todoist lists (tap to complete, add from the frame), an iCloud shared album, TheMealDB recipes, Home Assistant music, and agent messages pushed over a WebSocket.
- Secrets and tokens stay on the server; the frame only holds a dashboard key.
- Tuned for weak hardware: polling on a schedule, no redraws on unchanged data, a `?diag` perf overlay.

**Dashboard (Wes's):** adds family-member status and ETAs, chores, shopping, home status (lights, locks, temperature), and an agent that turns school emails into calendar events and reminders.

A full local capture of the posts and READMEs is in `reference/` (git-ignored).
