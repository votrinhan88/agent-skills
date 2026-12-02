---
name: summarize-paper
description: Write a short structured summary of an ML paper from an arXiv ID, a link, or pasted text, and file it in the .papers/ cache. Use when the author asks to summarize, digest, or file a paper.
---

# Summarize paper

## Steps

1. **Find the source.** Look in `.papers/` first for `<key>.md` (the summary) and `<key>.txt` (the source text). The key is the first author's surname, the year, and one title word, all lowercase (`hafner2019dream`, `ren2025gen3c`). For an arXiv ID or link, fetch the abstract page and the HTML version (`arxiv.org/abs/<id>`, then `ar5iv`). WebFetch cannot read PDFs, so for a PDF ask for pasted text.
2. **Fill the template below.** Aim for 200 to 300 words. Write `(not reported)` for anything the source does not say, and never invent results.
3. **File it.** Save the summary as `.papers/<key>.md` and the fetched text as `.papers/<key>.txt`, so the paper is not downloaded twice.
4. **Report** the path, and list any field marked `(not reported)`.

## Rules

- Give numbers only as the paper reports them, and name the table or section.
- Assume the reader knows the field. Flag links to methods and benchmarks they would recognize.
- Prefer clarity and omit secondary details.
- Contributions state what is new and why it matters. Method states how it works.
- Every claim must trace to the paper. Attribute the authors' hypotheses to them, and list the weaknesses they admit under Limitations.

## Template

```markdown
---
title:
alias:
authors:
venue:
year:
links:
tags: []
---

<!--
Guidance
- Target: 200-300 words
- Assume the reader knows the field
- Flag connections to related methods and benchmarks by name, with no links
- Contributions are claims. Method is mechanism. Each fact appears once.
- Overview and Problem are prose. Other sections have at most 3 items, one line each. Method may take 5.
- Front matter: venue is `arXiv preprint` if unpublished, alias stays blank if none, links are comma-separated
-->

# [Paper Title] - [Author et al.] - [Venue] [Year] - [Optional: Alias]
Overview (1-2 sentences).

## Problem & Position
What gap does this address versus prior work? What is relevant or novel?

## Contributions
What is new and why it matters. State the claim, not the mechanism.
1. **Claim**: why it matters
2. ...

## Method
How it works: components, inputs and outputs, objective, and training. Include the non-obvious design choices, with no claims of significance.
1. **Component or step**: what it does
2. ...

## Experiments
What was tested and what it shows.
1. **Setup or result**: what it shows
2. ...

## Limitations
What is limited or unaddressed.
1. **Limitation**: why it matters
2. ...
```
