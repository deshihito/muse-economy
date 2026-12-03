# Muse Bots - Population Work in Three Modes (Economy / Balancer / Ultrafast)

## Concept

- The goal is finishing population-scale work **fast and efficiently**. Parallelism is one means, not the premise. Measured across 71- and 533-item populations, the dominant cost and time factor is **rounds × resent context**, not the degree of parallelism — so every mode is built to minimize rounds and keep context lean.

- Pick a mode before starting (next section). The user naming a mode settles it. Otherwise: economy for intake-dominated populations (judgment, classification, extraction over large items), balancer when a wrong label is expensive or the user asks for verification, ultrafast only for heavy per-item work or a hard deadline. Scope note, measured (benchmarks 13–14): economy's edge scales with the task's intake share. On extraction over short documents a competent free-form agent self-organizes into pack-like batch reading and economy's speed edge shrinks to ~zero (its coverage guarantee remains). On generation work (writing tests, code, documents) economy showed no advantage at all — output-dominated work is bottlenecked by writing and the verify loop, not intake, so do not promise economy speedups there; use it, if at all, for the coverage manifest and batch discipline only.

- Mechanical work (find, count, extract, format) is always one central deterministic script, in every mode. It beat both serial agents and fleets on time and cost at every scale measured (362k lines scanned in ~4s, zero worker tokens).

- Report the mode and the scale you used in the final report.

## Modes

### Economy — the default for populations

- Before any agent runs, a **mechanical pre-label layer** settles the items a deterministic rule decides exactly (for example: ImportError fallback, control-flow exceptions, file-removal cleanup, attribute probes). Validate each rule's precision against known labels before trusting it; on the 533-item benchmark it covered 11% of the population at 100% precision, for free. **Hard gate, learned at 2,004 items (benchmark 16): never let unvalidated rules loose on the population, and treat runaway coverage as a defect, not a win.** A skill-following agent invented its own rules on the fly, pre-labeled 92.5% of 2,004 items, and the population's known decisive items all came out mechanical SAFE. If candidate rules would cover more than ~30% of a judgment population, stop and audit: label a random sample of rule-covered items independently and check the rules' precision on it before applying them. Blanket category rules ("all test code is SAFE", "all cleanup is SAFE") are exactly the failure shape — a rule may only pre-label the narrow idiom it was validated on.
- A script pre-pass fixes the remaining population and builds a **snippet pack**: one uniform context window per item, nothing more.
- One agent reads the pack in a few large batches — cap the ceremony: as few reads and file appends as the tools allow, because every extra round-trip resends the accumulated context and rounds, not items, are the dominant cost (measured: two mega-batches 33s / ~0.82M vs agent-chosen batching 55s / 1.23M at equal agreement). It writes verdicts to a file as it goes and keeps chat output to counts plus the minority rows. It opens an original source whenever a snippet cannot decide an item — forbidding that measurably degrades the decisive minority labels.
- Batch count between one and a few is not itself the lever, provided the pack carries per-item mechanical facts and spot-opening is allowed: one-shot with the full recipe reproduced the two-batch labels item-for-item at equal tokens (benchmark 18; slower wall-clock, since one giant generation is a single long output). The earlier one-shot failure (benchmark 8: recall 6/6 → 3/6) traced to its missing fact headers and forbidden spot-opening, not to the single generation. A single chat also has a practical floor (~0.8M tokens per 533 light items on the measured host) set by the pack itself, the session floor, and one full verdict generation; protocol discipline cannot go far below it.
- Measured (533 items): **55s, 1.23M tokens** — faster and cheaper than the single free-form agent (170s, 2.07M) and the balancer fleet (151s, 5.32M), with final labels identical to the fleet's adjudicated output.
- Do not add a same-rater escalation pass to economy. Measured twice (benchmarks 10–11), re-judging minority or flagged items with the *same* single rater doubled-to-tripled cost and made decisive labels worse, not better: a lone rater re-reading its own work argues itself into plausible stories (in bench 11 it flipped a source-acknowledged defect-swallowing site to SAFE against four independent RISKY reads). Verification requires an *independent* rater — that is balancer's layer, and it cannot be folded into economy. Economy's known residue is boundary-item variance; price it in rather than protocol around it.
- Never substitute free-form serial reading of the raw population for this protocol: an agent roaming the source re-reads files for many rounds and drifts into one blanket heuristic.

