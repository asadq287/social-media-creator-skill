# Social Media Creator — Claude Code Skill

A Claude Code slash command (`/social`) that turns Claude into a social media content strategist and builder. Give it an idea — it consults on strategy, drafts copy, then builds branded HTML assets (1080x1920) you can screenshot or screen-record for Instagram, TikTok, and Reels.

## What it does

1. **Discovers your brand** — Reads your project's `social/CLAUDE.md` or `CLAUDE.md` for business context (positioning, audience, proof points, voice). If none exists, it asks you and scaffolds one.
2. **Consults on strategy** — Diagnoses funnel stage (TOFU/MOFU/BOFU), recommends format, sharpens the hook, picks a selling angle, and drafts copy — all before building anything.
3. **Builds branded HTML** — Creates self-contained 1080x1920px HTML files with your brand colors, fonts, and layout. Open in a browser and screenshot.
4. **Repurposes on demand** — Can turn one piece into 7 distinct content assets (Rule of 7).

## Built-in frameworks

The skill has these content strategy frameworks baked in — no setup required:

- **TOFU-MOFU-BOFU** content funnel
- **The Subtle Seller** — selling without selling (Offer Awareness, Case Study, Silent Sticker)
- **Progressive Intrigue** — the Therefore/However/For Example transition test
- **Viral Video Retention** — 6-step Agitation-Retention Protocol
- **Storytelling** — 5-Second Moment + Mino Lee Framework
- **Hook Library** — categorised fill-in-the-blank templates
- **Variable Effort Schedule** — 7-day content calendar balancing energy and goals
- **Rule of 7 Repurposing** — 1 idea into 7 content assets

## Installation

Copy `social.md` into your project's `.claude/commands/` directory:

```bash
mkdir -p .claude/commands
cp social.md .claude/commands/social.md
```

Or clone this repo and copy:

```bash
git clone https://github.com/asadq287/social-media-creator-skill.git
cp social-media-creator-skill/social.md your-project/.claude/commands/social.md
```

Then open Claude Code in your project and type `/social`.

## Usage

```
/social                                  # Shows intro + asks what you want to create
/social carousel explaining our process  # Goes straight to strategy consultation
/social I want to post something today   # Suggests content based on your business context
/social tip post about common mistakes   # Consults, then builds a numbered tips template
```

## How it finds your brand

The skill looks for business context in this order:

1. `social/CLAUDE.md` — A dedicated config file with your brand, audience, differentiators, and proof points
2. `CLAUDE.md` — Your project's root instructions file
3. **Codebase scan** — If you have a website repo, it reads your homepage for positioning, stats, and CTAs
4. **Asks you** — If nothing is found, it interviews you and offers to save the answers as `social/CLAUDE.md`

## Example `social/CLAUDE.md`

The skill will scaffold this for you, but here's the structure:

```markdown
# [Business Name] — Social Media Content System

## Business Context

### What [Business Name] Is
[What the business does and its core thesis.]

### Positioning & Voice
- [How the brand sounds and positions itself]

### Key Differentiators
1. [What makes you different]

### Target Audience
- [Who you're talking to]

### Proof Points
| Metric | Value |
|--------|-------|
| [stat] | [number] |

### Conversion Path
- **Primary CTA**: [e.g., "Book a demo"]
- **Soft CTA**: [e.g., "Subscribe to newsletter"]

## Brand System

### Colors
| Token | Value |
|-------|-------|
| Primary | [hex] |
| Background | [hex] |

### Typography
| Role | Font |
|------|------|
| Heading | [font] |
| Body | [font] |
```

## Output

The skill generates self-contained HTML files at `social/YYYY-MM-DD-description.html`. Each file:

- Is exactly 1080x1920px (9:16 vertical — Instagram/TikTok native)
- Has all CSS inlined (only external dependency: Google Fonts)
- Includes CSS animations that play on page load
- Can be screenshotted (static) or screen-recorded (animated)

## License

MIT
