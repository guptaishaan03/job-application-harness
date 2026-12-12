# Doc 05 — Table 1: The Submissions Database ⭐ Essential

This table is the heart of the system. Every submission is recorded **at
submission time** — not from memory later — because the analysis in Doc 06 is
only as good as these fields.

## Schema (one row per submission)

| Column | What it captures | Why it matters |
|---|---|---|
| `submission_no` | Sequential ID | The join key for Table 2 |
| `company` | Employer | Company-level patterns (caps, reply speed) |
| `role` | Title as posted | Role-type analysis |
| `location` | As verified on the posting's own page | Location errors are a real failure class |
| `ats` | Greenhouse / Ashby / Lever / Workday / … | Platform patterns and gotchas |
| `publish_date` | The posting's own published date (blank + flagged if the board hides it — NEVER estimated) | Posting-age analysis |
| `application_date` | The day you applied | — |
| `days_after_posting` | application_date − publish_date | The reference data shows extreme-stale applications are near-zero yield |
| `gate_verdict` | CLEAN or STRETCH | Rejection rates differ sharply by verdict |
| `stretch_dimension` | If STRETCH: years bar / skills cluster / domain / thin sponsor / experience depth | The analysis found the penalty concentrates in ONE dimension (verbatim years bars) — you can only learn that if you record it |
| `keyword_match_count` | How many of the JD's must-have keywords the applicant's profile genuinely matches | Tests whether keyword overlap predicts responses |
| `matched_keywords` | The actual list | Feeds resume and prep work |
| `years_required` | The JD's verbatim experience ask (e.g. "1–2 years", "0–2 incl. internships") | — |
| `years_match` | MEETS / BELOW (by how much) / ABOVE | Separates "bar failed" from other rejection causes |
| `comp_min` / `comp_max` | Posted range, if shown | Market data + negotiation prep |
| `sponsor_history` | For internships: conversion/sponsorship track record — strong / moderate / thin / none found. **A weight, never a filter** | Tests whether the weight predicts conversion-stage outcomes |
| `essay_required` | yes/no | Essay applications behave differently; also an effort signal |
| `resume_variant` | Which tailored resume was sent | Connects wording choices to outcomes |
| `status` | Pending / Rejected / Assessment / Interview / Offer / Dead / Closed / Withdrawn | Kept current by Doc 06 |
| `outcome_date`, `days_to_outcome` | Filled when Table 2 records an outcome | Response-time distributions |

## Capture rules

1. **At submission time.** The row is written when the confirmation lands —
   confirmation evidence (banner/page text) is noted in the tracker.
2. **Publish date is never estimated.** If the board does not show one, leave
   it blank and flag it. A wrong date poisons `days_after_posting` for every
   later analysis.
3. **Verdicts are honest.** A STRETCH recorded as CLEAN makes the analysis
   lie. The gate's honesty here is what makes Doc 06 worth reading.
4. **Count only on confirmation.** A filled form is not a submission; a
   confirmation page/banner is. If the outcome of a submit is uncertain,
   verify before counting — never double-submit to "make sure".
5. **One row per application, forever.** Rejections and outcomes UPDATE the
   row's status; they never delete it. Dead leads stay in the table as DEAD —
   the funnel math (applied / rejected / dead / truly live) depends on it.

## The companion tracker

Alongside the CSV/table, keep a human-readable tracker with, per submission:
the gate notes, the exact confirmation evidence, form answers that deviated
from standing answers, and any platform incident (sign-in saga, code relay,
upload failure). Future sessions read the tracker to avoid re-fighting the
same portal.
