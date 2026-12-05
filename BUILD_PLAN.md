# PureProof build plan (11–20 December 2026)

This is a planning document. No backend, database or AI code exists in this repository before **11 December 2026, 12:00 PM**, as rulebook section 5.3 requires. Every item below is written and committed during the build window, on at least 8 of the 10 days, by each team member from their own GitHub account (rule 5.2).

**Goal for Demo Day:** every screen in the Round 1 mockup (`index.html`) works on real data from the backend, and nothing on screen is illustrative except where we say so.

---

## 1. How the system fits together

| Part | What it does | Technology |
|---|---|---|
| Frontend | The Round 1 screens, unchanged in look. Data comes from the API instead of the browser's local storage. | Plain HTML/JS (as now), served by the backend |
| API | Lots, scans, decisions, lab reports, certificates, verification, re-scans, suppliers, instruments, models | FastAPI (Python) |
| Store | Lots, scans, certificates, events, suppliers, instruments. Scan files are stored by their SHA-256 fingerprint. | SQLite for the demo (Postgres for pilots) |
| Seal | Fingerprint every scan file at upload; sign it and every certificate | SHA-256 + Ed25519 |
| Model registry | One folder per model version, holding the model file, its SHA-256 and its test metrics. The API checks every hash at start-up and refuses to load a file that doesn't match. | Files plus a JSON manifest |
| AI checks | Adulteration, unknown fraud, real scan, claim match, re-scan match, instrument drift | scikit-learn, TabPFN v2, XGBoost, PyTorch, Flower |

The verify page checks the certificate signature **in the browser** (WebCrypto Ed25519), so a buyer doesn't have to trust our server's word.

---

## 2. Which model for which dataset, and why

All preprocessing is fitted **inside each training fold**, never on the whole dataset. Splits are **by physical sample**, never by scan.

| Check | Data | Preprocessing | Models (primary in bold) | Why this choice |
|---|---|---|---|---|
| Adulteration: is it pure, and how much filler? (turmeric) | Turmeric ATR-FTIR, 350 samples, 0–9% wheat flour (Mendeley, CC BY 4.0) | SNV, then Savitzky–Golay first derivative (window 15, order 2), then crop to the informative regions (about 3000–2800 and 1800–800 cm⁻¹), then PCA to at most 50 components | **TabPFN v2** classifier (pure vs adulterated) and regressor (% flour); PLS-DA / PLS regression and XGBoost as baselines | With 350 samples, TabPFN is strongest at this size and needs no tuning. PLS is the chemometrics standard that judges will expect as a comparison. The PCA step keeps TabPFN well under its 500-feature limit. |
| Adulteration (honey, through the jar) | Cranfield SORS Raman, 17 honeys, rice and beet syrup at 10–50% (CC BY-ND 4.0) | Same chain, with a baseline correction for fluorescence | **PLS-DA + PLS regression**, with TabPFN as a challenger | There are only 17 honeys, so we validate **leaving one honey out**. CC BY-ND means we train locally and never commit derived files. |
| 90% range on every result | Calibration fold of each dataset | — | **Split conformal prediction**: intervals for %, prediction sets for classes | Gives a range with a stated coverage, without assumptions about the model |
| Spectral bands behind a result | — | — | **PLS VIP scores** mapped back to wavenumbers; SHAP on the XGBoost baseline as a cross-check | This is the highlighted region on the lot screen |
| Unknown fraud: does it look unlike every genuine sample? | Genuine (0%) turmeric only; Quadram datasets as an independent benchmark | Same chain | **DD-SIMCA** at α = 0.01 (the "99th percentile" limit on screen); MOMENT-1-small embeddings + Isolation Forest as a challenger | DD-SIMCA is the accepted one-class method for spectra and runs in milliseconds. MOMENT ships **only if** it beats DD-SIMCA's AUROC on held-out adulterated samples. |
| Real scan: is this a new scan or a copy? | Quadram repeat pairs (meat ×2, olive oil repeats) | SG derivative; high-pass residual for the noise pattern | Exact SHA-256 match, then **correlation of derivative spectra plus correlation of noise residuals** | Two real measurements share chemistry but not noise; a copy shares both. The limit is set above the highest similarity of any real repeat pair, and we publish its false-alarm rate. |
| Re-scan match on arrival | Same-sample and same-batch repeats | PCA fitted on genuine scans | **Mahalanobis distance** between the arrival and sealed scans, scaled by within-batch variation, **and** agreement of the AI results | Catches swaps (large distance) and dilution (distance plus a changed AI result). The limit is the 99th percentile of real repeat distances. |
| Claim match | Certificate text typed or pasted in | — | A small Claude model (Claude Haiku 5.5) extracts the claim as structured fields; **fixed rules** compare it with the AI result | The LLM only reads the text; the decision is ours and auditable. **Cut first** if we fall behind. |
| Instrument health | Daily reference scan per instrument | Distance to that instrument's baseline reference | **EWMA control chart**: watch at 60%, fail at 100% of the limit | Simple, explainable, standard in QC labs |
| Federated learning | Milk NIR, 8-band sensor, about 20,000 rows (Mendeley, CC BY 4.0) | Standardisation from federated means and variances (no raw data shared) | **MLP 8→64→32→classes** in PyTorch; **Flower** with FedAvg and FedProx (μ ∈ {0.01, 0.1}); 5 clients split with a Dirichlet α = 0.3 label skew plus one small client; 30 rounds, 2 local epochs | With 8 features, a small MLP trains in seconds on a CPU. FedProx handles the uneven labs. We report each lab alone, federated, and pooled. |
| Supplier risk | Our own lot history | — | (problems + 1) ÷ (lots + 4), the same transparent formula as the mockup | A person can check it by hand. No black box decides sampling. |

