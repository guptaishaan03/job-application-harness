# Doc 09 — Loops and Digests (Loop Engineering)

The system runs on loops, not on motivation. Each loop has an owner (a
scheduled run), a target, and an honest zero: a loop that finds nothing
reports nothing-found — it never manufactures work.

## The loops

### 1. Application loop (hourly while active)
- Target: a steady submission cadence toward the applicant's daily cap
  (e.g. ≥1 verified submission/hour of active hunting).
- Scope order: top-tier targets → verified-sponsor pool → broader pool.
- **The gate never lowers to feed the loop.** A zero-PASS hour is logged as
  zero, plainly.
- Each run also: scans the inbox for outcomes (Doc 06), ages dead leads,
  and updates Table 1 statuses.

### 2. Daily new-posting scan
- Every morning, sweep target boards for postings published since yesterday.
- Fresh postings (age 0–2 days) jump the queue — freshness is a real edge.

### 3. Rejection/outcome scan (part of every loop run)
- New outcome emails → Table 2 → Table 1 status updates.
- A rejection is logged the day it lands, with days-to-rejection computed.

### 4. Weekly market refresh
- Collect the week's new postings from the public board APIs
  (Greenhouse/Ashby/Lever), categorize them under the fixed taxonomy
  (Doc 08), append to the market sample, and compare against the baseline.
- **Report only on a material shift** — a primary category moving >3 points,
  a sub-signal surging/collapsing, or a new skill entering the top
  frequencies. Routine no-shift runs stay silent. Noise is not insight.

### 5. Company profiles (nightly, optional)
- For each company with a live application, maintain a one-page profile:
  what they do, their funnel behavior (reply speed from your own data),
  researched contacts not yet approached, and the honest expectation
  (likely silence / replies fast / slate mis-aimed).
- The recurring lesson this surfaces: researched contacts sitting
  un-approached for weeks while reply windows close is the most common
  self-inflicted loss. The profile exists to prevent it.

## Targets and caps

- The applicant sets numeric targets (applications/day, connections/day).
  Treat them as **hard caps across all lanes combined** — count out loud as
  items land, stop at the number, report the remainder as held.
- A general "keep going" never silently lifts a numeric cap, and never
  overrides a blocked lane (a portal waiting on the applicant's own sign-in
  or captcha stays parked until they act).

## The daily digest system (interview prep)

Applications get you screens; preparation converts them. Two deliveries a day:

### Read digest (~midday)
- One topic per day, rotating a fixed cycle: (1) AI/LLM systems, (2) memory
  & state, (3) SQL & data, (4) practical coding, (5) backend & deployment,
  (6) system design.
- Content is taught in **small chunks** — the applicant says "next" to
  advance; never dump the whole topic at once.
- Each chunk mirrors back what the applicant got right in their own words
  before correcting or extending — that restating is where the learning
  happens.

### Quiz digest (~evening)
- Exactly **2 questions** on the rotation topic.
- Tracked honestly in a digest tracker: done / not done / unresponsive.
  No reply = NOT done — the tracker never flatters.
- Correct answers are delivered with the next day's read digest, so a missed
  quiz still teaches.

### Why this shape
The reference deployment ran this for weeks: reads completed far more often
than quizzes, and the tracker made that visible instead of deniable — which
is the point. Preparation debt, like application data, only improves when it
is measured honestly.
