# Obsidian Vault Organization System

A set of Claude Code skills and templates for maintaining an Obsidian vault. The system provides automated tooling for duplicate detection, note consolidation, and weekly review workflows.

## What's Included

### Claude Code Skills

Three skills in `.claude/skills/` that Claude Code loads automatically:

- **vault-duplicate-detection** — Finds notes with overlapping content or similar titles. Run monthly or when you suspect redundancy.
- **vault-consolidation-detection** — Discovers groups of related notes that could be merged into single comprehensive documents. Uses multi-signal analysis (title patterns, wiki-links, shared tags, note size) with interactive review.
- **vault-weekly-review** — Generates a briefing for your weekly vault maintenance: inbox status, recent activity, daily notes summary, and system health.

### Templates

Five Obsidian templates in `Templates/`:

- **Canonical Note** — Single-source-of-truth reference notes with frontmatter, sections, and related links
- **Daily note** — Structured daily note (action needed, schedule, in progress, notes)
- **Inbox Note** — Quick capture with processing checklist
- **Weekly Review** — Guided weekly maintenance checklist
- **Work project notes** — Work project tracking with ticket and tag fields

### Documentation

- `CLAUDE.md` — Instructions for Claude Code when working in the vault
- `docs/Vault-Organization-System.md` — Full guide to the three-zone organization system
- `docs/Quick-Reference.md` — Cheat sheet for common tasks, searches, and commands

## Installation

### Skills

Copy the `.claude/skills/` directory into your vault:

```
your-vault/
  .claude/
    skills/
      vault-duplicate-detection/
        SKILL.md
      vault-consolidation-detection/
        SKILL.md
      vault-weekly-review/
        SKILL.md
```

Claude Code will pick up the skills automatically when you work in the vault directory.

### Templates

Copy the templates from `Templates/` into your vault's template folder. If you use Templater, update the template folder path in your Obsidian settings.

### CLAUDE.md

Copy `CLAUDE.md` to your vault root and edit it to match your vault's folder structure. The file tells Claude Code about your vault's organization, naming conventions, and folder layout.

## Usage

Once installed, use the skills by asking Claude Code naturally:

```
"Find duplicate notes in my vault"
"Search for notes that could be consolidated"
"Generate my weekly review briefing"
```

## The Three-Zone System

The vault organization follows a three-zone model:

1. **Capture (00-Inbox/)** — Low-friction inbox for everything. Don't overthink where things go.
2. **Active Work** — Time-bound folders for current projects, daily notes, and work in progress.
3. **Reference (Knowledge Base/)** — Consolidated canonical notes as single sources of truth.

Weekly reviews (15-30 minutes) keep the system running: process inbox, review daily notes, check for duplicates, and improve one canonical note.

See `docs/Vault-Organization-System.md` for the full guide.

## License

MIT
