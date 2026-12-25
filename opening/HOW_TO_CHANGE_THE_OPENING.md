# Changing the app opening without an update (app 255 and later)

Files live in GitHub `mahfouzmarket/mahfouz-market`, folder `opening/`.

1. Put the new video (1080x1920 mp4, ~4 s, max 25 MB, no sound needed) and
   optional music (m4a) in `opening/`, e.g. `ramadan_2027.mp4` / `ramadan_2027.m4a`.
2. Add an entry to `opening/mahfouz_opening.json`:
   - `id`: short name (letters, numbers, - . _)
   - `from` / `until`: Beirut time with +02:00 (or +03:00 in summer)
   - `video`, `sound` (optional), `volume` 0–1, `durationMs` 2000–8000,
     `background` (optional, e.g. "#E53A28")
3. Phones read the file ~8 s after opening the app, download the files in the
   background and show the new opening from the next launch inside the dates.
   After `until` they go back to the trolley basket by themselves.

- To change a video: upload it under a NEW file name and point to it (phones
  only re-download when the name changes).
- To switch everything off at once: `"openings": []`.
- If the file is missing/broken, phones keep the last good copy; if a video
  fails to play they show the normal basket.
- Christmas 2026 (20/12 → 07/01) is also built inside app 255, so it shows even
  before any download.
