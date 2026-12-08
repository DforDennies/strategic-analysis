# Contributing

Thank you for helping improve Strategic Analysis Frameworks. This guide covers how to contribute.

## Adding a Framework

Every framework entry **must** include these five sections:

1. **What** — Full definition with historical context (who proposed it, when, why it matters)
2. **When** — Specific conditions where the framework applies, AND where it does NOT apply
3. **How** — Step-by-step process, sub-factors, scoring criteria, or judgment rules
4. **Example** — A real (or realistic) business case. No toy examples.
5. **Common Mistakes** — What goes wrong when people misapply it, and how to avoid it

### Format

```markdown
## Framework Name

**What:** Definition with historical context...

**When:** Use when...

**When NOT to use:** Don't use when...

**How:**
1. Step one...
2. Step two...

**Example:**
...

**Common Mistakes:**
- Mistake 1 — why it's wrong and what to do instead
- Mistake 2 — ...
```

### Where to add

Add your framework to the appropriate reference file in `references/`. Check the [category table in README.md](README.md#categories) to find the right file.

If you also provide an English version, add it to the corresponding file under `references/en/`.

## Deepening an Existing Framework

You can improve existing entries by:

- Adding more sub-factors or scoring criteria to **How**
- Adding a real business case to **Example**
- Adding entries to **Common Mistakes**
- Adding a **Worked Example** section with a step-by-step walkthrough
- Adding comparison tables with related frameworks

## Adding a New Category

1. Create `references/XX-new-category.md` (pick the next number)
2. Create `references/en/XX-new-category.md` (English version)
3. Add index entries to `references/00-index.md`
4. Update the category table in `SKILL.md` (Step 0) and `AGENTS.md`
5. Update the Framework Index at the bottom of `SKILL.md` and `AGENTS.md`
6. Update all three READMEs (`README.md`, `README.zh-TW.md`, `README.ja.md`)

## Translating

- Chinese (Traditional) reference files live in `references/`
- English reference files live in `references/en/`
- The quick-reference index (`references/00-index.md`) is bilingual

When translating, don't translate literally — adapt business examples to the target audience. Framework definitions and judgment criteria should be precise; examples should be culturally relevant.

## Style Guidelines

- Use Markdown tables for structured comparisons
- Use code blocks for ASCII diagrams, payoff matrices, and worked examples
- Keep framework entries self-contained — a reader shouldn't need to jump between files
- Bold key terms on first use: `**BATNA**`, `**WTP**`
- Link related frameworks within the same file: "see BATNA above" or "see `references/11-game-theory.md`"

## Code of Conduct

This project follows the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Be respectful and constructive.

## Questions?

Open an issue with your question — there's no such thing as a dumb framework question.
