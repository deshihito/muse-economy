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

## Benchmark 2: repository review, normal vs fleet (2026-12-03)

A second bench on a real repository, run the same day, this time with token usage measured from the host's per-agent usage records.

- Target: the AGO BOT repository at its current main, 580 Python files and 137,443 lines, tests excluded.

- Task, identical for both conditions: find every silent exception swallow (`except` whose body is only `pass`) and every blocking `time.sleep(` call, reported as file:line. Ground truth was computed mechanically first: 71 and 17 locations.

- Condition N, normal review: one agent, one plain request, whole repository.

- Condition B, fleet review: the population sharded into 8 line-balanced shards of about 17,180 lines each, 8 Scout agents in parallel, results merged by the Coordinator.

- Times are agent lifetimes (agent creation to completion) from host records. Token figures are the host's recorded per-agent input and output tokens, summed over the condition's agents. Coordinator tokens for condition B are not included, because the Coordinator is the main agent and its usage is not separable from the surrounding session.

| condition | wall-clock | input tokens | output tokens | total tokens | accuracy vs ground truth | coverage |
|---|---|---|---|---|---|---|
| N, normal, 1 agent | 34 s | 688,809 | 2,781 | 691,590 | A 71/71, B 17/17, exact set match | 580/580 files |
| B, fleet, 8 agents | 24 s | 5,332,947 | 9,726 | 5,342,673 | A 71/71, B 17/17, exact set match | 580/580 files |

Findings:

- The fleet was 1.4x faster (24 s against 34 s) at identical, mechanically verified accuracy. Per-shard times were 13 to 24 s, so again the slowest shard set the total.

- The fleet cost 7.7x the tokens. The cause is visible in the per-agent records: almost every worker's input is about 688k tokens, the same as the single normal agent's, because on this host a subagent inherits the parent conversation's context. The review output itself is only about 1 to 2k tokens per worker. Fan-out on this host multiplies a fixed context cost of roughly the parent context size, per worker.

- That makes the absolute token numbers session-specific: they were measured inside a long session with a large context to inherit. The structural finding generalizes, the totals do not. In a fresh session the same fleet would pay a far smaller fixed cost per worker.

- This is also why the skill's efficiency rules exist in their current form: pass shared context by reference, give each worker the least context its shard needs, and reuse verified results instead of re-covering them. On a host with context inheritance, those rules are the difference between a fleet that scales and one that pays the parent context eight times for a 1.4x speedup.

## Consumption experiment: script-first worker (2026-12-03)

Same shard as condition B's heaviest shard (72 files), re-run with one change: the worker was instructed to write and run a single deterministic script (AST scan plus text scan) instead of reading files itself.

| run | wall-clock | input tokens | output tokens | total tokens | result |
|---|---|---|---|---|---|
| Original shard worker | 19 s | 688,426 | 1,386 | 689,812 | A 18, B 2 |
| Script-first worker | 13 s | 584,952 | 881 | 585,833 | A 18, B 2, identical |

Script-first cut output tokens by 36 percent and time by about a third, but input tokens fell only 15 percent. The remaining input cost is the inherited context resent on every model call, which no brief wording can remove. Ranked by measured effect on this host: spawn from a lean parent context first, fewer workers second, fewer rounds per worker third, and deterministic scripts wherever the task allows them, both for cost and for time.

## Benchmark 3: the optimized protocol (2026-12-03)

The first two benches raised the obvious question: can time efficiency and cost efficiency rise together, or is it always a trade? Two runs answer it, one per work class.

### Mechanical class: no trade-off exists

The benchmark 2 task is mechanically decidable, so the optimized protocol gives it to nobody: the Coordinator runs one deterministic script (AST plus text scan) over the whole population.

| condition | wall-clock | worker tokens | accuracy |
|---|---|---|---|
| Normal, 1 agent | 34 s | 691,590 | exact |
| Fleet, 8 agents | 24 s | 5,342,673 | exact |
| Central pre-pass, 0 agents | about 4 s | 0 | exact |

For mechanical classes the central pass dominates on both axes at once. Any fleet spent there is pure waste.

### Semantic residue: protocol cuts, the session tax remains

The 71 `except: pass` locations from benchmark 2 were then classified semantically (SAFE, RISKY, or UNCLEAR from a context snippet), once by a single agent and once by the optimized fleet: snippets pre-extracted centrally and passed by reference, 3 workers, compact row returns, nothing else to read.

