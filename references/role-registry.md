# Role Registry

Load this file when a task needs a role beyond the four generic ones, or when a domain pack registers its own roles.

## Generic roles

- Coordinator: decomposes, briefs, saturates, synthesizes. Exactly one per run, and it is the main agent unless the run is extra large. Tags: read, verify, judge.

- Scout: read-only. Search, read, enumerate, compare, measure. Returns condensed findings with sources. Tags: search, read, data, measure.

- Builder: writes one disjoint artifact or partition. Owns its file set exclusively for the run. Tags: code, write, data.

- Reviewer: judges only. Clean context, no editing, verdict plus specific defects. Tags: read, verify, judge.

## Registering a specialized role

- Define every specialized role as a specialization of exactly one generic role, inheriting its limits. A specialized Scout stays read-only. A specialized Builder still owns a disjoint partition. A specialized Reviewer still never edits.

- Give each registered role six fields: name, generic parent, job in one sentence, allowed tools, its done criteria, and its capability tags drawn from the standard set in `assignment.md` (search, read, code, write, data, measure, verify, judge). Assignment matches shards to roles by these tags, so a role without tags cannot be assigned.

- Keep the registry one line per role in a summary table, with detail below only for roles that need it.

## Examples of specializations

- Extractor (Scout): pulls structured records out of many sources into one fixed schema. Tags: search, read, data.

- FactChecker (Reviewer): checks claims in a draft against primary sources and returns only the claims that fail, with the source that refutes each one. Tags: search, read, verify.

- Coder (Builder): implements one module or one file group, with its tests, in its own worktree. Tags: code, write.

- Counter (Scout): enumerates a full population and returns counts per category, so coverage claims rest on the population and not on samples. Tags: read, data, measure.
