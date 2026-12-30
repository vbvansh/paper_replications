# Paper review

*Exploiting Longitudinal Context in Clinician-Verified Interactive Lesion Tracking*, [arXiv:2605.23118v1](https://arxiv.org/abs/2605.23118). Based on the paper and the released code (LongiSeg, December 2026).

## Summary

| Part | What the authors do |
|---|---|
| Input | Earlier scan + point, follow-up scan + point. Each point is a small Gaussian blob in an extra channel |
| Follow-up point | *Automatic*: carried over by uniGradICON registration. *Verified*: centre of the true tumour, standing in for a clinician |
| Network | Residual encoder U-Net; the same encoder processes both scans |
| Combining scans | Difference Weighting: `x_t * InstNorm(x_t - x_0) + x_t` at every skip connection |
| Pretraining | 2,606 CT pairs with synthetic follow-ups |
| Training | autoPET IV, Dice + cross-entropy, SGD, 1000 epochs |
| Test | One third of autoPET IV, and PanTrack (never used in training) |

## Main results (Dice)

| | autoPET IV | PanTrack |
|---|---|---|
| Proposed, automatic | 60.7 ± 2.6 | 58.2 ± 3.0 |
| Proposed, verified | 73.7 ± 1.5 | 60.0 ± 2.8 |
| Best other method, automatic | 56.6 ± 2.4 | 51.7 ± 3.4 |
| Best other method, verified | 68.7 ± 1.6 | 53.4 ± 2.7 |

## Strengths

- A practical clinical setup: checking one point is quick, and it prevents following the wrong tumour.
- A real external test on a different cancer and hospital.
- Code, model and PanTrack are public.

## Points to question

1. **The gain from the earlier scan is small and only shown on validation data.** With the same pretraining, the single-scan model reaches 56.9 Dice and the final model 58.5, a gain of 1.6. Table 1 gives no uncertainty, and the single-scan model is missing from the test results in Table 2. The lead over other methods therefore does not isolate the value of the earlier scan, although the paper says it does.
2. **The "up to 4.5 Dice from pretraining" figure mixes two changes.** It compares concatenation without pretraining (54.0) with difference weighting plus pretraining (58.5). Pretraining alone adds 2.5 for concatenation and 1.1 for the single-scan model. Difference weighting without pretraining is not reported.
3. **Verified prompts are ideal.** They are the exact centre of the true tumour. Real clicks would be less precise.
4. **The autoPET comparison favours the proposed model.** It was trained on that dataset and the other verified methods were not. The authors say this themselves; PanTrack is the fairer test.
5. **On PanTrack, detection is not better in verified mode:** 94.7 against 95.5 for the ULS model.

## Details that affect a replication

| Finding | Consequence |
|---|---|
| The paper gives no NSD tolerance and no definition of a detected lesion. The released tracking evaluation reports neither metric | Dice can be compared directly; NSD and detection rate need our own stated definitions |
| The released evaluation skips lesions without a prediction file | Count missing predictions and report them |
| The released v1.0 settings list all 670 autoPET scans, and the paper's test patients are not listed | The autoPET test row cannot be safely reproduced with the released model |
| Only finished models are released, not the pretrained-only one | Reproducing pretraining needs the [synthetic dataset](https://github.com/MIC-DKFZ/LesionLocator#%EF%B8%8F-lesion-dataset-with-synthetic-follow-ups) (2,606 pairs, 709 GB). Single files can be read from the archive, so a subset is possible |
| The baseline tumour mask is passed to the network but dropped before the first layer | The released code matches the paper: image and point only |
| Training points are weighted by squared distance to the tumour *edge* in the code, and by inverse squared distance to the *centre* in the paper | Follow the code, note the difference |

## Using CancerVerse

CancerVerse is not used in the paper, so there are no published numbers to compare with. It is an extension that can test the paper's claims on far more real follow-up data.

| | autoPET IV (paper) | CancerVerse, liver part |
|---|---|---|
| Patients with tumours on two or more dates | 285 patients in total | 1,217 |
| Consecutive scan pairs with tumours on both dates | not stated | 2,893 (2,031 with the same contrast phase) |
| Same tumour linked between dates | yes | **no** |
| Body area | whole body | liver plus 20 mm |

Risks to handle:

- **Tumour links must be created.** If the same registration method creates both the links and the automatic prompts, automatic tracking will look better than it is. Verified prompts are the safer main result, and a sample of links needs checking by eye.
- **The prepared scans differ from the released model's training data.** Intensities are clipped to -200...200 HU (the model expects about -1024...450) and cropped around the liver. Weak results without retraining may come from this, not from the method.
- **Many tumours are small.** 40% are under 10 mm, while the model works on 3 mm slices.
- **A tumour missing from a follow-up outline may not have disappeared.** Very small and treated tumours can be missing from the outlines.
