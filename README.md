# german-b2b-copy

An Agent Skill for writing, translating, and auditing natural German B2B copy (websites, landing pages, UI, client emails) in a clear **Sie auf Augenhöhe** register - neither stiff *Konzernsprech* nor buddy-buddy startup *Du*.

## Why this exists

Default LLM German is usually American English wearing German words: literal section headings (*"Was Kunden sagen."*), English subjectless card fragments (*"Ersetzt Telefonbuchungen..."*, *"Macht aus verstreuten Notizen..."*), mistranslated metric units (*"1 Tipp"* for *"1-tap"*, *"7 T."* for *"7d"*), and US SaaS idioms (*"Sie gehen mit einem Plan raus"*, *"reibungsloses Erlebnis"*).

This skill fixes that by calibrating against real German B2B websites (**MaibornWolff**, **Stripe DE**, **Qonto DE**, and **Apple Business DE**) and guarding against all four failure poles:
1. **American SaaS-Deutsch** (translated cadence, hype, subjectless fragments, false friends)
2. **Prospekt- / Konzernsprech** (*wahlweise*, *bzw.*, *ganzheitlich*, *nahtlos*, *Mehrwert*)
3. **Folksy over-correction** (dumbing down real IT/business terms to sound "conversational")
4. **Broken German grammar & units** (gender/case mismatches across noun lists, invented abbreviations)

## Install

### Any skills-compatible agent (`skills` CLI)

```bash
npx skills add bellemann/german-b2b-copy
```

### Claude Code / Codex / Cursor / Antigravity (manual `git clone`)

```bash
# Claude Code
git clone https://github.com/bellemann/german-b2b-copy.git ~/.claude/skills/german-b2b-copy

# Universal (.agents / Antigravity / Codex)
git clone https://github.com/bellemann/german-b2b-copy.git ~/.agents/skills/german-b2b-copy

# Cursor (project or global)
git clone https://github.com/bellemann/german-b2b-copy.git ~/.cursor/skills/german-b2b-copy
```

### Claude.ai / Claude Desktop

Download this repo as a `.zip` and upload it under **Settings -> Capabilities -> Skills** (or add the files to a Claude Project).

## Contents

- `SKILL.md` - core voice rules, German-first process, four-pole guardrails, and completion gate
- `references/real-world-benchmarks.md` - verbatim German B2B patterns from MaibornWolff, Stripe DE, Qonto DE, and Apple Business DE
- `references/translation-traps.md` - English-to-German trap tables for headings, fragments, idioms, false friends, and grammar agreement
- `references/examples.md` - worked before/after B2B website rewrites

## License

MIT
