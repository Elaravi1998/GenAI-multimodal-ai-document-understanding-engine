# 📄 Multimodal AI Document Understanding Engine

An extensible Python OOP prototype for ingesting and analyzing business documents across PDF, Word, text, spreadsheet and image formats. It extracts text and basic table structure, classifies document types, identifies common fields, retrieves evidence passages and exports JSON reports.

## 🚀 Features

- 📑 Multi-format ingestion: PDF, DOCX, TXT, Markdown, PNG/JPG, CSV and XLSX.
- 🖼️ Optional Tesseract OCR for image files.
- 🏷️ Rule-based document classification.
- 🔍 Field extraction: email, phone, date, currency amount and invoice number.
- 🧩 Configurable overlapping text chunks.
- 🔎 Local TF-IDF retrieval with ranked evidence passages.
- 🤖 Evidence-oriented question interface.
- 📊 JSON report export.
- 🧪 Synthetic sample documents for reproducible experimentation.

## 🏗️ Architecture

```text
Documents
    |
    v
Multi-format Document Loader
    |
    v
Text / Table / OCR Blocks
    |
    +----------------------+
    |                      |
    v                      v
Document Classifier   Field Extractor
    |                      |
    +----------+-----------+
               |
               v
           Chunking
               |
               v
        TF-IDF Retrieval
               |
               v
           Evidence QA
               |
               v
         JSON Report
```

## 📁 Repository Structure

```text
multimodal-ai-document-understanding-engine/
│
├── multimodal_ai_document_understanding_engine.ipynb
├── requirements.txt
└── README.md
```

The notebook creates `sample_documents/` and `artifacts/` when executed.

## 🛠️ Technologies

- Python
- Object-Oriented Programming
- Pandas
- Scikit-learn
- TF-IDF
- PyPDF
- Python-docx
- Pillow
- Pytesseract
- OpenPyXL
- JSON

## 💻 Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/multimodal-ai-document-understanding-engine.git

cd multimodal-ai-document-understanding-engine
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook multimodal_ai_document_understanding_engine.ipynb
```

Run all notebook cells sequentially.

## 📂 Supported Document Formats

| Format | Processing |
|---|---|
| PDF | Embedded text extraction |
| DOCX | Paragraph and table extraction |
| TXT / MD | Text extraction |
| PNG / JPG | Optional OCR |
| CSV | Tabular preview |
| XLSX | Spreadsheet preview |

### OCR Installation

Install the Tesseract OCR executable separately and ensure it is available in your system PATH.

The Python dependencies are included in `requirements.txt`.

## 🧠 Core OOP Components

| Class | Responsibility |
|---|---|
| EngineConfig | Runtime configuration |
| DocumentLoader | Multi-format ingestion |
| DocumentClassifier | Document categorization |
| FieldExtractor | Structured field extraction |
| Chunker | Text segmentation |
| RetrievalEngine | TF-IDF indexing and retrieval |
| EvidenceQA | Evidence-based question interface |
| ReportExporter | JSON report generation |
| MultimodalDocumentEngine | End-to-end orchestration |

## 🔍 Example Usage

```python
engine = MultimodalDocumentEngine(
    EngineConfig(enable_ocr=True)
)

engine.ingest([
    "sample_documents/invoice.txt",
    "sample_documents/agreement.docx"
])

print(engine.summary())

result = engine.ask(
    "What is the invoice total?"
)

print(result)

engine.export(
    "artifacts/document_analysis.json"
)
```

Execute the notebook's class-definition cells before running this example.

## 📊 Sample Capabilities

- Identify invoice, contract, purchase order, resume and policy documents.
- Extract common contact and financial fields.
- Retrieve relevant passages from multiple documents.
- Display evidence for document-related questions.
- Export document analysis into JSON format.

## ⚠️ Limitations

This is a learning and portfolio prototype, not a production document-processing service.

- Image OCR depends on image quality and a separately installed Tesseract executable.
- PDF processing extracts embedded text; scanned PDF OCR is not implemented.
- Complex page layout, reading order, visual table geometry, charts and handwriting are not understood.
- CSV/XLSX processing previews rows rather than reasoning over formulas or entire workbooks.
- Classification and field extraction are heuristic.
- TF-IDF is lexical retrieval, not semantic or multimodal embedding search.
- The QA layer returns supporting evidence passages rather than generating verified natural-language answers.
- Hosted LLMs, vision-language models, vector databases and production security controls are not included.

Always verify extracted information against the original document, particularly for legal, financial and medical use.

## 🚀 Future Enhancements

1. Integrate vision-language models for visual document understanding.
2. Add OCR support for scanned PDF documents.
3. Implement semantic embeddings and vector database integration.
4. Add LLM-based structured information extraction.
5. Add document summarization and visual question answering.
6. Implement confidence scoring and human review.
7. Add PII detection and document redaction.
8. Build a FastAPI backend with React or Streamlit frontend.

## 📜 License

Add a suitable open-source license before publishing or distributing this repository.

---

**Built with Python, AI Engineering and Multimodal Document Intelligence.**
