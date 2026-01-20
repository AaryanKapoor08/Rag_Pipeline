# Knowledge Assistant Framework

This project introduces a modular framework for building intelligent systems that combine document indexing, information retrieval, AI-driven response generation, and evaluation. Designed for flexibility, the framework supports various data sources and AI models.

---

## Key Features

- **Document Processing:** Breaks down large files (e.g., PDFs) into smaller, searchable segments.
- **Data Storage:** Embeds and stores document vectors in a high-performance database.
- **AI-Powered Responses:** Generates context-aware answers using advanced language models.
- **Performance Evaluation:** Compares AI-generated responses with expected answers to measure accuracy.

---

## System Workflow

1. **Data Preparation:** Documents are processed and indexed into manageable chunks.
2. **Storage & Retrieval:** Vector embeddings are stored in a database, enabling similarity-based searches.
3. **AI Response Generation:** Queries are answered using AI models, leveraging retrieved context.
4. **Evaluation:** Responses are assessed against predefined benchmarks for quality assurance.

---

## Installation Guide

### Step 1: Set Up Environment

Create a virtual environment to isolate dependencies:

```bash
python -m venv env
source env/bin/activate
# On Windows:
env\Scripts\activate
```

### Step 2: Install Dependencies

Install the required libraries:

```bash
pip install -r requirements.txt
```

### Step 3: Configure API Keys

Set up your API keys for the AI services:

```bash
export AI_API_KEY="your_api_key"
export RANKING_API_KEY="your_ranking_key"
```

---

## Usage Instructions

### Run the System

Execute the full pipeline:

```bash
python main.py execute
```

### Add New Data

Index new documents:

```bash
python main.py index --path "data/documents/"
```

### Query the System

Retrieve information:

```bash
python main.py search --query "What is the capital of France?"
```

### Evaluate Performance

Run evaluations using a dataset:

```bash
python main.py evaluate --file "data/evaluation/questions.json"
```

---

## Modular Design

The framework is built with modularity in mind, allowing developers to extend or replace components:

- **Storage Module:** Handles vector embeddings and database operations.
- **Processing Module:** Prepares and indexes data.
- **Retrieval Module:** Fetches relevant information based on queries.
- **AI Module:** Generates responses using language models.
- **Evaluation Module:** Measures system performance.

---

## Future Enhancements

- Support for additional file formats (e.g., images, videos).
- Integration with more AI models.
- Enhanced evaluation metrics for better insights.
