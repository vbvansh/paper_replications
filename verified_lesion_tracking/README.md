# Verified lesion tracking

Replication of *Exploiting Longitudinal Context in Clinician-Verified Interactive Lesion Tracking* (Kirchhoff, Rokuss et al., MICCAI 2026).
[Paper](https://arxiv.org/abs/2605.23118) · [Official code](https://github.com/MIC-DKFZ/LongiSeg) · [Released model](https://huggingface.co/ykirchhoff/LongiTrack)

**Status:** paper and released code reviewed ([paper_review.md](paper_review.md)). No experiments run yet.

## The idea

A tumour is marked with one point on an earlier CT scan. Registration carries that point to the follow-up scan, a clinician accepts or corrects it, and the model outlines the tumour in the follow-up scan using both scans.

## Questions

1. Do the published PanTrack numbers reproduce with the released model?
2. Does the earlier scan really help, compared with an equally trained model that sees only the follow-up scan?
3. Is synthetic pretraining still needed when much more real follow-up data is available?

## Planned experiments

| Experiment | Data | Compared with |
|---|---|---|
| Run the released v1.0 model, automatic and verified prompts | PanTrack | Table 2: Dice 58.2 and 60.0 |
| Link the same tumour between scan dates and check a sample by eye | CancerVerse | n/a |
| Run the released v1.0 model without retraining | CancerVerse test split | PanTrack result |
| Train single-scan, concatenation and difference-weighting models | CancerVerse | Table 1 trends |

The v1.1 model is not used on PanTrack, because PanTrack is part of its training data.

## Data

| Dataset | Content | Licence |
|---|---|---|
| [PanTrack](https://huggingface.co/datasets/mrokuss/PanTrack) | 45 patients, 161 CT scans, tumours linked over time | CC BY-NC 4.0 |
| [CancerVerse](https://huggingface.co/datasets/BodyMaps/CancerVerse) (liver part) | 3204 patients, 8201 CT scans, tumours **not** linked over time | CC BY-NC-ND 4.0 |
| [Longitudinal-CT](https://doi.org/10.57754/FDAT.qwsry-7t837) (autoPET IV) | 300 melanoma patients, two dates each | CC BY-NC 4.0 |
