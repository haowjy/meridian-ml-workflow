# Image, Vision, Diffusion, and Multimodal Audit Traps

Open when auditing vision datasets, image/video generation, diffusion/flow
training, segmentation, medical imaging, or VLM evaluations. Match each check
to the modality and declared claim.

## Never Audit by Eye Alone

Visual inspection alone misses subtle boundary/distribution defects and accepts
most flawed revisions. Always combine **programmatic measurements over the raw
arrays/images/masks** (with explicit size/tolerance thresholds) with paired
visual inspection.

## Concrete Failure Shapes to Probe

- **Proxy Goodharting and component trade-offs (generation):** decompose
  composite or reward scores across fidelity (`CMMD`/`FD-DINOv2`/`clean-fid`),
  alignment, artifacts, and train-set nearest-neighbor similarity. Flag runs
  where one reward (e.g., PickScore/HPS/Aesthetic) jumped while style fidelity
  dropped or training-image memorization rose, or where short-run gains were
  not confirmed on full multi-seed training.
- **Resize, codec, and channel mismatches:** verify image dimensions,
  anti-aliasing (`clean-fid` / `antialias=True`), JPEG/PNG encoding parity,
  EXIF orientation, RGB vs BGR channel order, and normalization ranges on the
  actual post-preprocessing tensors/images fed to the evaluator—not only the
  config.
- **Seed, CFG, VAE, and inference-knob drift:** check that paired comparison
  grids used identically reseeded CPU generators per prompt and matched
  scheduler, step count, VAE, and dtype (or document an explicit CFG sweep when
  scale/data changed).
- **Unit-of-generalization and cohort leakage:** verify zero overlap across
  splits on the unit the claim generalizes across (patient, case, slide; plus
  site/TSS for cross-site claims) and perceptual near-duplicates (SSCD). Run a
  quick metadata-only probe (acquisition date, resolution, file size, aspect
  ratio, source site) to confirm non-visual confounders do not explain the
  headline score.
- **VLM-as-a-judge blind spots:** check whether a VLM judge actually used the
  image (image-ablated text-only control), check order-swap consistency and
  self/family-preference bias, and reject ungrounded single-pass VLM scores on
  fine-grained generation or spatial measurements.
- **Segmentation / spatial measurement traps:** compute quantitative error maps
  against ground truth (IoU/Dice/boundary error by slice and worst-case
  failures, not mean-only) and inspect worst-performing samples alongside
  medians.
- **Timestep-noise and silent-pipeline illusions:** do not accept raw unbinned
  diffusion training loss as proof of improvement, and verify final weights
  were actually saved (e.g., stop hooks did not omit final checkpoints) and
  text-encoder caches did not silently ignore new validation prompts.
