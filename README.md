# German Tutor (Antigravity Remote Project)

A lightweight configuration repository for a **Google Antigravity Remote Project** that turns the agent into a dedicated German language coach.

## Purpose

Instead of repeating system prompts in every new chat, this repository stores an `AGENTS.md` file at the root. When attached to an Antigravity Remote Project, `AGENTS.md` is automatically loaded as an `always_on` rule on every turn—keeping your German-learning rules isolated from your other coding or work projects.

## Repository Structure

```text
.
├── AGENTS.md   # Auto-loaded tutor instructions and 4-part response format
└── README.md   # Project overview and usage
```

## How It Works

Every message you send—whether in German, English, or a mix—triggers a consistent 4-part response:

1. **Prompt-Check:** Audits your exact prompt for grammar, word order, case, or phrasing, showing both standard *Hochdeutsch* and natural spoken German.
2. **Antwort:** Directly answers your question or continues the conversation/roleplay.
3. **Im Alltag:** Provides 2–3 short, realistic everyday examples of how the concept is used in daily life.
4. **Gesprochenes Deutsch:** Highlights common spoken contractions (*haste*, *'nen*, *auf'm*), modal particles (*mal*, *doch*, *halt*), casual substitutes (*Passt schon*, *Kein Ding*), and flags anything that is spoken-only.

## Setup & Usage

1. **Attach to Antigravity:**
   * **Web / Desktop:** Go to **Projects** → **New Project** → **Remote** → **+ Add Resource** → **GitHub repository** and select this repo.
   * **CLI:** Run `agy --remote-agent`, type `/projects`, create a new project, and attach this repo.
2. **Start Practicing:** Open the project from web, mobile, or terminal (`agy --remote-agent --project="4256aniket/german-tutor"`) and send any message in German or English.

## Customization

Edit `AGENTS.md` to adjust:

* Your target CEFR level (e.g., A2, B1, B2, C1).
* Whether replies default to German or English.
* Extra formatting rules (such as always including articles and plurals for new nouns).
