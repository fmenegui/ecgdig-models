# ecgdig | Optional models for ECG image digitization

The [ecgdig ECG digitizer](https://github.com/fmenegui/ecg-classic) runs without trained weights
in classical mode. This repository hosts the ONNX files used by its hybrid reader.
See the [installation instructions](https://github.com/fmenegui/ecg-classic#hybrid-reader)
or [try the hybrid reader in your browser](https://fmenegui.com/ecg-classic/).

## Recommended pair

| Release | Files for inference | Role |
|---|---|---|
| [row-step1](https://github.com/fmenegui/ecgdig-models/releases/tag/row-step1) | `row.onnx` and `row.json` in the same directory | Trace height within a row. The JSON file specifies the horizontal scale. |
| [page-v3](https://github.com/fmenegui/ecgdig-models/releases/tag/page-v3) | `page_best.onnx` | Row positions, column boundaries and lead labels |

After installing ecgdig with the `hybrid` extra, run this command in the directory with the three files.

```bash
ecgdig ecg.jpg -o out --row-model row.onnx --page-model page_best.onnx
```

[All releases](https://github.com/fmenegui/ecgdig-models/releases) include earlier page models
(`page-v1` and `page-v2`) and optional photo rectification models (`dewarp-v1` and `dewarp-v2`).
Use the `page_model`, `row_model` and `dewarp_model` arguments of `ecgdig.Config` for the corresponding files.

## Training data

The page and dewarping models used renders of PTB-XL recordings. The row model also used
ECG-Image-Kit strips and real strips from the training set of the Kaggle PhysioNet ECG image
digitization competition. See the [row release notes](https://github.com/fmenegui/ecgdig-models/releases/tag/row-step1)
for the training mixture and attribution. PM-ECG-ID and LITFL images were excluded from training.

For research use. Check the recovered signals against the original page.
