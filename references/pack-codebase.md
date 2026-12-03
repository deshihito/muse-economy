# Codebase Pack

- Load this file for codebase runs: audits, migrations, multi-file changes, and repo-wide checks.

## Population

- The population is every file in scope, enumerated mechanically from a file listing such as `git ls-files` or the module tree, never from memory or from the files the Coordinator happens to know.

- For symbol-level runs, the population is every symbol in scope, enumerated from a symbol index or a full-text search index, with one manifest row per symbol.

- Exclude generated code, vendored code, and build output only by a recorded out-of-scope status with its reason, never by silently leaving them out of the manifest.

## Sharding

- Shard by directory or module boundary first, so imports, tests, and ownership stay inside one shard wherever the tree allows it.

- Balance shards by weight, not file count: a shard of a few large or central files outweighs a shard of many small ones, so split heavy modules and merge trivial files such as small configs and docs.

- Never split one file across shards. Every file has exactly one owner at a time.

## Specialized roles

- RepoScout (Scout): maps structure, call sites, and usages for one shard and returns verdict rows, not edits. Tags: search, read, data.

- ImpactScout (Scout): finds downstream dependents of a changed file or public interface across the whole tree. Tags: search, read, measure.

- CodeBuilder (Builder): edits only its own shard's files, in its own worktree or branch when the host allows it. Tags: code, write, read.

- DiffReviewer (Reviewer): checks one shard's diff against its brief and runs its tests, with a clean context. Tags: read, verify, judge, measure.

## Preferred tools

- Prefer `git ls-files`, ripgrep or grep, symbol search, and AST queries over wandering directory listings, and name the exact tools in each brief.

- Prefer the project's own test runner, type checker, and linter as the verification tools, named in the brief with the exact command.

## Done criteria

- An audit shard is done when every manifest file in it has a verdict row, and the finding counts reconcile with an independent recount by search.

- A change shard is done when its tests pass with counts named, the type checker and linter exit clean, and its diff touches only files it owns.

- A migration shard is done when the old pattern's search count in scope is zero and the new pattern's count equals the manifest count for that shard.

## Tier 2 triggers

- Tier 2 (silent): shards with no test coverage, and security, auth, or permission code, where a miss passes without any signal.

- Tier 2 (costly or irreversible): public interface changes, schema changes, and any deletion of files or symbols.

## Shared artifacts and single-writer risks

- These shared artifacts get one named owner for the whole run: lockfiles, package manifests, shared configs, CI workflow files, public interface and index or barrel files, and database schemas.

- A Builder that needs a shared artifact changed reports the needed change to the Coordinator instead of editing it. The Coordinator serializes all shared-artifact edits into one final pass.

- Merges between worktrees or branches are Coordinator-only. Workers never merge each other's work.

## Token efficiency without accuracy loss

- Search before reading: grep and symbol search narrow a shard to candidate lines first, and workers read only those ranges instead of whole files.

- Read each file once per run: the first reader writes its findings to an artifact, and later workers receive the reference and line ranges, not file contents pasted into their briefs.

- Return diffs, verdict rows, and counts, never full file contents, unless the Coordinator asks for one specific file.

- Build the manifest and the symbol index once in the first wave and share them by reference with every later wave.

- Stop a shard when its done criteria are checkably met, not when its budget runs out. The criteria, not the spend, decide completeness.

## Generation over many targets

- When the population work is generating artifacts against executable targets (tests for many functions, clients for many endpoints, docs from many schemas), run a **behavior-probe pre-pass** first: a script calls each target on a battery of inputs and records measured outputs and exceptions, and the generation pack carries those measurement rows next to the source. Writers convert measured rows into artifacts instead of guessing expected behavior and burning fix rounds. Measured (bench 15): ~2× the test cases at ≈1.5× cases per token versus free-form generation, with first-run failures only on inputs the battery never probed — so size the battery to the cases that matter.
- Pre-generate the output's mechanical skeleton by script (imports, stubs, boilerplate, one slot per manifest item) and have writers fill slots, so output-side mechanical work costs no agent rounds either.
- Do not fan generation out to a fleet at small scale: at 18 targets a 6-worker fleet matched serial wall time at 2.3× the tokens (bench 15F). Generation fleets pay only when per-item generation is heavy and the population is large enough to amortize the coordination floor.
