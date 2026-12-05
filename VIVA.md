# TokenTrim — Viva Reference

**Author:** Johnson Pillai (Roll No: 150096724110)

## Quick Summary
TokenTrim reduces prompt token count using three strategies (**Trim**, **Rewrite**, **Anchor**) and verifies that every extracted constraint (`RULE`, `NUMBER`, `ENTITY`, `FORMAT`) survives compression.

## Key Design Decisions
- **Exact Token Counting (`engine/tokens.py`)**: Uses `tiktoken` with the bundled `o200k_base` vocabulary rather than character-length heuristics.
- **Trim (`engine/rules.py`)**: Deterministic regex pipeline that masks quotes, code, URLs, and emails, strips filler/politeness, and drops duplicate sentences via Jaccard similarity.
- **Anchor (`engine/extractive.py`, `engine/strategies.py`)**: Protects sentences containing checklist constraints, prunes low-value sentences (`novelty × density < 0.30`), polishes via LLM with the checklist, and repairs any dropped items.
- **Constraint Verification (`engine/constraints.py`)**: Uses normalized exact matching for numbers/entities/formats, polarity-aware lexical matching for rules, and an optional LLM judge that must cite a verified quote.
