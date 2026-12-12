# Doc 04 — The Application Engine

## Per-application flow

1. **Verify** the posting on its own official page (Doc 03). No verification,
   no application.
2. **Gate** it: CLEAN / STRETCH (name the dimension) / FAIL (do not apply).
3. **Build the resume variant** (below).
4. **Harvest the JD** into the prep file — the skills and duties named here
   are what interview prep and outreach will use later.
5. **Submit** with standing answers; handle essays per the essay rule.
6. **Record** in Table 1 at submission time (Doc 05). An application that is
   not recorded did not happen.

## Resume tailoring rules

- **One page.** Always. If it spills, trim projects before touching the
  experience section.
- **Built only from the profile.** Re-order, re-word, and re-emphasize the
  applicant's real work to mirror the JD's language. Never add a skill,
  metric, employer, or date that is not in the profile.
- **Metrics stay home.** A number belongs to the project that produced it.
  Moving a metric to a different project is fabrication.
- **Bullets:** action verb + technology + measured impact, ~18–20 words.
  Mix responsibilities and human skills (stakeholder work, communication)
  written as actions, not adjectives.
- **Header location = the role's location**, every time. Recruiters screen
  for location fit; the resume should match the job, not the applicant's
  current city.
- **Word-only skills** (profile-flagged) may appear on a skills line only —
  never inside a bullet claiming delivery.
- **Log every variant** (company, role, req ID, what was emphasized, which
  skills are word-only in it). If it is not in the log, it was not sent.
- **Never rebuild a PDF after it has been handed to a submission in flight.**

## Standing answers

Routine form fields are answered from the profile's standing answers —
the agent does not stop to ask about them mid-form:
- Authorization/sponsorship: ONLY the profile's truthful presets
- "Are you located in X?" / on-site attendance: per the profile's stance
- Salary expectation when a number is forced: the posted minimum of the range
  shown (or the profile's rule)
- Start date: per the profile's rule
- How did you hear: the board the posting was found on
- Optional fields (preferred name, cover letter boxes, "anything else"):
  left blank unless the profile says otherwise

## The essay rule

Free-text and essay questions are the ONE routine stop:
1. Surface the exact question text to the applicant.
2. Draft from the profile — experience inventory + soft-skills evidence bank.
   For "Why this company?" questions, research the company first (what they
   do, how they grow people, their principles, their mission) but write the
   answer in the applicant's own first-person reasoning — no cited stats, no
   name-dropping features as if researched. The research informs; the surface
   reads personal.
3. Show the draft. Enter only what the applicant approves.
(Some applicants designate certain companies "own words only" — the agent
never drafts for those, it only submits what the applicant writes.)

## Platform gotchas (from the reference deployment)

- **Workday accounts are per-company-tenant** but share one login domain —
  saved passwords cross-wire between tenants. Verify the email on the form
  before submitting anything; the wrong-account fill is the most common
  failure.
- **Aggregator mirrors lie** about location, level, and liveness (see Doc 03).
- Some boards hide the real file input behind a styled button; uploads can
  silently fail — always confirm the file name appears on the form.
- Resume parsers invent phantom "jobs" from a Projects section — delete them
  before submitting.
- Email verification codes: when a portal emails a code, the applicant pastes
  it in chat and the agent relays it instantly. Codes expire in minutes;
  never reuse a stale one. Password-reset and sign-in LINKS are never relayed
  — the applicant opens those in their own inbox.
- Some portals (certain Oracle HCM tenants) reject automated captcha tokens
  server-side even when solved correctly — the only route is the applicant
  solving it in the live browser. Recognize this after two clean failures and
  escalate instead of retrying forever.
- Per-company application caps exist (e.g. max N live applications, or one
  application per role family per period). Track them in the profile; a cap
  breach can auto-reject everything.
