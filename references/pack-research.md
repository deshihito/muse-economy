# Research Pack

## Population and enumeration

- The population has two levels: the sub-questions the main question decomposes into, and the source set gathered for each sub-question.

- Enumerate sub-questions from the Coordinator's decomposition of the request, written into the manifest before any searching starts.

- Enumerate sources from search result listings, indexes and catalogues, bibliographies, and citation trails, and record one manifest row per sub-question and source pair.

## Sharding

- The sharding unit is one sub-question with its source set, so every shard ends with an answerable question and the sources that answer it.

- Split a shard by source cluster when its source set grows past roughly eight sources, and balance shards by expected reading weight, counting a long primary document as heavier than several short pages.

## Specialized roles

- SourceScout (Scout): finds and enumerates sources for its sub-questions and returns a relevance verdict per source. Tags: search, read.

- DeepReader (Scout): reads the sources that passed relevance in full and extracts findings with citations. Tags: read, data.

- Drafter (Builder): writes one assigned section of the synthesis draft, from verified findings only. Tags: read, write.

- FactChecker (Reviewer): checks load-bearing claims against the sources cited for them and returns only the claims that fail. Tags: search, read, verify.

## Sources

- Prefer primary sources: official documentation, original data, peer-reviewed papers, standards, and statements by the party itself.

- Avoid SEO content farms, unsourced summaries, generated roundup pages, and any single forum post as the sole support for a claim.

## Done criteria

- Every sub-question in the manifest is answered, or is returned as not found with the searches that were tried.

- Every load-bearing claim in a finding cites a source the worker actually read in full, not a snippet or an abstract.

- Every source in a shard carries a relevance verdict and a one-line reason, so unused sources are accounted for instead of silently dropped.

## Tier 2 triggers

- A second independent pass is mandatory when a load-bearing claim rests on a single source, or when two sources in the first pass disagree.

- A second independent pass is mandatory when a finding is surprising, contested, or will be acted on at real cost, and when only secondary sources support it.

## Shared artifacts and single-writer risks

- The shared artifacts are the manifest, the source registry with its citation table, and the synthesis draft.

- The citation table and the synthesis draft each get exactly one writer, the Coordinator or one assigned Drafter per section, while Scouts write only their own findings files and never edit the draft.

## Token efficiency without lowering accuracy

- Read search snippets and abstracts first, and open the full text only for sources that pass the relevance verdict.

- Dedupe sources across shards against the shared source registry before anyone reads, so the same document is never read twice by two workers.

- Cite as you go: each finding stores its citation and a short quoted evidence span in the findings file, so synthesis works from findings and never re-reads full texts.

- Stop searching a sub-question when new sources stop adding new facts and two independent sources already agree, and record that saturation as the stop reason in the return.