| condition | wall-clock | input tokens | output tokens | total tokens |
|---|---|---|---|---|
| N2, single agent, 71 items | 69 s | 169,432 | 6,646 | 176,078 |
| C2, fleet of 3, about 24 items each | 29 s | 497,670 | 5,957 | 503,627 |

The two conditions agreed on 65 of 71 labels (91.5 percent); every disagreement sat on a judgment boundary (SAFE against RISKY or UNCLEAR), with the fleet slightly more conservative (13 RISKY against 10). No accuracy ground truth exists for these labels, so agreement is reported instead of accuracy.

Two measured facts explain the cost side. First, each fleet worker's input (about 166k) nearly equals the single agent's (169k), even though it handled a third of the items: worker cost tracks round count times resent context, not item count. Second, the single agent here cost a quarter of benchmark 2's single agent, because it needed about 3 rounds instead of many. So for semantic work inside a long session, the fleet still buys time with tokens (2.4x faster, 2.9x the tokens) - the protocol shrinks the multiplier but the per-round context resend sets the floor. In a lean session that floor drops with the parent context, which is why the skill tells Coordinators to size fleets by their fixed cost and to spawn large fleets from fresh sessions.

The honest summary of all three benches: route mechanical work to a central deterministic pass and it stops being a trade-off at all; spend the fleet only where judgment is the work, with round budgets, reference-passed snippets, and the smallest fleet that meets the time target.

## Behaviour verification of the updated skill (2026-12-03)

Numbers show what the protocol can do; this checks what a fresh agent actually does. Two new chats with no prior conversation context received plain tasks, with the updated skill available to them. Behaviour was scored against the eval checks, and token usage was read from the host's per-agent records.

Task A, mechanical: find every bare `except:` and every builtin `eval(` call in the same repository. The agent ran one AST pass over all 580 files, spawned no workers, and answered correctly (0 and 0, verified against a mechanical ground truth), including the nuance that five textual `eval(` hits are not builtin calls. Time about 34 s, 420,026 tokens, all of it the agent's own rounds - the script itself is instant, the rounds around it are not.

Task B, semantic: find all 71 `except: pass` locations and classify each. The agent pre-passed with a script, classified all 71 itself in compact rows, and spawned no workers. Time about 65 s, 640,556 tokens. Two honest debits: the fleet never fired on a 71-item judgment task (the earlier fleet run did the same classification in 29 s), and with no second pass its labels drifted lenient against both earlier runs (agreement 59 of 71 with the single-agent run in benchmark 3), systematically rating permission and role-hierarchy swallows SAFE on a "the platform enforces it anyway" rationale.

Verdict: the efficiency half of the protocol showed up in behaviour - central pre-pass, no mechanical work handed to workers, compact returns. The volume half did not fire here: left to its own gate, the agent judged the task single-agent-sized and accepted the slower, unverified result. Whether the gate threshold or the description needs strengthening is exactly the kind of question the eval loop exists for; it is recorded here instead of smoothed over.

### Follow-up runs C and D: the gate after strengthening

The skill was then strengthened twice - first a judgment-population floor in the body (12 or more judgment items: fan out at least 3, or record an explicit exception, with a second-rater pass on minority labels), then the same hard rule moved into the description, the one surface every agent is guaranteed to see. The identical classification task was re-run in a fresh chat after each change.

Run C (body strengthened): still no fleet. About 72 s, 923,884 tokens, SAFE 67 / RISKY 4 - the same lenient drift as run B, no exception recorded.

Run D (description strengthened): still no fleet, and no subagents were created. About 90 s, 464,145 tokens. But the label behaviour changed: SAFE 56 / RISKY 5 / UNCLEAR 10, with the entire contested fails-open class (10 items) rated UNCLEAR instead of waved through as SAFE, and 65 of 71 labels agreeing with the benchmark 3 single-agent run - the same agreement the 3-worker fleet achieved. The systematic leniency bias disappeared in this run; the fan-out still did not happen.

