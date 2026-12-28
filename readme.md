# Eupheme

**Merge messy ZIPs into clean single files.**

<img width="1824" height="852" alt="image" src="https://github.com/user-attachments/assets/85e5c93e-8b85-418d-be11-2cd3dbdb0ab8" />


## Why Eupheme?

When working with **Gemini** (and other AI assistants), you often run into two frustrating limits:
- ZIP archives either aren't accepted or aren't processed effectively.
- You usually can't upload more than 10–20 files at once.

**Eupheme** solves this. Drop in a ZIP containing dozens—or even thousands—of files, and it consolidates everything into just **2 or 3 clean files** right in your browser. Those outputs can then be uploaded to Gemini and read effortlessly in a single prompt.

## How It Sorts & Merges

| Input Files | Output File |
| :--- | :--- |
| `.txt`, `.md`, `.tex`, `.py`, `.cpp`, `.js`, `.json`, and other plain-text/code files | **`merged_text_and_code.txt`** (with clear file path headers) |
| `.pdf` documents | **`merged_documents.pdf`** |
| `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.svg`, `.avif` images | **`merged_images.pdf`** (*Fit to Image* or *A4 Pages*) |
| *(Optional toggle)* PDFs + Images combined | **`all_visual_merged.pdf`** |

## Key Features

- **100% Client-Side & Private:** Runs entirely in your browser using `JSZip` and `pdf-lib`—nothing is uploaded to any server.
- **Built-in Preview & Copy:** Inspect and copy the merged text/code file directly from the app.
- **Flexible Downloads:** Download each merged file individually or grab them all as a single `.zip`.
- **Processing Log:** View a full breakdown of how every file in your archive was classified, merged, or skipped.

## Usage

1. Open `eupheme.html` in any modern web browser.
2. *(Optional)* Choose your **Image Page Mode** (*Fit to Image* or *A4 Pages*) and whether to generate a combined PDF of PDFs + Images.
3. Drag & drop your `.zip` file (or click **Choose file**).
4. Download the 2–3 merged files and upload them straight to Gemini.
