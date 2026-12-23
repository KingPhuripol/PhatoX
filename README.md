<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="PhatoX" height="64">
</picture>
<br>
<img src="assets/hema.png" alt="Hema, a violet octopus" height="120">

### Pathology review from a gross photo to a verdict the operating room can see

*Hema points. The pathologist decides.*

![Research use only](https://img.shields.io/badge/research%20use%20only-not%20a%20diagnostic%20device-7c3aed)
![React 19](https://img.shields.io/badge/React-19-20232a?logo=react)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-iPhone%20%2B%20iPad-F05138?logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

SmartMed lab, KMUTT

<img src="assets/web-review.jpg" alt="PhatoX review workstation with the Send verdict to OR panel" width="860">

</div>

> [!IMPORTANT]
> **Real:** the workflow from gross photo to verdict, the quality gate, region ranking, the pathologist's decisions, the operating room (OR) board and the audit log.
>
> **How regions are ranked:** on the slide-free images in this demo, regions are ordered by measured nuclear stain density, not by an AI model. The CONCH model scores tissue only on images like the H&E slides it was checked on.
>
> **Demo:** the instrument feed is simulated with public images. PhatoX has no imager and has not imaged any tissue. No pathologist has labelled any slide. It is not a diagnostic device, and the AI never sends a verdict.

## Contents

[Why it matters](#why-it-matters) · [Workflow](#workflow) · [Who uses what](#who-uses-what) · [Screens](#screens) · [Architecture](#architecture) · [Real vs demo](#real-vs-demo) · [Results](#results) · [Limits](#limits) · [Team](#team) · [Image credits](#image-credits) · [License](#license)

## Why it matters

During an operation, the surgeon waits while tissue is prepared and read. Slide-free imaging skips cutting the tissue, and software can suggest where to look first. PhatoX is the software between the two. It takes an image, ranks regions for review, and shows the pathologist's verdict in the operating room.

## Workflow

| Step | What happens | Status |
|---|---|---|
| Gross photo | The uncut specimen is photographed | Working, with a public demo photo |
| Mark area | The area to image is marked on the photo | Working |
| Instrument image | The imager sends its image to the case | Simulated with public images |
| Pseudo-H&E | The image is recoloured to look like an H&E slide | Working. Not validated against cut sections |
| Analysis | Image quality is checked and regions are ranked, by stain density on slide-free images | Working. Not validated by a pathologist |
| Review | The pathologist accepts, edits or rejects each region | Working, every decision is logged |
| Verdict | Positive, negative or deferred to permanent section | Working. Sent only by the pathologist |
| OR board | The surgeon sees the stage and the verdict | Working. It never shows an AI finding |

## Who uses what

| Role | Device | What they do |
|---|---|---|
| Grossing bench | Web | Takes the photo, marks the area, starts the analysis |
| Pathologist | Web or iPad | Reviews the regions and sends the verdict |
| Surgeon or OR | iPhone | Follows the stage and receives the verdict |

## Screens

Captured from the running demo in October 2026.

| Web | |
|---|---|
| ![Public home](assets/web-home.jpg)<br>Public home | ![Workstation home](assets/web-pilot.jpg)<br>Workstation home |
| ![Grossing](assets/web-grossing.jpg)<br>Grossing: the instrument image arrives | ![Pseudo-H&E](assets/web-pseudohe.jpg)<br>Input and pseudo-H&E side by side |

| iPad | | iPhone | |
|---|---|---|---|
| ![Worklist](assets/ipad-worklist.jpg)<br>Worklist | ![Case review](assets/ipad-case.jpg)<br>Case review | ![OR board](assets/ios-board.jpg)<br>OR board | ![Verdict](assets/ios-verdict.jpg)<br>Verdict received |

## Architecture

```mermaid
flowchart LR
  GROSS["Grossing bench<br/>photo and marked area"] --> WEB["Web workstation"]
  WEB --> API["FastAPI"]
  IPAD["iPad app<br/>pathologist"] --> API
  IPHONE["iPhone app<br/>OR board"] --> API
  INST["Instrument inbox<br/>simulated feed"] --> API
  API --> DB[("Cases, decisions,<br/>audit log")]
  API --> STORE[("Slide store")]
  WORKER["Worker<br/>quality check, region ranking"] <--> DB
  WORKER --> STORE
  WORKER --> MODEL["Pathology model<br/>on the same host"]
```

## Real vs demo

| Item | Real | Demo or simulated |
|---|---|---|
| Grossing, review, verdict, OR board, audit log | Working software | Cases are built from public images |
| Instrument feed | The inbox and how images arrive | The images are public, not from a PhatoX imager |
| Pseudo-H&E | A fixed colour transform | Tested only on input simulated from cut slides |
| Region order on slide-free images | Measured nuclear stain density | Not a model output, and names no tissue |
| Tissue classes | CONCH model weights, run locally | Not calibrated, and hidden on slide-free images |
| Segmentation, mutation prediction, recurrence risk | | Not built |

## Results

All results use public data. None of them is a clinical performance claim.

| Result | Number | Read it with |
|---|---|---|
| Cancer vs no cancer, whole field | AUROC 0.990 (95% CI 0.966 to 1.000) | Choledoch set, 38 cases, one centre, microscope images |
| Trained tumour score, held-out cases | mean AUROC 0.968, against 0.892 without training | 29 cases, camera crops and not whole slides. Off by default |
| Review queue, first pick lands on tumour | 51%, against 34% by chance | It orders the review and is not accurate |
| Whole slides read without error | 18 of 18 tried | Public TCGA-CHOL slides, 39 exist |
| Time per slide with the model | median 39 s | One laptop |
| Pseudo-H&E on simulated input | tumour AUROC falls from 0.948 to 0.937 | Simulated from cut H&E, not real slide-free images |

### On another organ

The tumour scores were built for bile duct cancer. We also ran them, unchanged, on 20 public lymph-node slides with and without breast cancer (CAMELYON16, 16 tumour and 4 normal).

| Score | Tile AUROC (95% CI) | Top tile lands on tumour, 13 slides | Slide AUROC (95% CI) |
|---|---|---|---|
| CONCH without training | 0.977 (0.949 to 0.996) | 77% | 0.92 (0.78 to 1.00) |
| Our trained score | 0.915 (0.806 to 0.993) | 69% | 0.73 (0.50 to 0.95) |

Chance for the top tile is 26%. By the rule set before the test, the trained score transfers to this organ, but it does worse than the untrained model, so it stays off. A first look at 8 of these slides was inconclusive, so this is a second look, on one centre's slides.

## Limits

- No pathologist has labelled any slide, so accuracy against a pathologist is not measured.
- There is no slide-free imager on the team.
- Pseudo-H&E has not been validated against cut sections.
- The quality check misses blur that comes from the scanner.
- The pathology model, CONCH, is licensed for non-commercial research only.

## Team

A team project at the SmartMed lab, King Mongkut's University of Technology Thonburi (KMUTT).

Hema, the mascot, is a violet octopus named after hematoxylin, the purple stain in H&E.

## Image credits

- Slide-free images: DeepDOF-SE data, Jin et al., *Nat Commun* 15, 2935 (2024), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resized, cropped and recoloured.
- Gross photo: "Villous Adenoma" by Ed Uthman, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Villous_Adenoma_(362868478).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0). Resized.

## License

All rights reserved. This page is a showcase: the source code is not public. Image credits above keep their own licenses.