Standing conclusion after four fresh-chat runs: the efficiency rules (central pre-pass, compact returns, no mechanical work for workers) are reliably adopted, and label quality can reach fleet-level agreement in a single pass, but fresh side-chat agents on this host do not spawn fleets for judgment populations even with the rule in both body and description. Every n here is 1, so run-to-run variance is a live alternative explanation for the label improvement. The protocol itself is not in doubt - every coordinator-run bench in this file followed it and produced the measured gains - what is unproven is automatic adoption by an agent that was never told to use the skill.

### Run E: explicit invocation separates the variables

One more fresh chat, same task, one change: the task's first line told the agent to use the muse_bots skill. Everything the earlier runs skipped then happened, in order: the agent announced the skill, ran the central AST pre-pass (71 items), sharded into 6 balanced shards, spawned 6 workers in parallel, collected compact rows, ran a second-rater pass over 20 minority-label items (19 of 20 agreement, the last adjudicated by the Coordinator against the source), and reported coverage 71 of 71 with final counts SAFE 58 / RISKY 6 / UNCLEAR 7. Total time about 98 s.

Token records complete the picture, including the new bottleneck: the 6 first-wave workers cost about 116k input each (696k total) and the 2 second-raters about 137k each - visibly cheaper per worker than the same work inside a long session (about 166k) and far below undisciplined workers (about 688k). The Coordinator, however, cost 1,259,919 input tokens on its own, because every worker handoff and synthesis round re-enters its context. Run total was about 2.25M tokens: the most faithful execution of the protocol and, on this host, the most expensive run of the five. Protocol fidelity and total cost are different axes; the Coordinator's context is the next cost target, ahead of the workers'.

Final conclusion of the verification series: the skill works as written - when it is invoked. Automatic adoption is the weak link: uninstructed fresh agents adopt its efficiency habits but not its fan-out, whatever the body and description say. Operators who want the fleet should invoke the skill explicitly, and hosts that want it automatic need a stronger trigger than description matching. Both halves of that sentence are measured, not theorized.

### Run F: Coordinator discipline, and its limits


### Run G: adjudication criteria land, artifact routing shows its scale limit

Run G repeated the setup after two fixes (population-based artifact threshold; briefs carry the deciding question for contested classes). Both fixes fired. Workers wrote full rows to artifact files and returned counts plus minority rows only. The second-rater pass took 14 items - every RISKY row, a SAFE audit sample, and the contested permission class - and answered the deciding question from the code: for two permission items it found the downstream attempts log their own failures and rated SAFE with that evidence; for one channel-permission item it found no downstream enforcement anywhere and the Coordinator adjudicated it from first-pass SAFE to UNCLEAR. Final: SAFE 66 / RISKY 4 / UNCLEAR 1, coverage 71 of 71 - the best-evidenced label set of any run, and the first time the contested class was settled item by item instead of by a shared heuristic or a blanket hedge.

The cost side went the other way, and that is also data. Total input was about 3.74M tokens (Coordinator about 1.59M, workers 190k to 395k each), the most expensive run of the series, and at about 137 s the slowest fleet run. Two causes, both structural: writing and verifying artifacts added rounds to every worker, and the task's deliverable was the full 71-row list itself, so the Coordinator re-imported every row at synthesis regardless of routing. The skill's artifact rule now states this limit: under roughly 100 rows, or when the deliverable is the rows, compact chat returns win end to end; artifact routing pays on larger populations and summary-shaped deliverables.

Run F repeated run E's exact setup after the skill gained Coordinator-context rules (artifact-routed returns, mechanical merge). The protocol fired fully again: pre-pass, 6 shards, parallel workers at about 133k input each, a second-rater pass, final counts SAFE 68 / RISKY 3 / UNCLEAR 0, about 109 s end to end.

Two measured debits. First, the Coordinator's cost did not clearly fall: its token record could not be cleanly separated from other chats active in the same minutes, and structurally the saving never engaged - the artifact-routing threshold was written per shard (over about 30 rows), every shard held only 11 to 12 rows, so all 71 rows still flowed through the Coordinator's chat. The rule has been rewritten to trigger on total population size instead. Second, label quality regressed against run E (agreement 61 of 71): this time both rater passes shared the same one-line heuristic for the contested fails-open class, so no disagreement surfaced for the Coordinator to adjudicate. A second rater only verifies when it can actually disagree, so the skill now requires briefs to carry the deciding question for contested classes, not just label definitions. Both fixes went into the skill and were re-verified as run G, above.

## Benchmark 4 — large population on CPython (2026-12-03)

