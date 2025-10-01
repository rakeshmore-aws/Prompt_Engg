# Prompt Engineering in Insurance — Jupyter Notebook README
## Overview
**Project:** Prompt Engineering in the Insurance Industry — reproducible Jupyter notebook implementing an experimental pipeline for evaluating prompt strategies (Baseline, Template, Domain-RAG) on synthetic insurance tasks.
**Notebook file:** `prompt_engg.ipynb`
**Purpose:** Provide a ready-to-run, fully-documented notebook that:
- Generates synthetic insurance claim data
- Defines prompt templates (Appendix A simplified)
- Implements mock and optional live LLM calls (OpenAI example)
- Simulates a retrieval-augmented generation (RAG) step
- Runs experiments comparing prompt strategies
- Produces evaluation metrics and renders figures (flowchart, results table)
- Saves sample outputs for inspection
---
## Contents
- `prompt_engg.ipynb` — main reproducible notebook
- Generated outputs (when you run the notebook):
  - `prompt_lifecycle.png` and `prompt_lifecycle.svg` — flowchart of the prompt lifecycle
  - `results_table.png` — rendered quantitative results table
  - `sample_outputs.json` — an example of inputs and model outputs saved by the notebook
---
## Prerequisites
- Python 3.8+
- Recommended packages (install via pip):
  - `openai`, `python-dotenv`, `graphviz`, `matplotlib`, `pandas`, `nbformat`
- System dependency:
  - Graphviz (for rendering flowchart). Install with your OS package manager:
    - Ubuntu/Debian: `sudo apt-get install graphviz`
    - macOS (Homebrew): `brew install graphviz`
- (Optional) OpenAI API key if you want to run live LLM calls
--
## Installation
1. Clone or download the repository files (or copy the notebook JSON into `prompt_engineering_insurance.ipynb`).
2. Create and activate a Python virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows
``
3. Install Python dependencies:
```bash
pip install openai python-dotenv graphviz matplotlib pandas nbformat
```
4. Install Graphviz (system package), if not already installed:
- Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install graphviz
```
- macOS (Homebrew):
```bash
brew install graphviz
```
---
## Configuration
Create a `.env` file in the same directory (optional, required only for live API calls):
```
OPENAI_API_KEY=sk-...
``
Alternatively, set `OPENAI_API_KEY` as an environment variable.
---
## Usage
1. Start Jupyter Lab / Notebook:
```bash
jupyter lab
# or
jupyter notebook
```
2. Open `prompt_engineering_insurance.ipynb`.
3. Notebook workflow:
- **Cell:** Environment check / API key load  
  - Ensure `OPENAI_API_KEY` detected if you plan live calls.
- **Cell:** Synthetic data generation  
  - Generates `n` synthetic claim vignettes. Modify `n` as desired.
- **Cell:** Prompt templates  
  - Contains `BASELINE_PROMPT`, `TEMPLATE_PROMPT`, and `DOMAIN_RAG_PROMPT`. You can replace or extend these templates.
- **Cell:** Mock retrieval  
  - `mock_retrieval()` simulates a retrieval step. Replace with a real vector DB retrieval for production (e.g., FAISS, Chroma, Pinecone).
- **Cell:** LLM call wrapper  
  - `USE_LIVE_OPENAI = False` by default (safe demo, zero-cost).  
  - To enable live calls, set `USE_LIVE_OPENAI = True` and ensure the API key is configured.
  - For live calls, change `MODEL_NAME` to a model available in your account (e.g., `gpt-4o-mini`, `gpt-4o`, or another provider's model).
- **Cell:** Experiment loop  
  - Runs experiments comparing the three prompt strategies across synthetic claims.
  - Produces `results` and `summary`.
- **Cell:** Visualization and outputs  
  - Renders `prompt_lifecycle.png` (flowchart) and `results_table.png` (results table).
  - Saves `sample_outputs.json` for inspection.
---
## Safety & Cost Considerations
- _Always_ de-identify real customer data. The notebook uses synthetic data by default.
- When using live LLM calls:
  - Use low `temperature` (0–0.2) for reproducible results.
  - Limit `max_tokens` to reduce cost.
  - Run small batches first and monitor usage/cost in your provider console.
  - Ensure you have organizational approval to send any data to an external API.
- The notebook includes a `mock` mode for safe experimentation without API costs.
---
## Extending the Notebook
- Replace `mock_retrieval()` with a real embedding-based retrieval pipeline:
  - Use `sentence-transformers` or provider embeddings; index with FAISS/Chroma/Pinecone.
  - Return top-k passages in `Retrieved_Documents` for Domain-RAG prompts.
- Replace `call_model()` mock with the OpenAI / vendor SDK:
  - Already implemented as an optional live call in the notebook.
  - Parse model responses robustly (handle non-JSON outputs, retries, timeouts).
- Improve hallucination detection:
  - Extract facts/entities from outputs and verify against retrieved docs.
  - Compute hallucination score per output.
- Replace synthetic dataset with de-identified historical claims (subject to approvals).
- Add SME ratings collection:
  - Export outputs to a CSV/Google Sheet for SME annotation (helpfulness, compliance).
  - Import SME ratings and compute human-evaluation metrics.
---
## File Layout (recommended)
```
/project-root
├─ prompt_engineering_insurance.ipynb
├─ .env                # optional, contains OPENAI_API_KEY
├─ prompt_lifecycle.png
├─ prompt_lifecycle.svg
├─ results_table.png
├─ sample_outputs.json
└─ README.md           # (this file)
```
---
## Example Commands
- Run notebook (from project root):
```bash
jupyter notebook prompt_engineering_insurance.ipynb
```
- Render DOT to PNG (if you adapt the DOT file separately):
```bash
dot -Tpng prompt_lifecycle.dot -o prompt_lifecycle.png
```
---
## Troubleshooting
- Graphviz errors:
  - Ensure the Graphviz system package is installed and on your PATH.
  - In some environments you may need to restart Jupyter after installing Graphviz.
- OpenAI errors:
  - Verify `OPENAI_API_KEY` is set and valid.
  - Check API quotas and model availability in your account.
- JSON parsing errors from model outputs:
  - Models sometimes return non-JSON text. Wrap parsing in try/except and add cleaning logic (e.g., extract JSON substring).
---
## Reproducibility Notes
- The notebook uses a fixed seed for synthetic data (`seed=42`) for reproducibility; change seed for different data.
- Set `USE_LIVE_OPENAI = False` for deterministic mock runs. Live LLM runs may be nondeterministic; use low temperature and fixed prompt templates to reduce variance.
---
## License & Attribution
- You may adapt and reuse this notebook for research and internal evaluations.
- If you publish results based on this code, please acknowledge the original authorship (adapted from prompts and templates provided in the research materials).
---
## Contact / Support
If you need assistance adapting the notebook, integrating a vector DB, or implementing improved hallucination checks, reply here describing your environment (language model provider, preferred embedding/vector DB) and I can provide tailored code snippets.
--- 
**End of README**