# RAG Documentation Assistant

**Ask a question about technical documentation and get an answer that points back to the source.**

I built a retrieval-augmented generation pipeline for Markdown documentation. It combines keyword and semantic search so it can find exact API names as well as relevant passages when a question uses different wording. The CLI shows which sections were retrieved and cites the source file and heading in the generated answer.

**Python · LangGraph · ChromaDB · Sentence Transformers · BM25 · OpenAI**

## What I built

| Component | Implementation |
| --- | --- |
| Markdown ingestion | Splits documents at headings and subheadings to keep explanations and code examples together. Embeds the resulting chunks locally with `all-MiniLM-L6-v2` and stores them in ChromaDB. |
| Hybrid retrieval | Combines BM25 keyword matching and vector similarity with Reciprocal Rank Fusion. The CLI prints both rankings and the final shortlist so you can inspect what the model sees. |
| Answer generation | Uses LangGraph to coordinate retrieval, prompt construction and generation. GPT-4o mini is prompted to cite the retrieved sections and say when they lack enough information. |

## What changed when I switched chunking strategies?

I compared fixed-length windows with heading-based splitting on the two MCP documents included in the repository.

| Metric | Fixed-length windows | Heading-based splitting |
| --- | ---: | ---: |
| Total chunks | 83 | 39 |
| Chunks with unmatched Markdown code fences | 34 | 0 |

Heading-based splitting produced **53% fewer chunks** and eliminated the unmatched code fences flagged by the comparison. This measures how well each splitter preserved Markdown structure on the bundled documents.

## Try it locally

Set `OPENAI_API_KEY` in your shell or in a local `.env` file. Then run these commands from the repository root.

```bash
python -m pip install -r requirements.txt
python demo/ingest_structure_based.py
python demo/user_query.py "What is the difference between Stdio and Streamable HTTP?"
```

You can inspect the chunking comparison without an API key by running `python demo/chunking_comparison.py`.

See the [project documentation](Project_Documentation.md) for the architecture and design trade-offs.