Population: CPython `Lib/` (test paths excluded) — 764 files, 361,950 lines, **533
`except: pass` sites** (7.5× benchmark 3's population), same SAFE/RISKY/UNCLEAR
classification task, three conditions run in fresh chats.

| Condition | Time | Total tokens | Coordinator share | Final labels |
|---|---|---|---|---|
| Single agent (subagents explicitly forbidden) | ~170s | **2.07M** | — | SAFE 523 / RISKY 3 / UNCLEAR 7 |
| Fleet, skill invoked | ~151s | 5.32M | 27.6% of input | SAFE 523 / RISKY 6 / UNCLEAR 4 |
| Fleet, **not invoked — self-adopted** | ~175s | ~5.65M | ~33% | SAFE 521 / RISKY 6 / UNCLEAR 6 (pre-adjudication) |

Findings:

- **No cost crossover at 533 items.** The single agent stayed cheaper (2.07M vs
  5.32M) and no slower, because it also scripts its reading (batched snippet
  extraction) and keeps rounds low. The fleet's per-worker fixed cost is the
  floor. The hypothesis "fleets win on cost at scale" is **not supported** up
  to ~500 items for this task shape.
- **Coordinator share does dilute with scale:** 56% of input (run E, 71 items)
  → 42% (run G) → 27.6% here. The coordinator cost is roughly constant; the
  worker total grows with the population.
- **Auto-adoption fired at scale.** The uninstructed chat declared the skill
  itself and ran the full protocol; at 71 items it never did (runs B–D). Task
  scale, not wording, appears to be the trigger.
- **Inter-run reliability is high:** first-pass agreement between the two
  independent fleet runs was 524/533 (98.3%); single-vs-fleet agreement
  97.6–97.9%. All disagreements sit in ~13 known boundary items.
- **Judgment depth differs where it matters.** On contested user-facing items
  (idlelib open/edit/rename failures) both fleet runs committed to RISKY; the
  single agent hedged UNCLEAR on the same three, and its reasons were visibly
  templated. The fleet found RISKY 6 vs the single agent's 3.
- Scope note: the fleet's pre-pass read "paths containing test" as a substring
  (excluding `unittest/`, `idle_test/`), fixing the population at 533 vs a
  component-exact count of 545 — a defensible reading of the task text, and a
  reminder that coverage is only as good as the manifest's scope definition.

## Benchmarks 5–6 — the three modes on the CPython population (2026-12-04)

Same 533-item classification population as benchmark 4, two further conditions
that became the skill's **economy** and **ultrafast** modes (benchmark 4's fleet
is **balancer**):

| Mode / condition | Time | Total tokens | Labels |
|---|---|---|---|
| **Economy**: script-built snippet pack (~37k tokens), one agent, large batches, verdicts to file | **55s** | **1.23M** | SAFE 523 / RISKY 6 / UNCLEAR 4 |
| Balancer (bench 4, fleet + second rater + adjudication) | 151s | 5.32M | SAFE 523 / RISKY 6 / UNCLEAR 4 |
| **Ultrafast**: 24 workers, one-turn bulk spawn, ~23 items each, no second pass | 69s | 5.75M | SAFE 523 / RISKY 4 / UNCLEAR 6 |
| Single free-form agent (bench 4 control) | 170s | 2.07M | SAFE 523 / RISKY 3 / UNCLEAR 7 |

Findings:

- **Economy dominated both axes.** Preparing the evidence centrally (one
  snippet per item) removed the two real cost drivers — the single agent's
  self-extraction rounds and the fleet's coordination rounds. Its final labels
  were **identical to balancer's adjudicated output**, minority sets included;
  against balancer's first pass it agreed 529/533, and the 4 differences were
  exactly the items balancer's adjudication later flipped to economy's answer.
- **Ultrafast lost to economy on light items.** 24 workers × ~212k input each
  for 23 items apiece is nearly all fixed cost, and the coordination floor
  (bulk spawn + 24 handoffs + merge ≈ 30–60s) exceeded the judging time it
  saved. Labels were also slightly worse: snippet-only workers missed 2 of the
  6 RISKY items and hedged 4 extra UNCLEARs where the snippet window cut off
  context the economy pass resolved by opening the original file.
