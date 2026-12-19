# Python for AI

A collection of beginner Python exercises and small experiments that build familiarity with language fundamentals, HTTP APIs, data handling, and introductory LLM calls. It is a learning repository, not one integrated AI application.

## What is included

- Python fundamentals: lists, tuples, sets, dictionaries, functions, classes, inheritance, and simple algorithms.
- API examples using `requests`, including sample weather/API calls.
- Introductory LLM examples using `langchain-openai`.
- Small data-analysis exercises with pandas and local CSV/JSON files.
- A Streamlit login example.

## Learning workflow

```mermaid
flowchart LR
    P[Python fundamentals] --> A[HTTP and API calls]
    A --> D[Data analysis exercises]
    A --> L[Introductory LLM calls]
    D --> R[Local CSV and JSON outputs]
```

Each script is independent; there is no shared application entry point or orchestrated pipeline.

## Project structure

```text
.
├── *.py                 # Standalone language, API and LLM exercises
├── data/                # Example weather CSV inputs
└── sales-analysis/      # Small pandas CSV analysis exercise
    ├── analyzer.py
    ├── helpers.py
    ├── data/
    └── output/          # Example generated output files
```

## Setup and usage

Requires Python 3.10 or newer.

```bash
git clone https://github.com/omkars0044/python-for-ai.git
cd python-for-ai
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python apicall.py
```

Run other examples individually, for example `python sales-analysis/analyzer.py` or `streamlit run login.py`. Some examples call public APIs and require network access. The LLM scripts require your own provider credentials; the checked-in sample values are placeholders. Do not add real keys to source files.

## Dependencies and configuration

`requirements.txt` lists direct third-party dependencies used across the exercises. Most scripts use only Python's standard library. The repository does not have a unified `.env`-based configuration layer.

## Error handling and security

- These are educational examples and do not consistently set request timeouts, validate API responses, or handle failures.
- Do not use real credentials in source files or submit sensitive input to external APIs.
- Example data and output files are for local learning; review them before replacing them with real data.

## Testing and evaluation

No automated test suite is included. Run each script with safe sample inputs and check its output. API-dependent examples can fail when providers, network access, or external response formats change.

## Limitations and future work

- No packaging, shared configuration, test framework, or project-level CLI is implemented.
- Add small tests for pure functions, move provider configuration into environment variables, and separate generated outputs from committed sample data.

## License

No license file is present. All rights are reserved unless the repository owner adds a license.
