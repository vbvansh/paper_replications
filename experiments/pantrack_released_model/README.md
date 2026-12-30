# Released model on PanTrack

**Status:** preparing. No results yet.

## Question

Do the published PanTrack numbers of [verified lesion tracking](../../code/verified_lesion_tracking/) reproduce with the model the authors released?

## Setup

| | |
|---|---|
| Model | LongiTrack v1.0, trained by the authors on autoPET IV. No training by us |
| Data | [PanTrack](https://huggingface.co/datasets/mrokuss/PanTrack): 45 patients, 161 CT scans, 116 pairs of consecutive scans |
| Automatic mode | The follow-up point comes from registration, as supplied with PanTrack |
| Verified mode | The follow-up point is the centre of the true tumour, as supplied with PanTrack |
| Code | Official LongiSeg code, fixed version |

Version 1.1 of the model is not used, because PanTrack is part of its training data.

## Published numbers to compare with

| Mode | Dice | NSD | Detection rate |
|---|---|---|---|
| Automatic | 58.2 ± 3.0 | 48.6 ± 3.0 | 93.7 ± 3.0 |
| Verified | 60.0 ± 2.8 | 49.7 ± 2.9 | 94.7 ± 2.7 |

The paper does not give the NSD tolerance or define a detected lesion, so Dice is the main comparison. Our definitions for the other two will be stated with the results.

## Things to watch

- Tumours without a prediction must be counted. The official evaluation skips them.
- Tumours that disappear in the follow-up scan have no outline to compare with. How they are scored will be reported separately.

## Results

To be added.

## Conclusion

To be added.
