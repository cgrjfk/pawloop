# PawLoop: a daily cat-feeding loop that turns habit into shelter support

## The problem

Shelter fundraising usually asks for a one-off act of generosity: see an appeal,
donate once, forget. Meanwhile the pets who most need attention are the ones a
cuteness-ranked feed buries — older animals, plain-looking animals, animals who
have already waited months. PawLoop attacks both problems with one small loop:
make helping a daily habit, and use that daily attention to surface the pets
least likely to be chosen on their own.

## The system

PawLoop is a cloud cat-feeding game that runs as a static web page. Each day the
player returns to feed a virtual cat, supervised by kitty, a real cat and the
game's chief supervisor. Feeding takes seconds, builds a streak, and opens the
day's session: alongside the game, the player meets a spotlight pet from a real
shelter listing. The design bet is simple — a tiny, pleasant daily ritual
retains people better than an occasional emotional appeal, and every retained
day is another chance to show an overlooked animal and invite support for its
shelter.

Three lightweight models run the loop, all shipping as JSON and executing in
the player's browser — a compact gradient-boosting model for the pet ranking,
logistic regressions for the two behaviour models:

1. **Spotlight-pet ranking** decides which pet each session surfaces.
2. **Donation-amount recommendation** decides whether, when, and how much to
   suggest giving — only after genuine engagement, never as an opening pop-up.
3. **Churn re-engagement** decides whether a lapsed player receives one gentle
   nudge instead of repeated notifications.

That restraint is the philosophy: PawLoop tries to still be open on the
player's phone next month, not to maximise one gift. Every return visit is a
fresh, unpressured chance to care about a specific pet; the models protect
that loop — right pet, right moment, quiet when asking would harm.

Four story mechanics deepen the loop. A **follow-the-story card** reports
back tomorrow on yesterday's spotlight pet (views, messages, progress) —
clearly labelled simulation in the demo, real PetFinder.my view/status data
in production. **Kitty's diary** gives a daily supervisor's verdict on that
pet. A **waiting-time bar** on each card fills with days waited and visibly
shrinks as demo care covers them. And the homepage shows **kitty herself,
photographed, not AI-generated** — the founder is a real cat.

## Models and data

**The pet model is trained on real data.** We used the PetFinder.my Adoption
Prediction (Kaggle 2019) `train.csv` — 14,993 listings, obtained via the public
Zenodo mirror (record 2654452). The label is adoption within 30 days
(`AdoptionSpeed <= 2`), positive rate 50.27%, with an 80/20 stratified split
(test n = 2,999). Our v1 logistic regression on 17 structured features reached
test AUC 0.6391. The shipped v2 model adds 19 description-text features —
counts against prior, hand-written semantic word lists (positive, health,
urgency, negative, contact, young, senior, trained; fixed before fitting, so
no vocabulary leakage), style statistics, and digit/age markers — all
computable in vanilla JavaScript from the listing text. Exportable candidates
(≤60 trees, depth ≤4, or logistic regression, including a distilled
HistGradientBoosting student, which lost) were selected by 5-fold CV on the
training split only; the winner, 60 depth-4 trees, was refit and
Platt-calibrated on cross-fitted training predictions. On the held-out test
set it reaches **AUC 0.6877**, PR-AUC 0.6710, Brier 0.2235 — above the v1
logistic (0.6391) and an age-only baseline (0.6071), and within 0.0034 AUC of
an unconstrained HistGradientBoosting with the same features (0.6911). The
whole model is a 42 KB JSON of trees; inference is a tree walk in the browser,
still zero server cost. Text features alone added +0.0093 AUC to the reference
model, so listing copy earns its place. The notebook also reports threshold
metrics (F1 0.641 at 0.5) and subgroup AUCs (cats 0.690, dogs 0.681; ≤12
months 0.687, older 0.652).

Crucially, the product inverts the prediction. The spotlight score is
`0.6 × (1 − p_fast_adoption) + 0.4 × min(days_waiting / 180, 1)`, so
long-waiting, low-appeal pets are surfaced first — the animals the feed would
otherwise forget.

