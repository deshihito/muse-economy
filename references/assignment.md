# Assignment and Coverage

Load this file when building the manifest, the assignment table, or the coverage ledger for any run at medium scale or above.

## The manifest

- Enumerate the full population in scope before assigning work: files, items, cases, sources, whatever the run's unit is.

- Write the manifest as a file when the run is large, one row per unit, so it survives context truncation and the closing check can count against it.

- When the population cannot be enumerated from where the Coordinator stands, send enumeration Scouts first. Their brief asks only for the list, with counts, and forbids doing the main work.

- A manifest row is never deleted. Rows leave scope only by a status change to out-of-scope, with the reason recorded.

- Every row carries a status from this lifecycle: pending, assigned, completed, failed, out-of-scope. The Coordinator owns every transition and makes them at two moments only: when a wave is assigned, and when a return is processed. The closing ledger counts rows by this status, so per-row status exists for every shard, large or small. A shard's status in the assignment table is only a rollup of its rows: queued, running, returned, verified, failed, or reassigned.

## The assignment table

```markdown
| shard | items | weight | required tags | role | owner | tier | tier reason | status |
|---|---|---|---|---|---|---|---|---|
| S1 | items 1-20 | 20 | search, read | Scout | worker-1 | 1 | - | running |
| S2 | items 21-30 | 30 | code, write | Builder | worker-2 | 2 | costly | queued |
```

- Weight is item count times per-item cost. A shard of 10 heavy items can outweigh a shard of 50 trivial ones, and the table should say so.

- Required tags come from the shard, not from the worker you happen to have. Standard tags: search, read, code, write, data, measure, verify, judge.

- A role declares its tags in `role-registry.md`. Assign only when the role's tags cover the shard's required tags.

- Tier 1 is one full pass. Tier 2 adds an independent second pass or a Reviewer. Set tier 2 where a miss is expensive, silent, or hard to detect later, and say why in one word (costly, silent, irreversible).

## Discovery expansion

- Every brief carries one extra line: report anything you find that belongs to the population but is not in your shard, and do not chase it.

- The Coordinator reviews discoveries at each wave boundary, adds real ones to the manifest as new rows, and assigns them in the next wave.

- Coverage claims made before the last wave closes are provisional, because the denominator can still grow.

## Reassignment

- Track status per item in the manifest rows, so a partial return marks exactly which items are done. Shard size does not change this, because the ledger counts rows, not shards.

- Reassign only the remainder. The new brief names the completed items as not yours.

- A shard that fails twice is reported as failed with its items named. It is never silently dropped from the denominator.

## The coverage ledger

```markdown
## Coverage
- Manifest rows: <total, including discoveries>
- Verified completed: <n> (<percent>%)
- Reused from a prior verified run, item unchanged: <n>
- Failed after reassignment: <n> - <shard ids and item ranges>
- Out of scope by user decision: <n> - <reason>
- Uncovered: <n> - <every row named, or "none">
```

- Verified completed means the return arrived and passed the synthesis check, not merely that a worker reported done.

- The headline coverage number is verified completed over manifest rows. Report the raw counts beside any percentage, and report reused rows as their own line, never folded into verified completed.

- Two-stage coverage keeps the denominator honest at lower cost: the triage pass touches every row, the deep pass touches flagged rows, and the audit sample of unflagged rows (the smaller of 20 rows or 10 percent) is recorded in the ledger notes with its result. A miss in the sample escalates the whole class to a deep pass, and the ledger then counts those rows as deep-pass rows.

- A run that ends below full coverage says so in its first lines, not in a footnote.
