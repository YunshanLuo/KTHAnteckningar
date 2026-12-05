# Sources to fetch — ME2322 group work

The report currently has **no real newspaper evidence**. Section 3 contains
`[VERIFY]` markers where citations are needed. This is deliberate: those
citations must come from genuine articles, retrieved by the team.

---

## 1. Newspaper articles (4–5 required) — MANDATORY

**Requirement:** 4–5 articles from *Svenska Dagbladet*, *Dagens Nyheter* and
*Dagens Industri*, with **at least one from each** outlet.

**Access:** Mediearkivet via KTH Library
<https://www.kth.se/en/biblioteket/soka-vardera/kom-at-elektroniskt/atkomst-till-dagstidningar-online-1.1341754>

**Selection criteria used in the report (Section 2):**
- Public-sector AI use, not private-sector deployment
- Reports concrete organisational practice, not forecasts
- Covers more than one framing (endorsement *and* critique)

### Search terms to try
| Swedish | English gloss |
|---|---|
| `AI offentlig sektor` | AI public sector |
| `generativ AI myndighet` | generative AI government agency |
| `ChatGPT kommun` | ChatGPT municipality |
| `AI socialtjänst` / `AI Försäkringskassan` / `AI Skatteverket` | AI in specific agencies |
| `AI arbetsflöde handläggare` | AI workflow case handler |
| `AI kompetens förvaltning` | AI competence administration |

### Where they plug into the report
- **Section 3, paragraph 2** ("Perceived characteristics, not capability") — `[VERIFY]`
- **Section 3, paragraph 4** ("Institutional conditions lag") — `[VERIFY]`

### How to add them
Add to `references.bib`:

```bibtex
@article{svd2026ai,
  author  = {{Svenska Dagbladet}},
  title   = {Exact headline here},
  journal = {Svenska Dagbladet},
  year    = {2026},
  month   = {November},
  day     = {3},
  note    = {Accessed via Mediearkivet}
}
```

Then cite in the text with `\cite{svd2026ai}` and delete the `[VERIFY]` marker.

---

## 2. Journal articles — 4–5 required, AJG grade 2+

**Requirement:** 4–5 articles in journals rated 2, 3, 4 or 4* on the
CABS Academic Journal Guide, at the intersection of your theoretical concept
and empirical case.

**AJG list:** <https://charteredabs.org/academic-journal-guide>

### Journals already verified on AJG (safe to cite)
These are all rated 3 or 4 and are directly on-topic:

| Journal | AJG 2024 | Relevance |
|---|---|---|
| *Research Policy* | 4* | Bergek 2008, Markard 2012 — transition theory |
| *Annual Review of Sociology* | 4 | Wejnert 2002 — diffusion framework |
| *Journal of Economics & Management Strategy* | 3 | Bresnahan 2024 — GPT concept |
| *Environmental Innovation and Societal Transitions* | 3 | Susur & Karakaya 2021; Bennich 2025 |
| *Information and Organization* | 3 | van den Broek 2025 — AI at work |
| *Energy Research & Social Science* | 2 | Lai & Karakaya 2024 |

**Important:** confirm each rating yourself on the AJG site before submission —
ratings are edition-dependent and the exam explicitly asks about this list.

### Still to find (2–3 more, public-sector specific)
The report's case is public-sector knowledge work, so add articles on
digitalisation in public administration. Suggested journals to search
(verify AJG rating first): *Public Administration Review*, *Government
Information Quarterly*, *Information Polity*, *Public Management Review*.

Note: the course literature above is *prescribed reading*. The assignment
asks for articles **you find yourself** — so ideally 4–5 of your final
journal citations should be your own selections, not just the course list.

---

## 3. Guest lecture — already covered

`juhl2026` (G4, King) is in `references.bib` and cited in Sections 2 and 3.
Satisfies the "at least one guest lecture" requirement.

⚠️ **G2 (Flower) slides were never posted to Canvas.** If your team wants a
second guest citation, email Beatriz.

---

## 4. Before submitting — checklist

- [ ] All `[VERIFY]` markers in `sections/03_findings.tex` replaced with real citations
- [ ] 4–5 real newspaper articles added to `references.bib`, at least one per outlet
- [ ] 4–5 AJG 2+ journal articles, ratings confirmed on the AJG site
- [ ] `Team XX` in `main.tex` replaced with real names
- [ ] AI disclosure section edited to match what actually happened
- [ ] Word count re-checked (currently ~1130, limit 1000–1500)
- [ ] Every member can present the whole thing alone (7 min)
