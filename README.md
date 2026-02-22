## **AD Applicability Extraction & Evaluation Pipeline**

### **Overview**

This project is an automated pipeline designed to solve the challenge of extracting and evaluating **Airworthiness Directives (AD)** applicability rules. Aviation regulations are often buried in unstructured PDF documents; this assignment result compares two approach of **Regex filtering** and **Large Language Models (LLM)** to transform regulatory text into machine-readable JSON and evaluate aircraft fleet compliance.

#### Key Features

- **Two-Stage Extraction**: Uses optimized Regex to locate the "Applicability" section, reducing LLM token costs and increasing accuracy.
- **Semantic Parsing**: Utilizes **Claude 4.5** (via LangChain) to parse complex natural language rules into structured Pydantic models.
- **Rule Engine**: A deterministic evaluation logic to check if specific Aircraft (Model, MSN, and Modifications) are affected by the extracted rules.
- **Data Integrity**: Strict schema validation using Pydantic to ensure the output is ready for database storage.

### Project Structure

```text
AD-TEST-SOJIAI/
├── data/pdf/           # Source AD documents (FAA & EASA)
├── .env                # API Keys and Environment variables
├── pyproject.toml      # Project dependencies and metadata
├── README.md           # Project overview and setup guide
├── report.md           # Detailed technical analysis and trade-offs
├── test.ipynb          # Main execution notebook with extraction logic
└── uv.lock             # Deterministic dependency lockfile

```

### Getting Started

#### Prerequisites

- Python 3.10+
- An **Anthropic API Key** (for Claude 4.5)
- [uv](https://github.com/astral-sh/uv) (recommended for fast package management) or `pip`

#### Installation

1. **Clone the repository**:

```bash
git clone <your-repo-url>
cd AD-TEST-SOJIAI

```

2. **Set up Environment Variables**:
   Create a `.env` file in the root directory:

```bash
ANTHROPIC_API_KEY=your_api_key_here

```

3. **Install Dependencies**:
   Using `uv`:

```bash
uv sync

```

### How to Run

#### Extraction & Evaluation

Open the `test.ipynb` notebook in VS Code or Jupyter.
The notebook is structured to:

1. **Load PDFs**: Extract raw text from the documents in `data/pdf/`.
2. **Segment Text**: Isolate the applicability paragraphs.
3. **Parse to JSON**: Convert text into structured `ADRule` objects.
4. **Run Tests**: Evaluate the 10 provided aircraft configurations against both ADs.
5. **Verification Result**: Validate result to ensure has a same result with the example.
