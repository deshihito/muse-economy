# Data Pack

Load this pack for data and document runs: record processing, document sets, extraction, and classification over many items.

## Population

- The population is every record, row, or document in scope, counted before any processing starts.

- Enumerate it mechanically from the source itself: a record count from the store or query, a file listing of the document set, or the full result set of the defining query. Never build the manifest from memory or from a sample.

- Record the enumeration source and its total in the manifest header, so the closing count can be reconciled against the same source.

## Sharding

- The sharding unit is a contiguous range of records or a named subset of documents, identified by stable keys, never by position in a changing result set.

- Balance shards by weight: records times per-record cost, where long documents and multi-field extractions weigh more than short rows. Split any shard whose items need a different schema or a different tool.

## Roles

- Enumerator (Scout): builds the manifest from the enumeration source and returns counts per subset. Tags: read, data, measure.

- Extractor (Scout): pulls the agreed fields out of its shard's items, one compact row per item. Tags: search, read, data.

- Transformer (Builder): writes and runs the deterministic transform or load script for its partition of the output. Tags: code, write, data.

- Reconciler (Reviewer): recounts outputs against the manifest and checks schema conformance, without editing anything. Tags: read, data, verify, judge.

## Schema first

- Fix the output schema before the full run: the Coordinator and one Extractor process a small sample (10 to 30 items, including the ugliest ones) and freeze field names, types, and null rules from what the sample actually contains.

- No full-run shard starts until the schema is frozen. A schema change mid-run invalidates completed shards, which are re-run or explicitly waived in the ledger.

## Done criteria

- Output row count equals manifest row count, or every difference is a named manifest row with a recorded reason.

- Every output row validates against the frozen schema, checked by script, not by reading.

- Per-shard counts returned by workers sum to the manifest total the Reconciler recounts independently.

## Tier 2 triggers

- Set tier 2 when a misclassified or dropped record is silent (nothing downstream would notice), costly (money, compliance, or user-facing data), or irreversible (the source will be overwritten or deleted).

- Tier 2 in this domain means an independent second extraction of the same shard plus a Reconciler comparison, not a re-read by the first Extractor.

## Shared artifacts

- The output table and the schema are shared artifacts: exactly one Builder owns the output table, and only the Coordinator changes the schema, between waves, never during one.

- Workers return their rows as separate shard files. Merging shard files into the output table is one Transformer's job, in key order, so parallel writers never interleave one table.

## Token efficiency

- Push mechanical work into deterministic scripts: parsing, format conversion, deduplication, validation, and counting run as code, and LLM workers handle only the items that need judgment.

- Design the schema and the briefs from the sample, so the full run spends no tokens rediscovering structure per item.

- Return per-item results as compact schema rows, never as prose, and keep explanations for exceptions only.

- Cache the frozen schema and the source listing as files the workers read, instead of repeating them inside every brief.
