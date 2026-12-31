# VLM_Document_GOTOCR2

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `semantics.visual_language_understanding` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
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
| Data | synthetic word images (100, 6 letters) |
| Verdict | **pass** - stable, accuracy above chance |
| Metric | word read accuracy (100 synthetic 6-letter word images) = **0.99** (reference: chance / trivial baseline = 0.05) |
| Compute | 0.011 GPU-h on one RTX 4090, seed 777 |


## Notes

GOT-OCR 2.0 (Wei et al. 2024); weights stepfun-ai/GOT-OCR-2.0-hf; examples ['xp i j cp', 'kzhehi', 'i ok n mt']; pass threshold 0.05 (chance about 0); seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlminfer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlminfer.py --model got_ocr2
python - <<'EOF'
import json; print(json.load(open("runs/vlm_got_ocr2/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
