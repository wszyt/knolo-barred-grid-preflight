# ClueFold
**A local proof pack for barred or blocked crossword clue sheets.** An editor adds one divider. There are still six entries and six clues, but *4 Across now starts in a different square*. ClueFold shows the exact mismatch and withholds a stale player export. English, synthetic examples; no external dictionary, account or model needed.

**Start with [the illustrated proofsheet](proofsheet.html)** (open directly; no script or external assets), compare [the old job](fixtures/hidden-divider.json) with [the repaired sheet](fixtures/repaired-sheet.json), or read [the corrected plain-text player copy](player-example.txt).

## Run the useful part — no dependencies
With Node 20 or later:

```sh
node bin/cluefold.mjs check fixtures/hidden-divider.json
# Intentionally exits 1: same count (6/6), wrong anchor, length and answer at 4A.
node bin/cluefold.mjs grid fixtures/hidden-divider.json
# Editorial slot inventory, including answers — do not send this to players.
node bin/cluefold.mjs text fixtures/repaired-sheet.json
node --test test/proof.test.mjs
```

For your own job, copy one fixture. `grid` is an array of rectangular rows (A–Z or #); `bars` contains only interior dividers between open neighbors, e.g. `{"row":2,"col":1,"after":"right"}`. `minLength` is the editor's declared minimum slot size. `clues` records a number, "across"/"down", start row and column, letter length, wording and an optional uppercase editorial answer. All coordinates are one-based. Input caps: 64 × 64 and 2 MiB. The tool does not upload jobs. See [the contract](notes/numbering-contract.md) and [scope limits](notes/scope-boundary.md).

`check` returns JSON. `text` prints ACROSS/DOWN, ordinal labels, clue wording and enumerations, but no separate answer key. Exit **0**: records match; **1**: hold (player stdout stays empty); **2**: malformed input. A clue author can still reveal an answer in their own wording. No eligible slots + no clues is a structural match, not a publishable puzzle. A structurally matched clue can be deliberately nonsense: see [the semantic counterexample](fixtures/unchecked-wording.json).

## Use the verified knowledge image
`pack/cluefold.v5` contains 10 original case cards and four rules, not executable code. Ask the pinned image what to check; run the calculator separately for unfamiliar diagrams.

- **SHA-256:** `5a361a928ec0e567076b819832f5909175014214fc2492db6fbd34456e295e53`
- **stateRoot:** `sha256-ebc7c59c25f1f6bca4cf2363457aa72fe169bd405c1b96f32f6cf4e06f025ad6`
- **Canonical receipt:** [bundle](evidence/hidden-divider/hidden-divider.receipt.json) · [official verify output](evidence/hidden-divider/verify.json) · [official cite output](evidence/hidden-divider/cite.json)
- [All 14 queries, hits, receipt IDs and expected evidence](evidence/index.json) · [MCP mount/verify](evidence/mcp-mount.json) · [expected refusals](evidence/negative-checks.json).

Install the locked **public** tools once; afterward the review uses local files and stdio only. No publish, token, registry lookup, private scope, external LLM, or hosted index is part of the review.

```sh
npm ci --ignore-scripts --no-audit --no-fund
node node_modules/@knolo/cli/bin/knolo.mjs verify pack/cluefold.v5
node node_modules/@knolo/cli/bin/knolo.mjs receipt verify evidence/hidden-divider/hidden-divider.receipt.json --pack pack/cluefold.v5
node node_modules/@knolo/cli/bin/knolo.mjs receipt cite evidence/hidden-divider/hidden-divider.receipt.json --pack pack/cluefold.v5
node scripts/review.mjs              # fresh builds, real MCP, all queries + negative checks
# Or just domain tests, source consistency, and verify/cite every saved bundle:
node scripts/review.mjs --quick
```

**Build a new image/receipt set** (use *new* output directories):
```sh
node scripts/build.mjs rebuilt-pack
node scripts/receipts.mjs rebuilt-pack new-evidence
```
The receiver is a new temporary directory with no publisher audit or mount config. The script also starts the official MCP binary over stdio, pins the byte digest with `knolo mount add`, runs `knolo_search/get/status/verify`, then uses CLI `receipt export --redact`, `verify`, and `cite`. The policy allows an anonymous local `box:reader` to query/read chunks only. Fresh export records may receive different IDs; the shipped image's byte digest and state root rebuild identically. The CLI verifies evidence, **not the correctness of a clue, a puzzle, this publication or a real-world event.**

## Review and provenance
[Validation record](qa/VALIDATION.md) · [Data/source inventory](PROVENANCE.md) · [Official Lane 3 rules](https://github.com/HiveForensics-AI/knolo-core/issues/294) · [Official receipt guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md). Repository dependencies are locked, not vendored. The project contributions are provided under the Apache License, Version 2.0; see [LICENSE](LICENSE). AI production and source provenance are disclosed above and in PROVENANCE.md.