**The other two models are trained on synthetic data, and we say so plainly.**
No public donor-level labels exist, so donation intent and churn are trained on
transparently labelled synthetic behaviour data (20,000 simulated users each)
with stated generative assumptions: the donation logit rises with session
minutes, feeds, pet views, past donations, and streak; the churn logit rises
with days away and ignored notifications and falls with streak and total feeds.
Gaussian noise (σ = 0.9) is added so the task is not trivially separable. The
resulting test AUCs — 0.7508 for donation intent (positive rate 19.6%) and
0.7740 for churn (positive rate 48.85%) — measure **simulation recovery only,
not real-world performance**. They show the pipeline learns the assumed
relationships; they are priors to be replaced by real labels, not evidence
about real donors.

The pet model exports to `pet_model_v2.json` (trees, word lists, feature
definitions, metrics); the behaviour models export to
`model_coefficients.json`. Reading only the exported JSON reproduces the test
metrics exactly, which the notebook verifies.

## Cost per 1,000 users

PawLoop targets the Budget Deployment category, and its architecture is the
budget: one Cloudflare Worker serves the page and a small anonymous-counter
API (total feeds, today's feeds, simulated pool), backed by Workers KV;
inference runs in the player's browser. On the free tier this costs
approximately **$0 per 1,000 users**. The assumptions are explicit: no
inference server and no per-request billing at any scale; hosting and counters
stay within free quotas (the binding limit is KV writes, 1,000/day, roughly
100 full feeding sessions daily before a flat $5/month tier — still not
per-inference pricing, because the models run on the client). Counters store
only aggregate numbers — no IP addresses, no personal data. Excluded are a
custom domain, human time, and payment processing — production donations route
through PetFinder.my's own payment channels, so PawLoop pays no card fees.

## The money path

Who pays? In production, players who choose to give. How do funds reach
shelters? Through PetFinder.my's own payment channels, directly to shelters —
PawLoop never holds, pools, or forwards money. That boundary is deliberate: a
small game should not become an unlicensed intermediary for charitable funds,
and donors should give through the platform they already trust. The submitted
demo never touches money at all; it demonstrates the loop, the spotlight
ranking, and the prompt logic with no payment surface. The donation model's
only job is timing and sizing a suggestion that, in production, would hand off
to PetFinder.my's existing donation flow.

## Impact

We are taking this to real users before the deadline, not just judges: the
Worker deployment package is ready, and outreach runs through kitty herself —
short videos of the real supervisor cat (she ate two goldfish; now she
supervises fundraising) on Bilibili and X, linking straight to the live page.
The anonymous counters exist precisely so impact claims can be measured
rather than asserted; until they show real numbers, we claim none. If the loop
retains even a modest daily audience, two things compound. First,
attention is redirected: every session spends its spotlight on a long-waiting,
low-appeal pet rather than the kitten who would be adopted anyway. Second,
giving is attached to a habit instead of a mood — streaks and daily feeding
create recurring, low-pressure moments to support shelters, which is the
pattern sustainable fundraising needs. Because running costs are approximately
zero, nearly every donated ringgit can go to animal care rather than servers,
and a shelter or platform partner could adopt the system without taking on an
infrastructure bill. The accompanying public notebook reproduces every number
in this writeup from the raw listings, so a partner can audit the ranking model,
inspect its coefficients, and re-run the training before trusting it with real
animals — transparency that matters when the output decides which pet gets seen.

## Limitations and next steps

The pet model's ceiling is real: the shipped model (AUC 0.6877) trails the
unconstrained reference (0.6911), photo and breed-embedding features remain
untapped because they would break the small-JSON budget, and its labels are
historical 2019 listings, so production use needs retraining on current
outcomes and calibration monitoring, not just AUC. The spotlight blend weights
(0.6/0.4) and 180-day cap are design choices to validate against real
adoptions. Most importantly, the donation and churn models rest on synthetic
assumptions; their AUCs (0.7508 and 0.7740) measure simulation recovery only,
not real-world performance. The roadmap replaces both with methods that learn
from live behaviour: a contextual bandit for donation-amount recommendation
(each suggestion is a fast-feedback trial) and survival analysis for churn
(predicting days-to-lapse, so the nudge lands on time), both fed by consented
event logging and A/B tested before any claim about donor behaviour is made.
Until then, prompts stay conservative, the demo stays money-free, and the one
model making real-world claims is the one trained on real pets.

Live demo (with live anonymous stats): https://pawloop.luckgril55.workers.dev/ · Mirror: https://cgrjfk.github.io/pawloop/ · Code and notebook: https://github.com/cgrjfk/pawloop

*Word count: about 1,460 words (links excluded).*