**What we will publish:** ROC-AUC and F1 per product against the PLS-DA and DD-SIMCA baselines; the lowest flour level reliably detected in turmeric; the false-alarm rate per product; the copied-scan detection rate; federated vs pooled vs local accuracy.

**Day-1 checks before any training:** the milk label granularity (and whether rows are repeat reads of one sample, which must stay in one fold); the turmeric FTIR range; honey labels against spectra; every licence again.

---

## 3. Every screen, connected

Each screen of the mockup maps to an API call. Nothing is left as a frontend picture once its backend exists.

| Screen | Calls | Replaces in the mockup |
|---|---|---|
| Lots | `GET /lots?status=` | The browser's sample lots |
| New scan | `POST /scans` (file upload, or a held-out sample from the dataset) | The demo sample list (kept, labelled as held-out real samples) |
| Lot, AI checks | `GET /lots/{id}` returns the four checks, the 90% ranges and the band importances | The fixed result for each demo sample |
| Sign-off | `POST /lots/{id}/decision` (an override needs a reason; the server enforces it) | The browser-only decision |
| Lab report | `POST /lots/{id}/lab-report` (the result becomes a new label) | The same |
| Certificate | `GET /certificates/{id}` (signed JSON plus QR) | The browser fingerprint |
| Verify | `GET /verify/{id}` and `POST /verify/text`; the signature is checked in the browser | The same |
| Arrivals | `POST /certificates/{id}/rescans` | The fixed arrival results |
| Suppliers | `GET /suppliers` | The browser calculation (same formula) |
| Labs and models | `GET /models`, `GET /federated/runs/latest`, `POST /instruments/{id}/reference-scans` | The illustrative curves and drift numbers |

---

## 4. Ten days, with commits every day

| Day | Date | Work | Done when |
|---|---|---|---|
| 1 | Fri 11 Dec (from 12:00 PM) | Backend skeleton; dataset fetch scripts (CC BY-ND honey stays outside Git); day-1 data checks | Data loads; schema notes committed |
| 2 | Sat 12 Dec | Preprocessing chain; grouped cross-validation harness; PLS-DA and XGBoost baselines | Baseline scores for turmeric and honey |
| 3 | Sun 13 Dec | TabPFN v2; conformal ranges; band importances | Primary model chosen per product |
| 4 | Mon 14 Dec | DD-SIMCA (and the MOMENT challenger); copy-check limit from Quadram repeats | Limits set and documented |
| 5 | Tue 15 Dec | Scans, seal and Ed25519 signing, lots, decisions; frontend switched to the API | New scan → lot → sign works end to end |
| 6 | Wed 16 Dec | Certificates, verify (browser signature check), lab reports, re-scan match | Certificate → verify → arrival works |
| 7 | Thu 17 Dec | Flower FedAvg and FedProx runs; Labs page reads the real run | Real federated curves on screen |
| 8 | Fri 18 Dec | Supplier scorecards, instrument health, model registry with hash checks; claim match if on time | All screens on live data |
| 9 | Sat 19 Dec | Evaluation report; tests; deployment | Published metrics; deployed link |
| 10 | Sun 20 Dec (until 11:59 PM) | Fixes, demo script, README and AI disclosure | Ready to demo |
| — | Mon 21 Dec, 10:00 AM–12:30 PM | Setup and UI polish only; code freeze at 2:00 PM | — |

**Owners:** _add one name per row once the team is confirmed_.

**If we fall behind, cut in this order:** claim match (LLM), the MOMENT challenger, the honey model (keep turmeric), the FedProx variant (keep FedAvg).

---

## 5. Rules we follow while building

- No backend, database or AI code before 11 December, 12:00 PM, and no pre-written code is uploaded afterwards.
- Commits on at least 8 of the 10 days; every member who writes code commits from their own account.
- The repository stays public, under the MIT licence.
- `README.md` lists every AI tool, outside API and open-source library used (rule 7.2), including Claude for coding help and Claude Haiku for claim reading.
- We never claim lead chromate or formalin detection: no public data exists for either.
