---
name: PDF2MD Split & Merge (MinerU)
description: >
  Convert large PDFs (exceeding MinerU's 200-page single-request limit) to Markdown by splitting into chunks, extracting each via mineru-open-api, and merging results into a single MD file. Handles Chinese filenames, auto-cleans temp chunk PDFs, and uses pypdf for zero-dependency PDF splitting. Supports both flash-extract (no token) and extract (token required) modes.
  Use this skill when you need to: "convert this PDF to Markdown but it's too big for MinerU", "split a PDF and extract each part", "batch OCR a multi-page scanned PDF", "merge multiple MinerU extractions into one file".
metadata: {"openclaw":{"emoji":"📄","requires":{"bins":["mineru-open-api","python"],"python_packages":["pypdf"]},"optional":{"env":["MINERU_TOKEN"],"config":["~/.mineru/config.yaml"]}}}
allowed-tools: Bash(mineru-open-api:*), Bash(python:*), Bash(pip:*)
---

# PDF2MD Split & Merge Workflow

Convert oversized PDFs (over 200 pages) to Markdown using MinerU with automatic splitting and merging.

## Prerequisites

```bash
pip install pypdf
npm install -g mineru-open-api
```

## Core Workflow

```python
import sys, os, subprocess, hashlib
from pathlib import Path
from pypdf import PdfWriter, PdfReader

PDF_PATH = "path/to/your.pdf"       # <-- change this
MAX_PAGES = 200
OUT_DIR = Path.home() / "MinerU-Skill"
pdf_stem = Path(PDF_PATH).stem
hash_suffix = hashlib.md5(str(Path(PDF_PATH).resolve()).encode()).hexdigest()[:6]
output_dir = OUT_DIR / f"{pdf_stem}_{hash_suffix}"

reader = PdfReader(PDF_PATH)
total = len(reader.pages)
print(f"Total pages: {total}")

# 1. Split PDF into chunks (max 200 pages each)
chunks = []
for start in range(0, total, MAX_PAGES):
    end = min(start + MAX_PAGES, total)
    writer = PdfWriter()
    for i in range(start, end):
        writer.add_page(reader.pages[i])
    chunk_name = f"{pdf_stem}_{start+1:03d}-{end:03d}.pdf"
    chunk_path = Path(PDF_PATH).parent / chunk_name
    with open(chunk_path, "wb") as f:
        writer.write(f)
    chunks.append((chunk_path, start+1, end))
    print(f"Chunk: {chunk_name} ({start+1}-{end})")

# 2. Extract each chunk via MinerU
all_md = []
for chunk_path, start, end in chunks:
    print(f"Extracting {chunk_path.name}...")
    chunk_out = output_dir / chunk_path.stem
    chunk_out.mkdir(parents=True, exist_ok=True)
    result = subprocess.run(
        f"mineru-open-api extract \"{chunk_path}\" -o \"{chunk_out}\" -f md",
        capture_output=True, text=False, timeout=600, shell=True
    )
    stdout = result.stdout.decode('utf-8', errors='replace')
    print(stdout[:300])
    if result.returncode != 0:
        print(f"ERROR on {chunk_path.name}: {result.stderr.decode('utf-8', errors='replace')[:300]}")
        sys.exit(1)
    md_files = list(chunk_out.rglob("*.md"))
    all_md.extend(md_files)

# 3. Merge all MD files
final_md = output_dir / f"{pdf_stem}.md"
with open(final_md, "w", encoding="utf-8") as out:
    for i, md_file in enumerate(all_md):
        with open(md_file, "r", encoding="utf-8") as f:
            content = f.read()
        if i > 0:
            out.write("\n\n")
        out.write(content)

print(f"\nDone! Final MD: {final_md}")

# Cleanup temp chunk PDFs
for chunk_path, _, _ in chunks:
    chunk_path.unlink()
print("Temp chunk PDFs cleaned.")
```

## Agent Rules

- **Default chunk size**: 200 pages max per `mineru-open-api` request
- **Use `extract`** when token is configured (higher page/file limits, VLM model)
- **Use `flash-extract`** when no token (limited to 20 pages / 10 MB per chunk)
- **Merging**: append chunks sequentially with `\n\n` separator
- **Output location**: `~/MinerU-Skill/<filename>_<md5hash6>/<filename>.md`
- **Move to source dir**: `Move-Item -Path <final_md> -Destination <pdf_dir>` (on Windows)
- **Cleanup**: always remove chunk PDFs after successful extraction
