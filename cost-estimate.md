# PawLoop running-cost estimate

Target category: **Budget Deployment**. Design rule: no server-side inference,
no database in the critical path, nothing that bills per user.

## Architecture

- Static page (HTML/CSS/JS, < 200 KB) on Cloudflare Pages free tier.
- The pet model is a compact gradient-boosting model (60 trees, 42 KB JSON);
  the donation/churn models are logistic regressions (~1 KB). Inference is a
  tree walk / dot product in the visitor's browser:
  **zero server compute per prediction**.
- Optional shared state (donation-pool counter, leaderboard) on Cloudflare
  Workers + KV free tier. The demo runs fully client-side without it.

## Free-tier limits used (Cloudflare, as of 2026)

| Resource | Free tier | PawLoop usage assumption |
|---|---|---|
| Pages requests / bandwidth | Unlimited (fair use) | 1 page load ≈ 200 KB |
| Workers requests | 100,000 / day | ≤ 2 calls per session (pool read/write) |
| KV reads | 100,000 / day | 1 read per session |
| KV writes | 1,000 / day | Batched pool updates, ~1 write / 50 feeds |
| KV storage | 1 GB | Coefficients + counters < 1 MB |

## Cost per 1,000 users

Assumptions: 1,000 monthly active users, 10 sessions each per month
(10,000 sessions), 3 feeds per session.

- Page loads: 10,000 × 200 KB = 2 GB bandwidth → free tier, **$0**
- Worker calls: 20,000 / month ≈ 670 / day, far under 100k/day → **$0**
- KV reads: 10,000 / month → **$0**; KV writes ≈ 600 / month → **$0**
- Model inference: in-browser → **$0**
- **Total: ≈ $0 per 1,000 users per month.**

Headroom: the binding constraint is KV writes (1,000/day). With write
batching that supports roughly 50,000 feeds/day before any paid tier is
needed; the first paid step (Workers Paid, $5/month) then covers orders of
magnitude more. Even at 100,000 monthly users the projected bill is
$0–5/month, i.e. **≤ $0.05 per 1,000 users** in the worst case.

## Why this matters for shelters

A small shelter raising RM 3,000/month through PawLoop keeps essentially
100% of it (minus PetFinder.my's own payment-channel fees, which exist with
or without PawLoop). There is no per-donation platform cut and no AI bill
that grows with success — the models get *cheaper* per user as traffic
grows, because inference rides on the donor's own device.
