# Data and Split Hygiene

Open when building, filtering, deduplicating, or splitting a dataset or
benchmark. The project's rules and the declared unit of generalization govern
which isolation boundaries apply.

## Split Isolation by Unit of Generalization

Isolate train, validation, and test along every shared unit that the scientific
claim generalizes across (not only row or example ID):

- **Text / fiction / dialogue:** story, author, book, series/franchise, shared
  cast/world, and multi-item prompt template.
- **Speech / audio:** speaker, recording session, and studio/corpus.
- **Vision / medical / scientific:** patient, case, whole-slide image, and—when
  the claim is cross-site or cross-scanner—tissue source site (TSS), hospital,
  scanner, and acquisition batch/date.
- **Code / web:** repository, fork family, and template generator.

Test non-content metadata baselines (acquisition date, source site, length,
format counts): if metadata predicts the label near or above the model's score,
document or eliminate the cohort confounder before treating the split as clean.

## Deduplication and Contamination

- Run exact and near-duplicate checks across splits (e.g., 8-gram / 20-word
  shingles for text; SSCD or perceptual similarity for images) and enforce zero
  cross-split near-duplicates.
- Watch transitive cluster collapse in similarity graphs: pairwise classifiers
  with low false-positive rates can still chain distinct items into giant
  clusters. Audit cluster size distributions and spot-check large clusters
  before dropping or merging.
- Never trust a Hugging Face `"train"` split label blindly—check against your
  held-out evaluation benchmarks for upstream contamination.

## Anti-Shortcut Parity and Source Damage

- **Match non-treatment surface cues:** where typography or formatting is not
  the variable under study, normalize quotes, apostrophes, dashes, ellipses,
  whitespace, HTML entities, line breaks, and dividers identically across
  sides/classes so models learn the task rather than provenance markers.
- **Guard against length shortcuts:** in pairwise and counterfactual datasets
  where length should not decide the label, match lengths or balance shorter
  and longer corruptions evenly.
- **Avoid single-source negative skew:** when training quality or preference
  judges, use multiple generator families or same-source pairs; pairing raw web
  human text against one AI family measures source recognition rather than
  quality.
- **Gate on objective source damage, not only builder-balanced features:**
  checks on length or format counts that the builder already balanced will not
  catch source damage; gate on stray dividers, running headers, broken line
  breaks, wrong format, and cross-split near-duplicates, and report surface and
  non-linear probes beside same-source controls.
- **Scrub target leakage and stock shortcuts:** never include target answers or
  reference passages inside generation prompts, and audit recurring synthetic
  names or template markers before training.
