# Literary Consistency Checker

## Overview
This project is an advanced **Retrieval-Augmented Generation (RAG)** pipeline designed to verify the consistency of character backstories against full novel texts. It utilizes a two-stage retrieval process and a semantic judge to validate claims against narrative constraints.

## Features
- **Hybrid Retrieval**: Combines semantic search (`sentence-transformers/all-MiniLM-L6-v2`) with entity-based boosting.
- **Concurrent Processing**: efficient multi-threaded verification of claims.
- **Fact-Checking Persona**: Uses Google Gemini 1.5 Pro to act as a strict literary judge.

## Installation

### 1. Prerequisites
- Python 3.8+
- A Google Cloud API Key (for Gemini)

### 2. Install Dependencies
Run the following command to install the required Python packages:

```bash
pip install -r requirements.txt
pip install sentence-transformers scikit-learn
```

### 3. Environment Setup
You must set your **Google API Key** as an environment variable.

**Windows (PowerShell):**
```powershell
$env:GOOGLE_API_KEY='your-actual-api-key-here'
```

**Linux/macOS:**
```bash
export GOOGLE_API_KEY='your-actual-api-key-here'
```

Alternatively, you can create a `.env` file in the project root:
```env
GOOGLE_API_KEY=your-actual-api-key-here
```

## Usage

1.  **Prepare Data**:
    - Place your book text files (`.txt`) in `data/books/`.
    - Ensure `data/test.csv` contains the claims you want to verify.

2.  **Run the Pipeline**:
    ```bash
    python main.py
    ```

3.  **View Results**:
    - The script will generate `results.csv` containing the consistency verdicts and detailed rationales.

## File Structure
- `main.py`: Main execution script.
- `reasoner.py`: Core RAG and LLM logic.
- `pathway_ingest.py`: Data ingestion utilities.
- `data/`: Directory for input books and CSVs.
