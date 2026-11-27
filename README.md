# coral-audit

Anytime-valid sequential adversarial evaluator auditing and iterative Stackelberg invariant hardening for autonomous multi-agent discovery systems (anchored to [CORAL](https://github.com/Human-Agent-Society/CORAL) and the ADRS systems optimization benchmark).

## Scope
- **Tier 1 (Deterministic Hard Invariants):** Runtime and post-condition invariant checkers with property-based fuzzing (`Hypothesis`) targeting zero-tolerance specification bugs (`PRISM`, `Transaction Scheduling`, `EPLB`, `LLM-SQL`).
- **Tier 2 (Anytime-Valid Sequential Auditing):** Predictable betting e-processes (test supermartingales), Ville's inequality Type-I error control under adaptive peeking, and arithmetic-mean e-merging.
- **Iterative Invariant Hardening:** Monotone leader-follower (Stackelberg) invariant promotion against reward hacking and cross-agent exploit propagation.

## Quickstart
```bash
uv sync --extra dev
uv run pytest -v
uv run ruff check .
```
