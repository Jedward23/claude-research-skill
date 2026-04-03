# /research — Deep Industry Research Skill for Claude Code

**Pick an industry. Choose your sources. Get a research report in your inbox.**

One command. Claude does the rest — transcribes YouTube videos, scrapes articles, pulls social media posts, and emails you a beautiful report. Set it on a schedule and never miss a trend again.

```
/research
```

## How It Works

```mermaid
flowchart LR
    A["You type<br/><b>/research</b>"] --> B["Pick an<br/>industry"]
    B --> C["Choose<br/>sources"]
    C --> D["Claude researches<br/>everything in parallel"]
    D --> E["Get a beautiful<br/>report in your inbox"]
    E --> F["Set a schedule:<br/>daily, weekly,<br/>or bi-weekly"]

    style A fill:#0f172a,stroke:#334155,color:#fff
    style B fill:#1e40af,stroke:#3b82f6,color:#fff
    style C fill:#1e40af,stroke:#3b82f6,color:#fff
    style D fill:#7e22ce,stroke:#a855f7,color:#fff
    style E fill:#15803d,stroke:#22c55e,color:#fff
    style F fill:#c2410c,stroke:#f97316,color:#fff
```

## What It Does

1. **You pick an industry** (e-commerce, SaaS, healthcare, fintech, etc.)
2. **Claude suggests sub-topics** based on what's trending right now
3. **You choose your sources** — YouTube, news, blogs, social media, or all of them
4. **Claude researches everything in parallel** — transcribes YouTube videos, scrapes articles, pulls social media posts
5. **You get a structured report** emailed to you as a beautifully formatted HTML email
6. **Set it on a schedule** — daily, weekly, or bi-weekly research digest delivered to your inbox

### What the Email Looks Like

- Gradient header with research metadata
- Executive summary with bold key findings
- Color-coded stat cards with the most important data points
- YouTube video table with clickable links
- Best quotes highlighted in yellow callout boxes
- Social media posts styled like tweet cards
- Categorized actionable takeaways
- All sources linked at the bottom

---

## Quick Start (2 minutes)

### Step 1: Install the Skill

Copy the skill folder into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/Jedward23/claude-research-skill.git

# Copy the skill to your Claude Code skills directory
cp -r claude-research-skill/skills/research ~/.claude/skills/research
```

Or if you prefer, just copy the single file manually:

```bash
mkdir -p ~/.claude/skills/research
curl -o ~/.claude/skills/research/SKILL.md https://raw.githubusercontent.com/Jedward23/claude-research-skill/main/skills/research/SKILL.md
```

### Step 2: Get Your Supadata API Key (Required)

[Supadata](https://supadata.ai/?ref=jason) is what powers the YouTube transcripts, social media scraping, and web scraping. The free tier gives you 100 credits/month — enough for ~4-5 full research sessions.

1. Sign up at [supadata.ai](https://supadata.ai/?ref=jason) (free account)
2. Copy your API key from the dashboard
3. Add it to your shell:

```bash
echo 'export SUPADATA_API_KEY="your_key_here"' >> ~/.zshrc
source ~/.zshrc
```

### Step 3: Get Your Resend API Key (Optional — for email delivery)

If you want the research report emailed to you:

1. Sign up at [resend.com](https://resend.com) (free — 100 emails/day)
2. Copy your API key
3. Add it to your shell:

```bash
echo 'export RESEND_API_KEY="your_key_here"' >> ~/.zshrc
echo 'export RESEARCH_EMAIL="you@example.com"' >> ~/.zshrc
source ~/.zshrc
```

### Step 4: Run It

Open Claude Code and type:

```
/research
```

Or with an industry:

```
/research e-commerce
```

That's it. Claude will walk you through the rest.

---

## How It Works

```
/research
    │
    ├── 1. Pick your industry
    ├── 2. Choose sub-topics (or "all")
    ├── 3. Choose sources (YouTube, news, blogs, social, or all)
    │
    ├── 4. Research (runs in parallel)
    │   ├── Agent 1: YouTube — searches, transcribes top videos via Supadata
    │   ├── Agent 2: News — finds and scrapes articles via Supadata
    │   ├── Agent 3: Blogs — finds and scrapes posts via Supadata
    │   └── Agent 4: Social — finds X/TikTok/Instagram posts via Supadata
    │
    ├── 5. Synthesize — compiles all findings into structured report
    ├── 6. Save — markdown file in your current directory
    ├── 7. Email (optional) — sends HTML email via Resend
    └── 8. Schedule (optional) — set up recurring digest
```

### What Supadata Does

[Supadata](https://supadata.ai/?ref=jason) is the engine behind the research. It provides:

| Endpoint | What It Does | Credits |
|---|---|---|
| `/v1/transcript` | Transcribes YouTube videos | 1 credit |
| `/v1/metadata` | Gets social media post details (YouTube, X, TikTok, Instagram) | 1 credit |
| `/v1/web/scrape` | Scrapes any webpage to clean markdown | 1 credit |

A typical research session uses ~15-25 credits. The free tier gives you 100/month.

---

## Scheduling a Recurring Digest

After your first research run, Claude will ask if you want to set up a recurring email digest:

| Schedule | What You Get |
|---|---|
| **Every day** | Fresh research every morning at 8 AM |
| **Every 2 days** | Research every other day |
| **Every week** | Weekly roundup on Mondays |
| **Every 2 weeks** | Bi-weekly deep dive |

You can change the time, frequency, or cancel anytime by telling Claude:
- "Change my research digest to weekly"
- "Cancel my research digest"
- "List my scheduled research"

> **Note:** Scheduled digests require Claude Code's Remote Triggers feature (Max plan) and both API keys (Supadata + Resend).

---

## Credit Usage

### Supadata (free tier: 100 credits/month)

| Action | Credits |
|---|---|
| Transcribe a YouTube video | 1 |
| Get social media metadata | 1 |
| Scrape a webpage | 1 |
| **Typical full research session** | **~15-25** |

Need more? [Upgrade your plan](https://supadata.ai/?ref=jason) — starts at $5/month for 300 credits.

### Resend (free tier: 100 emails/day)

Each research email = 1 email. Daily digest = 1 email/day. You'll never hit the free tier limit.

---

## File Structure

```
~/.claude/skills/research/
└── SKILL.md          # The complete skill — this is all you need
```

The skill is entirely self-contained in a single markdown file. No dependencies, no build step, no configuration files. Just drop it in and go.

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)
- A [Supadata](https://supadata.ai/?ref=jason) API key (free)
- A [Resend](https://resend.com) API key (free, optional — only for email delivery)

---

## License

MIT — do whatever you want with it.
