# domain-ml: Domain-Knowledge Prefix Documents

> Real machine-learning domain documents for context-prefix construction

## What This Is

Part of [mlcosplay](../README.md) - the grounding-frame repository. Where the frame in the repo root answers **who** the agent is (identity, relationship, methodology in ~300 tokens), this folder answers **what the agent knows** (the domain itself, at thousands of tokens).

The two layers complement, they don't compete. The frame carries no domain content; the domain documents carry no identity. Stack them.

These are real specimens - the actual domain knowledge used internally alongside the [mlpoking](https://github.com/cepunkt/mlpoking) framework, showing how the theory translates into a working prefix.

## The Loading Regimes

Prefix construction in practice has moved through three regimes:

1. **Static frame** - one compact grounding block, tuned and frozen
2. **Appended documents** - relevant material placed in the prefix, curated per use
3. **Dynamically loaded context** - the agent loads what it needs on demand (the emerging "skills" pattern, now widely adopted)

The documents here are specimens of regime 2: complete, self-contained domain serializations placed in the prefix as a whole.

## The Documents

Eight files: the same ML domain, serialized in four formats, each in two tiers.

| Format | Style | Base (slim always-load extract) | Full (complete domain load) |
|--------|-------|--------------------------------|----------------------------|
| **plist** | bracket blocks, `//`-separated values | [`plist_base.md`](plist_base.md) | [`plist_full.md`](plist_full.md) |
| **telegraphic** | bold-lead bullets, prose-compressed | [`telegraphic_base.md`](telegraphic_base.md) | [`telegraphic_full.md`](telegraphic_full.md) |
| **axiomatic** | numbered axioms, `::`-separated | [`axiomatic_base.md`](axiomatic_base.md) | [`axiomatic_full.md`](axiomatic_full.md) |
| **toon** | [TOON](https://github.com/toon-format/toon)-spec structured serialization | [`toon_base.md`](toon_base.md) | [`toon_full.md`](toon_full.md) |

The tiers differ in coverage, not just trimming: `base` carries the load-bearing operator and vocabulary for light-weight contexts; `full` carries the complete domain including derivations, observation shelves, and engineering doctrine.

## Test Status

The four formats are staged for A/B comparison (retention of load-bearing content, token cost, behavioral drift under load). **No conclusive results yet** - internal use predates formal measurement. The question of optimal prefix length remains open; there is currently no accepted measurement instrument for it.

If you want to test them: they are complete and self-contained, free to use. Results are welcome.

## Background

- **[The grounding frame](../README.md)** - the I/You/We/What/How/Lingo layer this stacks with
- **[mlpoking](https://github.com/cepunkt/mlpoking)** - the theory: why positioning works, constraint topology, traversal economics
- **[mlrp](https://github.com/cepunkt/mlrp)** - application to fiction/roleplay systems

Licensed Apache 2.0 - see the repository [LICENSE](../LICENSE) and [NOTICE](../NOTICE).