- **Mode guidance that follows:** economy is the default for judgment and
  extraction populations; balancer buys verification at ~4x cost; ultrafast is
  rational only when per-item work is heavy enough (minutes per item) that
  worker time dwarfs the coordination floor, or under a hard deadline.
- The skill now ships these as named modes (economy / balancer / ultrafast)
  with mode selection up front; the fleet protocol below remains balancer's
  playbook.

## Benchmark 7 — heavy per-item investigation on Django (2026-12-04)

Task shape chosen to be ultrafast's home turf: classify 96 Django functions
that have no in-package references (dead code? public API? dynamically
reached?) — each item needs repo-wide investigation across 533k lines of code
plus tests and docs (template-tag registration under other names, signal
receivers, `__all__`, documentation). Stratified sample of a mechanically
extracted population of 407 candidates.

| Condition | Time | Total tokens | Labels (PUBLIC/INTERNAL/TEST-ONLY/DYNAMIC/DEAD) |
|---|---|---|---|
| Single agent, scripted investigation | 148s | **1.98M** | 17 / 39 / 4 / 36 / 0 |
| **Ultrafast**: 24 workers × 4 items, free investigation | **71s** | 7.69M | 26 / 39 / 4 / 27 / 0 |

Findings:

- **Ultrafast finally wins on time: 2.1× faster, at 3.9× the tokens.** Heavy,
  item-specific investigation is the first measured task shape where worker
  time clearly exceeds the coordination floor.
- **The win is capped by duplicated shared work.** The serial agent amortizes
  investigation passes — one repo-wide grep answers many items at once. The 24
  workers re-ran equivalent passes independently (~294k input per worker for 4
  items). Fleets duplicate shareable investigation; serial amortizes it.
  Ultrafast's edge grows only when per-item work is deep *and* item-specific.
- **The serial agent's quality was high.** All 9 apparently-unreferenced items
  it refused to call DEAD were in fact alive via registration under a different
  name (`do_filter` → `"filter"`) or as signal receivers — verified by hand.
  DEAD 0 in both conditions is the true answer for this population.
- **Agreement 85/96 (88.5%), and 9 of the 11 disagreements are one label-design
  ambiguity**: documented template filters are both PUBLIC (documented API) and
  DYNAMIC (reached by template string). The task defined no precedence; the
  serial agent chose mechanism, the workers chose documentation status. With a
  precedence rule the conditions agree ~98%. Label sets for judgment tasks
  need precedence rules for overlapping categories — a brief-design lesson,
  recorded here because it masquerades as a quality difference.

## Benchmark 8 — economy pushed to its limit (2026-12-04)

Same 533-item CPython population as benchmarks 4–6. Two squeezes applied to
economy at once: (1) a deterministic pre-label layer — 4 pattern rules
(ImportError fallback, GeneratorExit/StopIteration control flow, file-removal
cleanup, getattr probe) that mechanically settled **59 items (11%)**, all SAFE,
at 100% precision against benchmark 5's labels; (2) a one-shot protocol for
the remaining 474: read the snippet pack in as few rounds as possible, emit
all verdicts in 1–2 writes, never open an original file.

| Condition | Time | Total tokens | Agreement with bench 5 | RISKY recall (of bench 5's 6) |
|---|---|---|---|---|
| Economy (bench 5, batched) | 55s | 1.23M | — | 6/6 |
| **Economy-extreme (bench 8)** | 63s | **0.82M** | 97.4% (519/533) | **3/6** |

Findings:

- The squeeze bought only **1.5× on cost** (1.23M → 0.82M), not the hoped-for
  3×. Read pagination and the fixed base context resent every round put a
  floor under a single chat at roughly 0.8–1.2M tokens for ~500 items on this
  host, regardless of protocol discipline.
- **Minority recall is what paid.** The one-shot sweep missed 2 of the 6
  decisive RISKY items (both canonical "user action silently lost" cases that
  every batched/fleet run caught) and hedged 5 more items UNCLEAR with
  "not shown in snippet" — a direct cost of forbidding spot-opening of
  originals, which benchmark 5's protocol allowed.
- It also produced 3 novel RISKY claims the other conditions called SAFE;
  spot-checking shows they are defensible-but-weaker readings of genuinely
  murky items, not clear wins.
- **Design consequence for economy mode:** keep moderate batches and
  spot-opening; add the mechanical pre-label layer (it is free and exact);
  do not one-shot a whole population in a single generation pass when the
  minority labels are the product. Economy's practical floor on this host is
  ~1M tokens per 500 light items, and squeezing below it trades away exactly
  the labels that matter.

## Benchmark 9 — economy-mounted ultrafast (2026-12-04)

The hybrid the measurements suggested: economy's front end (mechanical
pre-labels + snippet pack) with ultrafast's back end — the 474-item residue
sharded 16 × ~30 items, workers judging from the pack only, one write each,
mechanical merge.

