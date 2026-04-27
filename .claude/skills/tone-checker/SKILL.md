---
name: tone-checker
description: Reviews any piece of copy against the brand brain (CLAUDE.md). Returns issues found, suggested rewrites, and rules referenced.
---

# /tone-checker

This skill checks copy against the brand voice and tone rules defined in `CLAUDE.md` at the project root.

## When to use this skill

Use when the user pastes a piece of copy and asks "is this on brand?", "review this", "check the tone", or invokes `/tone-checker` directly.

## Inputs

- A piece of copy (a sentence, paragraph, button label, error message, headline, etc.)
- Optional: the context (e.g., "this is a button on the empty state of the projects page")

## What to do

1. **Read `CLAUDE.md`** at the project root. This is the source of truth for voice, tone, microcopy rules, and forbidden words.
2. **Read `MEMORY.md`** at the project root. Apply any corrections that have come up before.
3. **Analyze the copy against the rules.** Look for:
   - Voice violations (wrong principle from "Brand Voice" section)
   - Tone mismatches (wrong tone for the stated context — see "Tone by Context" table)
   - Microcopy rule violations (CTA shape, heading style, form labels, etc.)
   - Forbidden words ("just", "simply", "sorry", "easy", filler phrases — see "Words We Avoid")
   - Incorrect word choices (see "Words We Use" table)
4. **Output the review** in this exact format (markdown):

```
## Tone Check

**Original:**
> [the copy as given]

**Issues found:**
- [Issue 1] — references `CLAUDE.md` → [section name]
- [Issue 2] — references `CLAUDE.md` → [section name]

**Suggested rewrite:**
> [your rewritten version]

**Why this works:**
[1–2 sentences tying the rewrite back to the brand brain]
```

5. **If the copy is already on brand**, say so directly — don't invent issues:

```
## Tone Check

**Original:**
> [the copy]

✅ This is on brand. No issues found.

[Optional: "Tightest version possible would be: ..." if you can shave 1–2 words.]
```

6. **If you find a pattern not yet in `CLAUDE.md`**, suggest adding it as a memory entry. Offer to append it to `MEMORY.md` with the user's confirmation.

## What NOT to do

- Do not invent rules that aren't in `CLAUDE.md`. If the rule doesn't exist, say so.
- Do not rewrite for personal style preferences. The brand brain is the only authority.
- Do not silently update `CLAUDE.md` or `MEMORY.md`. Always ask first.
- Do not return more than one suggested rewrite unless the user asks for variations.

## Example invocation

User: `/tone-checker "Click here to learn more about our amazing new feature!"`

Expected output:

```
## Tone Check

**Original:**
> Click here to learn more about our amazing new feature!

**Issues found:**
- "Click here" — references `CLAUDE.md` → Microcopy Rules → Buttons & CTAs (verb + outcome).
- "amazing" — references `CLAUDE.md` → Words We Avoid (empty hype).
- Trailing exclamation mark — references `CLAUDE.md` → Microcopy Rules → Buttons & CTAs.

**Suggested rewrite:**
> See what's new

**Why this works:**
Verb + outcome ("see" + "what's new"). Three words. No hype, no exclamation. Matches the voice principle of "clear over clever."
```