### Balancer — verified quality

- The fleet protocol of the sections below: shard the population, fan out per the scale table, second-rate the minority and contested labels, adjudicate disagreements against the source.
- Buys verified, committed judgments on boundary items. Measured (533 items): 151s, 5.32M tokens — about 4x economy's cost for the verification layer.
- Choose it when the cost of a wrong label is high, the user asks for checked results, or items need deep per-item reading that a snippet cannot carry.

### Ultrafast — wall-clock at any cost, narrow niche

- 16–32 workers spawned in a single turn, tiny pre-built shards, no second pass, mechanical merge, counts-plus-minority reporting only.
- Coordination has a floor of roughly 30–60s (bulk spawn, one handoff per worker re-entering the Coordinator, merge), and each worker carries a fixed input floor (measured ~210k tokens per worker on the reference host) before any content. For light per-item judgment those floors make ultrafast **slower and far more expensive than economy** — measured 69s and 5.75M tokens on the same 533 items, with slightly worse labels (snippet-only workers hedged or missed items the economy pass resolved by opening the original).
- Mounting economy's front end on it (pre-labels + snippet-pack shards, benchmark 9) improves agreement (98.7%) but not the outcome at 533 items: 72s, ~4.25M tokens, minority recall 4/6 vs economy's 6/6. The recall gap traced to the snippet-only constraint, not to parallelism: workers in any pack-based mode must be allowed to spot-open originals for items the snippet cannot decide.
- Use it only when per-item work is heavy (minutes of reading or reasoning per item, so worker time dwarfs the coordination floor), when the population is so large that serial batching takes many minutes, or under a hard deadline that justifies any cost. Measured on heavy repo-wide investigation (96 Django dead-code candidates, benchmark 7): **71s vs the serial agent's 148s — 2.1× faster at 3.9× the tokens**. Note the cap: if items share investigation passes (one search answers many items), a serial agent amortizes them while each worker re-runs them, which eats the speed advantage. Ultrafast's edge is real only when per-item work is deep *and* item-specific.

## Classify before spawning

- Run this gate first, every time, and let it conclude "work serially" when the task does not split.

- Check size. One step or one source means do it yourself and stop. Anything larger goes to the scale table below.

- Judgment populations have a floor. When 12 or more items each need an individual judgment call (a label, a rating, a verdict), free-form serial rating is not an available conclusion, however feasible it looks: one rater roaming the raw source silently relabels a whole class with a single shortcut heuristic, and that is how unverified results ship. Use the economy pack protocol (structured, uniform per-item context, verdicts written per batch) or fan out at least 3 workers in balancer/ultrafast mode. In balancer mode, also re-rate the minority labels with a second independent rater. State the mode you used in the final report.

- Check independence. Draw the dependency graph in your head. Subtasks that need another subtask's output cannot start yet, so fan out only within one level of the graph and run the levels in order.

- Check read versus write. Independent reads fan out freely. Writes to disjoint files or items fan out with isolation. Writes to one shared artifact get exactly one Builder, and everyone else supports as Scout or Reviewer, because collision rework destroys the throughput this skill exists to buy.

- Check shared context. If every worker would need the entire context anyway, duplication buys nothing. Work serially.

- Cost posture comes from the mode, not from a per-task debate. Economy minimizes tokens, ultrafast ignores them, balancer spends them on verification. Do not relitigate the trade-off mid-run; switch modes only when the user asks or the task's shape changes class (for example, snippets stop being sufficient and per-item work turns heavy).

## Scale by size

This table sizes the fleet in balancer and ultrafast modes. Economy mode does not spawn; it batches.

- Small, 2 independent parts: spawn both, in the same turn.

- Medium, 3 to 7 independent parts: spawn 3 to 7 workers in one block, one per part. Count judgment populations by items, not by parts: 12 or more items needing individual judgment is at least medium, even when all the items sit in one file.

- Large, 8 to 16 independent parts: spawn 8 to 16 workers in one block. Shard populations (every file, every item, every case) into balanced shards so workers finish at similar times, and split any shard that would make one worker the straggler.

