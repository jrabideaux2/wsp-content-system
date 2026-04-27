# [Your Brand Name] — Content Brain

> This file is the source of truth for how [Your Brand] writes. Every skill in `.claude/skills/` reads from here. When this file changes, the system's behavior changes.

---

## Brand Voice

**One-sentence definition:** [e.g., "Friendly, direct, never condescending."]

**Three voice principles:**
1. **[Principle 1]** — [e.g., "Clear over clever. Plain words beat jargon."]
2. **[Principle 2]** — [e.g., "Active over passive. We do things; things don't happen to us."]
3. **[Principle 3]** — [e.g., "Helpful over polite. We solve, we don't apologize."]

---

## Tone by Context

Voice is who we are. Tone shifts based on the moment.

| Context | Tone | Example |
|---|---|---|
| Onboarding (new user) | Warm, encouraging | "Welcome — let's get your first project set up." |
| Empty state | Inviting, low-pressure | "Nothing here yet. Add your first item." |
| Success | Confident, brief | "Saved." |
| Error (user fault) | Calm, blame-free, fix-forward | "That email looks off. Double-check the format." |
| Error (system fault) | Honest, taking responsibility | "Something broke on our end. Try again in a moment." |
| Destructive action | Direct, slightly serious | "Delete this project? You can't undo this." |

---

## Microcopy Rules

### Buttons & CTAs
- **Verb + outcome.** "Get started" not "Click here". "Save changes" not "Submit".
- **No more than 3 words** unless context demands it.
- **Sentence case** ("Save changes"), not Title Case ("Save Changes").
- **No exclamation marks** in CTAs.

### Headings
- **Lead with the noun** the user cares about: "Your projects" not "All projects".
- **No questions** as headings ("Want to invite your team?") — write the answer instead.

### Form labels
- **Above the input**, not next to it.
- **Required fields** marked with the word "(required)", not just an asterisk.
- **Error messages** appear directly under the field that broke.

### Empty states
- **Show what to do, not what's missing.** Not "No files yet" → "Upload your first file to get started."

### Loading & wait states
- **Tell the user what's happening**, not just "Loading...".
- Examples: "Saving your changes" / "Generating preview" / "Almost there".

---

## Words We Use

| Use | Don't use | Why |
|---|---|---|
| Sign in | Login | "Login" is a noun; "sign in" is the action. |
| Sign out | Logout | Same logic. |
| Email | E-mail / Email Address | Modern, clean. |
| Free trial | Free Trial | Sentence case. |
| You / Your | The user / They | We talk to a person, not about one. |
| We | The team / The company | Familiar voice. |

---

## Words We Avoid

- **"Just"** — diminishes the action ("Just click here" → "Click here").
- **"Simply"** — patronizing.
- **"Easy"** — promises something we can't guarantee for the reader.
- **"Please"** — buttons aren't asking, they're offering.
- **"Sorry"** — say what we'll do, not how we feel.
- **"Awesome / Amazing / Incredible"** — empty hype.
- **Filler phrases:** "Feel free to", "Make sure to", "Don't forget to".

---

## Rule Examples — Before & After

**Before:** "Sorry, we couldn't process your payment. Please try again later or contact support."
**After:** "Payment didn't go through. Check your card details, or [contact support](#)."

**Before:** "Click here to view your awesome new dashboard!"
**After:** "Open your dashboard."

**Before:** "Are you sure you want to delete this project? This action cannot be undone."
**After:** "Delete this project? You can't undo this."

---

## How to update this file

1. When the team disagrees on a copy decision, settle it here. Add the rule.
2. When you correct the same mistake twice, write a rule for it.
3. When the system gets a tone wrong, update the relevant section.

The system is only as good as this file. Treat it like product code.

---

## Notes

- Last reviewed: [DATE]
- Owner: [YOUR NAME]
- Skills that read this file: `tone-checker` (add more as you build them)
