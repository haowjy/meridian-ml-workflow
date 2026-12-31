# Image, Vision, Diffusion, and Multimodal Experiment Design

Open when designing vision datasets, image/video generation, diffusion/flow
training, segmentation, medical imaging, or VLM evaluations. Match each check
to the modality and task (for example, apply generation panels to generation,
and mask/boundary checks to segmentation).

## Pre-Training Dataset Forensics

Run a dataset forensic pass (full scan when feasible, or stratified scan on
massive corpora) before training and save its summary beside the split manifest:

- Check decode integrity, EXIF orientation (apply `exif_transpose` before
  resizing when orientation matters), channel count (`!= 3` / RGBA / grayscale),
  color space (RGB vs BGR), bit depth, and black/constant/low-entropy frames.
- Log resolution, aspect-ratio, and letterboxing distributions; check for
  unintended resolution-bucketing skew across classes or prompts.
- Run perceptual or embedding deduplication (e.g., SSCD `τ ≈ 0.95`) across
  splits and audit large clusters to prevent transitive collapse.
- In medical, microscopy, and multi-site vision datasets, split on the unit of
  generalization (patient, case, slide, and site/scanner for cross-site claims)
  and check whether acquisition date, scanner, or site metadata predicts the
  label.

## Preprocessing, Seed, and Inference Parity

- **Resize and codec parity:** match resizing filters (`antialias=True` /
  `clean-fid` conventions) and image format/compression across arms. Aliased
  resizing or JPEG quality mismatches can shift FID by 6+ points.
- **Reseed CPU generators per call:** `torch.Generator` mutates in place; pass
  a freshly seeded CPU generator per prompt/arm when building seed-locked A/B
  grids across checkpoints.
- **Match inference knobs or predeclare sweeps:** keep scheduler, step count,
  VAE, precision/dtype, and negative prompts matched across arms. In
  diffusion/flow scaling or data studies where the protocol permits tuning,
  predeclare a CFG sweep across arms because optimal CFG shifts with compute
  and data scale.
- **Diffusion/flow diagnostics:** bin training loss by timestep/noise level
  (raw batch loss is dominated by timestep sampling noise), lock validation
  prompt sets before caching text-encoder embeddings, and verify final weights
  actually saved (so stop hooks do not omit final checkpoints).
- **Verify graph/pipeline integrity:** watch `torch.compile` graph breaks under
  variable aspect-ratio bucketing, verify frozen-VAE latent scaling factors,
  and patch workflow graphs (e.g., ComfyUI JSON) at exact keys rather than
  regenerating them and stripping distilled paths or sigmas.

## Multi-Metric Panels and Visual Review Artifacts

No single scalar metric guards image or multimodal models against Goodharting
(for example, optimizing PickScore/HPS can degrade CLIP fidelity or raise
memorization; FID suffers from sample-size, Inception-feature, and normality
bias; short-run scores often fail to transfer to full training).

- **For image/video generation:** pair a decomposed panel—distribution fidelity
  (e.g., `CMMD` or `FD-DINOv2` alongside `clean-fid`), fine-grained prompt/atom
  alignment, artifact/anatomy checks, and train-set nearest-neighbor similarity
  for memorization. When short-run proxies guide selection in a training study,
  confirm winners on multi-seed full training.
- **For segmentation and spatial tasks:** track per-slice and worst-case
  IoU/Dice/boundary error alongside means, not mean-only summaries.
- **Emit human-readable visual artifacts alongside JSON metrics:** fixed-seed
  paired contact sheets (baseline vs candidate side by side with exact
  seed/prompt captions), pixel/mask error heatmaps, and worst-case failure
  grids; also keep unlabeled per-item files with item IDs so blind human spot
  checks do not leak arm names.
- **Design VLM judges to prove image reliance:** require observation-before-score
  anchoring, include an image-ablated (text-only) control, swap presentation
  order, and use cross-family judges to counter self-preference bias.
