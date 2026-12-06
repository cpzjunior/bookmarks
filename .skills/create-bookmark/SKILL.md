---
name: create-bookmark
description: Create a complete bookmark proposal for the cpzjunior/bookmarks repository from a URL — extract the page's real content, write equivalent Brazilian Portuguese and English descriptions, classify it using the repository's category-specific guidance, and produce ready-to-paste entries for both README files. Use whenever the user wants to add, save, catalog, describe, classify or categorize a link or resource in this repository, or pastes a URL and asks where it belongs — even if they don't say "bookmark". Also covers partial requests such as only describing a link, only classifying it, or checking whether it already exists. Triggers include "adicionar bookmark", "novo link", "classificar esse link", "descrever esse site", "add this to the list".
---

# Bookmark Create

Turn a URL into a reviewable bookmark proposal for this repository: **extract → describe → classify → propose**. The workflow is read-only. It produces text for the user to review; it does not edit the repository.

## Input

- `url` (required for a full run): an `http`/`https` link.
- Optional: a title or pasted page content when the page cannot be fetched.

Operations — infer from the request, default to the full run:

| Request | Steps to run |
|---|---|
| Add / create / catalog a link (default) | 1 → 2 → 3 → 4 |
| Only extract / summarize a link | 1 |
| Only describe (user supplies title/content) | 2 |
| Only classify (user supplies title/content) | 3 |
| Check whether a link already exists | 3 |

If a step needs input the user hasn't given (no URL or no usable content), ask for exactly that and stop.

## Step 1 — Extract

Read the page with an available web or browser tool, or `curl`. If the page cannot be read, ask the user for its title and a pasted summary or page text.

From that content only:

- Determine the resource's real title (prefer the page title; trim site-name suffixes like " | Site" when they add nothing; for YouTube keep the author in parentheses as the repository does).
- Identify what it is (repository, article, documentation, video, channel, tool, website) and its main subject and purpose.
- Write a concise factual summary sufficient for the next steps. Keep technical names and terminology intact.
- Ignore ads, navigation and boilerplate.

If the page cannot be read or its content is too thin to identify the resource (for example, a JavaScript-only page, login wall or blocked bot), stop and ask for the title and a pasted summary. Never infer content from the URL alone or invent details.

## Step 2 — Describe

Write one Brazilian Portuguese description, then translate it to English. Both must carry exactly the same information. Keep the descriptions concise, factual and focused on the resource's usefulness. Do not mix classification advice into them.

## Step 3 — Discover and classify

1. Discover categories from the repository root. A category is a top-level, non-hidden folder containing one or both of `README.md` and `README.pt-BR.md`. Ignore `.skills` and other hidden or unrelated folders.
2. Read each category's `CATEGORY.md` when it exists. Its `description` and instructions define what belongs in that category and any category-specific organization or rules. Read the relevant category's full file before classifying.
3. For a category without `CATEGORY.md`, infer its purpose from the category table in the root README files and its own README headings and entries. Treat these as legacy categories; do not assume there is a fixed category list.
4. Choose the most appropriate category and subcategory using the category instructions and existing headings in its Portuguese and English README files. Preserve the heading and placement conventions used there.
   - If two categories are similarly plausible, ask the user which one.
   - If no category fits, suggest creating one using `references/category-template.md`; do not classify it into an unrelated category.
   - If a category fits but no existing subcategory does, suggest a new heading rather than silently adding one.
5. If a URL was provided, check every category's `README.md` and `README.pt-BR.md` for that exact URL. If it already exists, report all matching locations and stop before proposing another entry, unless the user wants a duplicate.

Do not invent categories, subcategories, category rules or existing entries. If repository files cannot be inspected, say what could not be verified and ask the user for the relevant category contents.

## Step 4 — Propose

Return a single proposal in this shape (surrounding labels use the user's language; entries follow the repository's format):

```text
URL:            <url>
Título:         <title>
Categoria:      <existing category>            (or "— nova, ver sugestão")
Subcategoria:   <existing subcategory, PT / EN> (or "— nova, ver sugestão")
Referência:     <CATEGORY.md or README used to classify/style the entry>
Justificativa:  <1–3 sentences>

Entrada para <category>/README.pt-BR.md, sob "<PT heading>":
- [Title](url): Descrição em português.

Entrada para <category>/README.md, sob "<EN heading>":
- [Title](url): English description.
```

Omit any entry block that cannot yet be placed because the user needs to approve a new category or subcategory. In that case, provide the suggested category or heading and explain why it fits. For a new category, include the suggested kebab-case folder name and a draft `CATEGORY.md` based on `references/category-template.md`.

Read the relevant category's README files before proposing entries. Match their exact entry format, heading names, ordering and language conventions; do not assume all categories use the same structure.

## Error handling

- Extraction insufficient → stop and ask; keep nothing invented.
- Description unsupported by the page content → return the extraction result and say what's missing.
- Category guidance or README unavailable → report what could not be inspected; do not guess classification or placement.
- If a later step fails, still show the results of the earlier steps.

## Restrictions

- Read-only: never create, edit or delete repository files while running this workflow. Only if the user reviews a proposal and explicitly asks to apply it may you insert entries or create a category.
- New categories and subcategories are proposals requiring user approval; never create directories or headings on your own.
- Do not generate descriptions from assumptions, and do not mix classification advice into descriptions.
- Never invent a reference, source, fact or URL.
