# Cline Task — ME2322 group report: integrate evidence into the LaTeX draft

You are working in the repository `/home/yunshan/openclaw`.

## Objective

Take the existing LaTeX draft at `group project/07_Report/` and integrate
newly supplied evidence from `group project/08_External_sources/`, then make
the report submission-ready.

**Do not invent sources. Do not invent findings.** If a required source is
missing, stop and report it. This is a graded academic assignment; a
fabricated citation is a fail-grade offence. Completing 80% honestly is
better than 100% with one fake reference.

---

## Current state

`group project/07_Report/` contains:

```
main.tex                      document skeleton — already compiles
references.bib                bibliography (Harvard / agsm)
preview.pdf                   current build (~7 pages, ~1130 body words)
sources-to-fetch.md           older checklist, superseded by 08_External_sources/SOURCES.md
sections/00_abstract.tex
sections/01_introduction.tex   ~248 words, complete
sections/02_methods.tex        ~274 words, complete
sections/03_findings.tex       ~362 words, CONTAINS [VERIFY] MARKERS
sections/04_reflections.tex    ~246 words, complete
sections/05_ai_disclosure.tex  needs team edit
sections/06_appendix.tex       complete (2 tables)
```

`group project/08_External_sources/` contains the evidence and its manifest:

```
SOURCES.md                              read this first
WHAT_YOU_MUST_DO.md                     which blocks are the human's vs. yours
01_Newspaper_Mediearkivet/              EMPTY + README with protocol
02_Primary_documents_public_sector/     3 verified PDFs — PRESENT
03_Journal_articles/                    3 PDFs PRESENT + README (+ 1 KTH-only entry)
04_AI_guides_and_policy/                2 verified PDFs — PRESENT
```

**Read `WHAT_YOU_MUST_DO.md` before starting.** It distinguishes what the
human is fetching (newspapers) from what you can integrate now (the agency
reports, municipal guides and journal articles). Do not wait for the
newspapers — begin with what is present.

Verified content markers, already checked — use these, do not re-derive:

- `FK2026_000930` p.11: AI-based document interpretation in scanning;
  masking tool for disclosure cases; synthetic test data. p.13: automation
  bias named; AI competence training; guideline on publicly available AI
  services. pp.14–15: legal framework as the binding constraint. p.15:
  staff survey, generally positive attitude.
- `FK2025_016953` ch.3 pp.25–28: Mörbylånga pilot. **p.26**: "AI-initiativ
  [riskerar] att förbli isolerade pilotprojekt snarare än skalbara och
  tillförlitliga lösningar" — nearly verbatim the "pilots without
  institutional learning" claim.
- Municipal guides: compiled by staff in Malmö, Lund, Helsingborg, Höör,
  Skurup (April 2024), shared via AI Sweden's southern node, explicitly to
  avoid "reinventing the wheel" across all 290 municipalities.
- `straub2023` — **arXiv preprint**, MD5-identical to arXiv:2210.17218. No
  page-number citations from this file.

---

## Hard constraints

### Environment — read before touching `main.tex`

The TeX installation is **minimal**. These packages are NOT installed:
`etoolbox`, `booktabs`, `parskip`, `caption`, `xcolor`, `setspace`.

(`biblatex` *is* present, but the draft uses `harvard` + `bibtex`. Do not
migrate to `biblatex` — it would require rewriting every citation in the
document for no benefit.)

Never add a package without first confirming it exists:

```bash
kpsewhich <package>.sty
```

Currently loaded and working: `fontenc`, `inputenc`, `lmodern`, `geometry`,
`harvard`, `graphicx`, `array`, `url`.

`harvard` does **not** provide `\citeauthor`. Use its native commands:

| Want | Use |
|---|---|
| "Wejnert (2002) argues…" | `\citeasnoun{wejnert2002}` |
| parenthetical "(Wejnert 2002)" | `\cite{wejnert2002}` |
| "Wejnert's (2002)" | `\possessivecite{wejnert2002}` |

`lmodern` must stay loaded — without it the PDF falls back to Type 3 bitmap
fonts, text becomes unselectable, and plagiarism scanners extract garbage.
Verify after any font change with `pdffonts main.pdf` — you must see Type 1
or TrueType, never Type 3.

### Word count

Body text (Sections 1–4) must stay **1000–1500 words**, excluding references
and appendix. Currently ~1130. You have ~370 words of headroom. Measure:

```bash
cd "group project/07_Report"
python3 - <<'EOF'
import re
tot=0
for f in ['sections/01_introduction.tex','sections/02_methods.tex',
          'sections/03_findings.tex','sections/04_reflections.tex']:
    t=re.sub(r'%.*','',open(f).read())
    t=re.sub(r'\\[a-zA-Z]+\*?(\[[^\]]*\])?(\{[^{}]*\})?','',t)
    w=len(t.split()); tot+=w; print(f'{f:34} {w:5}')
print(f'{"TOTAL":34} {tot:5}')
EOF
```

### Build

```bash
cd "group project/07_Report"
latexmk -pdf -interaction=nonstopmode main.tex
```

Must finish with **zero** `^!` errors and zero undefined citations. Check:

```bash
grep -E '^!|Undefined' main.log
grep -iE 'error|warning' main.blg
```

---