- Extra large, more than 16 parts: spawn one Coordinator per group of up to 8 workers and let each Coordinator run its group. If the host limits delegation depth, flatten instead: fill every available slot in wave one and refill each slot the moment its worker returns, until the queue is empty.

- Spawn every worker of a wave in a single turn. Spawning one, waiting, then spawning the next is serial work wearing a parallel costume.

- Keep slots saturated. When a worker returns and unstarted independent work remains, spawn its replacement immediately instead of summarizing first.

## Assign for coverage

- Coverage is measured against a named population, never against the plan you happened to write. Detail and templates live in `references/assignment.md`.

- Enumerate the population first and write it as a manifest: every file, item, case, or source in scope, one row each. When the population is not yet known, the first wave is enumeration Scouts whose only job is the manifest, and the main work waits for it.

- Build the assignment table before spawning: shard, items, required capability tags, role, owner, status. No shard without an owner, and no worker without a shard.

- Match shards to roles by capability tags, not by order. A shard goes only to a role whose declared tags cover its requirements. When nothing matches, split the shard until a part matches, or register a specialization in `references/role-registry.md` first.

- Balance by weight, not by count. Estimate each shard's weight as its item count times its per-item cost, and give every worker a similar total weight. Split heavy shards and merge trivial ones.

- Tier the coverage. Every shard gets one full pass. High-risk shards, where a miss is expensive or silent, get a second independent pass or a Reviewer on top. State the tier per shard in the table.

- Grow the population during the run. Workers report items they discover outside their shard to the Coordinator instead of chasing them. The Coordinator adds each discovery to the manifest and assigns it in the next wave, so coverage expands past the initial enumeration instead of being capped by it.

- Reassign failures, do not abandon them. A failed or stalled shard goes to a fresh worker with a corrected brief, covering only the items the first worker did not complete. Completed items stay marked and are never redone.

- Close on the ledger, not on impressions. A run closes only when every manifest row is completed, failed after reassignment, or explicitly declared out of scope by the user. Report coverage as verified completed over total manifest rows, and name every uncovered row.

## Brief every worker

- Give every worker a brief with all of these parts. A vague brief is the documented cause of duplicated work and gaps.

  - Objective, one sentence, self-contained.
  - The real context it needs, as facts, files, or links, not a loose summary of them.
  - What is explicitly not theirs, naming the adjacent parts and who owns them.
  - The tools and source types to use, and what to avoid.
  - The output format, as a schema or fixed headings, with a length bound.
  - An artifact rule: large outputs go to a file or external store, and the worker returns only the reference plus a short summary.
  - A budget from the caps table below, and a stop rule that says to return "not found" instead of searching forever.
  - Done criteria stated as a checkable end state, not as process steps.
  - One report, to the Coordinator only, on completion. Workers never message each other.
  - A discovery line: report anything that belongs to the population but is not in your shard, and do not chase it.

- Write the plan down before spawning when the run is large, so the plan survives context truncation and the synthesis step can check coverage against it.

## Tool-call caps per worker

- Scout on a simple lookup: at most 10 tool calls.

- Scout on a comparison or one shard of a large run: at most 15 tool calls.

- Scout on deep research: at most 40 tool calls, with the sources named so far returned when the cap hits.

- Builder: at most 30 tool calls, including its own tests and checks.

- Reviewer: at most 10 tool calls. A Reviewer reads and judges, it does not re-run the work.

- A worker that hits its cap returns what it has, labelled partial. Hitting a cap is a result, not a failure to hide.

## Use the four generic roles

- Coordinator: the main agent. Owns classification, decomposition, briefs, the plan, and the final answer.

- Scout: read-only exploration. Search, read, enumerate, compare. Returns condensed, sourced findings.

- Builder: produces one disjoint artifact or partition, in isolation (its own file set, worktree, or branch) when writes could collide.

- Reviewer: judges an output against the brief's done criteria and the rubric in `references/verification.md`. The Reviewer gets a clean context without the producer's reasoning, and never edits, only judges.

- Register domain-specific roles only as specializations of these four, in `references/role-registry.md`. Domain packs follow `references/domain-packs.md` and may add roles, tools, and done criteria, but may never weaken the scale rules, the single-writer rule, or the exceptions below.

- Keep delegation one level deep by default. Coordinators-of-Coordinators appear only at the extra-large scale above.

