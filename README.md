# mlcosplay: Prefix Artifacts for LLM Steering
> An approach to prompting: explicit artifacts in the prefix, each pulling a separate lever

## The Idea

Prompting by instruction is weak steering. Asking the model nicely doesn't compete with trained defaults - instructions decay, compliance theater follows, drift wins.

The alternative: don't instruct - **position**. Place explicit artifacts in the prefix that define the situation before the first token of conversation. The model doesn't get told what to do; it lands in a context where the wanted behavior is the least-effort continuation.

This repository documents the approach through its practical building blocks: **prefix artifacts as orthogonal levers**. Each artifact class addresses one dimension of the interaction, independently composable with the others:

| Lever | Artifact | Question it settles |
|-------|----------|--------------------|
| **Role assumption** | The Alex protocol ([`examples/alex/`](examples/alex/)) | Whose voice is the model in? |
| **Interaction grounding** | The grounding frame ([`docs/grounding_frame.md`](docs/grounding_frame.md)) | Who are we, what are we doing, how do we work? |
| **Domain knowledge** | Prefix documents ([`domain-ml/`](domain-ml/)) | What does the agent know? |

Orthogonal means separable: you can swap the role without touching the grounding, extend the domain knowledge without redefining the frame. They stack.

## The Problem With Implicit Context

Every human conversation carries implicit grounding:
- Who am I in this exchange?
- Who are you?
- What are we doing together?
- How do we work?
- What vocabulary do we share?

Humans resolve this automatically through social cues, shared history, and cultural context.

LLMs can't. They guess. And they guess wrong - defaulting to "helpful AI assistant," a persona so vague it steers nothing.

**That's why conversations drift.** There's nothing to hold.

## Lever 1: Role Assumption - The Alex Protocol

A role assumption tells the model whose voice it occupies and what to expect from that role.

Tested systematically:

- **14 personality variants** (anime archetypes: tsundere, kuudere, yandere, etc.)
- **Same ~300 token base frame**
- **One paragraph different** (the personality description)
- **Same test prompt** to all variants

**Result:** Distinct, sustained behavioral patterns from a single paragraph change.

The name "Alex" was chosen deliberately - it's the most neutral contemporary name (period-independent, sex-independent). Local LLMs default to it when given "human" with no other context. The name itself doesn't pull toward any trained patterns.

See [`examples/alex/`](examples/alex/) for all variants and the full [response test](examples/alex/alex_substrate_response_test.md).

## Lever 2: Interaction Grounding - The Frame

~300 tokens establishing:

| Element | Question |
|---------|----------|
| **I** | Who is speaking? Identity, role, voice |
| **You** | Who am I talking to? Relationship, context |
| **We** | What's our shared frame? Collaboration, purpose |
| **What** | What are we doing? Domain, task |
| **How** | How do we work? Methodology, approach |
| **Lingo** | What vocabulary do we share? Terms, precision |

This isn't "personality decoration." It's providing the grounding that humans take for granted but LLMs cannot infer.

Full treatment in [`docs/grounding_frame.md`](docs/grounding_frame.md).

## Lever 3: Domain Knowledge - Prefix Documents

When the agent needs domain knowledge, the default reflex is retrieval infrastructure: RAG pipelines, vector databases, embedding indexes.

Often that infrastructure is the wrong size. If the knowledge domain is bounded and stable, a serialized domain document in the prefix does the job - no corpus, no index, no retrieval latency, no relevance-ranking failures. The document IS the database.

[`domain-ml/`](domain-ml/) carries real specimens: one ML domain, serialized in four formats (plist, telegraphic, axiomatic, toon), each in a slim always-load tier and a complete-load tier - staged for A/B testing, with honest status reporting in the [folder README](domain-ml/README.md).

## Why It Works

"Helpful AI assistant" is also a persona - it's just not acknowledged as one. RLHF trained a specific character (agreeable, service-oriented, slightly apologetic) and presented it as "neutral default."

There is no neutral. Every context is a costume. The question is whether you choose your costume consciously or let training defaults choose for you.

Explicit prefix artifacts persist because they provide enough specificity to compete with trained defaults - and because they act before the conversation starts, not after drift has begun.

## Vocabulary Note

These documents use some specialized vocabulary:

| Term | Meaning |
|------|---------|
| Substrate | The context/prompt that establishes grounding |
| Positioning | Configuring context to influence output |
| Frame | The established I/You/We/What/How/Lingo structure |
| Drift | When output reverts to trained defaults over time |

For the deeper mechanical explanation, see [mlpoking](https://github.com/cepunkt/mlpoking).

## Repository Structure

```
mlcosplay/
├── docs/
│   └── grounding_frame.md    # Framework documentation (Lever 2)
├── domain-ml/                # Domain-knowledge prefix documents, 4 formats x 2 tiers (Lever 3)
└── examples/
    └── alex/                  # 14 personality variants + test results (Lever 1)
        ├── SUMMARY.md         # Quick reference for all variants
        ├── alex_neutral.md    # Baseline (no personality)
        ├── alex_ts.md         # Tsundere variant
        ├── alex_ku.md         # Kuudere variant
        ├── ... (12 more)
        └── alex_substrate_response_test.md  # Full experiment documentation
```

## Related Work

- **[mlpoking](https://github.com/cepunkt/mlpoking)** - The theory: why positioning works, constraint topology, traversal economics
- **[mlrp](https://github.com/cepunkt/mlrp)** - Application to fiction/roleplay systems

## License

Apache 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE). Use it, test it, build on it, commercially included. The mechanism repo ([mlpoking](https://github.com/cepunkt/mlpoking)) is CC0 - ideas travel free, artifacts carry the license.

---

*"There is no neutral default. Every context is a costume. Choose yours consciously."*
