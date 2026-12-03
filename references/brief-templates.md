# Brief Templates

Load this file when writing briefs for a large or extra-large run, or when a brief has already failed once and needs tightening.

## Standard brief

```markdown
## Assignment
- Objective: <one sentence, self-contained>
- Context: <facts, files, or links this subtask depends on, given as the real thing>
- Not yours: <adjacent parts, and who owns them>
- Tools and sources: <named tools, preferred source types, what to avoid>
- Output: <schema or fixed headings, length bound>
- Artifact: write large output to <location> and return the reference plus a summary of at most <N> lines
- Budget: at most <T> tool calls. If the target does not exist, return "not found" and stop
- Done when: <checkable end state>
- Report: once, to the Coordinator, on completion
- Discoveries: report anything that belongs to the population but is not in your shard, and do not chase it
```

## Scout variant

- Add the source-quality rule: prefer primary sources, and name the source for every load-bearing fact.

- Add the coverage rule: state how much of the assigned population or source set was actually covered.

## Builder variant

- Add the partition rule: the exact file set or item range owned, and a ban on touching anything outside it.

- Add the self-check rule: run the partition's own tests or checks before reporting, and report the result counts.

## Reviewer variant

- Give the Reviewer the output and the original brief, and nothing of the producer's reasoning.

- Ask for a verdict in a fixed shape: pass, or fail with each defect listed against the done criterion it breaks.
