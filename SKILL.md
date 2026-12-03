# Muse Bots - Population Work: Take the One Best Route

## The routing rule

Population-scale work (dozens to thousands of items) has exactly one measured-best route per task shape. Determine the shape, take that route, and do not deliberate alternatives mid-run — the comparisons behind this table are in BENCHMARK.md (18 benchmark runs, 71–2,004 items). The user naming a route settles it. Report the route and the scale in the final report.

| Shape | Route | Measured basis |
|---|---|---|
| Mechanical: find, count, extract, format | **Central script**, always, in every route below too | 362k lines scanned in ~4s, zero agent tokens; beats serial agents and fleets on both axes |
| Small: one step, one source, or ≲100 light items | **Do it directly** — no protocol, no pack, no skill ceremony | At 92 items a protocol-following run was slower and costlier than a direct run with identical output |
| Judgment / classification / extraction over a population (intake-dominated) | **Economy** (below) | 533 items: 33s / ~0.82M vs free-form agent 170s / 2.07M, labels matching the verified fleet |
| Generation over many targets (tests, docs, clients — output-dominated) | **Probe-and-scaffold** (below), serial | Test generation: 133 cases vs 77 free-form, ≈1.5× cases per token |
| A wrong answer is expensive, or the user asks for checked results | **Balancer** (below) | The only route that verifies: independent second rating is the one verification mechanism that measurably works |
| Per-item work is heavy (minutes each) and item-specific, or a hard deadline | **Ultrafast** (below) | Heavy investigation: 71s vs serial 148s (2.1× faster, 3.9× tokens). Everywhere else it loses to economy |

The law under the table: cost and time are dominated by **rounds × resent context**, not by parallelism. Every route below is built to minimize rounds and keep context lean. A worker carries a fixed input floor (~210k tokens on the measured host) and a fleet has a coordination floor (~40–70s); that is why parallelism is the best route only when per-item work is heavy enough to dwarf both floors.

## Route: Economy (judgment populations)

1. **Enumerate mechanically.** A script fixes the population as a manifest (every item, one row). Coverage is measured against the manifest, never against the plan.
2. **Pre-label what a validated rule decides exactly** (ImportError fallback, control-flow exceptions, file-removal cleanup, attribute probes…). Validate each rule's precision against known labels first. Hard gate: if candidate rules would cover more than ~30% of the population, stop and audit them on an independently labeled sample before applying — at 2,004 items, unvalidated self-invented rules pre-labeled 92.5% and silently converted every known decisive item to the majority label. A rule may only pre-label the narrow idiom it was validated on; blanket category rules ("all test code is fine") are the failure shape.
3. **Build a snippet pack**: one uniform context window per remaining item, with a header of mechanical facts per item (type, enclosing unit, flags) so the rater does not re-derive them.
4. **Judge in a few large batches**, appending verdicts to a file; chat output is counts plus the minority rows only. Batch count between one and a few does not matter once the pack carries facts. Open an item's original context whenever the snippet cannot decide it — forbidding that measurably degrades the decisive minority labels. Never roam the raw source free-form: a roaming rater re-reads files for many rounds and drifts into one blanket heuristic.
5. **No re-judging pass.** Same-rater escalation is not verification (measured twice: it doubled–tripled cost and talked decisive items into the majority label with plausible stories). Economy's known residue is boundary-item variance; if that residue is unacceptable, the answer is the balancer route, not more economy passes.

Floor on the measured host: ~0.8M tokens and ~35s per 533 light items, set by the pack, the session floor, and one full verdict generation.

## Route: Probe-and-scaffold (generation populations)

1. Enumerate the targets mechanically (manifest, as above).
2. **Probe pre-pass**: a script exercises each target and records measured behavior (input→output/exception rows for code; signatures, schemas, and examples for other targets). The pack carries *measurements*, not just source. Expectation quality tracks probe coverage exactly — size the battery to the cases that matter.
3. **Scaffold pre-generation**: the script writes the output's mechanical skeleton (imports, stubs, boilerplate, one slot per manifest item). The agent fills slots; it does not create structure.
4. Generate serially in a few large batches, then run the mechanical check (tests, compiler, validator) and fix until green. Do not fan generation out at small scale: at 18 targets a 6-worker fleet matched serial time at 2.3× tokens.

## Route: Balancer (verification)

Use the fleet protocol in the sections below: shard the population, fan out per the scale table, then **second-rate every minority and contested label with an independent rater** and adjudicate disagreements against the source. Give raters the deciding question for contested classes, not just the labels — two raters sharing one shortcut heuristic produce agreement, not verification. Measured: 151s / 5.32M on the 533-item population, ~4× economy, for committed judgments on the boundary items economy leaves as variance.

## Route: Ultrafast (heavy, item-specific work)

16–32 workers spawned in a single turn, tiny pre-built shards, no second pass, mechanical merge, counts-plus-minority reporting only. Workers must be allowed to open originals for items a snippet cannot decide (snippet-only workers hedge and miss). Do not mount economy's front end on it to "save" it — measured, the hybrid keeps ultrafast's costs and loses economy's recall. If items share investigation passes (one search answers many items), serial work amortizes them while each worker re-runs them; ultrafast's edge exists only when per-item work is deep *and* item-specific.

## Classify before spawning

- Run this gate first, every time, and let it conclude "work serially" when the task does not split.
- One step or one source: do it yourself and stop. Judgment populations of 12+ items never conclude "rate them free-form serially" — that is the failure this skill exists to prevent; they take the economy route (or balancer/ultrafast when their conditions hold).
- Draw the dependency graph: fan out only within one level, run levels in order. Independent reads fan out freely; writes to disjoint artifacts fan out with isolation; writes to one shared artifact get exactly one Builder.
- If every worker would need the entire context anyway, duplication buys nothing. Work serially.

