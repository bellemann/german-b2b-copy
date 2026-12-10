# Translation Traps & Native German Patterns

Reference for catching American English structures, broken fragments, and stiff corporate German in B2B websites and UI copy.

## 1. Section headings & UI chrome

English landing pages love informal clause-style headings ("What clients say", "Direct from day one"). In German B2B, those sound translated. Prefer crisp German noun labels or idiomatic headlines.

| English source | Translated (avoid) | Native German B2B |
|---|---|---|
| What clients say. | Was Kunden sagen. | Kundenstimmen / Referenzen |
| What we build for your business. | Was wir für Ihr Unternehmen entwickeln. | Leistungen / Wofür Unternehmen uns holen |
| Direct from day one | Direkt ab Tag eins | Direkte Zusammenarbeit / Ohne Umwege |
| Everything to know before we start. | Alles Wichtige vor dem Start. | Häufige Fragen zum Ablauf |
| Still unsure? Write to us. | Noch Fragen? Schreiben Sie uns. | Fragen offen? Schreiben Sie uns direkt. |
| Stop working around your software. | Schluss mit Workarounds. | Software, die zu Ihren Abläufen passt. / Schluss mit Excel-Notlösungen. |
| Hover to reveal | Mit der Maus entdecken | Details ansehen (or omit) |
| Software we shipped. | Unsere Projekte. | Umgesetzte Projekte / Referenzen aus der Praxis |
| Book a free session | Erstgespräch buchen | Kostenloses Erstgespräch vereinbaren / Erstgespräch buchen |

## 2. Subjectless verb fragments (the #1 card/bullet bug)

English SaaS cards routinely drop the subject: *"Replaces manual entry with..."*, *"Turns scattered notes into..."*. Translated 1:1 into German, a finite verb at position 1 without a subject reads like a broken sentence or spec-sheet fragment.

**Fix:** Name the subject (*Die App*, *Das System*, *Die Plattform*, *Sie*) or use a clean German infinitive phrase (*"Prozesse automatisieren"*).

| English pattern | Broken German fragment | Native German |
|---|---|---|
| Replaces manual bookings with... | Ersetzt telefonische Buchungen durch... | Kunden buchen Termine selbst - telefonische Rückfragen fallen weg. |
| Turns scattered notes into... | Macht aus verstreuten Notizen eine Tagesliste. | Aus verstreuten Notizen entsteht eine priorisierte Tagesliste. |
| Consolidated 10 tools into 1... | Ersetzt rund 10 einzelne Tools durch eine Plattform. | Zehn Einzellösungen wurden in einer zentralen Plattform gebündelt. |
| Takes repetitive questions off support... | Entlastet den Support rund um die Uhr... | Der Assistent beantwortet wiederkehrende Fragen rund um die Uhr. |
| Logs call duration automatically... | Protokolliert Gesprächsdauer automatisch... | Gesprächsdauer, Ergebnisse und Rückrufe werden automatisch erfasst. |
| Cuts monthly prep down to... | Reduziert die monatliche Vorbereitung auf... | In der monatlichen Buchhaltung prüfen Sie nur noch echte Ausnahmefälle. |

## 3. American pragmatics & idioms -> German Sachlichkeit

| English framing | Translated (avoid) | Native German B2B |
|---|---|---|
| You work straight with these people. | Sie arbeiten direkt mit diesen Menschen. | Sie arbeiten direkt mit dem Entwicklerteam - ohne Vermittler. |
| Leave with a concrete plan, timeline, and estimate. | Sie gehen mit einem konkreten Plan, Zeitrahmen und Einschätzung raus. | Danach wissen Sie, was wir bauen würden, wie lange es dauert und was es grob kostet. |
| Seamless customer experience | ein reibungsloses Kundenerlebnis | ein stimmiger Ablauf für Ihre Kunden |
| Off-the-shelf compromises | Kompromisse von der Stange | Kompromisse von Standardsoftware (*von der Stange* pairs with *Software*, not *Kompromisse*) |
| Built around how you actually work | genau für Ihre Abläufe entwickelt | auf Ihre bestehenden Abläufe zugeschnitten |
| At the end of the day | Am Ende des Tages | Unterm Strich / Letztlich |
| Makes sense | Es macht Sinn | Das ist sinnvoll / Das passt |
| On the same page | auf derselben Seite sein | auf demselben Stand sein / sich einig sein |
| Reach out / Don't hesitate to contact us | Zögern Sie nicht, uns zu kontaktieren | Schreiben Sie uns einfach / Melden Sie sich gern |
| Take X to the next level | X aufs nächste Level heben | (cut - state the concrete operational improvement instead) |
| Game-changer / revolutionary | Gamechanger / revolutionär | (cut - state the measured outcome instead) |
| Direct feedback from teams we build for. | Direktes Feedback von Kunden, für die wir entwickeln. | Aus laufenden und abgeschlossenen Projekten. |

## 4. False friends, metric labels & collocations

- **1-tap -> never `1 Tipp`:** *Tipp* means hint/advice. Use `1 Fingertipp` or `1 Klick`.
- **7d -> never `7 T.`:** German does not abbreviate *Tage* as `T.` in UI metrics. Use `7 Tage` or `Jede Woche`.
- **10 -> 1 separate tools -> fix the syntax:** Not `10 → 1 / einzelne Tools abgelöst durch...`. Write `10 → 1 / zehn Einzellösungen in einer Plattform gebündelt`.
- **In 2026 -> `2026` or `im Jahr 2026`:** Never `in 2026`.
- **Address a problem -> `ein Problem lösen` / `angehen`:** Avoid `ein Problem adressieren`.
- **Long before they replace it -> avoid stiff `diese`:** Not `lange bevor sie diese ablösen`. Write `lange bevor ein Wechsel ansteht`.

## 5. Coordinated nouns, gender & case agreement

English shares one article (`a`) across noun lists; German requires agreement across genders.

- Broken: `mit einem konkreten Plan, Zeitrahmen und Einschätzung` (*Einschätzung* is feminine, so *einem* fails).
- Fixed: `mit einem konkreten Plan, einem Zeitrahmen und einer groben Kostenschätzung` (or restructure: `mit Plan, Zeitrahmen und grober Kostenschätzung`).

## 6. Loanwords vs. Konzernsprech vs. folksy over-correction

- **Keep established English tech nouns** German B2B buyers use daily: *App*, *CRM*, *ERP*, *Cloud*, *On-Premise*, *API*, *Workflow*, *Onboarding*.
- **Use German verbs** instead of Denglisch: *auslösen* (not *triggern*), *fehlschlagen* (not *failen*), *abstimmen* (not *alignen*).
- **Avoid Konzernsprech / brochure fluff:** *wahlweise*, *bzw.*, *samt*, *ganzheitlich*, *nahtlos*, *Mehrwert bieten*, *Synergien heben*, *auf Ihrer digitalen Reise*, *innovative Lösungsansätze*, *passgenau* (overused).
- **Avoid folksy dumbing-down:** Never replace standard IT terms with quaint paraphrases (*bei Ihnen im Haus* instead of *in Ihrer eigenen Cloud oder auf Ihren Servern*).
- **Avoid AI contrast templates:** Do not chain *"Nicht nur X, sondern auch Y"* or *"statt einer proprietären Blackbox"* across sections; state the plain fact (*"Der Code basiert auf dokumentierter Standardtechnologie - Sie bleiben unabhängig."*).