## Tasks, in order

### Task 1 — Read the evidence (do this before writing anything)

1. Read `group project/08_External_sources/SOURCES.md`.
2. Read the primary documents. Use `pdftotext` for searching; these are large:

```bash
cd "group project/08_External_sources/02_Primary_documents_public_sector"
pdftotext -layout FK2026_000930_AI_datadrivet_arbete.pdf - | head -200
```

Priorities:
- `FK2026_000930_AI_datadrivet_arbete.pdf` — concrete AI use in case
  handling. Document interpretation in scanning, masking of personal data,
  synthetic test data, AI training for staff. **This is the core of your
  Findings.**
- `FK2025_016953_AI_verkstad_forutsattningar.pdf` — ch. 7 (governance) and
  the Mörbylånga pilot. Evidence of the "pilots without institutional
  learning" pattern.
- `Dir_2026_116_offentlighetsprincipen_AI.pdf` — public-access principle vs
  AI. Supports the accountability argument in Findings §4 and Reflections.
- the two municipal guideline PDFs in `04_AI_guides_and_policy/` — evidence
  that guidance is emerging bottom-up from municipalities, not top-down.

**Record what you actually find as notes** in
`group project/07_Report/evidence-notes.md`, quoting page numbers. Every
claim you later put in the report must be traceable to a page.

### Task 2 — Add citations to `references.bib`

Add entries for the five primary documents you read. Harvard/agsm style.
Report documents are `@techreport`; guidance is `@misc`.

Example shape:

```bibtex
@techreport{fk2026datadrivet,
  author      = {{F{\"o}rs{\"a}kringskassan}},
  title       = {{\"O}ka f{\"o}rm{\aa}gan att anv{\"a}nda {AI} och ny teknik genom datadrivet arbete},
  institution = {F{\"o}rs{\"a}kringskassan},
  type        = {Svar p{\aa} regeringsuppdrag},
  number      = {FK 2026/000930},
  year        = {2026},
  note        = {Dated 2026-03-09}
}
```

⚠️ Escape Swedish characters properly: `{\aa}` `{\"a}` `{\"o}` `{\"A}`.
Unescaped `å` in a `pdflatex` build can break the bibliography.

### Task 3 — Rewrite `sections/03_findings.tex`

This section has two `[VERIFY: newspaper citations]` markers. Requirements:

- Cite the primary documents for concrete claims, **with page numbers**
  where it matters, e.g. `\cite[pp.~7--8]{fk2026datadrivet}`.
- **Leave the `[VERIFY]` markers in place** if the newspaper folder is still
  empty. Do not swap them for primary-document citations and delete the
  marker — the assignment separately requires newspaper evidence, and
  hiding the gap makes it worse, not better. Instead keep the marker and add
  a `% TODO` comment directly above naming exactly what is needed.
- Keep the section's existing argument structure (five paragraphs:
  change agents → perceived characteristics → general-purpose gap →
  institutional lag → summary). Improve it with evidence, don't replace it.
- Watch the word budget. Findings is currently 362 words; you may grow it to
  ~550 by trimming redundancy elsewhere, but the total must stay under 1500.

### Task 4 — Tighten `sections/04_reflections.tex`

Currently correct but asserted rather than evidenced. Add at least one
concrete, cited link between the findings and the sustainability dilemmas —
for example, tie the masking/document-interpretation cases to the
burden-shifting argument from Lai & Karakaya.

### Task 5 — Update the abstract

`sections/00_abstract.tex` currently promises an evidence base that partly
does not exist yet. Soften any claim not yet supported by real sources, and
restore it once the newspaper articles arrive.

### Task 6 — Build and verify

Run the build. Then confirm all of:

```bash
cd "group project/07_Report"
pdffonts main.pdf | grep -ci 'Type 3'      # must print 0
pdftotext main.pdf - | grep -c 'VERIFY'    # report this number honestly
pdfinfo main.pdf | grep Pages
```

Check the rendered references page actually lists every new entry:

```bash
pdftotext -layout main.pdf - | sed -n '/^References/,$p' | head -60
```

---

## Output you must produce

1. Updated `.tex` files in `group project/07_Report/`.
2. `group project/07_Report/evidence-notes.md` — what each source says,
   with page numbers.
3. A clean `preview.pdf`.
4. A final report to me containing:
   - the exact word count of Sections 1–4
   - number of `VERIFY` markers remaining
   - which sources you actually read vs. which were missing
   - anything in the assignment brief you believe is still unmet

## Stop conditions — report instead of guessing

- A package is needed but not installed → stop, report the name.
- The build fails in a way you cannot fix → report the error verbatim.
- A source is missing whose absence blocks a required section → report which
  requirement is blocked. Do not substitute a similar-looking source.
- You find a factual claim in the draft that the sources do not support →
  correct it and tell me what you changed and why.

## Definition of done

- [ ] `latexmk` build clean, zero errors
- [ ] zero Type 3 fonts in output PDF
- [ ] Sections 1–4 total 1000–1500 words
- [ ] every primary document in `02_` and `04_` cited at least once
- [ ] every citation in the text resolves in `references.bib`
- [ ] no invented sources, no invented page numbers
- [ ] `VERIFY` markers either resolved with real newspaper citations or
      still present and reported
