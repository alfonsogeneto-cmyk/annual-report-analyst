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

_Coming soon_