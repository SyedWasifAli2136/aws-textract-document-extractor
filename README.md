# AWS Textract Document Extractor

A Python pipeline that uses **Amazon Textract** to extract structured text, tables, and key-value pairs from PDF and image documents. Supports multi-page PDFs by converting each page to high-resolution images before processing — with output saved as both JSON and Markdown.

---

## Features

- **Full Text Extraction** — Extract all text content from PDFs and images, page by page
- **Table Detection** — Automatically detect and parse tables into structured 2D arrays
- **Key-Value Pair Extraction** — Extract form fields (e.g. invoice fields, labels and values) with confidence scores
- **Multi-page PDF Support** — Converts each PDF page to 300 DPI images before sending to Textract
- **Dual Output Format** — Saves results as both `.json` (structured) and `.md` (human-readable)
- **Config Validation** — Validates all required environment variables before execution
- **Multi-format Input** — Supports PDF, PNG, JPG, JPEG

---

## Tech Stack

| Layer | Technology |
|---|---|
| OCR & Extraction | Amazon Textract (`analyze_document`) |
| PDF Processing | PyMuPDF (fitz) at 300 DPI |
| Image Handling | Pillow |
| AWS SDK | boto3 |
| Config | python-dotenv |
| Output | JSON + Markdown |

---

## Project Structure

```
aws-textract-document-extractor/
│
├── amazon_textract.py      # Main extraction pipeline
├── sample_docs/            # Place your input documents here
│
├── requirements.txt
├── .env.example            # Environment variable template
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SyedWasifAli2136/aws-textract-document-extractor.git
cd aws-textract-document-extractor
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up AWS credentials

Create an IAM user in AWS Console with the `AmazonTextractFullAccess` policy, then:

```bash
cp .env.example .env
# Fill in your AWS credentials and document path
```

### 5. Place your document

Put your PDF or image in the `sample_docs/` folder and update `DOCUMENT_PATH` in `.env`.

### 6. Run

```bash
python amazon_textract.py
```

---

## Output

Two files are generated after each run:

### `textract_output.json`
Structured JSON containing:
- `full_text` — all extracted text
- `num_blocks` — total Textract blocks detected
- `tables` — array of tables per page
- `key_value_pairs` — form fields with confidence scores
- `raw_response` — full Textract API response

### `textract_output.md`
Human-readable Markdown with:
- Full document text (page-separated)
- Form fields as bold key: value pairs with confidence scores
- Tables rendered in Markdown table format

---

## Example Output

**Key-Value Pairs:**
```
Account Number: 503201267  (confidence: 99.2%)
Total Amount Due: $4,336.91  (confidence: 98.7%)
Bill Date: 2025 September 15  (confidence: 99.1%)
```

**Extracted Table:**
```
| Description              | Amount     |
|--------------------------|------------|
| Electricity              | $1,816.78  |
| Water Treatment          | $1,110.39  |
| Wastewater Treatment     | $1,302.06  |
| Stormwater Management    | $16.84     |
```

---

## Extraction Pipeline

```
Input Document (.pdf / .png / .jpg)
        │
        ▼
   PDF? ──Yes──▶ Convert each page to 300 DPI PNG
        │                    │
        No                   ▼
        │         Textract analyze_document()
        └──────────────────▶ (TABLES + FORMS)
                             │
                    ┌────────┼────────┐
                    ▼        ▼        ▼
               Full Text  Tables  Key-Value
                    │        │        │
                    └────────┴────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
            textract_output.json  textract_output.md
```

---

## AWS Setup Guide

1. Go to [AWS Console → IAM](https://console.aws.amazon.com/iam)
2. Create a new IAM user
3. Attach the `AmazonTextractFullAccess` managed policy
4. Generate access keys and copy into your `.env` file
5. Make sure your AWS region supports Textract (e.g. `us-east-1`, `eu-west-1`)

> **Note:** Amazon Textract pricing is based on pages processed. See [AWS Textract pricing](https://aws.amazon.com/textract/pricing/).

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built by [Syed Wasif Ali](https://github.com/SyedWasifAli2136) · AI Engineer*
