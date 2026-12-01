# Machine translations

English machine translations of the texts in `segments/`, aligned back to their segments.
They are shown in the DharmaNexus reader under the original text.

```
translations/<model>/<filename>.json
```

One file per text, named like its segment file. It holds a JSON list with one unit per line,
in segment order:

```json
[
{"segs": ["SA_T06_sthtvbh:0", "SA_T06_sthtvbh:1"], "en": "…", "model": "mitra-v4", "translated_at": "2026-11-25T05:19:12Z"},
{"segs": ["SA_T06_sthtvbh:2"], "en": "…", "model": "mitra-v4", "translated_at": "2026-11-25T05:19:12Z"}
]
```

- `segs`: the segments the English covers. Usually one. Several when the alignment could not
  split the translation between them.
- `translated_at`: when the unit was translated (UTC). A text translated again gets a new file
  and new times, so the history shows what changed and when.
  - The first units of the 2026-11 run were written before times were recorded. Their times
    are estimates, to within a few minutes.
- `model`: the model that produced the unit. Its folder holds all its files.

## mitra-v4

- **Model:** the Dharmamitra MT model `v4` (Qwen3.5-9B fine-tune).
- **Serving:** vLLM with fp8 weights and fp8 KV cache, temperature 0.2.
- **Chunking:** texts are translated in windows of 1–3 segments. A window closes at a sentence
  end, and at 400 characters (150 for Chinese).
- **Alignment:** each window's English is split back onto its segments with the
  `mitra-qwen35-2b-embedder-sentence-alignment` model. The search is exact within the window.
- **Quality:** these are unreviewed machine translations. In the D4064 pilot review (MQM), the
  main errors were in Tibetan case-particle parsing.

## gemini-3.8-flash-icl

Replaces `mitra-v4` for the Abhidharma texts (`SA_T07_*`, 16 texts); their `mitra-v4` files are removed.

- **Model:** Gemini 3.8 Flash, no thinking, temperature 0.2, through the Gemini Batch API (2026-11-29).
- **In-context examples:** for each window of 1–3 segments, up to eight reference pairs are retrieved (TF-IDF over
  character n-grams, a quota per source): three Sanskrit sentences with their published Japanese translation
  (the aligned Sanskrit–Japanese Abhidharma data, 23k pairs), one from Pruden's AKBh, two from other human
  English translations, and one each from the post-corrected MITRA-parallel Sanskrit–Tibetan and Sanskrit–Chinese
  alignments. English made by machine from the Japanese is not used.
- **Units:** the model returns one English string per segment, so every unit covers one segment and no
  alignment step is needed. A segment the model leaves empty (it only continues the previous one) has no unit.
- **Output format:** answers whose diacritics came back garbled (a Gemini JSON-mode problem with `\uXXXX`
  escapes, 1–3% of segments) were requested again as numbered plain-text lines.
- **Fallback:** a window the model never answered usably keeps its `mitra-v4` units, marked `"model": "mitra-v4"`
  inside the file.
- **Quality:** MQM review of 50 random segments (Gemini 3.8 Flash as judge), penalty per segment (minor 1,
  major 5, critical 10): 0.48, against 2.06 for `mitra-v4`. On segments that also have English made from the
  published Japanese: 0.32, against 1.26 for `mitra-v4` and 2.34 for the Japanese-based English.

### Texts with Tibetan or Chinese parallels (2026-12-01)

The same model folder also holds 554 texts translated with their Tibetan and Chinese versions in context. These
are the texts where at least half the segments have an aligned Tibetan or Chinese segment in the post-corrected
MITRA-parallel data. Their `mitra-v4` files are removed.

- **Model:** Gemini 3.8 Flash, no thinking, temperature 0.2, through the Gemini Batch API.
- **Context:** each Sanskrit segment is shown with its aligned Tibetan and/or Chinese segment. The model is asked to
  use them for meaning, terminology and syntax, but to translate the Sanskrit as it stands. No retrieved examples.
- **Requests:** three consecutive windows of 1–3 segments (about 7.4 segments) per request. Texts added after the
  `mitra-v4` run were cut into windows with the same rules.
- **Output format:** numbered plain text, one `[n]` block per segment. An answer counts only if it has every number
  from 1 to n once and in order; others were requested again (up to three rounds).
- **Units and fallback:** as above. Six requests never came back usable; their segments keep `mitra-v4` where a
  `mitra-v4` translation exists.

Loaded into the DharmaNexus database by `invoke load-machine-translations --lang=<lang>`
(dharmanexus-postgresql).
