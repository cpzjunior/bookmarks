---
name: create-bookmark
description: Create a complete bookmark proposal for the cpzjunior/bookmarks repository from a URL — extract the page's real content, write equivalent Brazilian Portuguese and English descriptions, classify it into the repository's existing categories and subcategories, and produce ready-to-paste entries for both README files. Use whenever the user wants to add, save, catalog, describe, classify or categorize a link or resource in this repository, or pastes a URL and asks where it belongs — even if they don't say "bookmark". Also covers partial requests such as only describing a link, only classifying it, or checking whether it already exists. Triggers include "adicionar bookmark", "novo link", "classificar esse link", "descrever esse site", "add this to the list".
---

# Bookmark Create

Turn a URL into a reviewable bookmark proposal for this repository: **extract → describe → classify → propose**. The workflow is read-only. It produces text for the user to review; it does not edit the repository.

Run from the repository root (the scripts locate it via `git`, or accept `--root`).

## Compatibility

This skill is not tied to any AI provider or agent tool. It needs only:

- an agent that can read these instructions, run shell commands and read repository files;
- Python 3.10+ (standard library only, no installs) for `taxonomy.py`;
- a way to read the page (a web tool or `curl`), or a user willing to paste the content.

`taxonomy.py` does the deterministic work (taxonomy, duplicates); the model in use only does the judgment work (summary, descriptions, translation, classification), so any capable model can run it.

## Input

- `url` (required for a full run): an `http`/`https` link.
- Optional: a title, or pasted page content, when the page cannot be fetched.

Operations — infer from the request, default to the full run:

| Request | Steps to run |
|---|---|
| Add / create / catalog a link (default) | 1 → 2 → 3 → 4 |
| Only extract / summarize a link | 1 |
| Only describe (user supplies title/content) | 2 |
| Only classify (user supplies title/content) | 3 |

If a step needs input the user hasn't given (no URL, no content), ask for exactly that and stop.

## Step 1 — Extract

Read the page with whatever the agent has available (a web fetch/browse tool, or `curl` and similar). If the agent cannot read the page, ask the user for the title and a pasted summary or the page text.

Then, from that content only:

- Determine the resource's real title (prefer the page title; trim site-name suffixes like " | Site" when they add nothing; for YouTube keep the author in parentheses as the repo does).
- Identify what it is (repository, article, documentation, video, channel, tool, website) and its main subject and purpose.
- Write a concise factual summary sufficient for the next steps. Keep technical names and terminology intact.
- Ignore ads, navigation and boilerplate.

**If the page cannot be read or the content is too thin to know what the resource is** (JavaScript-only pages, login walls, blocked bots): stop and ask the user for the title and a pasted summary. Never infer content from the URL alone and never invent details — a wrong bookmark is worse than a missing one.

## Step 2 — Describe

Write one Brazilian Portuguese description, then translate it to English. Both must carry exactly the same information. Read `references/describe.md` for the style rules and translation constraints — the repository's existing entries are the style reference.

## Step 3 — Classify

Run `python <skill_dir>/scripts/taxonomy.py --url "<url>"`. It prints the live taxonomy (categories = top-level directories; subcategories = headings in each category's README, paired EN ↔ PT-BR) and any existing entries with the same URL.

- If `duplicates` is non-empty, tell the user where it already exists and stop before proposing an entry, unless they want it anyway.
- Otherwise classify using `references/classify.md`. The script output is the source of truth: never assume a category or subcategory that doesn't appear in it.

Do not classify if the taxonomy script fails; report the error instead.

## Step 4 — Propose

Return a single proposal in this shape (the user reads Portuguese; write the surrounding labels in the user's language, keep the entries as specified):

```
URL:            <url>
Título:         <title>
Categoria:      <existing category>            (or "— nova, ver sugestão")
Subcategoria:   <existing subcategory, PT / EN>
Sugestão de nova categoria / subcategoria: <only if justified, else omit>
Justificativa:  <1–3 sentences>

Entrada para <category>/README.pt-BR.md, sob "<PT heading>":
- [Title](url): Descrição em português.

Entrada para <category>/README.md, sob "<EN heading>":
- [Title](url): English description.
```

Entry format, placement order and the pt-BR/EN file rules are in `references/repo-conventions.md` — read it before writing the entries.

## Error handling

- Extraction insufficient → stop and ask; keep nothing invented.
- Describe fails or is unsupported by the content → return the extraction result and say what's missing.
- Taxonomy unavailable → return title and descriptions, skip classification, say why.
- If a later step fails, still show the results of the earlier steps.

## Restrictions

- Read-only: never create, edit or delete repository files while running this workflow. Only if the user reviews the proposal and then explicitly asks to apply it may you insert the entries.
- New categories/subcategories are suggestions that need the user's approval; never create directories or headings on your own.
- Don't generate descriptions from assumptions, and don't mix classification advice into the descriptions.