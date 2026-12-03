# Verification

Load this file at the synthesis step of any run whose result the user will act on.

## Rubric for merged results

- Factual accuracy: each load-bearing claim traces to a worker artifact or a named source.

- Citation accuracy: each citation actually supports the claim attached to it.

- Completeness: every part of the original request and every shard in the plan is accounted for.

- Source quality: primary sources outrank summaries, and a claim resting on one weak source is labelled as such.

- Done criteria: each brief's done criteria were met, or the shortfall is reported as a shortfall.

## Conflict handling

- List disagreements between workers explicitly in the working notes.

- Resolve each one by opening the underlying artifact or source, never by averaging and never by picking the more confident worker.

- Carry any disagreement that cannot be resolved into the final answer as an open point.

## Revision loop

- Send a failing merged result back at most once by default, with the defects named, to the role that can fix it.

- Re-verify after the revision. A second failure is reported to the user as a failure, with the defects, instead of looping again silently.
