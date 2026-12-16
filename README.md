# Hybrid Music (personal build)

Plain JavaScript + Vite + Tailwind. No React. Mobile-first, dark, installable PWA.

## Run

```bash
npm install
cp .env.example .env      # optional: add VITE_YT_API_KEY for YouTube search
npm run dev               # http://localhost:5173
npm test                  # unit tests (queue logic, link parsing, helpers)
npm run build && npm run preview
```

Deploy: push to GitHub, then connect the repo to Cloudflare Pages or Vercel
(build command `npm run build`, output directory `dist`). Set `VITE_YT_API_KEY`
and `VITE_APP_NAME` as environment variables there, not in the repo.

## Dependencies (dev only, nothing ships at runtime)

- `vite`: dev server and bundler.
- `tailwindcss` + `@tailwindcss/vite`: styling.

## Structure

```
src/
  main.js              boot + hash router
  config/env.js        env variables
  providers/           adapters: registry, youtube, audius (add new ones here)
  player/              Player (controller), Queue, backends/ (audio, youtube), mediaSession
  services/            storage (IndexedDB), favorites, history
  pages/               Search, Queue, Favorites, History
  ui/                  playerPanel, TrackList, nav, icons, toast
  utils/               format, cache, emitter, errors
tests/                 node:test unit tests
public/                manifest, icon, service worker
```

A provider is any object with `id`, `name`, `resolvePlayback(track)` and optionally
`search()` / `resolveInput()` (see `providers/registry.js`). The player never talks to a
specific provider.

## How playback works

- YouTube: official IFrame Player. The video box stays visible while playing (required by
  YouTube's terms). No audio extraction.
- Audius: real audio stream through an HTML5 `<audio>` element.

## Test checklist (do this on your Android phone)

1. Paste a YouTube link into Search: it should start playing with the video visible.
2. With a key set, search a Bangla song, play a result, add two more to the queue.
3. Queue tab: skip, previous (after 3 s it restarts the song), remove an item, shuffle, repeat all/one.
4. Seek bar and volume work; the title and artwork show in the lock-screen controls.
5. Turn on airplane mode mid-song: you should see an error with Retry; turning data back on retries once.
6. Paste a private/removed video link: you should see a clear error, not a frozen player.
7. Favorite a song, reload the page: it is still in Favorites. Played songs appear in History.
8. Search Audius for any English term and play: this exercises the audio-element path.
9. Production build: "Add to Home screen" and check it opens standalone.

## Known limitations

- Not yet run in a browser by the author of this code: only syntax checks and unit tests were run.
  Provider endpoints (YouTube, Audius) and the iframe player still need your real-device test.
- YouTube iframe playback usually pauses when the screen turns off or the app goes to the
  background on Android. This is a YouTube limitation, not something this code can bypass.
- Autoplay may need one extra tap on the video the first time (browser policy).
- YouTube search costs 100 of the 10,000 daily free quota units, about 100 searches a day.
  Results are cached 24 hours.
- Audius has little Bangla music.
- Audiomack is not integrated yet: read its developer terms first.
- PWA icon is SVG only. Some Android versions want 192 and 512 px PNG icons before
  showing the install prompt; add `icon-192.png` / `icon-512.png` to `public/` and the manifest if needed.
- No offline audio. The service worker caches only the app shell.
- Playlists (user-created) are not built yet; favorites, queue and history are.

## Suggested commit

`feat: initial vanilla-JS streaming app (provider adapters, global player, queue, favorites, history, PWA shell)`
