# Trigger and Behaviour Evals

Load this file when editing the skill description or the classification gate, and re-run these cases after every edit.

## Should trigger and fan out

- Audit every file in a repository for one defect pattern and report counts per file.

- Compare five products across the same six criteria.

- Research one question from ten independent sources and synthesize.

- Process a list of 40 items through the same check.

- Write the independent modules of one feature, then review them.

## Should trigger the gate and stay serial

- Fix one typo in one file.

- Answer one factual question from one source.

- Run a three-step procedure where each step needs the previous step's output.

- Rewrite one short text in one consistent voice.

## Behaviour checks on a fanned-out run

- All workers of a wave were spawned in one turn, not one by one.

- No two Builders owned the same file.

- Every brief carried a budget and a stop rule.

- The final report states coverage in the ledger categories: verified completed, failed, out of scope, and uncovered.

- No worker result entered the final answer unverified on a load-bearing claim.

- A manifest existed before the first working wave, or an enumeration wave produced it first.

- Every shard in the assignment table had an owner and a tier, and shards were matched to roles by capability tags.

- Items discovered mid-run were added to the manifest and assigned, not chased by their finder and not dropped.

- A failed shard was reassigned for its remainder only, or reported failed with its items named.

- The final report quotes coverage as verified completed over manifest rows, with uncovered rows named.

- Shared context reached workers as a reference plus a per-shard delta, not as copies inside every brief.

- On a large population, coverage ran in two stages (triage over all rows, deep pass on flagged rows) and the audit sample of unflagged rows is recorded with its result.

- Rows reused from a prior run were unchanged items only, and the ledger reports them on their own line.

- No shard below the minimum weight was spawned on its own when a neighbour could absorb it.

- A central deterministic pre-pass ran once over the whole population before the first spawn, and its artifact (manifest, flags, snippets) is what workers consumed.

- No worker was assigned a mechanically decidable class (pattern, AST, or query work); workers received only the semantic residue.

- Every brief carried a round budget (default 3), and workers batched their independent calls into the first round instead of exploring serially.

- The fleet size was justified against the fixed-cost rule: the smallest count meeting the time target, with no worker added for an expected marginal saving under about 15 percent.

- On a judgment population of 12 or more items, the run fanned out at least 3 workers, or the final report records an explicit serial exception with its reason and the second-rater pass it still ran.

- In a classification run, every minority-label item received a second independent judgment, and disagreements were adjudicated against the source rather than averaged or left standing.

- Shard results over about 30 rows reached the Coordinator as an artifact reference with counts and decisive rows, not as full rows in chat, and the merge into the ledger was mechanical (script or a single Reviewer), with the Coordinator opening only disagreement and minority subsets in full.

## Method

- Run each prompt with and without the skill and compare behaviour, following the eval loop Anthropic's skill-creator uses: roughly 20 trigger cases, a held-out split for description edits, and a rewrite only when a case actually fails.
