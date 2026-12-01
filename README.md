# Annual Report Analyst

> 🚧 **Work in progress**

A multi-agent RAG system that answers financial questions about public companies using their annual reports (10-K filings).

## Goal

Build and evaluate a question-answering system over long financial documents, measuring how much each improvement helps:

- LLM without documents (baseline)
- Basic RAG (single agent)
- Improved retrieval (metadata filters, hybrid search, reranking)
- Multi-agent system (planner, retriever, calculator, verifier)

## Dataset

[FinanceBench](https://github.com/patronus-ai/financebench) open-source sample: 150 questions about public companies, with verified answers and evidence pages.

License: CC BY-NC 4.0 (non-commercial use).

## Project structure

_Coming soon_

## Results

All versions use the same answering model (`openai/gpt-oss-20b`), the same validated judge (`openai/gpt-oss-120b`) and the same 150 questions.

| Version | Overall | metrics-generated | domain-relevant | novel-generated |
|---|---|---|---|---|
| No RAG (baseline) | 12.7% | 4.0% | 8.0% | 26.0% |
| Basic RAG | _coming soon_ | | | |
| Improved retrieval | _coming soon_ | | | |
| Multi-agent | _coming soon_ | | | |_Coming soon_

## How to run

## How to run

1. Clone the repository and create a virtual environment with **Python 3.11**:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate        # Windows
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your [Groq API key](https://console.groq.com/keys). The other settings have defaults that work out of the box.
3. Run the notebooks in order (`01` → `05`). Long steps are cached and resumable:
   - PDF parsing (notebook 04): ~1.5-2 h on CPU
   - Embeddings (notebook 05): ~1-1.5 h on CPU