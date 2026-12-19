# PawLoop 🐾

**A daily cat-feeding loop that turns habit into shelter support.**

PawLoop is a cloud cat-feeding game built for the
[PetFinder.my – AI Fur Good](https://www.kaggle.com/competitions/petfinder-ai-fur-good/)
Kaggle hackathon. Each day you return to feed a virtual cat — supervised by
**kitty**, a real cat and the game's chief supervisor (she ate two goldfish;
now she supervises fundraising). Feeding takes seconds, builds a streak, and
opens the day's session: alongside the game you meet a **spotlight pet** from a
real shelter listing — chosen by a model to surface the animals a
cuteness-ranked feed would bury: older, plain-looking, long-waiting pets.

▶️ **Play the live demo (with live anonymous stats):** https://pawloop.luckgril55.workers.dev/

Mirror: https://cgrjfk.github.io/pawloop/

## How it works

Three lightweight models run the loop, all shipping as JSON and executing in
your browser — no inference server, ever:

1. **Spotlight-pet ranking** — a compact gradient-boosting model (60 depth-4
   trees, 42 KB JSON) predicts fast adoption; the product *inverts* it:
   `spotlight = 0.6 × (1 − p_fast) + 0.4 × min(days_waiting / 180, 1)`, so
   long-waiting, low-appeal pets are surfaced first.
2. **Donation-amount recommendation** — logistic regression decides whether,
   when, and how much to suggest giving: only after genuine engagement, never
   as an opening pop-up.
3. **Churn re-engagement** — logistic regression decides whether a lapsed
   player gets one gentle nudge instead of repeated notifications.

## Models and data — honestly

- **The pet model is trained on real data**: PetFinder.my Adoption Prediction
  (Kaggle 2019) `train.csv`, 14,993 listings via the public Zenodo mirror
  (record 2654452). Label: adoption within 30 days. 80/20 stratified split,
  test n = 2,999. **Test AUC 0.6877**, PR-AUC 0.6710, Brier 0.2235 — above a
  logistic baseline (0.6391) and within 0.0034 AUC of an unconstrained
  HistGradientBoosting with the same features (0.6911). 17 structured features
  + 19 description-text features from prior hand-written word lists (fixed
  before fitting, no vocabulary leakage), all computable in vanilla JavaScript.
- **The donation and churn models are trained on synthetic data, and we say
  so plainly.** No public donor-level labels exist, so they use transparently
  labelled simulated behaviour data (20,000 users each, stated assumptions,
  σ = 0.9 noise). Their AUCs (0.7508 / 0.7740) measure **simulation recovery
  only, not real-world performance** — priors to be replaced by real labels.
  Roadmap: a contextual bandit for donation amounts and survival analysis for
  churn, fed by consented live behaviour.

The public notebook [`pawloop_notebook.ipynb`](pawloop_notebook.ipynb)
reproduces every number from the raw listings. Exported models:
[`pet_model_v2.json`](pet_model_v2.json) and
[`model_coefficients.json`](model_coefficients.json). Full writeup:
[`writeup.md`](writeup.md).

## Cost: ≈ $0 per 1,000 users

The architecture is the budget. This demo is a static page; inference runs in
the player's browser. The production design adds one Cloudflare Worker serving
the page plus a small anonymous-counter API (aggregate counts only — no IP
addresses, no personal data) on the free tier. No per-request inference
billing at any scale. See [`cost-estimate.md`](cost-estimate.md).

## The money path

Who pays? In production, players who choose to give. How do funds reach
shelters? **Through PetFinder.my's own payment channels, directly to
shelters — PawLoop never holds, pools, or forwards money.** A small game
should not become an unlicensed intermediary for charitable funds. This demo
never touches money at all: the pool is simulated and no payment surface
exists.

## Repository contents

| File | What it is |
|---|---|
| `index.html` | The complete game — one static file, models embedded |
| `pawloop_notebook.ipynb` | End-to-end training notebook (data → models → exported JSON) |
| `pet_model_v2.json` | Spotlight-pet model: trees, word lists, feature definitions, metrics |
| `model_coefficients.json` | Donation / churn logistic-regression coefficients |
| `writeup.md` | Kaggle writeup (1,445 words) |
| `cost-estimate.md` | Cost-per-1,000-users estimate and assumptions |

## License

MIT — see [`LICENSE`](LICENSE). The PetFinder 2019 dataset is **not**
redistributed in this repository; it is a non-commercial research dataset
available from Kaggle / the Zenodo mirror linked in the notebook.
