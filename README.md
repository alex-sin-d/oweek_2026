# OWeek 2026

An orientation app prototype I built for Western's 2026 OWeek while I was a PM intern at the USC (the University Students' Council). It's a Next.js web app made to feel like a phone app.

The idea was pretty simple. First years land on a campus they've never seen, with 169 events packed into five days, and a lot of those events only tell you a room number. I mean, "UCC 269" means nothing to you on day one.

## What's in it

- **Schedule:** all 169 events, Sept 7 to 11.
- **Map:** Mapbox with 3D buildings, search, filters, and a simulated walk from Perth Hall to the ACEB that shows what's happening nearby on the way.
- **Passport:** 51 spots around campus you collect as stamps, so walking around actually feels like a game.
- **Shuttle, notices and onboarding:** shuttle routes, pinned notices, and a quick profile setup the first time you open it.
- **Demo mode:** `/demo` walks through the whole thing with numbered callouts, for live demos.

## The tricky part: where is everything?

Every event location was typed by a person, so the same room shows up as "UCC 269", "UCC Community Room (269)" and "Community Room 269". The map needs one building for each, so `src/lib/resolveVenue.ts` goes down a list until something matches:

1. Exact venue id (`perth_fireside`)
2. Alias (`Perth Fireside`)
3. Raw label from the schedule (`Perth Fireside Lounge`)
4. Cleaned-up text (lowercase, extra spaces and underscores gone)

Rooms land on their building, so "UCC 269" puts the pin on the UCC but the event card still says "Community Room 269, UCC". That's 68 venues mapped onto 51 buildings, and there are 83 tests on it, because honestly one wrong match sends a first year to the wrong side of campus.

## Running it

You need a Mapbox token in `.env.local`:

```
NEXT_PUBLIC_MAPBOX_TOKEN=your_token_here
```

```
npm install
npm run dev
npm test
```

## Heads up

- The event data, building names and the Western and USC logos belong to Western and the USC.
- Some commits were made with Claude Code, and they're marked with co-author trailers.
