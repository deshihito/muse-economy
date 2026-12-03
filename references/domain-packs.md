# Domain Packs

Load this file when a run belongs to a domain that has a pack, or when writing a new pack.

## What a pack is

- A pack is one reference file, named `pack-<domain>.md`, that adapts the generic fleet to one domain without touching the core skill.

- A pack may add: specialized roles (registered in `role-registry.md`), brief variants, preferred tools and source types, domain done criteria, and domain vocabulary for sharding a population.

- A pack may never weaken: the classification gate, the scale table, the single-writer rule, the brief contract, the budget and stop rules, or the never-parallelize list. Throughput dies by collision and by endless runs, in every domain equally.

## Writing a pack

- Start from the population of the domain: name the unit the fleet shards by (files, items, cases, sources), the balanced shard size, and where the population is enumerated from (a listing, an index, a query), so the manifest in `assignment.md` can be built mechanically instead of from memory. A pack that cannot name its population source cannot promise coverage.

- Name the domain's shared artifacts explicitly, because those are where the single-writer rule will bite.

- Name the domain's checkable end states. A domain whose results cannot be checked needs Reviewers with clean context, not more Builders.

- Keep the pack under one file and link it from one line in this index.

## Draft a pack on the fly

- A missing pack never blocks a run. When a domain has no pack, the Coordinator drafts an ephemeral one for the run by answering four questions: where the population is enumerated from, what the sharding unit is, what a checkable end state looks like, and what triggers tier 2.

- Run under the ephemeral pack, and save it as `pack-<domain>.md` afterwards when the domain is likely to recur. Coverage of new domains grows this way, one real run at a time, instead of waiting for packs to be written up front.

## Index

- `pack-research.md` - research runs. Sharding unit: one sub-question or one source set.

- `pack-codebase.md` - codebase audits, migrations, and multi-file changes. Sharding unit: one file or one module.

- `pack-data.md` - record and document processing. Sharding unit: one record batch or one document.
