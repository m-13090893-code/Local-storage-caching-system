# Activity 08 — Local Storage Caching

> **🛠️ Stack for this lesson** — Vanilla JS / browser fetch / public APIs.
> 📥 Template: [/learn/w35/template/activity-08-caching](/learn/w35/template/activity-08-caching)

A `CacheManager` class with the storage layer (`setCache`, `getCache`, `removeCache`, `clearAllCache`), the cache-first loader, the stats tracker, and the dashboard UI all implemented. You'll write the missing pieces — TTL expiration, quota handling, automatic cleanup, and three caching strategies.

**Time:** ~75 minutes · **Concept:** Concept 08 — Caching strategies

---

## What You'll Build

Five TODOs inside `CacheManager` and `CacheUtils`:

| # | TODO | Where |
|---|------|-------|
| 1 | TTL expiration in `getCache(key)` | line ~73 |
| 2 | Auto-cleanup loop (start in constructor + cleanup methods at the bottom) | constructor + `startAutoCleanup`, `cleanupExpiredEntries` |
| 3 | Quota-exceeded handler that drops the oldest entry | `handleStorageQuotaExceeded` |
| 4 | Three strategies in `CacheUtils`: cache-first, network-first, stale-while-revalidate | bottom of file |
| 5 | Performance metrics card in the stats dashboard | `updateStats` |

`setCache` already writes `expiry: Date.now() + ttl`; you just consume it.

## Run It

```bash
python3 -m http.server 8002
```

Open `http://localhost:8002`. The app loads three demo APIs (Pokémon, weather, quotes) on click.

## Verify

Your activity is done when:

- [ ] **Load Fresh Data** populates all three panels and stores entries in `localStorage` (visible in DevTools → Application → Local Storage).
- [ ] **Load Cached Data** returns instantly when entries are fresh, and cleanly falls back to the network when entries are missing.
- [ ] After dropping the TTL to 10 seconds in the settings panel, an entry served at t=0 is considered expired at t=11 and refetches from the network.
- [ ] Filling localStorage to the quota and trying another `setCache` call doesn't throw — the oldest entry is evicted and the new one stored.
- [ ] The auto-cleanup loop (every 60s) removes expired entries from `localStorage` even if no one calls `getCache`.
- [ ] The Stats panel shows hit rate, miss rate, and average response time for cached vs network paths.
- [ ] In the strategy demo, **stale-while-revalidate** returns the stale entry immediately *and* fires a background refresh (visible as a delayed Network request).

## Stretch

Pick one and write a short note in your reflection about what you tried:
- Add a `version` field; bumping it invalidates all entries automatically.
- Add per-endpoint TTL overrides (weather: 5 min, quotes: 1 hour, Pokémon: 24 hours).
- Replace `localStorage` with `IndexedDB` and compare the API surface and quotas.

## 🪞 Reflect on Your Work

Answer in 2-3 sentences each, in this README under your TODO commits. Your tutor reads these as part of grading.

1. **What did you learn that you didn't know before?** Pick the most surprising thing — the size of the localStorage quota, how `JSON.parse` handles corrupted entries, the way stale-while-revalidate trades freshness for latency.
2. **How did you collaborate with AI?** If you used Claude / ChatGPT / Cursor / Copilot, what part of the work did *you* contribute — the prompt, the verification, the design decision, the bug-fix? If you didn't use AI, what was the hardest thing to figure out alone?
3. **How do you know your code works?** Describe one specific thing you did to confirm — measuring cache vs network response times, watching localStorage in DevTools, deliberately filling quota to test the eviction path.

> AI is a great collaborator. Owning your thinking, verifying the output, and explaining your design choices is what *learning* looks like in this course.

## Submit

When the Verify checklist is green, head to **[/learn/w35/certification](/learn/w35/certification)** and submit your activity link with screenshots showing localStorage entries and the stats dashboard.

<!-- claude-template-fix: readme-v3 -->
