# PDF to Markdown

**Reduce the token overhead of giving academic documents to AI assistants.**

PDF to Markdown is a local Python tool that converts academic PDFs into clean, text-first Markdown (`.md`) and extracts embedded images into a separate `images/` folder. The Markdown links each image near its approximate position in the original document.

## Why this project exists: use fewer AI input tokens

Uploading a long academic PDF directly to an AI assistant can be more expensive in context usage than sending only the information the model needs. Some AI document pipelines process a PDF using **both its extracted text and rendered page images**. That visual processing can add a substantial number of input tokens, even when most of the page is ordinary selectable text.

For example, OpenAI's API documentation says PDF inputs are processed using extracted text and page images. By contrast, non-PDF text/document inputs are processed as text only. See [OpenAI's file-input documentation](https://developers.openai.com/api/docs/guides/file-inputs/) for the provider-specific details.

This project creates a **text-first Markdown version** of the PDF. You can provide the Markdown to an AI assistant and attach only the particular extracted diagrams or figures that are relevant to your question, rather than automatically sending every rendered page. That selective workflow can reduce input-token usage and keep irrelevant visual content out of the context.

### How much could it save? An illustrative calculation

There is no honest universal percentage: token usage depends on the AI provider, model, PDF processing method, page count, visual detail, and which images you choose to include. Also, converting a text-only PDF to Markdown does **not** magically reduce the number of tokens in its words; the main potential saving comes from avoiding unnecessary page-image processing and sending only relevant figures.

Consider this hypothetical 100-page academic PDF:

| Input component | Direct PDF upload | Text-first Markdown workflow |
|---|---:|---:|
| Extracted document text | 100,000 tokens | 100,000 tokens |
| Page-image processing overhead (assumed for illustration) | 100,000 tokens | 0 tokens |
| Extra selected diagrams | Included in page processing | 0 in this example |
| **Illustrative total** | **200,000 tokens** | **100,000 tokens** |

Calculation:

```text
Token reduction = (PDF tokens - Markdown workflow tokens) / PDF tokens

               = (200,000 - 100,000) / 200,000
               = 0.50
               = 50%
```

In this example, the text-first workflow uses **50% fewer input tokens**. This is a demonstration of the calculation, not a measured benchmark or a promise of typical savings. If the provider already extracts only text from a PDF, savings may be negligible. If diagrams are essential, include the relevant extracted images; image inputs still consume tokens.

For a reliable comparison, count the actual input tokens for the same model and provider, using the provider's token-counting tools where available. OpenAI explains that text-only token estimates do not include all request components and that images/files can affect the full input count in its [token guide](https://help.openai.com/en/articles/4936856-understanding-tokens).

### The intended workflow

1. Convert the academic PDF into a Markdown file and an `images/` folder.
2. Upload or paste the Markdown into your AI assistant.
3. Attach only the diagrams, graphs, or figures needed for the current question.
4. Keep the original PDF for visual verification and page references.

**Primary goal:** make academic material more efficient to use with AI assistants by separating searchable/selectable text from visual assets, so users can choose what actually enters the model's context.

## Features

- Extracts selectable text from PDF pages.
- Extracts embedded raster images into a separate folder.
- Inserts relative Markdown image links at their approximate locations in the document flow.
- Preserves page order and adds page boundary comments.
- Uses a basic font-size heuristic to recognize some headings.
- Supports a custom output directory.
- Runs locally; no account, API key, or internet connection is required after installation.

## Example output

Input:

```text
Physics_Notes.pdf
```

Output:

```text
Physics_Notes_markdown/
├── Physics_Notes.md
└── images/
    ├── page_001_img_001.png
    ├── page_002_img_002.jpg
    └── ...
```

The Markdown contains links such as:

```markdown
![Image from page 1](images/page_001_img_001.png)
```

## Requirements

- Python 3.9 or newer
- pip
- Git (optional, only needed to clone the repository)

## Installation

### 1. Install Python

Download Python from [python.org](https://www.python.org/downloads/).

**Windows:** During installation, enable **Add Python to PATH**.

**macOS:** Install the current Python 3 release from python.org, or use Homebrew:

```bash
brew install python
```

**Linux (Ubuntu/Debian):**

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip git
```

Check the installation:

```bash
python --version
```

On some systems, use `python3 --version`.

### 2. Get the project

Clone with Git:

```bash
git clone https://github.com/YOUR_USERNAME/pdf-to-markdown.git
cd pdf-to-markdown
```

Or download the repository ZIP from GitHub and extract it.

### 3. Create a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt:

```bat
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Usage

### Basic conversion

```bash
python -m pdf_to_markdown "Physics_Notes.pdf"
```

Or, if installed as a package:

```bash
pdf2md "Physics_Notes.pdf"
```

The default output folder is created beside the PDF:

```text
Physics_Notes_markdown/
```

### Choose an output folder

```bash
python -m pdf_to_markdown "Physics_Notes.pdf" --output "converted_notes"
```

### Overwrite an existing output folder

By default, the tool refuses to write into a non-empty output directory, to help prevent accidental overwrites.

```bash
python -m pdf_to_markdown "Physics_Notes.pdf" --output "converted_notes" --overwrite
```

**Note:** `--overwrite` permits writing into the existing folder. It does not clean up old files that are no longer referenced. For a clean conversion, delete the old output folder first.

### See all options

```bash
python -m pdf_to_markdown --help
```

## How it works

1. PyMuPDF opens the PDF and reads each page's text and layout blocks.
2. Text blocks and image blocks are collected with their page coordinates.
3. Embedded images are written into the `images/` directory.
4. Text and image Markdown fragments are ordered approximately from top to bottom and left to right.
5. A Markdown file is written with relative links to the extracted images.

## Current limitations (V1)

PDF is a page-description format, not a word-processing format. It does not always contain semantic information such as heading levels, paragraphs, reading order, or image captions. This version therefore reconstructs a practical reading order from coordinates and uses heuristics.

- **Scanned PDFs:** OCR is not included in V1. Scanned pages without a text layer may produce little or no text. OCR is planned for a future version.
- **Multi-column layouts:** the current top-to-bottom, left-to-right ordering can mix lines from side-by-side columns. Complex academic layouts may need manual correction.
- **Equations:** selectable equation text may be extracted, but equations are not guaranteed to become clean LaTeX. Some equations are stored as vector drawings or images and may not be extracted as image blocks.
- **Tables:** table structure is not reconstructed as Markdown tables in V1.
- **Vector diagrams:** diagrams drawn from PDF vector paths may not be exported as separate image files.
- **Image placement:** images are placed in approximate reading order, not at pixel-identical coordinates or exact text baselines.
- **Formatting:** bold, italics, colors, links, headers and footers are not fully preserved.

For best results, use PDFs with selectable text and embedded raster images.

## Troubleshooting

### `python` is not recognized

Try `python3` on macOS/Linux or `py` on Windows.

### `No module named fitz`

Activate your virtual environment and run:

```bash
pip install -r requirements.txt
```

### The output folder already exists

Choose a different output directory or use `--overwrite`. Delete the previous output folder first if you want to remove stale images.

### The PDF has no extracted text

It may be a scanned PDF or contain outlined/vector text. OCR support is not part of V1.

## Development

Install in editable mode:

```bash
pip install -e .
```

Run the converter:

```bash
pdf2md path/to/file.pdf
```

## Roadmap

- [x] Text extraction
- [x] Embedded image extraction
- [x] Markdown image links
- [x] Basic heading detection
- [ ] OCR for scanned PDFs
- [ ] Improved multi-column reading order
- [ ] Markdown table reconstruction
- [ ] Better LaTeX equation handling
- [ ] Figure captions and layout-aware image placement
- [ ] Optional batch conversion

## License

MIT. See [LICENSE](LICENSE).
