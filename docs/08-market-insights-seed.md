# Doc 08 — Market Insights Seed

What the reference deployment actually measured. Use these as starting
priors; your own Table 1 ⨯ Table 2 data replaces them over time.

## The market sample

1,427 real postings collected from official boards; 1,244 categorized under
a fixed taxonomy (one primary category per job). Primary-category split of
the market (4-per-company cap applied):

| Category | Share |
|---|---|
| Product engineering | 26.2% |
| AI / ML | 24.5% |
| Systems / infrastructure | 21.8% |
| Data | 9.8% |
| Backend | 5.6% |
| Everything else | 9.2% |
| Unclear | 2.8% |

GenAI sub-signals inside the sample: agent-building roles ~119, forward-deployed
roles ~105, AI platform/infra ~34, RAG ~28, evaluation platforms ~26 — and
text-to-SQL exactly 1. **Agents and evaluation are where the demand is;
standalone "NLP" labels are not.**

Honest market AI share is ~25–31% of postings. A personal pipeline tilted
~40% AI is over-tilted — breadth across product/systems/data work is what
the market actually hires.

## The skill stack the market pays for (ranked)

1. **Production agent building** — shipping agentic systems real users depend on
2. **Systems/infrastructure fundamentals** — the most common gap; consistent
   hashing, backpressure, queues, caching come up everywhere
3. **Backend + APIs + data as one stack** — not three separate skills
4. **Evaluation** — the scarcest skill in the sample; people who can measure
   model/system quality are rare and wanted
5. **Product engineering judgment** — scoping, tradeoffs, shipping
6. **Delivery/communication** — explaining technical work to stakeholders

Do-not-chase: pure model training, deep-learning architectures as a headline,
the "NLP" label, speech — thin demand at early-career level.

## The funnel (260 real applications, one applicant)

- **~87% of applications never get any response.** The scarce event is a
  human look, not a rejection.
- Rejections that do come: median **6 days**, ~90% by day 14, essentially all
  at the first resume screen.
- **CLEAN applications rejected ~13%; STRETCH ~22%.** The stretch penalty is
  real but specific: it concentrates in applications that failed a **verbatim
  years bar**. Stretches on skills clusters were much safer; bars that appear
  only in a "preferred" section were nearly harmless.
- **Domain stretches (right skills, wrong industry) went 4/7 rejected with
  zero conversions** — the weakest category.
- Posting age at application had no protective effect; applications filed
  300+ days after posting were dead weight.
- Both human responses (one interview, one assessment) came on roles where
  the role's **core duty, named in the must-have layer, was the applicant's
  strongest work, on a team where that work is the product**. This became the
  top scoring signal ("P-1 shape" in Doc 03).
- Referrals are the multiplier: benchmark data (Ashby) puts referred
  candidates at roughly **40% interview rate vs ~3% cold**. One of the two
  human responses in the funnel traces to an employee referral.
- First-screen pass benchmark (Gem): ~8%. Calibrate expectations accordingly:
  the game is verified-fit volume + referrals, not resume perfection.

## How to use these seeds

- Weight your discovery scoring toward the P-1 shape and the skill stack.
- Spend effort roughly **80% networking/referrals, 20% cold applications**
  once the basic pipeline is running — the funnel math demands it.
- Re-derive every number from your own tables within the first 50 outcomes;
  keep the seeds only where your data agrees.
