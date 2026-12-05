# AGENTS.md — ME2322 group project: session memory dump & work log

> Project root: `/home/yunshan/Documents/ME2322GroupProject`
> Course: ME2322 Industrial Transformation and Technological Innovation, HT26
> Assignment: INL1 Part 1 (group report), theme "Adoption of large-language models"
> Deadline: 24 November 2026, 11:59 (report) / seminars 24–25 Nov / Part 2 by 8 Jan 2027
> Last updated: 23 November 2026

This file is the complete memory of the work done on this repository. It is
written to be consistent with the report's own AI disclosure
(`07_Report/sections/05_ai_disclosure.tex`) — the two must always agree.

---

## 1. Current state of the report (verified 2026-11-23)

- **Build:** `latexmk -pdf -interaction=nonstopmode main.tex` → exit 0.
  `07_Report/main.pdf`: 9 pages. 0 undefined citations, 0 `^!` errors.
- **Fonts:** 0 Type 3 fonts (`pdffonts`); `lmodern` loaded (Type 1, selectable text).
- **Bibliography:** `references.bib`, Harvard style (`harvard.sty` + `agsm.bst`).
  18 entries, 18 cited, **0 uncited**.
- **Body word count** (Sections 1–4, script in §8): **1463** (limit 1000–1500
  excluding appendix and references). Per section: Introduction 270, Methods 296,
  Findings 604, Reflections 293.
- **VERIFY markers:** 0 in sources and 0 in rendered PDF.
- **Newspaper evidence:** 5 articles — SvD ×2 (news 2026-09-28; debate
  2026-06-26), DN ×1 (DN Debatt 2025-07-03), Di ×2 (debate 2025-07-03 and
  2026-01-07). All three required outlets covered. "Dagens industri" appears
  9× in the rendered PDF. Full texts of the two Di articles:
  `07_New_Articles/usable/DI_2025-07-03_slottner_offentlig-sektor-ai.txt` and
  `DI_2026-01-07_det-svenska-ai-haveriet.txt` (both retrieved from the web
  editions — see §6 open item about the Methods wording).
- **Journal articles:** 7 cited, all AJG 2+ (PAR 4*, PA 4, GIQ 3, ERSS 2, JEMS 3,
  EIST 3, Annual Review of Sociology 4). Self-selected: Selten et al. 2023,
  Cordella & Gualdi 2024, Straub et al. 2023. Course literature: Wejnert 2002,
  Bresnahan 2024, Susur & Karakaya 2021, Lai & Karakaya 2024.
- **Guest lecture:** G4 (King, Patrick Ghirmai Juhl) cited in Methods + Findings
  (satisfies the ≥1 requirement).
- **Unstructured data:** Försäkringskassan FK 2026/000930 (16 pp., 2026-03-09);
  Försäkringskassan & Skatteverket FK 2025/016953 (126 pp., 2026-01-12);
  Kommittédirektiv 2026:116 (6 pp., 2026-09-03); municipal guidelines from
  Malmö/Lund/Helsingborg/Höör/Skurup via AI Sweden's southern node (v0.9,
  2024-04-26) + companion staff guide.

---

## 2. How the AI use is disclosed (must stay consistent with §5 of the report)

`07_Report/sections/05_ai_disclosure.tex` states, accurately:

- An AI assistant (Cline, with a team of subagents) drafted initial versions of
  the report structure, the theoretical framing and the prose of sections 1–4;
  all drafted text was reviewed, revised and fact-checked by the team.
- AI assistance was used to identify candidate journal articles; CABS AJG
  ranking was checked against the guide.
- An AI assistant located and evaluated the newspaper articles and produced the
  evidence notes (`evidence-notes.md`) on which the report's newspaper citations
  rest; the choice of sources was checked against the course requirements.
- A `% TODO (team)` block in the section lists what the team must confirm and
  personalise before submission (tool names/models, who reviewed what, whether
  AI touched the final prose, the newspaper selection story, who retrieved the
  PDFs).

Any process document must not claim anything stronger or weaker than this.

## 3. Complete work log (chronological)

### 3.0 Preflight / permissions (20–21 Nov)
- `07_Report` and `08_External_sources` were root-owned; the baseline build
  failed with latexmk exit 13 ("Cannot write file 'main.aux'").