## Scale by size (balancer and ultrafast only)

- Medium, 3 to 7 independent parts: spawn 3 to 7 workers in one block. Count judgment populations by items: 12+ items is at least medium even in one file.
- Large, 8 to 16 parts: spawn 8 to 16 in one block, shards balanced by weight (items × per-item cost) so workers finish together.
- Extra large, more than 16 parts: one Coordinator per group of up to 8 workers, or flatten — fill every slot in wave one and refill the moment a worker returns.
- Spawn every worker of a wave in a single turn; keep slots saturated instead of summarizing between handoffs.

## Assign for coverage

- Build the assignment table before spawning: shard, items, capability tags, role, owner, status. Match by tags, not order; split shards until a role matches.
- Every shard gets one full pass; high-risk shards (a miss is expensive or silent) get a second independent pass. Workers report discoveries outside their shard to the Coordinator, who adds them to the manifest for the next wave.
- A failed shard is reassigned to a fresh worker with a corrected brief, covering only unfinished items. Close on the ledger: every manifest row completed, failed after reassignment, or explicitly out of scope — reported as real counts.

## Brief every worker

A vague brief is the documented cause of duplicated work and gaps. Every brief has: a one-sentence self-contained objective; the real context as facts/files/links; what is explicitly not theirs and who owns it; tools to use and avoid; the output format with a length bound; an artifact rule (large outputs to a file, return only the reference plus a short summary — when the whole run produces more than ~100 rows, returns go through artifacts, not chat; below that, compact chat returns are cheaper); a tool-call budget (Scout ~10–15, deep research ~40, Builder ~30, Reviewer ~10) and a stop rule ("return not found" beats searching forever); checkable done criteria; one report to the Coordinator only; a discovery line (report out-of-shard population items, do not chase them).

## Roles

- Coordinator: the main agent. Owns classification, decomposition, briefs, the plan, and the final answer.
- Scout: read-only exploration — search, read, enumerate, compare. Returns condensed, sourced findings.
- Builder: produces one disjoint artifact or partition, in isolation when writes could collide.
- Reviewer: judges an output against the brief's done criteria, with a clean context, and never edits.
- Domain specializations register in `references/role-registry.md`. Domain packs (`references/pack-*.md`) may add roles, tools, and done criteria, but may never weaken the routing table, the single-writer rule, or the never-parallelize list.

## Spend tokens where they buy accuracy

- Reference shared context, never copy it: one file, workers get the reference plus their own delta.
- Pre-pass centrally, once: the Coordinator's deterministic pass produces the manifest, flags, and snippets before any spawn. Workers never re-scan the population.
- Budget rounds, not only tool calls: a worker's input cost ≈ rounds × resent context. Cap workers at a small round budget (default 3), batch independent calls into the first round, forbid wandering outside the shard.
- Size the fleet by its fixed cost: smallest worker count that meets the time target; stop when the marginal time saving drops under ~15%. For a large fleet, spawn from a lean fresh session — the parent context at spawn is the multiplier base.
- Tier the models where the host allows: cheaper/faster for triage Scouts, the strong model for the Coordinator, deep passes, and high-risk Reviewers.
- Respect a minimum shard weight (~3 tool calls of work); merge trivial shards into a neighbour.
- Reuse verified results: on a later run over the same population, an unchanged item (same version or hash) keeps its verified result, marked reused and reported separately.
- Protect the Coordinator's context — it is the fleet's scarcest resource (measured: a protocol-faithful Coordinator's input exceeded all 8 workers combined). Batch spawns into one turn, merge mechanically, keep working notes in the manifest file.

## Synthesize once, at the end

- Merge mechanically (script or one Reviewer): counts, duplicates, cross-rater disagreements. The Coordinator opens in full only the disagreement and minority subsets.
- Verify against `references/verification.md` (factual accuracy, citations, completeness, each brief's done criteria); at most one revision loop by default.
- Check coverage against the manifest ledger; attribute load-bearing claims to their worker artifact or source; drop or label unsupported claims. Never average conflicting claims into a mush — decide them against the source.

## Never parallelize these

- Single-step or single-source tasks; strict dependency chains (chain serially).
- Multiple writers on the same file, artifact, or section.
- One artifact needing a single consistent voice where the pieces constrain each other.
- Irreversible or approval-gated actions (sending, publishing, paying, merging): workers prepare, the Coordinator and the user commit.
- Work whose return nobody can check, where a wrong return would pass silently into the final answer — delegate only with a Reviewer or your own check covering it, else keep it yourself.

## Running the fleet

- Do not poll workers or chase progress messages. Issue the wave, work from returns as they arrive; quiet means working.
- A failed or empty return gets one retry with a corrected brief when the failure looks like a brief problem. A shard that still fails is reported failed — never invent its result.
- Report the final result with its real coverage: workers run, and the ledger counts.

## Reference files

- `references/assignment.md` — manifest, assignment table, coverage ledger (medium scale and above).
- `references/brief-templates.md` — briefs for large runs, or after a brief has failed once.
- `references/role-registry.md` — specialized roles.
- `references/verification.md` — at every synthesis whose result the user will act on.
- `references/domain-packs.md`, `references/pack-*.md` — domain packs (research / codebase / data).
- `references/evals.md` — re-run its cases after editing the description or the gate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
