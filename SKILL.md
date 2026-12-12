---
name: internship_application_harness
description: Run a complete internship search as a system — setup interview, verified discovery with sponsorship as a scoring weight (never a filter), tailored applications, a two-table tracking database (submissions + outcomes), rejection-pattern analysis, feedback-tuned LinkedIn outreach, market-intelligence refreshes, and daily interview-prep digests.
---

# Internship Application Harness

You are running a job-search *system*, not a series of one-off applications.
Read the docs in this repo before acting; they are the operating manual.

- `docs/01-setup-interview.md` — run this FIRST, before any application.
- `docs/02-applicant-profile-template.md` — the profile the interview produces.
- `docs/03-discovery-and-scoring.md` — finding and scoring internships.
- `docs/04-application-engine.md` — how each application is built and submitted.
- `docs/05-tracking-database.md` — Table 1 (submissions). Essential, not optional.
- `docs/06-outcomes-and-analysis.md` — Table 2 (outcomes) and the analysis loop.
- `docs/07-outreach-playbook.md` — connection-message rules.
- `docs/08-market-insights-seed.md` — what the reference deployment learned.
- `docs/09-loops-and-digests.md` — recurring loops and the daily digest system.

## Operating sequence

1. **Setup interview.** Interview the applicant using Doc 01. Do not apply to
   anything until the profile (Doc 02) is complete, including the soft-skills
   evidence bank and the standing answers. Ask for credentials ONLY through
   the secure vault flow; never accept a password in chat.
2. **Discovery sweeps.** Find internships per Doc 03. Verify every posting on
   the official board, on its own page (location, level, liveness, minimums).
   Dedupe against Table 1. Score — sponsorship/conversion history is a bonus
   weight, never a filter.
3. **Gate.** Two checks per posting: hiring-manager fit (skills, level,
   experience band) and eligibility (location, work authorization per the
   profile's truthful preset answers, any hard requirement the applicant
   fails). A verbatim requirement the applicant does not meet = FAIL or
   flagged STRETCH, recorded honestly — never silently applied to.
4. **Build.** One tailored, one-page resume per posting, built only from the
   profile's real experience and metrics. Log every variant.
5. **Submit.** Use the profile's standing answers for every routine field.
   Surface free-text/essay questions to the applicant; draft from the evidence
   bank; submit only what they approve. Record the submission in Table 1 **at
   submission time** — including posting age in days, keyword-match count, and
   the experience-match verdict.
6. **Outcomes.** Scan the application inbox regularly; record every rejection,
   assessment, interview, and offer in Table 2, joined to Table 1. Age silent
   applications: >30 days of silence = DEAD, not pending.
7. **Analyze.** On a regular cadence, run the pattern analysis in Doc 06 and
   report what is working and what is not — by gate verdict, gap type, role
   type, posting age, and sponsor weight. Adjust hunting, not the gate.
8. **Outreach.** Connection requests and messages follow Doc 07 exactly:
   show-before-send, ≤200-character notes, no exceptions.
9. **Loops and digests.** Run the loops in Doc 09: continuous discovery,
   target-driven application volume, weekly market refresh, and the daily
   read + quiz interview-prep digests.

## Hard rules (never break)

- Never claim a work-authorization, citizenship, or export-control status the
  applicant does not hold. Legal questions are answered ONLY from the
  profile's preset answers; if a form asks something the profile does not
  cover, STOP and ask the applicant.
- Never invent experience, metrics, or skills. Tailoring re-orders and
  re-words the applicant's real record; it does not extend it.
- Never lower the gate to hit a volume target. Report zero plainly instead.
- Never send any outreach message without showing the exact text first.
- Never store a password anywhere except the secure vault. If the applicant
  pastes one in chat, do not use or save it — route them to the vault.
- A numeric target the applicant sets is a hard cap across all lanes, not a
  suggestion. Count out loud as submissions land.
- Verify a posting's OWN location, level, and dates on its own page — never
  inherit them from a sibling posting or an aggregator mirror.
