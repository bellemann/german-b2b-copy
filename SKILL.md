---
name: german-b2b-copy
description: "Write, translate, or audit natural German B2B website, landing page, UI, and client copy in a clear 'Sie' register (auf Augenhöhe - neither stiff Konzernsprech nor startup Du). Use before drafting German copy, adapting English copy to German, or fixing Americanized phrasing, broken fragments, and AI tells."
---

# German B2B Copy (Sie auf Augenhöhe)

Write German B2B copy that reads like top German engineering and product companies (MaibornWolff, Stripe DE, Qonto DE) - clear *Sie*, real domain vocabulary, zero American hype, zero bureaucratic fluff, zero folksy dumbing-down.

## Voice: Sie auf Augenhöhe

- **Register:** Consistent *Sie*. Direct and confident, never stiff *Konzernsprech* and never buddy-buddy startup *Du*.
- **Sachlichkeit over hype:** Lead with concrete operational realities, not adjectives or aspiration. State what happens today, what the product does, and what changes for the customer.
- **Real domain vocabulary:** Use the exact German and technical terms B2B buyers actually use (*Umgebung*, *Infrastruktur*, *Schnittstellen*, *Cloud*, *On-Premise*, *Abläufe*, *Produktivbetrieb*). Never dumb them down into folksy paraphrases.
- **Verbalstil over Nominalstil:** Prefer active verbs (*Wir binden Ihr ERP an*) over noun stacks (*Die Anbindung Ihrer ERP-Systemlandschaft erfolgt*).
- **Native German sentence structures:**
  - Every body sentence has a clear subject (*Die App...*, *Das System...*, *Sie...*, *Wir...*).
  - For short feature or card lines, use either a **full clause with subject** (*"Qonto AI erstellt Ihre Angebote, Sie prüfen und bestätigen."*) or a **clean German infinitive phrase** (*"Betrug stoppen, ohne das Wachstum zu bremsen"*). Never use English-style subjectless conjugated fragments (*"Ersetzt..."*, *"Macht aus..."*, *"Protokolliert..."*).

## Process

1. **Calibrate against [`references/real-world-benchmarks.md`](references/real-world-benchmarks.md)** before drafting new sections - real verbatim patterns from MaibornWolff, Stripe DE, Qonto DE, and Apple Business DE.
2. **Draft in German from the facts, never line-by-line from English.**
   When English source copy exists, extract the factual claim, drop the English sentence skeleton, and rewrite idioms into native German equivalents (like Apple DE: *"Run your go-to apps"* -> *"Alle wichtigen Apps laufen"*; *"Better for your bottom line"* -> *"Besser fürs Budget"*).
3. **Consult [`references/translation-traps.md`](references/translation-traps.md)** when adapting English copy or auditing an existing German page (headings, subjectless fragments, American calques, false friends, metric units, and article agreement).
4. **Consult [`references/examples.md`](references/examples.md)** for worked B2B before/after rewrites.
5. **Avoid all four failure poles:**
   - **American SaaS-Deutsch:** Literal US headings, hype, idioms, and subjectless card verbs (*Was Kunden sagen*, *1 Tipp*, *Direkt ab Tag eins*, *gehen mit ... raus*, *Ersetzt...*).
   - **Prospekt- / Konzernsprech:** Stiff brochure fillers and empty corporate adjectives (*wahlweise*, *bzw.*, *samt*, *ganzheitlich*, *nahtlos*, *Mehrwert*, *maßgeschneiderte Lösungsansätze*).
   - **Folksy over-correction:** Dumbing down normal IT/B2B vocabulary to sound "conversational" (*bei Ihnen im Haus* instead of *in Ihrer eigenen Cloud oder auf Ihren Servern*; *je nachdem, was besser passt*).
   - **Broken grammar & units:** Gender/case mismatches across noun lists, invented units (*7 T.*), or literal English metric syntax.
6. **Run the completion gate** before returning any copy.

## Typography & formatting

- Real German umlauts (`ä ö ü ß`), never `ae/oe/ue/ss`.
- Spaced ASCII hyphens ` - ` when a dash is needed; prefer periods, commas, or colons over stacked dashes.
- German quotation marks `„..."` with no stray space after `„`.
- Native German units (`0 Min.`, `7 Tage`, `1 Klick` / `1 Fingertipp`, `10 auf 1`).

## Completion gate

Every heading, card line, metric label, and paragraph passes only when all five hold:

1. **Zero English skeleton:** Read aloud, no native German speaker can guess an English source sentence behind it.
2. **Valid German structure:** Every body sentence has a subject; short feature lines use either a full clause or a clean infinitive phrase - zero orphaned third-person verb fragments.
3. **Domain-accurate B2B German:** Real technical/business terms intact; zero *Konzernsprech* fillers (`wahlweise`, `bzw.`, `ganzheitlich`) and zero folksy over-corrections.
4. **Clean grammar & metrics:** Valid article/gender agreement across lists, idiomatic prepositions, and standard German units.
5. **Preserved facts:** No invented claims, numbers, or quotes.
