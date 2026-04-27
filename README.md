# Content System Starter

A starter content system you can open in Claude Code, customize with your brand voice, and deploy as a live tool your team uses on Monday.

Built for the **Build Scalable AI Content Design Systems** workshop with [Yuval Keshtcher](https://uxwritinghub.com).

---

## What's inside

```
content-system-starter/
├── CLAUDE.md                 ← The Brain. Your voice + tone rules.
├── MEMORY.md                 ← The Learning Loop. Auto-updated by the system.
├── .claude/
│   └── skills/
│       └── tone-checker/
│           └── SKILL.md      ← Your first Skill. Run it with /tone-checker.
├── public/
│   └── index.html            ← The Share Link. Deployed to Render as a live URL.
└── render.yaml               ← Ready-to-deploy config (Render Blueprint).
```

The 4 parts of the system:

| Part | File | What it does |
|---|---|---|
| 🧠 The Brain | `CLAUDE.md` | Holds your voice, tone, and brand rules. Every skill reads from this. |
| ⚡ The Action | `.claude/skills/tone-checker/SKILL.md` | A reusable command. Run `/tone-checker` on any copy. |
| 🔄 The Learning Loop | `MEMORY.md` | Logs corrections and edge cases. Gets smarter over time. |
| 🌐 The Share Link | `public/index.html` | Live URL your team opens — no terminal needed. |

---

## 5-step setup

### 1. Use this template
Click the green **"Use this template"** button at the top of this page → **"Create a new repository"** → name it (e.g., `acme-content-system`) → Create.

You now have your own copy of this repo on your GitHub. The original is unchanged.

### 2. Clone it to your computer
Open your terminal and run (replace `YOUR-USERNAME` and `YOUR-REPO-NAME`):

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

### 3. Open it in Claude Code
From inside the folder:

```bash
claude
```

Claude Code automatically reads `CLAUDE.md` and treats it as your brand brain.

### 4. Customize the Brain
Open `CLAUDE.md` and replace the placeholders with your actual brand voice, tone, and rules. We'll do this together in the workshop, step by step.

### 5. Try your first Skill
Inside Claude Code, type:

```
/tone-checker "Click here to download our amazing new feature now!"
```

The skill reads your `CLAUDE.md`, checks the copy against it, and tells you what to change.

---

## Deploying the Share Link

When you're ready to share the tool with your team:

1. Push your changes to GitHub: `git add -A && git commit -m "customize for my team" && git push`
2. Go to [render.com](https://render.com) → **New** → **Static Site** → Connect this repo
3. Render auto-detects the `render.yaml` config — just click **Create Static Site**
4. **Add your Anthropic API key as an environment variable** (see below)
5. You get a live URL like `your-content-system.onrender.com`
6. Share it in your team's Monday standup

### Anthropic API Key (required for the deployed tool)

The deployed web tool calls Claude on behalf of your team. It needs your Anthropic API key — but **never commit the key to this repo**. It goes in Render's encrypted environment variables.

**One-time setup on Render:**

1. From your service in the Render dashboard → **Environment** → **Add Environment Variable**
2. Key: `ANTHROPIC_API_KEY`
3. Value: paste your `sk-ant-...` key (get one at [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys))
4. Save → Render redeploys automatically with the key available to the tool

**Cost expectation:** ~$5 covers your first month of team testing. Each tone-check call costs less than $0.01.

> First time on Render? Sign up with your GitHub account at [render.com/register](https://render.com/register) — free tier covers static sites forever.
>
> Don't have an API key yet? Create one at [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys) and add $5 in credits at [console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing).

---

## What you build during the workshop

By the end of the 2 hours you will have:
- ✅ Customized `CLAUDE.md` with your real brand voice
- ✅ A working `/tone-checker` tuned to your team
- ✅ A `MEMORY.md` log that fills as your team uses the tool
- ✅ A deployed live URL on Vercel
- ✅ The architecture to add `/microcopy-gen`, `/error-message`, or any skill you need next

---

## Need help?

- 📖 [Claude Code Terminal Guide](https://code.claude.com/docs/en/terminal-guide) — what every command does
- 📩 Email Yuval: y@uxwritinghub.com
- 🐙 [Open an issue](https://github.com/Yuvalkesh/content-system-starter/issues) on this repo
