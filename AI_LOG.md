# WorkWorth — shared AI log

This file is the handoff between Grok and ChatGPT. Append a dated note at the bottom when you change the app. Do not delete earlier notes.

Last updated: 2026-12-29 by Grok.

## Where things live

- GitHub source: `jaironuno08-glyphy/Workworth` (last code push before this file: 2026-03-09).
- Empty repo: `jaironuno08-glyphy/Workworth-` (no commits).
- Grok preview app: rebuilt in the Grok app builder. It is **not** a drop-in replacement for the Vite + Capacitor repo. Do not overwrite `src/App.jsx` with the preview code.

## What Grok looked for

Asked to read "what ChatGPT did / the log."

- No `LOG`, `HANDOFF`, `CHATGPT`, or similar file in the GitHub tree.
- No such file uploaded into the Grok workspace.
- So there was nothing from ChatGPT to read. This file is the log going forward.

## Source of truth in the repo

Use `App.jsx_fix app jsx` (repo root). That is the working neon dashboard.

Do **not** treat `src/App.jsx` as good. It is corrupted:

- GNU nano banners (`GNU nano 8.7.1`) are saved inside the file.
- The gigs page JSX is not closed, and `marketCard` is never defined.
- Firebase config is truncated (`apiKey` / `appId` cut off). Do not commit or reuse those keys.
- Components under `src/components/` are mostly stubs. Several are empty (`BestShift.jsx`, `GoalMeter.jsx`, `TaxBreakdown.jsx`).

## Behavior that is already decided

- Live shift: start, pause, reset, bank.
- Gross = `(seconds / 3600) * hourlyRate`.
- Taxes = `gross * (taxRate / 100)`. Net = gross − taxes.
- WWC this shift = `net * wwcPerDollar`.
- Banking adds WWC to banked + lifetime, adds gross/net to lifetime, clears the shift.
- Streak: first bank of a new day after yesterday increments. Same day does not increment. A gap resets to 1.
- Streak bonus when banking: `1 + min(streak - 1, 14) * 0.02` (max +28%).
- Level = `floor(lifetimeWWC / 1000) + 1`.
- Weekly forecast comes from the schedule (end − start, in hours). End at or before start means off.
- Defaults from that file: name Jairo, $22/hr, 22% tax, 10 WWC per net dollar, $880 weekly goal, schedule Mon/Thu/Sat/Sun 11:00–19:30, Fri 12:00–20:30, Tue/Wed off.
- Persist locally. No accounts unless the user asks.

## What the Grok preview added (2026-12-29)

- Clock uses a start timestamp, not `setInterval`, so a backgrounded tab does not under-count.
- Elapsed time shown as `HH:MM:SS`.
- Schedule uses time inputs instead of decimal hours.
- Weekly bar of daily gross. Recent banked shifts list.
- Reset-everything asks on screen before wiping `localStorage` key `workworth.v1`.
- Bank is disabled until the shift is at least 1 second.
- Globe tab: rotating 3D globe, glowing city markers, drag to spin. Coffee, lunch, and phone show hours at the user's hourly rate. Prices are rough shelf prices, not a live feed. A Line chip adds sample restaurant waits. White Crab (Baltimore, about 18–25 min, 3 parties ahead) matches the public LineLess demo. The other doors are samples, not live rooms.
- Not rebuilt: gigs marketplace, referral links, Firebase sync.

## For ChatGPT

1. Read this file first.
2. If you change pay math, schedule, storage key, or navigation, add a note below.
3. Do not paste editor chrome back into source files.
4. Do not put API keys in the repo.

## Notes

- 2026-12-29 Grok: Read the GitHub repo. No ChatGPT log existed. Rebuilt the live tracker in the Grok preview from `App.jsx_fix app jsx`. Added this file so the next session can see what was done.
- 2026-12-29 Grok: Added a Globe tab. Rotating three.js globe, glowing city markers, drag to spin, tap or list to select. Coffee / lunch / phone show hours at the user's hourly rate using rough shelf prices, not a live feed. Nav is now Home, Live, Globe, Coins, Week, You.
- 2026-12-29 Grok: Added a Line chip on the globe, based on the public LineLess demo (getlineless.vercel.app). White Crab shows about 18–25 min with 3 parties ahead. Join with a name and party size. Other doors are samples, not live LineLess rooms.
