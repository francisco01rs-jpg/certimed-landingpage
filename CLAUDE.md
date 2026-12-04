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

## Organizzazione ad agenti
CertiMed lavora con due reparti di agenti; le decisioni negli snodi restano a Francisco (prodotto e numeri) e Chiara (clienti e mercato).
- **Reparto tech** → repo `certimed-mvp` (skill `tech-lead` e ruoli PO, Architetto, Developer, Tester).
- **Reparto growth** → repo `certimed-website` (Head of Growth, Lead Researcher, Content & SEO, Outreach, Customer Success).

Questo repo è solo la landing dell'evento ed è **pubblico**: niente lead, contatti, bozze di outreach o dati interni qui.

Strumenti installati per lavorare sulla pagina (`.claude/`):
- agenti `seo-specialist`, `a11y-architect`, `code-reviewer`;
- skill `seo`, `browser-qa` (controllo visivo e accessibilità prima di pubblicare);
- regole generali in `.claude/rules/common/` e per il web in `.claude/rules/web/`.

Ogni modifica pubblicata va su un branch `claude/*`; il merge su `main` (= deploy Vercel) lo decide Francisco, i testi verso i clienti li approva Chiara.

## Provenienza di `.claude/`
Selezione da [everything-claude-code](https://github.com/affaan-m/everything-claude-code) (commit `4adeee6`, licenza MIT in `.claude/ECC-LICENSE`). Solo file markdown: nessun hook, script o installer. Gli strumenti tech e growth sono stati spostati nei repo dei reparti.
