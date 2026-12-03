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

- The final report states coverage as completed, failed, and never started.

- No worker result entered the final answer unverified on a load-bearing claim.

## Method

- Run each prompt with and without the skill and compare behaviour, following the eval loop Anthropic's skill-creator uses: roughly 20 trigger cases, a held-out split for description edits, and a rewrite only when a case actually fails.