| Condition | Time | Total tokens | Agreement with bench 5 | RISKY recall |
|---|---|---|---|---|
| Economy (bench 5) | **55s** | **1.23M** | — | **6/6** |
| Economy-extreme (bench 8) | 63s | 0.82M | 97.4% | 3/6 |
| **Economy-mounted ultrafast (bench 9)** | 72s | ~4.25M | 98.7% | 4/6 |
| Ultrafast (bench 6, no pack) | 69s | 5.75M | 98.5% | 4/6 |

Findings:

- **No time win at this scale.** The workers themselves finished within ~45s,
  but bulk spawn + 16 handoffs + merge put the end-to-end at 72s — the
  coordination floor again, roughly 40–70s on this host however the run is
  organized. Economy's 55s stands.
- **A per-worker input floor of ~210k tokens** appeared in every fleet run
  (bench 6: ~212k × 24, bench 9: ~213k × 16, bench 7: ~294k with repo
  investigation). N workers therefore cost ≥ N × 210k before any content —
  the single constant that explains all fleet totals on this host.
- **The recall gap is the snippet-only constraint, not parallelism.** Across
  benches 6, 8 and 9, the same two items (idlelib open/edit actions silently
  lost) were missed by every snippet-only protocol and caught by every
  protocol allowed to open originals (bench 5, balancer). Their snippets
  genuinely under-determine the label. Decisive-item quality tracks
  *spot-opening permission*, not batch size or worker count.
- Where the hybrid should win: populations large enough that serial batching
  takes many minutes (thousands of items), where the fixed coordination floor
  amortizes — with spot-opening restored for undecidable items. Untested at
  that scale; stated as the design's expected niche, not a result.

## Benchmarks 10–11 — trying to perfect economy, and what actually held (2026-12-04)

Two attempts to improve on benchmark 5's economy protocol, same population:

| Run | Addition | Time | Tokens | RISKY (of consensus 6) |
|---|---|---|---|---|
| Economy (bench 5) | — | **55s** | **1.23M** | **6/6** |
| Bench 10 | Pre-labels v2 (19.5%), fact headers, same-rater escalation opening original files | 140s | 2.76M | 4/6 |
| Bench 11 | Pre-labels v2, mechanically flagged escalation dossiers (141 items, full enclosing functions, no file opening) | 85s | 2.40M | 1/6 |
| Balancer (bench 4) | Fleet + independent second rater + adjudication | 151s | 5.32M | 6/6 |

Findings:

- **Every addition cost more than it bought.** Escalation rounds multiply the
  dominant term (rounds × resent context). Opening original files was the
  worst (bench 10); pre-extracted dossiers were cheaper but still doubled
  economy's cost (bench 11).
- **Same-rater escalation is not verification — it can manufacture
  confidence.** Bench 11's second pass flipped 15 UNCLEAR → SAFE, including
  one item (`email/_header_value_parser.py:1164`) where the source itself
  carries an `# XXX: Need to figure out how to register defects` comment and
  four other independent reads said RISKY. A single rater re-reading its own
  work argues itself into a plausible story; it does not check anything.
- **The "recall" yardstick itself needed auditing.** The 6 decisive items
  were re-read from source for this write-up. Two are firm RISKY (one is the
  XXX-comment case; one a rename failure with no feedback path). Four are
  genuinely contested boundary items where reasonable raters split — across
  all runs in this document their labels distribute RISKY/UNCLEAR/SAFE, with
  the cross-run majority matching bench 5's and balancer's sets. Single-rater
  protocols (any economy variant) carry irreducible variance on exactly these
  items; the independent second rater is balancer's irreducible core, and no
  within-one-rater protocol trick replaced it.
