PawBoost Studio

Zero-API ($0.00 / 1,000 MAU) client-side dual ML web app and embeddable shelter widget for PetFinder.my - AI Fur Good.

Live Web App: https://ramo9892.github.io/pawboost-studio/

License: MIT

Hosting & AI Inference Cost: $0.00 / month (GitHub Pages static HTML/JS, zero backend, zero paid APIs)

Data Compliance: Built exclusively on the official competition starter datasets (18 anonymized profiles bundled for demo; zero live scraping of PetFinder.my).

Features

Urgency Gallery — Ranks 18 real anonymized PetFinder.my starter profiles by estimated slow-adoption risk using an exported 21-feature Logistic Regression model running directly in the browser, with search, species/care/photo filters, and a sandbox RM checkout modal with client-side safeguards (3s cooldown throttle, RM 500 session cap, duplicate transaction-hash rejection).

Photo Grader & Fundraising Card Generator — Analyzes any fresh uploaded pet photo 100% on-device using HTML5 <canvas> pixel diagnostics (Laplacian variance sharpness/blur, brightness, contrast, saturation), pairs it with the interactive 12-flag Pawpularity Ridge lab and exact marginal lift tips, and exports a downloadable PNG fundraising share card.

Widget Studio — Live preview of a zero-dependency embeddable shelter pet card (light/dark theme, accent color, compact mode) with a copyable embed snippet.

Model, Audit & Cost Dashboard — Interactive Chart.js slice AUC and flag-lift charts, embedded Phase-1 Kaggle validation figure (pawboost_report.png), synthetic unit-economics projections per 1,000 MAU, and live session bot-protection audit log.

Verified Phase-1 Kaggle Metrics (5-Fold CV, Pure CPU)

Adoption-Urgency Model (n = 14,993, slow_adoption_rate = 0.4973)

Model

5-Fold AUC

Brier Score

Notes

Dummy Baseline

—

0.2500

Constant prior

Logistic Regression (Browser JSON, 5.5 KB)

0.6504

0.2331

Deployed live in index.html

LightGBM Benchmark

0.6808

0.2255

Upper-bound offline benchmark

Pawpularity Photo-Flag Model (n = 9,912, mean = 38.04)

Model

5-Fold RMSE

MAE

Notes

Dummy Baseline

20.5948

—

Constant mean

Ridge Regression (12 Binary Flags)

20.5997

15.4401

Deployed with honest DS caveat

LightGBM Benchmark (12 Flags Only)

20.5837

—

Minimal gain from metadata alone

Honest Data Science Note: The 12 binary metadata flags alone carry minimal predictive signal for Pawpularity (RMSE 20.5837–20.5997 vs. dummy 20.5948). PawBoost Studio surfaces this directly in the UI and augments the flag model with real client-side <canvas> pixel quality checks (sharpness, brightness, contrast, saturation) on fresh user photos at zero API cost.

Unit Economics ($0.00 / 1,000 MAU Hosting & AI)

Synthetic projection assuming ~3% payment gateway fee; zero backend or API charges.

Scenario

Donors / 1k MAU

Avg Pledge (RM)

Gross (RM)

Est. Gateway 3%

Hosting & AI

Net to Shelters (RM)

Conservative (1.5%)

15

25

375.00

11.25

0.00

363.75

Base (3.5%)

35

30

1,050.00

31.50

0.00

1,018.50

Optimistic (6.0%)

60

35

2,100.00

63.00

0.00

2,037.00

Repository Files

index.html — Complete self-contained PawBoost Studio web application (with embedded Phase-1 model weights, 18 demo profiles, and validation chart).

pawboost_models.json — Exported browser-ready Logistic Regression & Ridge coefficients, 5-fold CV slice metrics, and economics (5.5 KB).

pawboost_demo_pets.json — 18 anonymized PetFinder.my starter-set pet profiles.

pawboost_report.png — Phase-1 Kaggle validation report (slice AUC + Ridge flag lift).

LICENSE — MIT License.

Bot & Abuse Safeguards

Client-side action cooldown (3s between simulated pledges)

Per-session pledge cap (RM 500)

Duplicate transaction-hash rejection logged to the live audit feed

Production hook documented for Cloudflare Turnstile on live payment gateways
