# Adding a new category

1. Create a folder at the repository root, for example `education/`.
2. Add `CATEGORY.md` using the template below.
3. Create `README.pt-BR.md` and `README.md` for the category's entries.
4. Add the category to the tables in `README.pt-BR.md` and `README.md`.

Use the category's `CATEGORY.md` to describe what belongs in it and any organization or classification rules specific to that category. Existing categories without this file are legacy categories; their root README table description and category README contents provide the guidance.

## Template

```markdown
---
description: One line explaining what belongs in this category and when to choose it.
reference: education/README.pt-BR.md   # optional; a representative entry or category README
---

## Organization
- Explain how entries should be grouped and placed.

## Rules
- Add any category-specific curation or classification rule.
```

Omit `## Organization` or `## Rules` when they are not needed. Keep category-specific guidance here rather than adding special cases to the `create-bookmark` skill.
