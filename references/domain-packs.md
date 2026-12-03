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

## Index

- No packs registered yet. Add one line per pack: name, domain, and the sharding unit it uses.
