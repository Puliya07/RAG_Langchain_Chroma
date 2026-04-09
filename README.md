# RAG with LangChain + Chroma (Notebook Pipeline)

This repository contains a notebook-based Retrieval-Augmented Generation (RAG) system built with:

- LangChain
- Chroma vector database
- OpenAI embeddings + chat model
- Local PDF ingestion and chunking

The main implementation lives in:

- `pipeline.ipynb`

## What This System Does

The pipeline performs the following steps:

1. Loads PDF documents from a local directory.
2. Splits documents into chunks (`chunk_size=400`, `chunk_overlap=80`).
3. Builds a local Chroma vector store under `RAG_Langchain_Chroma/chroma_db/`.
4. Retrieves top-k relevant chunks for a query.
5. Filters chunks by relevance score.
6. Sends the grounded context to an OpenAI chat model and returns:
   - Answer text
   - Source document paths

## Project Structure

```text
RAG_Langchain_Chroma/
    ├── pipeline.ipynb              # main notebook pipeline
    └── chroma_db/                  # persisted Chroma DB used by notebook
    └── README.md
```

## Requirements

- Linux/macOS/Windows
- Python 3.13 (based on current local environment)
- OpenAI API key

Dependencies are pinned in `requirements.txt`.

## Setup

### 1) Activate your virtual environment

```bash
source venv/bin/activate
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Configure environment variables

Create a `.env` file in the workspace root:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

## How To Run

Open and run the notebook:

- `RAG_Langchain_Chroma/pipeline.ipynb`

Execute cells in order.

### Important notebook parameters

In the notebook, update:

- `DATA_PATH = "path_to_pdf_directory"`

Set this to the folder containing your PDF files.

The Chroma persist path is created automatically:

- `CHROMA_PATH = <workspace>/RAG_Langchain_Chroma/chroma_db`

### Query configuration

The notebook exposes these tunables:

- `RETRIEVAL_K = 5`
- `RELEVANCE_THRESHOLD = 0.7`
- `MIN_RELEVANT_CHUNKS = 2`
- `LLM_MODEL = "gpt-4o-mini"`
- `LLM_TEMPERATURE = 0`

Example query variable:

- `query_text = "what are the different types of anomalies in time series data?"`

## Expected Output

The final query cell returns:

- A concise grounded response
- A `Sources` list derived from document metadata

If too few relevant chunks are found, it returns:

- `Unable to find enough high-confidence matches in the vector store.`

## Troubleshooting

### 1) SQLite / Chroma write issues

If you see errors like SQLite code 14 (`unable to open database file`):

- Ensure `CHROMA_PATH` is writable.
- Use an absolute path for `persist_directory`.
- Remove stale `chroma_db/` and regenerate the store.

The notebook already includes safeguards:

- Clears shared Chroma client cache before rebuild.
- Recreates the persist directory.
- Checks write permission before writing.

### 2) Empty or weak retrieval

- Lower `RELEVANCE_THRESHOLD` (for example, `0.6`).
- Increase `RETRIEVAL_K`.
- Ensure your PDFs actually contain the target topic.

### 3) API/authentication errors

- Confirm `.env` exists and contains `OPENAI_API_KEY`.
- Re-run the `load_dotenv()` / generation cells.

## Notes

- The project is notebook-first (no CLI app yet).
- The vector store is rebuilt from scratch when generating data.
- Keep sensitive keys out of version control.

## Next Improvements (Optional)

- Add a Python script entrypoint (non-notebook pipeline).
- Add query evaluation metrics and retrieval diagnostics.
- Add metadata-aware filtering (file, page, section).
- Add tests for chunking and retrieval behavior.