- Use redundancy where volume buys reliability: for a high-stakes checkable question, assign the same brief to 2 or 3 Scouts independently and compare their returns instead of trusting one. That redundant pass is the shard's tier 2 coverage, not an exception to the tier system.

## Spend tokens where they buy accuracy

- Volume is the concept, and waste is not volume. Every rule in this section cuts tokens that buy no accuracy, so the fleet can cover more for the same spend. Detail lives in `references/assignment.md` and the domain packs.

- Reference shared context, never copy it. Write shared context to one file once, and give each worker the reference plus only its own delta. Ten workers must not mean ten copies of the same context in ten briefs.

- Give each worker the least context its shard needs. A worker that reads only its shard is cheaper and sharper than one carrying the whole task.

- Pre-pass centrally, once, deterministically. Before any spawn, the Coordinator runs one deterministic pass over the whole population (a script, a grep, an AST scan, an index query) and writes the shared artifact: the manifest, the flags, and extracted snippets for anything workers will need to read. Workers never re-scan the population and never open a source the pre-pass already extracted. Measured why: on a 580-file, 137k-line repository, one central script finished a two-pattern scan in about 4 seconds at zero worker tokens, beating both a single review agent (34 seconds, about 0.69M tokens) and an 8-worker fleet (24 seconds, about 5.34M tokens) on time and cost at the same time, with identical results.

- Mechanical classes never go to workers. If a class is decidable by pattern, AST, or query, the pre-pass decides it and the fleet receives only the semantic residue. This is not a trade-off knob: for mechanical work the central pass dominates the fleet on both axes at once, so spending workers on it is pure waste under this skill's own concept.

- Budget rounds, not only tool calls. A worker's input cost is roughly its round count multiplied by the context resent each round, so rounds are the real cost unit. Cap a worker at a small round budget (default 3: fetch references, work, return), batch every independent call into the first round, and forbid exploratory wandering outside the shard. Measured on one host: a 3-round worker cost about 166k input tokens in total, while an undisciplined worker over the same population cost about 688k.

- Size the fleet by its fixed cost. Each worker costs roughly (its rounds × the parent context size at spawn) before it reads a single item, so worker count is a cost decision, not only a speed decision. Choose the smallest count that meets the time target, and stop adding workers when the expected marginal time saving falls under about 15 percent. For a large fleet, spawn from a lean session: the parent context at spawn time is the multiplier base, so a dedicated fresh session is the cheapest place to run one.

- Cover in two stages. Stage one is a cheap triage pass over the whole population (the central pre-pass above, deterministic wherever the class allows): full coverage, shallow per item, flagging what needs depth. Stage two spends deep passes only on flagged items, plus an audit sample of unflagged items (the smaller of 20 items or 10 percent of them). If the audit sample finds even one miss, escalate that whole class to a deep pass. Coverage stays at the full population, depth goes where the signal is, and the sample is what keeps the cheap stage honest.

- Make tier 2 adaptive. A second pass triggers on risk, on a worker reporting low confidence, or on disagreement, instead of running blanket. The exception stays blanket: classes where a miss is silent or irreversible always get tier 2.

- Judgment runs always get a second rater on the decisive subset. In classification-style work, a second independent pass re-judges every minority-label item plus a sample of majority-label items, and the Coordinator adjudicates disagreements against the source, never by averaging. A label distribution that rests on one rater's heuristic is a finding about the rater, not about the population.

- Give raters the adjudication criteria, not just the labels. A second rater who shares the first rater's shortcut heuristic produces agreement, not verification - measured: in one run, both passes rated an entire contested class with the same one-line rationale and no disagreement ever surfaced. So when a class is known to be contested, the brief carries the deciding question for that class (for example: does the protected action re-validate and surface its own failure, or does the swallow remove the only record?). Raters answer that question per item; the Coordinator adjudicates where their answers differ.

- Tier the models where the host allows it. Scouts on triage run on the cheaper, faster model. The strong model goes to the Coordinator, to deep passes, and to Reviewers of high-risk shards.

- Respect a minimum shard weight. A shard worth less than about 3 tool calls of work costs more in spawn overhead than it saves, so merge it into a neighbour. Spawn overhead is a fixed cost per worker, and merging trivial shards is how the fleet amortizes it.

