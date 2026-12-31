# Data and Split Hygiene

Open when building, filtering, deduplicating, or splitting a dataset or
benchmark. The project's rules and the declared unit of generalization govern
which isolation boundaries apply.

## Non-Obvious Split and Leakage Traps

- **Isolate on hidden shared units, not only row IDs:** catch companion items
  with identical canonical targets (such as companion bills), shared
  franchises/series/worlds, multi-item prompt templates, and cross-site
  acquisition cohorts (hospital, scanner, tissue source site, date).
- **Probe non-content metadata baselines:** check whether acquisition date,
  source site, resolution, length, or format counts predict the label near or
  above the model's score; eliminate or document the cohort confounder before
  calling the split clean.
- **Watch transitive cluster collapse in similarity graphs:** pairwise near-dup
  classifiers with low false-positive rates can still chain distinct items into
  giant clusters. Audit cluster size distributions and spot-check large clusters
  before dropping or merging.
- **Verify upstream `"train"` splits:** never trust a Hugging Face `"train"`
  label blindly—check against held-out eval benchmarks for contamination.

## Anti-Shortcut Parity and Source Damage

- **Match non-treatment surface cues:** where typography or formatting is not
  the variable under study, normalize quotes, apostrophes, dashes, ellipses,
  whitespace, HTML entities, line breaks, and dividers identically across arms
  so models learn the task rather than provenance markers.
- **Guard against length and single-source skew:** match lengths or balance
  shorter and longer corruptions evenly in pairwise/counterfactual sets, and use
  multiple generator families or same-source pairs for quality/preference
  judges—pairing raw web human text against one AI family measures source
  recognition rather than quality.
- **Gate on objective source damage, not only builder-balanced features:**
  checks on length or format counts the builder already balanced will not catch
  stray dividers, running headers, broken line breaks, or cross-split
  near-duplicates; report surface and non-linear probes beside same-source
  controls, and audit recurring synthetic names or template markers before
  training.