- **Economy's final form is benchmark 5 plus the pre-label layer** — the one
  unambiguous win (free, exact, validated). Expected cost ~1.1M tokens / ~55s
  per 533 light items, balancer-grade labels on ~98–99% of items, with
  boundary-item variance as the known, priced-in residue.

## Benchmark 12 — the rounds diet: economy's floor (2026-12-04)

One more economy variant: pre-labels v2 + fact-header pack, but with the
round count structurally capped — the whole pack read in ≤2 reads, all 429
verdicts written in ≤2 appends (two mega-batches), no escalation pass,
spot-opening allowed (used 0 times).

| | Time | Tokens | Agreement vs bench 5 | RISKY |
|---|---|---|---|---|
| Bench 5 (agent-chosen batching) | 55s | 1.23M | — | 6 |
| **Bench 12 (rounds-capped)** | **33s** | **~0.82M** | 98.9% | 4 firm + 2 contested as SAFE |

The rounds diet worked: 1.7× faster and a third cheaper than bench 5 at the
same agreement level. Combined with bench 8 (also ~0.82M, but one-shot and
no spot-opening, which cost recall), the recipe that holds the floor is:
**few large batches (not one shot), spot-opening permitted, no re-judging
pass.** Economy's measured floor on this population is ≈0.8M tokens / ~35s
per 533 light items. Across all five economy variants (benches 5, 8, 10, 11,
12), agreement stays within 98.7–98.9% and the same ~6 boundary items move —
that residue is single-rater variance, and it is now thoroughly priced in.

## Benchmarks 13–14 — does economy generalize beyond review? (2026-12-04)

The optimizations above were all measured on review/classification work.
Two more families, each against a free-form single agent:

**Bench 13 — extraction** (structured records for 218 skills: name,
purpose, category; names mechanically checkable against frontmatter):

| | Time | Tokens | Name accuracy | Coverage |
|---|---|---|---|---|
| Economy (digest pack) | 83s | 1.19M | 149/149 | 218/218 |
| Free-form | 89s | 1.25M | 149/149 | 218/218 |

A tie. The free-form agent self-organized — it batch-read file heads through
the shell, improvising the same pack the protocol would have built. With
short source documents, intake is cheap either way and the pack saves
little. Economy's residual value here is guaranteed coverage, not speed.

**Bench 14 — generation** (write passing pytest suites for 18 stdlib
functions, ≥3 cases each, run pytest and fix until green):

| | Time | Tokens | Tests | Asserts | Pass |
|---|---|---|---|---|---|
| Economy (source pack) | 71s | 1.58M | 63 | 75 | 63/63 |
| Free-form | 76s | 1.19M | 77 | 75 | 77/77 |

Economy did not help; the free-form run wrote more tests and empirically
probed three edge behaviors the pack-only run took from documentation. (The
economy run's token total is partly confounded by pytest-environment
troubleshooting rounds, but even discounting that, there is no win to
claim.)

**The scoping law:** economy's advantage is proportional to the task's
*intake share*. Review/classification is intake-dominated (3.1× faster,
0.59× cost, bench 5 vs 4-S). Extraction over short documents is mixed
(~1.0× — a competent free-form agent converges to pack-like behavior on its
own; the edge grows with item size and population). Generation is
output-dominated — the bottleneck is writing and the verify loop, which no
intake pack touches. The skill's economy claims are scoped accordingly;
making the good pattern *reliable* rather than agent-dependent remains
economy's value even where its measured edge is small.

## Benchmark 15 — structural optimization for generation (2026-12-04)

Same generation task as bench 14 (tests for 18 stdlib functions), with two
structural additions: a **behavior-probe pack** — a script actually calls
each function on a battery of inputs (118 recorded calls) and the pack
carries measured input→output/exception rows next to the source — and a
**script-generated scaffold** (imports + one stub test function per target).

| | Time | Tokens | Test cases | First-run failures | Pass |
|---|---|---|---|---|---|
| Bench 14 free-form | 76s | 1.19M | 77 | 3 expectation corrections | 77/77 |
| Bench 14 source pack | 71s | 1.58M | 63 | 0 | 63/63 |
| **Bench 15S probe+scaffold, serial** | 89s | 1.38M | **133** | 2 (both on cases outside the probe battery) | 133/133 |
| Bench 15F probe pack, fleet ×6 | 77s | 2.68M | 125 | 0 | 125/125 |

Findings:

