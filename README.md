# Breast Cancer Data Pipeline — MySQL to PostgreSQL ETL

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![ETL](https://img.shields.io/badge/Workflow-ETL-success) ![Databases](https://img.shields.io/badge/Databases-MySQL%20%7C%20PostgreSQL-blue)

A Python ETL pipeline designed to extract breast-cancer dataset records from a source **MySQL** database, transform data in chunks and load the results into **PostgreSQL**. Pagination and chunking are used to bound extraction memory.

> This is a data-engineering demonstration. It does not provide clinical analysis or medical advice.

## Architecture

```mermaid
flowchart LR
 A[MySQL source] --> B[Pagination and chunk extraction]
 B --> C[Python transformation]
 C --> D[Cleaning and type normalization]
 D --> E[PostgreSQL batch load]
 E --> F[Target tables]
```

## Components
- `task/main.py` — ETL orchestration.
- `task/pagination.py` — source connection and paginated/chunked extraction.
- `task/transform.py` — cleaning and schema transformation.
- `task/load.py` — target database loading.
- `task/test.py` — connection/module diagnostic or test script.
- `task/pyproject.toml` — project configuration.

## Requirements
- Python version compatible with `task/pyproject.toml`.
- MySQL source database and credentials.
- PostgreSQL target database and credentials.
- Network access between the runner and both databases.

## Setup
Clone the repository:

```bash
git clone https://github.com/M-Abdullah-Shahzad/Breast_cancer_pipline-.git
cd Breast_cancer_pipline-
cd task
```

Create and activate a virtual environment:

```powershell
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
python -m venv .venv
source .venv/bin/activate
```

Install dependencies using the project's configuration. If `pyproject.toml` defines a standard pip-installable project:

```bash
python -m pip install .
```

Check the project's actual dependency manager and environment-variable names before execution; never commit database credentials.

## Run
From the `task/` directory, inspect the configuration and then run:

```bash
python main.py
```

Configure source and target connection settings as required by the code. Use a development database and a small test dataset first.

## Validation and test cases

The repository includes `task/test.py`; inspect its contents to determine whether it is a pytest suite or a diagnostic script. Suggested checks:

| Test | Expected result |
|---|---|
| Source connection | MySQL connection succeeds with valid credentials |
| Pagination | Consecutive chunks contain no unintended gaps/duplicates |
| Transform | Expected columns and data types are produced |
| Target connection | PostgreSQL connection succeeds |
| Load | Transformed rows are inserted into target schema |
| Failure handling | Database errors are surfaced without silent partial success |
| Re-run | Duplicate handling follows the pipeline's documented policy |

No test pass is claimed by this documentation update.

## Data handling and limitations
Use synthetic or approved data for development. Apply access controls to database credentials and restrict access to exported datasets. Since the project uses a breast-cancer dataset, do not infer clinical meaning from the ETL pipeline itself.

## Improvements
Add an explicit `.env.example`, schema diagram, row-count reconciliation, structured logging, idempotent load strategy and isolated database tests.

## License
No license is declared.
