# SEG_Semantic_RealTime_STDC

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-STEP (19 classes), 96 x 320 |
| Verdict | **pass** - converged, mIoU above chance |
| Metric | val mIoU = **0.275** (reference: chance / trivial baseline = 0.0182) |
| Training loss, first 10 % → last 10 % | 0.97622 → 0.30209 |
| Compute | 0.008 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

96x320, 5027 train / 2981 val frames; steps 6000; lite re-implementation

## Method and Workshop deviations

See the docstring at the top of `code/segrt.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/segrt.py --model stdc
python - <<'EOF'
import json; print(json.load(open("runs/seg_stdc/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
