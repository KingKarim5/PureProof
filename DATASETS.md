# Datasets

Every dataset below holds real measurements made by research labs, with the adulteration level recorded when the samples were prepared. Team Tesseract does not fabricate or synthesize any training dataset.

Verified on 5 December 2026. Re-check each page and licence on 11 December before training begins.

## Core datasets used in the 10-day build

| Dataset | Source & DOI | What it holds | Licence | Used for |
|---|---|---|---|---|
| **Turmeric adulteration, multimodal (v2)** | [Mendeley Data](https://data.mendeley.com/datasets/cb5kbt7bgv/2) · `10.17632/cb5kbt7bgv.2` (Guru Prasad M. S., Yeole & Kumar) | 350 lab-prepared samples: pure turmeric (`0%`) and wheat flour spikes at `1, 2, 3, 5, 7, 9%` (50 samples per class); ATR-FTIR spectra, high-res RGB images (+ EfficientNet-B0 features), and HunterLab CIE $L^*a^*b^*$ colour/reflectance | **CC BY 4.0** | Lead demo: adulteration detection + flour % regression; multimodal spectrum+image check; `0%` samples for unknown-fraud one-class training |
| **UK honey SORS dataset** | [Cranfield University / FSA / STFC](https://dspace.lib.cranfield.ac.uk/items/f8600248-2468-4b50-b992-a7618246e2a2) (*Foods*, 2024) | Through-jar Spatial Offset Raman Spectroscopy (SORS) of 17 authentic UK honeys spiked with **rice and sugar-beet syrups** at `10, 20, 30, 50%` (w/w) | **CC BY-ND 4.0** *(train locally only; do NOT commit modified files to this repo)* | Adulteration check; non-invasive scanning through the jar |
| **Quadram Institute food authentication datasets** | [QIBChemometrics GitHub](https://github.com/QIBChemometrics) & [Quadram CSR](https://csr.quadram.ac.uk/example-datasets-for-download/) | 983 MIR spectra of fruit purées (authentic strawberry vs. adulterated; Holland et al., 1998); 120 ATR-FTIR/MIR spectra of minced meats (60 samples measured twice; Al-Jowder et al., 1997); 60 extra virgin olive oils with repeat scans (Tapp et al., 2003); 60 benchtop-NMR coffees | **Creative Commons** (cite original papers) | Unknown-fraud benchmark (DD-SIMCA / MOMENT); real repeat-measurement pairs to calibrate the copy-check and arrival re-scan thresholds |
| **Liquid & solid milk with impurities (NIR)** | [Mendeley Data](https://data.mendeley.com/datasets/3gxjgxkg76/1) · `10.17632/3gxjgxkg76.1` (Modi et al., Charotar Univ., 2024) | ~20,000 spectral rows from a low-cost 8-band sensor (`400–1100 nm`); pure milk and milk with refined sugar, flour, coffee powder, or milk powder (liquid & solid) | **CC BY 4.0** | Federated-learning demo only (split across five simulated labs using Flower with a trainable parametric model) |

## Optional camera-only datasets

| Dataset | Source & DOI | What it holds | Possible use |
|---|---|---|---|
| **Red chilli adulteration images (`DS-WH-1`)** | [Mendeley Data](https://data.mendeley.com/datasets/mszn5hk9nv/1) · `10.17632/mszn5hk9nv.1` (Brar, May 2025) | High-resolution images of *Wonder Hot* red chilli powder mixed with sawdust, wheat bran, rice hulls, and low-grade chilli at `5, 10, 15%` | Optional camera-only check for shops without a spectrometer |
| **Red chilli adulteration images (`DS-KT-1.0`)** | [Mendeley Data](https://data.mendeley.com/datasets/ppy7vg8h7z/2) · `10.17632/ppy7vg8h7z` (Brar) | *Khammam Teja* red chilli powder: 1,339 binary images (DS I) + 5,275 multi-class images across 19 classes (6 adulterants at `5, 10, 15%`) | Same |
| **Multispectral turmeric adulteration images** | [Mendeley Data](https://data.mendeley.com/datasets/b7cwddkcjm) · `10.17632/b7cwddkcjm` | Calibration multispectral images of adulterated turmeric powder | Optional backup imaging check |

*(Check each optional dataset's exact licence on Mendeley before downloading on 11 December.)*

## Rules for honest evaluation

- **Split by sample, never by scan or image.** Where a sample was measured twice or photographed multiple times, every file from that physical sample stays in the same train/test fold.
- **Fit preprocessors inside each fold.** Spectral downsampling/binning, SNV, Savitzky–Golay, and PCA/PLS reduction (required to stay within TabPFN v2's 500-feature limit) are fit strictly on training folds to prevent leakage.
- **Keep instruments separate.** A model is evaluated on the instrument type it was trained on; cross-instrument transfer is reported separately.
- **Keep `CC BY-ND 4.0` files out of Git.** Download the Cranfield honey files via a local fetch script; never commit derivative CSVs to this public repository.
- **Match federated learning to trainable models.** Flower (FedAvg / FedProx) trains a parametric classifier (e.g., PyTorch MLP / 1D-CNN or XGBoost) on the 8-band Milk NIR data; TabPFN v2 serves small-N regimes without FedAvg weight updates.
- **Credit every dataset** in the pitch deck, this file, `README.md`, and the app's About page.

## Day-1 checks (11 December, after 12:00 PM)

- **Milk NIR:** inspect CSV schema and label granularity; keep strictly for the federated-learning demo if percentage concentrations are unspecified.
- **Turmeric v2:** verify ATR-FTIR wavenumber range and confirm ≤500-feature reduction pipeline for TabPFN v2.
- **UK Honey SORS:** confirm label-to-spectrum alignment and verify `rice` and `sugar-beet` syrup classes.
- **Quadram:** pull active files from `github.com/QIBChemometrics` and confirm repeat-pair sample IDs.

## Explicitly not covered by public data

- **Lead chromate in turmeric** and **formalin / water / neutralisers in milk:** no open-access public spectral dataset is available. These are on the post-hackathon roadmap with a partner lab and are never claimed in the Demo Day build.
