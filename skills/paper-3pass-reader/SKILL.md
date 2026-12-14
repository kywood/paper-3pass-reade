---
name: paper-3pass-reader
description: Use when the user wants a research paper (arXiv link, PDF or pasted text) explained as one easy-to-read web page ordered by Keshav's three-pass reading method (pass 1 title, abstract, conclusion; pass 2 figures and tables; pass 3 details).
---

# Paper 3-pass reader page

Goal: read one paper and produce a single self-contained HTML page that a busy reader can read from the top and stop at any point. Write in the user's language (Korean examples below; translate the labels).

## 1. Get the real paper
- Always read the actual paper text. Never write from memory.
- For arXiv, the HTML version (`https://arxiv.org/html/<id>`) is easiest to read as text. Use the PDF if there is no HTML version.
- Note how many pages, figures and tables the paper has.

## 2. Page structure (keep this order)
Very top, one line in small grey text (13px): "Note ·" followed by each key term of the paper with a few-word meaning (for example: faithfulness = only says what the documents say).

Title: "<paper short name>, read in 3 passes". Below it in small text: original title, year, arXiv id, page count, "Reading method: Keshav, How to Read a Paper".

**Pass 1 · 5 min: title, abstract (the one-paragraph summary at the start of the paper), conclusion only**
- One goal line: done when you can say in one sentence what problem it solves and what it claims.
- "One-line summary:" in large text, one phrase in the accent colour.
- Two cards side by side: "The problem (from the abstract)" and "The answer (from the conclusion)". Paraphrase simply; do not translate word for word.

**Pass 2 · 15 min: figures and tables**
- One flow diagram (inline SVG) of how the method works. If the paper has no figure, say the diagram was drawn from the text.
- Show the main results table as horizontal bars, not a table. The proposed method in colour, baselines in grey. One line saying what the numbers measure.
- If the paper has example tables, show them as cards: a "Meaning:" line, then the question or input, then a good example (solid border) and a bad example (dashed border). Never show answers without the question.

**Pass 3 · when needed: details**
- One goal line: enough to implement it, and when to read this part.
- A table: item | what the model is asked to do | how the score is computed.
- "How the experiment was run": data, baselines, human annotation, models used, as a short list.
- "Remember": 2 to 3 lines.
- "Beyond the paper (guess)": thoughts that are not in the paper, clearly marked as guesses.
- Last line in small text: what was skipped (usually related work and formula notation).

## 3. Writing rules
- Very plain, short words. Concrete examples over long sentences.
- Turn formulas into words ("number of Yes ÷ number of claims").
- Mark everything that is not in the paper as a guess.
- Give the English term in brackets once, the first time it appears.

## 4. Design
- White background, dark grey text, a clean sans-serif font (Noto Sans KR for Korean).
- When the paper has three main items, give each its own colour and reuse it everywhere (diagram numbers, card top border, bars, first table column). Default set: teal #0F766E, orange #C2410C, purple #4338CA.
- Good examples: green solid border. Bad examples: red dashed border.
- Each pass heading: a light grey band with an accent-coloured badge ("Pass 1 · 5 min").
- No colour pickers, decorative images or emoji.
- Support dark mode with CSS `light-dark()`.

## 5. Delivery
- Produce one self-contained HTML file (inline CSS and SVG, no remote images). Publish it as an artifact or save it as a file, whichever the environment offers.
- Reply in one to three sentences with the link.