- Reuse verified results across runs. The manifest persists. On a later run over the same population, a row whose item is unchanged (same version or hash) keeps its verified result and is marked reused instead of being covered again. The ledger reports reused rows separately, so coverage never quietly mixes fresh and cached work.

- Keep returns compact and structured. Conclusions and evidence pointers come back, reasoning does not. Detail lives in the artifact, and the Coordinator opens artifacts only for load-bearing or conflicting claims.

- Route bulk returns through artifacts, not chat. The threshold is the population, not the shard: when the whole run will produce more than about 30 rows, workers write their full rows to artifact files and return only the counts, the minority or decisive rows, and the artifact reference, however small their own shard is. A 71-row run split six ways still puts 71 rows through the Coordinator if every shard answers in chat - measured, that routing left the Coordinator's cost unchanged. Every row returned in chat re-enters the Coordinator's context and is resent on every later Coordinator round, so chat returns are the most expensive channel the fleet has. Know the limit of this rule, also measured: writing and verifying artifacts costs workers extra rounds, and when the final deliverable is the full row set itself, the Coordinator re-imports every row at synthesis anyway. Below roughly 100 rows, or when the deliverable is the rows, compact chat returns are cheaper end to end; artifact routing earns its overhead on larger populations and on summary-shaped deliverables.

## Synthesize once, at the end

- Collect artifacts and references, not transcripts. Open an underlying artifact directly when a claim carries the answer.

- Protect the Coordinator's context; it is the fleet's scarcest resource. Measured on one host: in a fully protocol-faithful run, the Coordinator's own input reached about 1.26M tokens - more than all 8 of its workers combined - because every handoff and synthesis round resends its accumulated context. Three rules follow. Batch every spawn of a wave into one turn and do not narrate between handoffs. Merge mechanically (next rule) instead of reading every return. And keep the Coordinator's own working notes in the manifest file, not in chat prose it must carry.

- Merge mechanically, read selectively. A script, or one Reviewer holding the artifacts, merges worker outputs into the ledger: counts per category, duplicates, and cross-rater disagreements. The Coordinator reads the merged artifact and opens in full only the disagreement subset and the minority-label subset; everything else stays as counts. Where workers disagree, surface the disagreement and decide it at Coordinator level against the source. Never average two conflicting claims into a mush.

- Verify the merged result against the rubric in `references/verification.md`, covering factual accuracy, citation accuracy, completeness against the original request, source quality, and each brief's done criteria. Allow at most one revision loop by default.

- Check coverage against the manifest using the ledger in `references/assignment.md`: every row accounted for as verified completed, failed, out of scope, or uncovered, counted once.

- Attribute load-bearing claims to the worker artifact or source they came from. Drop or label any claim no worker actually supported.

## Never parallelize these

- Single-step or single-source tasks.

- A strict dependency chain where each step needs the previous output. Chain serially instead.

- Multiple writers on the same file, artifact, or section.

- One artifact that needs a single consistent voice or judgment throughout, where the pieces constrain each other.

- Irreversible or approval-gated actions such as sending, publishing, paying, or merging. Workers prepare these, the Coordinator and the user commit them.

- Work whose return nobody can check, where a wrong return would pass silently into the final answer. Delegate a part like this only when a Reviewer or your own check covers it. When neither is possible, keep that part yourself.

## Running the fleet

- Do not poll workers and do not chase progress messages. Issue the wave, then work from returns as they arrive.

- Give a failed or empty return one retry with a corrected brief when the failure looks like a brief problem. Report a shard that still fails as failed, never invent its result.

- When a worker is quiet, treat quiet as working. Intervene only on a failure signal or a budget overrun.

- Report the final result with its real coverage: how many workers ran, and the ledger counts (verified completed, failed, out of scope, uncovered) from `references/assignment.md`.

## Reference files

- Load `references/assignment.md` when building the manifest, the assignment table, or the coverage ledger for any run at medium scale or above.

- Load `references/brief-templates.md` when writing briefs for a large run or after a brief has failed once.

- Load `references/role-registry.md` when a task needs a specialized role.

- Load `references/verification.md` at every synthesis step whose result the user will act on.

- Load `references/domain-packs.md` when a run belongs to a domain that has a pack, or when writing a pack.

- Load `references/evals.md` after editing the description or the gate, and re-run its cases.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