- **The probe table works as a generation lever — on output density.**
  Writers converted measured rows into tests at roughly double the rate
  (133 cases vs 77 free-form; ≈1.5× cases per token and per second).
  Raw time/tokens did not drop because the extra productivity went into
  volume; on a fixed-quota task the same effect would appear as savings.
  Expectation quality tracked probe coverage exactly: the serial run's only
  two failures were cases the battery had not probed.
- **Fleet generation does not pay at this scale.** 77s ≈ serial's 89s at
  2.3× the tokens (six worker floors plus a coordinator that ingested six
  long reports). Generation items are independent, but 18 items is far
  below the scale where the coordination floor amortizes.
- General rule for generation populations: pre-measure everything about
  the target that a script can measure (behavior, signatures, examples),
  pre-generate the output's mechanical skeleton, and let the agent spend
  its rounds on the judgment residue. This is the generation-side analog
  of the snippet pack — pack *measurements*, not just source.

## Benchmarks 16–17 — scale, and whether the skill fires (2026-12-04)

**Bench 16 — skill-driven economy at 2,004 items.** A fresh agent, told
only to follow this skill's economy mode, audited every pass-only `except`
across three codebases (CPython Lib, Django, AGO BOT; 10,024 except clauses,
~1M lines). Results: **580s, 5.41M tokens, full coverage** — its enumeration
was *better* than the independent AST check used to verify it (it handled
3.16-dev syntax and unparseable fixtures with a text fallback; Django and
BOT counts matched exactly). It found 3 genuine RISKY items in AGO BOT that
no earlier run had labeled. But two failures matter:

- **Per-item efficiency got worse, not better** (≈2,700 tokens/item vs
  bench 12's ≈1,540): the agent spent its rounds inventing pipeline
  infrastructure and built a ~2MB pack. Self-construction overhead is the
  dominant term at this scale.
- **Its self-invented pre-label rules covered 92.5% of the population
  unvalidated** — and the six known decisive CPython items came out
  SAFE×4 / UNCLEAR×2, RISKY 0. Rule overreach at scale silently converts
  the decisive minority into mechanical SAFE labels. This is the failure
  the validated-rules discipline exists to prevent, and the skill now
  states it as a hard gate (below).

**Bench 17 — does the skill need to be invoked?** 92 `print()` calls in
AGO BOT, classified with and without naming the skill. The unnamed agent
self-organized (AST enumeration, same labels, including the single DEBUG)
and was *faster and cheaper* (54s / 0.72M) than the skill-following run
(84s / 0.81M) — identical output. At ~100 items, reading the skill costs
more than it saves; the protocol's value concentrates at populations
where free-form roaming actually degrades (533+) and in its guardrails
(mode choice, validated rules, no one-shot, no same-rater escalation).

## Benchmark 18 — one-shot, retried with the full recipe (2026-12-04)

Bench 8's one-shot failure left a "never one-shot" rule. Retested with
everything bench 8 lacked (pre-labels v2, fact headers, spot-opening
allowed): one read, one write for all 429 residue items.

| | Time | Tokens | Labels |
|---|---|---|---|
| Bench 12 (2 mega-batches) | 33s | ~0.82M | RISKY 4 firm, 98.9% agreement |
| Bench 18 (one-shot) | 62s | ~0.85M | **Identical to bench 12, item for item** |

One-shot did not degrade this time — bench 8's failure was its other
deficits (no fact headers, spot-opening forbidden), not the single
generation. But one-shot also did not *win*: tokens tie, and wall time
worsened because one giant verdict generation is a single long output.
Conclusion: batch count between one and a few is not the lever once the
pack carries facts and spot-opening is allowed; the floor for this
population is ~0.82M tokens and ~35–60s per 533 items, set by the pack
itself, the session floor, and one full pass of verdict generation. The
skill's one-shot prohibition is revised accordingly.

## What this does and does not show

- The first bench shows fan-out buying wall-clock time on per-item reading work, at equal measured accuracy, on a population of 24. It does not show an accuracy improvement, and it did not measure token cost.

- The second bench measures token cost on a real repository, and the honest summary is: 1.4x faster, 7.7x the tokens, identical accuracy, with the token multiplier dominated by per-worker context inheritance on this host.

- One run per condition, one host, one model family. Re-run it on your own population before quoting the ratios.
