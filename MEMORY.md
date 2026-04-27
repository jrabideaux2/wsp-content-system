# Memory — Content System Learning Loop

> This file is the system's memory. Every correction, every edge case, every "we decided X" gets logged here. The system reads this file alongside `CLAUDE.md` so it carries context forward.
>
> Skills append to this file automatically. You can also edit it by hand.

---

## How to read this file

Each entry follows this shape:

```
## YYYY-MM-DD — [Short title]
**Context:** What was being written / who flagged it
**Original:** What the copy said
**Correction:** What we changed it to
**Rule learned:** Why — and where this should apply going forward
```

When you see a pattern repeat 3 times, promote it to `CLAUDE.md` as a real rule.

---

## Entries

### YYYY-MM-DD — Example: Replaced "Click here" with verb + outcome
**Context:** New onboarding email CTA
**Original:** "Click here to set up your account"
**Correction:** "Set up your account"
**Rule learned:** All CTAs should start with a verb and describe the outcome. Already in `CLAUDE.md` → Microcopy Rules → Buttons & CTAs.

---

### YYYY-MM-DD — Example: Removed "Sorry" from error message
**Context:** Payment failure notification
**Original:** "Sorry, your payment was declined."
**Correction:** "Payment didn't go through. Check your card details."
**Rule learned:** Don't apologize in error messages. Tell the user what to do next. See `CLAUDE.md` → Tone by Context → Error (user fault).

---

<!-- New entries go below this line -->
