# TokenTrim — Prompt Compressor & Constraint Verifier

**Author:** Johnson Pillai (Roll No: 150096724110) · **Course:** B.Tech CSE, ITM Skills University  
**Assignment:** Prompt Reducer  
**Repository:** https://github.com/Johnson0026/tokentrim

TokenTrim compresses verbose LLM prompts using three side-by-side strategies while automatically verifying that every critical rule, number, entity, and formatting constraint remains intact.

---

## Core Capabilities

- **Three Compression Strategies (`engine/strategies.py`)**:
  - **Trim**: Deterministic, zero-LLM pass using phrase rules (`engine/rules.py`) and Jaccard duplicate-sentence removal while masking quotes, URLs, and code blocks.
  - **Rewrite**: Single-shot LLM compression on Groq (`gpt-oss-120b`) instructed to preserve all constraints.
  - **Anchor**: Hybrid pipeline combining Trim, constraint-anchored extractive pruning (`engine/extractive.py`), LLM polishing with the extracted checklist, and automated repair.
- **Constraint Extraction & Verification (`engine/constraints.py`)**: Regex-based extraction of `RULE`, `NUMBER`, `ENTITY`, and `FORMAT` items, verified with exact/normalized checks, polarity-aware lexical matching, and an optional LLM second opinion with verified evidence quotes.
- **Exact Token & Cost Ledger (`engine/tokens.py`)**: Uses the bundled `o200k_base` `tiktoken` vocabulary to compute exact token savings, payback call count, and monthly cost reduction.
- **Equivalence Output Test**: Runs both the original and compressed prompts against a sample user message and scores response equivalence (0–10) with randomized ordering.

---

## Project Structure

| Path | Purpose |
|---|---|
| `api/index.py` | FastAPI backend (`/api/reduce`, `/api/test`, `/api/docs`) |
| `engine/constraints.py` | Constraint checklist extraction and verification |
| `engine/rules.py` | Deterministic phrase-trimming and deduplication rules |
| `engine/extractive.py` | Novelty × density sentence scoring for Anchor pruning |
| `engine/strategies.py` | Trim, Rewrite, and Anchor orchestration |
| `engine/tokens.py` | Offline `o200k_base` token counter |
| `public/` | Blueprint-themed web UI (`index.html`, `styles.css`, `app.js`) |
| `tests/test_engine.py` | Unit tests for the compression and verification engine |

---

## Running Locally

```bash
git clone https://github.com/Johnson0026/tokentrim.git
cd tokentrim
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt uvicorn
export GROQ_API_KEY="your_groq_api_key"
uvicorn api.index:app --port 8000
```

Open `http://localhost:8000` in your browser.
