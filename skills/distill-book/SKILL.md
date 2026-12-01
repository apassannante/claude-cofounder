---
name: distill-book
description: >
  Turns a raw PDF or epub into extracted text plus distilled wiki pages with source and confidence tags,
  in a raw/ -> processed/ -> wiki/ structure. Handles scans without a text layer (OCR). Use when the
  founder downloads a book or a long document and says "distill it", "add it to the knowledge base",
  or invokes /distill-book.
---

# distill-book

Structure:
```
raw/{pdf,epub}/              original (not versioned if heavy: add to .gitignore)
processed/{text,markdown}/   extracted text / OCR
wiki/<topic>/                distilled pages + wiki/indexes/by-topic.md
```

## Steps
1. **Place the original** in `raw/pdf/` or `raw/epub/` as `author_short-title.ext`.
2. **Extract the text**:
   - epub: unzip and convert the XHTML to text;
   - PDF with a text layer: PyMuPDF or `pdftotext`;
   - scanned PDF (no text layer): OCR (Tesseract or any local OCR). Slow but reliable.

   Output to `processed/text/`.
3. **Read the text in full** (or the part the founder specifies).
4. **Distil into a wiki**: 3-6 `.md` pages under `wiki/<topic>/`, one per big idea:
   - the idea at the top, then the key points;
   - every claim with its **source** (chapter/page) and a **confidence tag** `[high/medium/low]`;
   - a `00-overview.md` that links the others.
5. **Update** `wiki/indexes/by-topic.md`.
6. If the book changes how the project should work, add it to the "Books, turned into questions" section of `CLAUDE.md` as 2-3 questions, or to `BACKLOG.md`.

## Rules
- Copyright: these are sourced distillations, not reproductions. Never copy long passages. The summary must be much shorter than, and different from, the original.
- Honest confidence: "low" when it is your interpretation, not the book's explicit claim.

## Output
The list of wiki pages created + 3-4 lines: the most actionable ideas for the project. Do not paste the wiki into the chat.