- Fixed by `chown -R yunshan:yunshan 07_Report 08_External_sources` (via polkit,
  password supplied by the user; `sudo` itself is blocked in this headless
  environment because `pam_fprintd` hangs before password auth).
- Baseline build after the fix: exit 0, 7 pages.

### 3.1 Phase 1 — evidence extraction
- All 8 source PDFs read with `pdftotext`; page numbers obtained by counting
  form-feed markers.
- Deliverable: `07_Report/evidence-notes.md` (~58 KB) — per-source records with
  verbatim Swedish quotes, page numbers, and bibliographic facts.
- Two files in `07_New_Articles/` were identified as **unusable** metadata
  captures (headline + "Klicka här för att läsa webartikeln", 469/484 chars):
  `Articles.2026-11-20T14_31_15…` ("Arbetsförmedlingens AI-system ska granskas",
  2026-11-05) and `Articles.…14_31_35…` ("Debatt: Bråttom att utse en myndighet
  för ansvarfull AI", 2023-04-03). Not cited.
- Key correction vs. the original brief: the FK2025 "isolerade pilotprojekt"
  quote is on **p.14**, not p.26; cited as p.14 everywhere.
- `straub2023`: the file on disk was the arXiv preprint (MD5-identical to
  arXiv:2210.17218) at the time; the bibliography cites the published GIQ 40(4)
  101881 version. (A later check on 23 Nov confirmed the typeset GIQ version is
  now on disk and the preprint copy was renamed …_SUPERSEDED.pdf.)

### 3.2 Phase 2 — bibliography
- Added 8 empirical entries to `references.bib` (keys `lofqvist2025sandbox`,
  `svd2026aiwork`, `svd2026municipal`, `fk2026ai`, `fk2025verkstad`,
  `dir2026116`, `kommun2024riktlinjer`, `kommun2024vagledning`), with escaped
  Swedish characters; 2 Di entries (`slottner2025di`, `teigland2026di`) were
  added later (23 Nov) by the team.
- `bibtex main` clean; empty-author warning for the anonymous SvD news article
  fixed by using the outlet as the author entity (standard Harvard practice).
- On 23 Nov (final cleanup): 11 uncited course-literature entries deleted;
  18/18 entries now cited, 0 orphans.

### 3.3 Phases 3–6 — prose (findings, reflections, abstract, disclosure, methods)
- Both `[VERIFY]` markers in Findings resolved with real citations.
- Deleted the unsupported comparative adoption-speed claim (no source measures
  it); wrote the weaker, SvD-supported claim instead.
- "Binding constraint" wording weakened to match FK2026's actual phrasing
  ("en central ram", pp.14–15).
- "Employers always one step behind" attributed to the article's reporting
  (journalist's paraphrase), not as a direct quote.
- Selten et al. cited for confirmation bias only (automation bias was the
  weaker mechanism in their data, p.271).
- Reflections now cite Selten 2023, Cordella & Gualdi 2024, FK2026 p.11 +
  Lai & Karakaya 2024 (burden shifting).
- Abstract states the real evidence base: SvD, DN and Dagens industri, public-
  sector documents, journal articles.
- Methods updated to the actual retrieved set (5 articles, all three outlets).
- AI-disclosure bullet fixed (it had falsely claimed AI was not used for the
  newspaper evidence) and the `% TODO (team)` block appended.
- Final cleanup (23 Nov): one sentence citing `straub2023` added to Findings
  "The general-purpose gap" ("fragmented landscape … concepts and standards
  developed in isolation"); 11 orphan bib entries removed; word count 1463.

### 3.4 Phase 7 — build & verification
- Final: latexmk exit 0; 9 pages; Type 3 fonts 0; `^!`/Undefined 0;
  `grep -iE 'Warning--|Warning:|^!|error' main.blg` empty (the literal
  `grep -iE 'error|warning' main.blg` always matches bibtex's stats line
  `warning$ -- 0`, which is a counter, not a diagnostic); VERIFY 0;
  all 18 references render on the references page; "Dagens industri" ×9.

---

## 4. Requirements audit (23 Nov) — status snapshot

Met: theme + RQ; ≥1 L1–4 concept; demarcated case; 5 newspapers, ≥1 per outlet;
unstructured track; guest lecture; 7 AJG 2+ journal articles; body 1463 words;
suggested structure; Harvard references; AI disclosure present; build clean.

Open human items (see §6): team names, disclosure personalisation, AJG
self-check, Mediearkivet wording, executive-summary/word-count decision,
seminar preparation, Part 2 reflection.

---

## 5. Key files and ownership rules (from the original task brief)

- `07_Report/evidence-notes.md` — verification record; every cited claim must
  be traceable to it.
- `07_Report/references.bib` — Harvard/agsm; never migrate to biblatex.
- `07_Report/sections/03_findings.tex` + `04_reflections.tex` — evidence-backed
  prose; no unsourced claims.
- `07_Report/sections/05_ai_disclosure.tex` — truthful; must match this file.
- `07_New_Articles/usable/` — source texts for the two Di articles; do not delete.
- Never invent sources, pages, quotes, or statistics. Unsupported claims get
  weakened, not backfilled.

## 6. Open items for the team (human-only)

1. Replace `Team XX` in `main.tex` `\author` with real group number/names.
2. Personalise `05_ai_disclosure.tex` per its `% TODO (team)` block.
3. Verify AJG 2024 ratings yourself at charteredabs.org (PAR 4*, PA 4, GIQ 3).
4. Methods says all 5 newspapers came via Mediearkivet, but the two Di texts
   are from the web editions ("Hämtad 2026-11-23 (webbupplaga)"). Either fetch
   the print copies in Mediearkivet or reword the Methods sentence.
5. Executive summary is optional (not in the suggested structure) and its
   ~105 words are not excluded by the 1000–1500 rule. Recommend removing it or
   trimming ~70–100 words from Sections 1–4.
6. Prepare the 7-min seminar presentation (every member presents alone) and
   take feedback notes for Part 2 (due 8 Jan).

## 7. Environment traps (for any future build/edit work)

- Minimal TeX install: check `kpsewhich <pkg>.sty` before adding packages.
  Missing: booktabs, etoolbox, parskip, caption, xcolor, setspace, microtype,
  titlesec, enumitem, tocloft.
- `harvard.sty` has no `\citeauthor` — use `\citeasnoun`, `\cite`,
  `\possessivecite`.
- `lmodern` must stay loaded (Type 1 fonts; plagiarism scanners need selectable
  text).
- Keep `references.bib` + `\bibliographystyle{agsm}`; do not migrate to biblatex.
- Swedish chars in bib must be escaped: {\aa} {\"a} {\"o} {\AA} {\"A} {\"O}.

## 8. Verification commands (canonical)

Word count (body, Sections 1–4):

```bash
cd /home/yunshan/Documents/ME2322GroupProject/07_Report
python3 - <<'PY'
import re
def wc(f):
    s = open(f, encoding='utf-8').read()
    s = re.sub(r'(?m)^%.*$', '', s)
    s = re.sub(r'\\cite[a-z]*(\[[^\]]*\])?\{[^}]*\}', '', s)
    s = re.sub(r'\\paragraph\{[^}]*\}', '', s)
    s = re.sub(r'\\[a-zA-Z]+\*?(\[[^\]]*\])?', '', s)
    s = s.replace('{', '').replace('}', '')
    return len([w for w in s.split() if re.search(r'[A-Za-zÅÄÖåäö]', w)])
tot = 0
for f in ['01_introduction', '02_methods', '03_findings', '04_reflections']:
    n = wc(f'sections/{f}.tex'); tot += n; print(f'{f:18s}{n}')
print('BODY TOTAL        ', tot)
PY
```

Build & checks:

```bash
cd /home/yunshan/Documents/ME2322GroupProject/07_Report
latexmk -pdf -interaction=nonstopmode main.tex
grep -icE "undefined|^!" main.log            # must be 0
grep -iE 'Warning--|Warning:|^!|error' main.blg   # must be empty
pdffonts main.pdf | grep -ci 'Type 3'        # must be 0
pdftotext main.pdf - | grep -c 'VERIFY'      # must be 0
pdfinfo main.pdf | grep Pages
```

## 9. Last verified numbers (23 Nov 2026, final cleanup run)

Build exit 0 · 9 pages · 0 undefined/`!` · 0 Type 3 · 0 VERIFY ·
bib 18/18 cited, 0 uncited · body words 1463 · "Dagens industri" ×9 in PDF.
