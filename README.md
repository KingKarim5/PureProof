# PureProof

**PureProof checks food in 30 seconds, and lets the next buyer check the check.**

Aethermind 2026, Round 1 · Track 2.3: Daily Goods (FMCG) and Retail · SDG target 2.1

| | |
|---|---|
| Live mockup | [kingkarim5.github.io/PureProof](https://kingkarim5.github.io/PureProof/) |
| Pitch deck (PDF) | [docs/PureProof_Round1.pdf](docs/PureProof_Round1.pdf) |
| Video pitch | [youtube.com/watch?v=NyPHg0ilTrE](https://www.youtube.com/watch?v=NyPHg0ilTrE) |

> **Round 1 rules.** This repository contains only the static frontend mockup and documentation. No backend, database or AI code will be added before 11 December 2026, 12:00 PM, as the Aethermind 2026 rulebook requires.

## The problem

In FY2024–25, 571 of the 1,713 food samples tested by the Bangladesh Food Safety Authority (33.3%) were adulterated, contaminated or substandard, up from 8.5% two years earlier. Most lots of spice, honey and milk are sold untested, because a lab check costs Tk 1,000–10,000 per test and takes 1–2 weeks. Fast tests have lost trust too: the Z-300 formalin meter used by mobile courts was found unfit by BCSIR in 2014.

Fast tests aren't trusted, and trusted tests aren't fast.

## What PureProof does

1. **Scan.** A QA officer scans a sample on the FTIR or NIR instrument the lab already has.
2. **Seal.** The scan file is hashed (SHA-256) and signed (Ed25519) at capture, with device and time.
3. **AI checks.** Four checks run in seconds:
   - *Adulteration:* is the sample pure, and how much filler is in it?
   - *Unknown fraud:* does the scan look unlike every genuine sample, even for a new adulterant?
   - *Real scan:* is this scan new, or a copy of an earlier batch's scan?
   - *Claim match:* does the certificate's claim agree with the scan?
4. **Sign.** A person approves or holds the lot. Every override needs a written reason.
5. **Certify.** A QR certificate travels with the lot. Anyone can check the result, the signer and the scan behind it.
6. **Re-check.** When the product arrives, a supershop or inspector re-scans it. PureProof checks that the arrival scan matches the sealed scan and agrees with the AI result. A swapped or diluted batch fails.

Every certificate shows a **trust level**: *Self-checked* (the seller's own scan), *Re-scan matched* (an independent party re-scanned and it agreed), or *Lab-confirmed* (an accredited lab tested it).

Every scan, lab result and re-scan also builds a **supplier scorecard**, so traders who fail are sampled more and sent to the lab more often.

Flagged lots go to an accredited lab. The lab report stays the legal document; PureProof decides which lots need one.

## Mockup screens

Open `index.html` or the live link. It is an interactive, frontend-only mockup: it runs in your browser and keeps its sample data on your device. Every lot, supplier and AI result in it is illustrative; **Reset the demo** restores the starting data. The Light and Dark buttons at the top right switch the colour theme.

The screens are connected: a scan you make on *New scan* appears in *Lots*, your sign-off issues a certificate, the certificate can be checked on *Verify*, an arrival re-scan changes its trust level, and every outcome updates the supplier scorecards.

| Screen | What you can do |
|---|---|
| Today (`#today`) | The start screen: every lot as a ticket on a board (needs a decision, with the lab, certified, stopped), what just happened, and suppliers to watch |
| Lots (`#lots`) | See which lots need a decision; filter by status |
| New scan (`#new`) | Pick a demo sample (pure, 2–9% flour, unknown additive, honey with syrup, or a re-saved copy of an old scan); it is fingerprinted and the four checks appear |
| Lot (`#lot-…`) | Spectrum against the genuine range, the region behind the flag, the four checks, the seal, the lot's passport and history; approve, hold, override with a required reason, request a fresh scan, or attach a lab report |
| Certificate (`#cert-…`) | Certificate with a working QR code that opens the verify page; copy its text |
| Verify (`#verify`) | Check an ID, or paste a certificate's text: Verified, Verified with notes, Not verifiable (edited) or Not found |
| Arrivals (`#arrivals`) | Re-scan a delivery: same batch, swapped batch or diluted batch |
| Suppliers (`#suppliers`) | Scorecards and sampling plans, computed from every lot, lab result and re-scan |
| Labs and models (`#labs`) | Federated learning across five labs (illustrative curves), labels gained from lab reports, instrument health with reference scans |

## Planned system (build window: 11–20 December)

- **Backend:** FastAPI with a versioned model registry; each model file is checked against its SHA-256 hash at start-up.
- **Adulteration check:** spectral preprocessing (SNV, Savitzky–Golay), then TabPFN v2 (version pinned; Prior Labs licence with attribution), with PLS-DA and XGBoost baselines.
- **Unknown-fraud check:** DD-SIMCA trained on genuine samples only; MOMENT embeddings with a one-class model are tested as a challenger and kept only if they beat it.
- **Real-scan check:** exact hash match plus embedding similarity, with the limit set from real repeat measurements.
- **Claim match:** an LLM extracts the claim from the certificate; rules compare it with the AI result.
- **Every result:** a 90% range from conformal prediction, and the spectral bands that drove it (PLS importance scores or SHAP).
- **Re-scan match:** the arrival scan must fall within normal within-batch variation of the sealed scan and agree with its AI result; the limit is set from real repeat and same-batch measurements.
- **Learning from lab results:** lab reports on flagged lots become new labels; a retrained model is released only if it beats the current one on held-out data.
- **Instrument health:** a daily reference scan on each instrument flags drift before it causes false alarms.
- **Federated learning:** Flower (FedAvg and FedProx) training a small neural network on the 8-band milk NIR data, split across five simulated labs.

The full plan, with the model chosen for each dataset and the day-by-day schedule, is in [BUILD_PLAN.md](BUILD_PLAN.md).
- **Seal and verify:** Ed25519 signatures modelled on C2PA; the verify page checks signatures in the browser.

Results will be split by sample, never by scan, so repeat measurements can't inflate the scores.

## Data

All training data is real, public and labelled by the researchers who made the samples. See [DATASETS.md](DATASETS.md) for sources, licences and how each dataset is used.

## Limits we state up front

- The datasets come from research labs; real-world accuracy comes from pilots.
- One model per instrument type.
- Toxins such as lead chromate and formalin are not in any public dataset we found. They are on the roadmap with a partner lab and are not claimed in the demo.

## Licence

MIT. See [LICENSE](LICENSE). The datasets keep their own licences; see [DATASETS.md](DATASETS.md).

## Team

**Team Tesseract**

- MD Nafiul Haque Nafee
- Hasnain Ashraf
- Maliha Rahman Tain
- Khondkar Nahiyan Karim

## AI use, outside APIs and open-source tools

This section follows the rulebook's rule on mentioning AI use. We list every AI tool, outside API and open-source tool used so far, and what it was used for.

### Media made fully by AI (labelled)

| Item | Made with | Label |
|---|---|---|
| Video pitch (YouTube) | Animation code, script and captions written with **Claude** (Anthropic). Voiceover generated by a **Microsoft neural text-to-speech voice** (`en-US-AndrewMultilingualNeural`) through the open-source **edge-tts** tool. Background music synthesised in code (NumPy); no recorded music. | A permanent **"AI-GENERATED"** watermark in the bottom-right corner of every frame, and the same note in the YouTube description |
| Spectrum graphic on the pitch deck cover and in the video | Drawn by code written with Claude; the curves are illustrative, not measured data | Captioned "illustrative" on the slide |

### AI used to help write code

- **Claude (Anthropic)** helped write the Round 1 frontend mockup (`index.html`), the video's animation and rendering scripts, and the pitch deck layout.
- From 11 December, the team will list here any AI assistance used for the backend and AI code.

### AI used to create data

- **No AI-generated or synthetic data is used to train or test any model.** All training data is real, public and labelled by the researchers who made the samples. See [DATASETS.md](DATASETS.md).
- The lots, suppliers, spectra and AI results shown in the mockup are **illustrative demo values**, written with Claude's help. The mockup says so on screen.

### AI used to make audio

- **Microsoft neural text-to-speech** (Azure/Edge voice `en-US-AndrewMultilingualNeural`), called through **edge-tts**, produced the video voiceover.

### AI used for research and writing

- **Claude (Anthropic)** helped with research, the problem statement, the pitch deck text, the video script and this documentation. All sources are cited in the deck and in [DATASETS.md](DATASETS.md), and the team checked the figures against them.

### Outside APIs and services

| Service | Used for |
|---|---|
| Google Fonts | Fonts in the mockup (Bricolage Grotesque, Instrument Sans, IBM Plex Mono) |
| cdnjs | Serves the `qrcode-generator` library to the mockup |
| GitHub Pages | Hosts the live mockup |
| Microsoft Edge text-to-speech service (via edge-tts) | Video voiceover |
| YouTube | Hosts the video pitch |

### Open-source tools and libraries

| Tool | Licence | Used for |
|---|---|---|
| qrcode-generator 1.4.4 | MIT | QR codes on mockup certificates |
| edge-tts | Open source | Calling the text-to-speech voice |
| Playwright with Chromium | Apache 2.0 / BSD | Rendering the video frames and the deck PDF |
| FFmpeg | LGPL / GPL | Encoding the video and audio |
| NumPy | BSD | Synthesising the background music |
| Pillow | Open source | Image processing for the video |
| Fonts: Inter, Archivo, IBM Plex Sans, IBM Plex Mono, DejaVu Sans Mono, Bricolage Grotesque, Instrument Sans | SIL Open Font Licence (DejaVu: free licence) | Mockup, deck and video |

### Planned for the build (11–20 December)

These are not in the repository yet. They will move to the lists above, with versions, when they are added: the **Anthropic API (Claude Haiku 5.5)** for the claim-match check; **TabPFN v2** (Prior Labs licence, with attribution); **scikit-learn**; **XGBoost**; **PyTorch**; **Flower** (federated learning); **MOMENT** (only if it beats DD-SIMCA); **FastAPI**; **SQLite** and **PostgreSQL**; an Ed25519 signing library.
