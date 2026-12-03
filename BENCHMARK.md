# Benchmark

Measured 2026-12-03 on the maintainer's Muse host. One run per condition, so treat these as indicative numbers with their conditions attached, not as guarantees.

## Protocol

- Population: 24 real `SKILL.md` files from the maintainer's own skill library, enumerated in full and fixed before the runs.

- Accuracy is checked mechanically against the files themselves, never by impression: counts are compared to a script-computed ground truth, and quoted text must appear verbatim in the source file.

- Wall-clock time runs from the moment the first agent (or wave) is spawned to the moment the last worker's result arrives, so parallel numbers include spawn overhead.

- Token usage was not measured in these runs, because the host does not expose per-agent token counts. These results speak about time and accuracy only.

## Task 1: mechanical extraction

For each file, count the lines starting with `## ` and whether it contains the string "Available connectors".

| condition | wall-clock | accuracy |
|---|---|---|
| Serial, 1 agent, all 24 files | 11 s | 24/24 exact, totals matched ground truth |

The single agent solved this with one deterministic search command. That is the finding: a task a script collapses into one call has no parallel headroom, and this skill's gate routes such work to a deterministic tool instead of a fleet. No parallel condition was run for this task, because the serial result already sits at the tool floor.

## Task 2: semantic extraction

For each file, state its purpose in one sentence and quote one thing it explicitly says not to do, verbatim, or answer "none stated".

| condition | wall-clock | coverage | verbatim quotes verified |
|---|---|---|---|
| Serial, 1 agent, all 24 files | 53 s | 24/24 files | 21/21 |
| Parallel, 6 agents, 4 files each | 23 s | 24/24 files | 21/21 |

The parallel fleet finished in 23 s against the serial agent's 53 s, a 2.3x speedup, with identical measured accuracy: every returned quote in both conditions appears verbatim in its source file, and both conditions covered the full population. Per-shard completion times in the parallel run were 17 to 23 s, so the slowest shard, not the average, set the total, which is why the skill balances shards by weight and splits stragglers.

## What this does and does not show

- It shows fan-out buying wall-clock time on per-item reading work, at equal measured accuracy, on a population of 24.

- It does not show an accuracy improvement, and it does not measure token cost. Parallelism here is a time purchase, exactly as the skill's concept states.

- One run per condition, one host, one model family. Re-run it on your own population before quoting the ratio.
