# MM_Geo_CROMA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised (original training) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | example input only |
| Verdict | **pass** - loads, stable output (example input only) |
| Metric | output shape = **None** |
| Compute | 0.006 GPU-h on one RTX 4090, seed 777 |


## Notes

CROMA (Fuller et al. 2023) base, use_croma.py + antofuller/CROMA weights, SAR + optical at 120 px; code https://github.com/antofuller/CROMA; output (2, 768); example input only (no matching data on the server); seed 777

## Method and Workshop deviations

See the docstring at the top of `code/pubinfer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/pubinfer.py --model croma
python - <<'EOF'
import json; print(json.load(open("runs/pub_croma/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
