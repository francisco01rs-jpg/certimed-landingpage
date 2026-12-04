# CertiMed — istruzioni per Claude

## Il prodotto
CertiMed è un software (SaaS) per la **compliance documentale degli studi odontoiatrici** in Italia:
genera, fa firmare e archivia la documentazione obbligatoria dello studio.

- Documenti: consensi informati, DVR (D.Lgs 81/08), nomine privacy/DPO (GDPR), registri antincendio, autorizzazioni sanitarie.
- Firma digitale su tablet in studio (eIDAS), timestamp, hash SHA-256, audit trail completo (chi, quando, da quale dispositivo).
- Promesse chiave: −70% tempo admin, attivazione < 24h, € 0 di setup, "audit-ready in 30 secondi".
- Clienti: titolari e studi associati odontoiatrici. Lingua di prodotto e marketing: **italiano**.

## Questo repository
Oggi contiene solo la **landing page** usata a We Make Future 2025 (Stand B14).

- `index.html` — pagina singola, HTML + CSS + JS inline, nessun build step né dipendenze.
- `vercel.json` — deploy statico su Vercel (`outputDirectory: "."`).
- Sezioni: `#hero`, `#problema`, `#soluzione`, `#come-funziona`, `#live-demo` (simulazione firma), `#social-proof`, `#cta-finale`.
- Design: token CSS in `:root` (blu `--b*`, teal `--t*`, grigi `--g*`), font DM Sans / DM Mono / Instrument Serif (corsivo per le `em` nei titoli).
  Per qualunque output visivo usa la skill **certimed-design** e riusa i token esistenti: niente colori o font nuovi.
- Anteprima locale: `python3 -m http.server 8000` e apri `http://localhost:8000`. Controllo visivo con Playwright (preinstallato).

## Regole di lavoro
- Testi rivolti a clienti in italiano, tono professionale e concreto; niente promesse normative non verificate.
- Dati sanitari dei pazienti (consensi) sono categorie particolari ex art. 9 GDPR: mai dati reali in esempi, demo, test o log.
- Nomi, testimonianze e numeri nella pagina sono marketing: non inventarne di nuovi presentandoli come reali.
- Branch di lavoro `claude/*`; niente push su `main` né deploy senza ok esplicito (vedi "Snodi umani").
- Commit piccoli e descrittivi (stile in `.claude/rules/common/git-workflow.md`).

## Organizzazione ad agenti (bozza, da definire in plan mode)
Due reparti, ognuno con un capo reparto (modello forte) che coordina sotto-agenti (modello più leggero).
Gli agenti eseguono; **le decisioni negli snodi restano a Francisco ("Tu") e Chiara.**

**Workflow tecnico (#tech):** Richiesta → Product Owner → Architetto → Developer → Tester → *ok di Francisco* → Deploy (novità annunciate a #growth). Se il Tester trova un bug si torna al Developer.

**Workflow commerciale (#growth):** Head of Growth (piano settimanale) → Lead Researcher → Content & SEO → Outreach (bozze) → *ok e invio di Chiara* → Demo (Chiara o Francisco) → Customer Success (onboarding, feedback al PO).

### Snodi umani
- **Francisco — prodotto e numeri:** ok ai rilasci in produzione, budget e costi agenti, prezzi e contratti, privacy/GDPR del software, accessi a GitHub e tool.
- **Chiara — clienti e mercato:** demo e chiamate, ok a post e campagne, invio messaggi LinkedIn/email, rapporti con studi e fornitori, voce del brand.
- Nessun agente invia messaggi a terzi, pubblica contenuti o fa deploy in autonomia.

### Mappa ruolo → strumenti già installati (`.claude/`)
| Ruolo | Agenti | Skill |
|---|---|---|
| Product Owner | `planner` | `product-lens` |
| Architetto | `architect`, `security-reviewer` | `security-review`, `healthcare-phi-compliance` |
| Developer | `tdd-guide`, `code-reviewer`, `a11y-architect` | `verification-loop`, `certimed-design` |
| Tester | `e2e-runner` | `e2e-testing`, `browser-qa` |
| Compliance (trasversale) | `healthcare-reviewer` | `healthcare-phi-compliance` |
| Head of Growth | `marketing-agent` | `marketing-campaign`, `market-research` |
| Lead Researcher | — | `lead-intelligence`, `market-research` |
| Content & SEO | `seo-specialist` | `seo`, `article-writing`, `content-engine`, `brand-voice` |
| Outreach | — | `lead-intelligence` (outreach-drafter), `brand-voice` |

Regole generali in `.claude/rules/common/` e per il web in `.claude/rules/web/` (caricate in automatico).

## Provenienza di `.claude/`
Agenti, skill e regole sono una selezione da [everything-claude-code](https://github.com/affaan-m/everything-claude-code)
(commit `4adeee6`, licenza MIT in `.claude/ECC-LICENSE`). Importati solo file markdown: nessun hook, script o installer.
Sono generici e in inglese, pensati per stack diversi (Next.js, Supabase, HIPAA USA): vanno adattati a CertiMed
(GDPR/normativa italiana, sito statico) prima di usarli come ruoli definitivi. Non modificarli alla cieca: se li adatti, annotalo qui.
