# Revas Realty

A plain-spoken guide to Dholera — India's first greenfield smart city, on the
Delhi–Mumbai Industrial Corridor — and to buying land in it without the hype.

Next.js with GSAP and Lenis for the scroll work. A single long-form page plus
the buyer's guide.

---

## Screenshots

Captured from the running dev server at 1600×900, in
[`docs/screenshots/`](docs/screenshots/).

### Hero

Coordinates, the corridor it sits on, and the three framing claims — India's
first greenfield smart city, DMIC connectivity, long-term growth potential.

![Aerial view of the Dholera site under the DHOLERA headline](docs/screenshots/hero.webp)

### The plan, the land, the bigger picture

| The plan | The land |
|---|---|
| ![Section introducing the master plan](docs/screenshots/plan.webp) | ![The land section](docs/screenshots/land.webp) |

### What makes the plan different

Five points: a city drawn first, roads/rail/runway, industry as the anchor,
utilities underground, room to breathe.

![The five differentiators of the Dholera plan](docs/screenshots/different.webp)

### From a vision to a neighbourhood

The timeline — DMIC and Dholera SIR notified, master plan takes shape,
activation area builds out, airport, fab and expressway.

![Four-stage timeline from notification to airport, fab and expressway](docs/screenshots/timeline.webp)

### The buyer's guide

![Dholera Plot Buyer's Guide call to action](docs/screenshots/guide.webp)

> The site's whole pitch is "without the hype", and the copy keeps to that —
> it describes what is planned and what is built rather than promising returns.
> Keep it that way. Any figure added later should be checkable against a public
> source, and the timeline should say what has actually happened versus what is
> scheduled.

---

## Running it

The lockfile is `bun.lock`, so bun is the intended package manager:

```bash
bun install
bun run dev          # http://localhost:3000
bun run build
bun run start
bun run lint
```

npm works too, but it will write a `package-lock.json` that does not belong in
the repo — delete it rather than committing it.

---

## Notes

- **`AGENTS.md` is partly generated.** `next dev` writes the
  `nextjs-agent-rules` and `nextjs-agent-feedback` blocks and restores them if
  removed, so commit the file with your work rather than trying to strip them —
  removing them from a diff only recreates the change.
- This Next.js version has breaking changes from older conventions. The
  generated note in `AGENTS.md` says to read the relevant guide in
  `node_modules/next/dist/docs/` before writing code, which is worth doing.
