# Job Application Harness — Internship Edition

A complete, shareable system for running a high-volume, data-driven internship
search with an AI agent (built for Muse). It packages everything learned from
a real, months-long deployment of the same system for full-time roles —
discovery, gating, tailored applications, tracking, outcome analysis, outreach,
market intelligence, and daily interview prep — re-tuned for **internships**.

## The one big difference for internships

For full-time H-1B searches, sponsorship history is a hard filter. For
internships it is **not**: the goal is to apply to as many good internships as
possible. Sponsorship/conversion history is kept only as a **scoring weight** —
a company that historically sponsors and converts interns ranks a little higher,
but nobody gets filtered out for lacking it.

## What is inside

| File | What it does |
|---|---|
| `SKILL.md` | The master skill. A friend installs this and their agent runs the whole system. |
| `docs/01-setup-interview.md` | The intake interview the agent runs first — identity, standing answers, experience, and the soft-skills evidence bank. |
| `docs/02-applicant-profile-template.md` | The profile file the interview fills. Every later decision reads from it. |
| `docs/03-discovery-and-scoring.md` | Where internships are found, how they are verified, deduped, and scored (sponsorship = weight, never a gate). |
| `docs/04-application-engine.md` | Tailored resumes, standing answers, and the hard rules that keep applications truthful and safe. |
| `docs/05-tracking-database.md` | **Table 1** — every submission, captured at submission time (posting age, keyword match, experience match). |
| `docs/06-outcomes-and-analysis.md` | **Table 2** — rejections/acceptances harvested from email, joined back to Table 1, and the pattern analysis built on top. |
| `docs/07-outreach-playbook.md` | The feedback-tuned rules for LinkedIn connection messages that actually get replies. |
| `docs/08-market-insights-seed.md` | Seed insights from the reference deployment: 1,400+ real postings categorized and a 260-application funnel analyzed. |
| `docs/09-loops-and-digests.md` | Loop engineering (hourly application loop, market refresh, inbox scans) and the daily theory/system-design digest system. |
| `SHARING.md` | How to share this repo and the exact setup steps for the friend receiving it. |

## Design principles (learned the hard way)

1. **Verify on the official board, on the posting's own page.** Aggregator
   mirrors lie about location, level, and whether a posting is even alive.
2. **Capture data at submission time.** Posting age, keyword overlap, and the
   experience gap are only useful if recorded when you apply — they power
   every later insight.
3. **Outcomes close the loop.** A rejection is data. Join it to the submission
   and the system learns what is working; without Table 2 you are guessing.
4. **The gate never lowers to hit a number.** Volume targets are met with more
   hunting, never with weaker fits or duplicate applications.
5. **Credentials live in the vault, never in chat or files.** The agent asks
   for logins only through the secure vault flow.
6. **Outreach is show-before-send, always.** No message leaves without the
   human seeing the exact text first.
7. **Never misrepresent.** Work authorization, citizenship, and export-control
   questions are answered from the applicant's own truthful preset answers —
   the agent never improvises on legal questions.

## Privacy

This repo contains **no personal data** from the reference deployment — no
names, emails, credentials, or application history. All numbers in
`docs/08-market-insights-seed.md` are aggregate statistics. Each user fills
their own profile via the setup interview.

## Quickstart (for the friend receiving this)

1. Get this repo (clone or unzip) and open it with your Muse.
2. Copy `SKILL.md` into your custom skills folder (your Muse will tell you
   where, or see `SHARING.md`).
3. Tell your Muse: **"Set up the internship application harness."**
4. Answer the setup interview honestly and completely — it takes ~30–45
   minutes and everything else depends on it.
5. Add your job-site logins through the secure vault when your Muse asks —
   never paste passwords in chat.
6. Set your daily targets (applications/day, connections/day) and let the
   loops run.
