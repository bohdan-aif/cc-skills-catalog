# Claude Code Skills Catalog

> 31 plug-and-play skills for Claude Code - lead gen, outreach, content creation, video editing, and more

## What Are Claude Code Skills?

Skills are markdown instruction files that give Claude Code deep domain knowledge and specialized capabilities. Install a skill and Claude instantly knows how to perform complex workflows - from scraping leads to editing videos to writing blog posts.

## Installation

Each skill installs with a single command:

```bash
git clone https://github.com/bohdan-aif/cc-skill-{name}.git ~/.claude/skills/{name}
```

Then use the skill's slash command (e.g., `/scrape-leads`) or just describe what you need - Claude Code will automatically use the skill when relevant.

## Skill Bundles

Install multiple related skills at once:

| Bundle | Skills | Install |
|--------|--------|---------|
| [cc-lead-generation](https://github.com/bohdan-aif/cc-lead-generation) | 11 skills: scraping, enrichment, classification, campaigns | `git clone ... && ./install.sh --all` |
| [cc-youtube-content](https://github.com/bohdan-aif/cc-youtube-content) | 7 skills: research, scripting, titles, thumbnails, diagrams, analytics | `git clone ... && ./install.sh --all` |
| [cc-content-repurposing](https://github.com/bohdan-aif/cc-content-repurposing) | 2 skills: shorts extraction, social media publishing | `git clone ... && ./install.sh --all` |
| [cc-presentations-diagrams](https://github.com/bohdan-aif/cc-presentations-diagrams) | 2 skills: HTML slides, Excalidraw diagrams | `git clone ... && ./install.sh --all` |
| [cc-seo](https://github.com/bohdan-aif/cc-seo) | 1 skill: SEO blog posts | `git clone ... && ./install.sh --all` |
| [cc-upwork-outreach](https://github.com/bohdan-aif/cc-upwork-outreach) | 2 skills: job applications, diagrams | `git clone ... && ./install.sh --all` |
| [cc-skill-development](https://github.com/bohdan-aif/cc-skill-development) | 1 skill: TDD skill creation | `git clone ... && ./install.sh --all` |

---

## Individual Skills by Category

### Lead Generation & Enrichment

| Skill | Description | Install |
|-------|-------------|---------|
| [scrape-leads](https://github.com/bohdan-aif/cc-skill-scrape-leads) | Scrape B2B leads via Apify with quality verification and AI classification | `git clone https://github.com/bohdan-aif/cc-skill-scrape-leads.git ~/.claude/skills/scrape-leads` |
| [gmaps-leads](https://github.com/bohdan-aif/cc-skill-gmaps-leads) | Generate B2B leads from Google Maps with deep contact enrichment | `git clone https://github.com/bohdan-aif/cc-skill-gmaps-leads.git ~/.claude/skills/gmaps-leads` |
| [google-serp-leads](https://github.com/bohdan-aif/cc-skill-google-serp-leads) | Scrape Google search results and extract 100+ contact fields with AI | `git clone https://github.com/bohdan-aif/cc-skill-google-serp-leads.git ~/.claude/skills/google-serp-leads` |
| [enrich-emails](https://github.com/bohdan-aif/cc-skill-enrich-emails) | Find missing email addresses using Tomba.io | `git clone https://github.com/bohdan-aif/cc-skill-enrich-emails.git ~/.claude/skills/enrich-emails` |
| [classify-leads](https://github.com/bohdan-aif/cc-skill-classify-leads) | Classify lead responses (interested/not) using Claude AI batch processing | `git clone https://github.com/bohdan-aif/cc-skill-classify-leads.git ~/.claude/skills/classify-leads` |
| [deep-research](https://github.com/bohdan-aif/cc-skill-deep-research) | Research leads and generate personalized pitch decks | `git clone https://github.com/bohdan-aif/cc-skill-deep-research.git ~/.claude/skills/deep-research` |
| [personalize-leads](https://github.com/bohdan-aif/cc-skill-personalize-leads) | Generate deeply personalized icebreakers from lead websites | `git clone https://github.com/bohdan-aif/cc-skill-personalize-leads.git ~/.claude/skills/personalize-leads` |
| [casualize-names](https://github.com/bohdan-aif/cc-skill-casualize-names) | Batch-convert formal names to casual forms for cold email personalization | `git clone https://github.com/bohdan-aif/cc-skill-casualize-names.git ~/.claude/skills/casualize-names` |

### Outreach & Campaigns

| Skill | Description | Install |
|-------|-------------|---------|
| [smartlead-campaigns](https://github.com/bohdan-aif/cc-skill-smartlead-campaigns) | Create and manage SmartLead cold email campaigns | `git clone https://github.com/bohdan-aif/cc-skill-smartlead-campaigns.git ~/.claude/skills/smartlead-campaigns` |
| [smartlead-autoreply](https://github.com/bohdan-aif/cc-skill-smartlead-autoreply) | Auto-reply to cold email responses via SmartLead API | `git clone https://github.com/bohdan-aif/cc-skill-smartlead-autoreply.git ~/.claude/skills/smartlead-autoreply` |
| [generate-demo-site](https://github.com/bohdan-aif/cc-skill-generate-demo-site) | Generate personalized demo websites for leads | `git clone https://github.com/bohdan-aif/cc-skill-generate-demo-site.git ~/.claude/skills/generate-demo-site` |
| [generate-demo-voicebot](https://github.com/bohdan-aif/cc-skill-generate-demo-voicebot) | Create personalized AI voice agents for leads using VAPI | `git clone https://github.com/bohdan-aif/cc-skill-generate-demo-voicebot.git ~/.claude/skills/generate-demo-voicebot` |
| [upwork-apply](https://github.com/bohdan-aif/cc-skill-upwork-apply) | Generate personalized Upwork job applications | `git clone https://github.com/bohdan-aif/cc-skill-upwork-apply.git ~/.claude/skills/upwork-apply` |

### Email Infrastructure

| Skill | Description | Install |
|-------|-------------|---------|
| [zapmail-mailboxes](https://github.com/bohdan-aif/cc-skill-zapmail-mailboxes) | Manage ZapMail email infrastructure and mailbox provisioning | `git clone https://github.com/bohdan-aif/cc-skill-zapmail-mailboxes.git ~/.claude/skills/zapmail-mailboxes` |
| [clean-inboxes](https://github.com/bohdan-aif/cc-skill-clean-inboxes) | Bulk-clean Gmail inboxes via Google Workspace MCP | `git clone https://github.com/bohdan-aif/cc-skill-clean-inboxes.git ~/.claude/skills/clean-inboxes` |

### YouTube & Content Creation

| Skill | Description | Install |
|-------|-------------|---------|
| [write-script](https://github.com/bohdan-aif/cc-skill-write-script) | Write YouTube video scripts with research and hooks | `git clone https://github.com/bohdan-aif/cc-skill-write-script.git ~/.claude/skills/write-script` |
| [research-brief](https://github.com/bohdan-aif/cc-skill-research-brief) | Generate YouTube video research briefs | `git clone https://github.com/bohdan-aif/cc-skill-research-brief.git ~/.claude/skills/research-brief` |
| [generate-title](https://github.com/bohdan-aif/cc-skill-generate-title) | Generate optimized YouTube video titles | `git clone https://github.com/bohdan-aif/cc-skill-generate-title.git ~/.claude/skills/generate-title` |
| [youtube-thumbnail](https://github.com/bohdan-aif/cc-skill-youtube-thumbnail) | Generate YouTube thumbnails with Gemini AI | `git clone https://github.com/bohdan-aif/cc-skill-youtube-thumbnail.git ~/.claude/skills/youtube-thumbnail` |
| [youtube-analytics](https://github.com/bohdan-aif/cc-skill-youtube-analytics) | Analyze YouTube channel performance | `git clone https://github.com/bohdan-aif/cc-skill-youtube-analytics.git ~/.claude/skills/youtube-analytics` |
| [cross-niche-outliers](https://github.com/bohdan-aif/cc-skill-cross-niche-outliers) | Find viral content patterns across YouTube niches | `git clone https://github.com/bohdan-aif/cc-skill-cross-niche-outliers.git ~/.claude/skills/cross-niche-outliers` |
| [generate-diagrams](https://github.com/bohdan-aif/cc-skill-generate-diagrams) | Generate hand-drawn whiteboard diagrams from video scripts | `git clone https://github.com/bohdan-aif/cc-skill-generate-diagrams.git ~/.claude/skills/generate-diagrams` |
| [blog-posts](https://github.com/bohdan-aif/cc-skill-blog-posts) | Write SEO-optimized blog posts for agency websites | `git clone https://github.com/bohdan-aif/cc-skill-blog-posts.git ~/.claude/skills/blog-posts` |

### Content Repurposing

| Skill | Description | Install |
|-------|-------------|---------|
| [create-shorts](https://github.com/bohdan-aif/cc-skill-create-shorts) | Extract vertical shorts from long-form video with captions and branding | `git clone https://github.com/bohdan-aif/cc-skill-create-shorts.git ~/.claude/skills/create-shorts` |
| [post](https://github.com/bohdan-aif/cc-skill-post) | AI social media manager for LinkedIn, X, Instagram, Facebook | `git clone https://github.com/bohdan-aif/cc-skill-post.git ~/.claude/skills/post` |

### Video Production

| Skill | Description | Install |
|-------|-------------|---------|
| [jump-cut-vad](https://github.com/bohdan-aif/cc-skill-jump-cut-vad) | Remove silences from talking-head videos using neural VAD | `git clone https://github.com/bohdan-aif/cc-skill-jump-cut-vad.git ~/.claude/skills/jump-cut-vad` |
| [pan-3d-transition](https://github.com/bohdan-aif/cc-skill-pan-3d-transition) | Create 3D pan transitions in Remotion videos | `git clone https://github.com/bohdan-aif/cc-skill-pan-3d-transition.git ~/.claude/skills/pan-3d-transition` |
| [remotion-best-practices](https://github.com/bohdan-aif/cc-skill-remotion-best-practices) | 37+ reference files for Remotion framework - video creation in React | `git clone https://github.com/bohdan-aif/cc-skill-remotion-best-practices.git ~/.claude/skills/remotion-best-practices` |

### Presentations & Diagrams

| Skill | Description | Install |
|-------|-------------|---------|
| [frontend-slides](https://github.com/bohdan-aif/cc-skill-frontend-slides) | Create animation-rich HTML presentations | `git clone https://github.com/bohdan-aif/cc-skill-frontend-slides.git ~/.claude/skills/frontend-slides` |
| [excalidraw-diagrams](https://github.com/bohdan-aif/cc-skill-excalidraw-diagrams) | Generate Excalidraw diagrams with Gemini AI | `git clone https://github.com/bohdan-aif/cc-skill-excalidraw-diagrams.git ~/.claude/skills/excalidraw-diagrams` |

### Meta / Skill Development

| Skill | Description | Install |
|-------|-------------|---------|
| [writing-skills](https://github.com/bohdan-aif/cc-skill-writing-skills) | Create, test, and deploy Claude Code skills using TDD methodology | `git clone https://github.com/bohdan-aif/cc-skill-writing-skills.git ~/.claude/skills/writing-skills` |

---

## Quick Start

1. Pick a skill from the table above
2. Run the install command (clones into `~/.claude/skills/`)
3. Open Claude Code in any project
4. Use the slash command or describe your task — the skill activates automatically

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed
- API keys vary by skill - check each skill's README for details

## License

All skills are released under the MIT License.
