# MediSuite – Medical Coding Assistant

An AI-powered medical coding assistant that helps healthcare providers code diagnoses (ICD-10), procedures (CPT-4), and generate CMS-1500-style insurance claim forms. Supports guided workflows, summary input, and document upload (PDF/images) with OCR.

## Features

- **Guided mode** – Step-by-step collection of patient info, clinical notes, and code confirmation  
- **Summary mode** – Provide patient details and clinical information in one go  
- **Document upload** – Upload PDF or JPG/PNG; the assistant extracts text (OCR) and suggests codes  
- **ICD-10 & CPT-4 lookup** – Fuzzy matching against bundled code sets and code lookup  
- **Claim generation** – Builds PDF claim forms (CMS-1500 style) with patient, insurance, diagnoses, and procedures  
- **Multiple LLM backends** – Use OpenAI or Mistral via a common interface  

## Requirements

- **Python 3.8+**
- **Tesseract OCR** – For text extraction from images/PDFs  
- **Poppler** – For PDF to image conversion (`pdf2image`)  
- **API key** – OpenAI and/or Mistral (depending on which backend you use)  

## Installation

### 1. Clone and enter the project

```bash
cd MediSuite-Ai-Agent-main
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Install system dependencies

**Linux (Debian/Ubuntu)** – use the provided script:

```bash
chmod +x setup.sh
./setup.sh
```

Or manually:

```bash
sudo apt update
sudo apt install -y tesseract-ocr poppler-utils
```

**Windows** – install manually:

- [Tesseract for Windows](https://github.com/UB-Mannheim/tesseract/wiki) – add its install directory to `PATH`, or set `TESSERACT_CMD`  
- [Poppler for Windows](https://github.com/oschwartz10612/poppler-windows/releases) – set `POPPLER_PATH` to the `bin` folder  

**macOS**:

```bash
brew install tesseract poppler
```

### 5. Set API keys

Choose one or both backends and set the corresponding key:

```bash
# For OpenAI (used with --llm openai)
set OPENAI_API_KEY=your-openai-api-key

# For Mistral (default for CLI)
set MISTRAL_API_KEY=your-mistral-api-key
```

On Linux/macOS use `export` instead of `set`.

## Usage

### Command-line interface (CLI)

Run the assistant in the terminal. You can select the LLM backend:

```bash
# Use Mistral (default)
python main.py

# Use OpenAI
python main.py --llm openai
```

Follow the prompts to choose guided mode, summary mode, or document upload, then provide patient and clinical information. The assistant will suggest ICD-10/CPT-4 codes and generate a claim PDF when you confirm.

### Graphical interface (GUI)

Launch the desktop app (tkinter):

```bash
python app.py
```

Use the chat to select a mode (e.g. option 3 for document upload), type messages, and use **Upload** when document upload is enabled. You can reset the conversation and open generated PDFs from the UI.

**Note:** The GUI uses the same agent logic; ensure the required API key (and Tesseract/Poppler if you use document upload) is configured.

## Project structure

| File / folder      | Description |
|-------------------|-------------|
| `main.py`         | CLI entry point; selects OpenAI or Mistral and starts the agent |
| `app.py`          | GUI (tkinter) for the same assistant |
| `Agent.py`        | Core `MedicalCodingAgent`: conversation flow, code matching, claim generation |
| `llm_interface.py`| Abstract LLM interface |
| `openai_implementation.py` | OpenAI-backed LLM implementation |
| `mistral_implementation.py`| Mistral-backed LLM implementation |
| `PDFBuilder.py`   | Builds CMS-1500-style PDF claim forms |
| `ICD10.json`      | ICD-10 code data for lookup/matching |
| `CPT4.json`       | CPT-4 code data for lookup/matching |
| `requirements.txt`| Python dependencies |
| `setup.sh`        | Linux setup for Tesseract, Poppler, and pip install |

## Environment variables (optional)

| Variable        | Description |
|----------------|-------------|
| `OPENAI_API_KEY`  | API key for OpenAI (when using `--llm openai`) |
| `MISTRAL_API_KEY` | API key for Mistral (default CLI backend) |
| `TESSERACT_CMD`   | Path to Tesseract executable (default on Linux: `/usr/bin/tesseract`) |
| `POPPLER_PATH`    | Path to Poppler `bin` (default on Linux: `/usr/bin`) |

## License

MIT License. See [LICENSE](LICENSE) for details.
