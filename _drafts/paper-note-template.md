---
# HOW TO USE THIS TEMPLATE
# 1. Copy this file into the _posts/ folder.
# 2. Rename it YYYY-MM-DD-short-name.md, e.g. 2026-12-05-logic-tensor-networks.md
#    (the date in the file name is the date shown on the note).
# 3. Fill in the fields below, write your summary, then commit and push.
# Files in _drafts/ are never published, so this template stays private.

title: "Short title for your note"
description: "One or two sentences shown in the paper notes list."
tags: [neurosymbolic, calibration] # lowercase; use hyphens instead of spaces

paper:
  title: "Full title of the paper"
  authors: "First Author, Second Author, et al."
  venue: "Conference or journal, year"
  tldr: "The paper's main contribution in one sentence."
  links: # delete any line you don't have; add more like `slides: https://...`
    paper: https://arxiv.org/abs/0000.00000
    code: https://github.com/owner/repo

toc:
  sidebar: left # table of contents beside the note; delete these two lines to hide it
---

## Problem

What problem does the paper address, and why does it matter?

## Key idea

The core insight in two or three sentences.

## Method

How it works. Math is supported: inline like $$ p(y \mid x) $$, or as a display block:

$$
\mathrm{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{n} \left| \mathrm{acc}(B_m) - \mathrm{conf}(B_m) \right|
$$

Images: put files in `assets/img/notes/` and use `![caption](/assets/img/notes/figure.png)`.

## Results

Main findings, datasets, and key numbers.

## Strengths

-

## Limitations and open questions

-

## Relevance to my research

How this connects to calibration, neurosymbolic models, or verification.
