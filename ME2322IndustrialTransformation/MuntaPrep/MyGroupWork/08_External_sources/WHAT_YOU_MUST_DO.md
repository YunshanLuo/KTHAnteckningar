# What you must do manually before Cline can finish this

Audited the whole `group project/` tree on 2026-11-20. This file is the
complete answer to "what's left for me?"

**Read the bottom line first:**

- **7 of 16 blocks below are truly yours** (cannot be delegated — they need
  your login, your identity, or your group's consent).
- **6 blocks Cline can do** once the 7 are unblocked.
- **3 blocks are already done.**

Cline can be started **right now** on the parts that don't depend on your
manual work. See §5.

---

## 1. YOURS — cannot be delegated, in priority order

### ☐ 1.1 The five newspaper articles (blocking — highest priority)

This is the only true blocker. Everything downstream waits on it.

- **What:** retrieve 5 articles from Mediearkivet via KTH login, save as PDF
  into `08_External_sources/01_Newspaper_Mediearkivet/`.
- **Which:** the 5 recommended in `ARTICLE_LINKS.md` (headlines, dates,
  URLs and the specific claim each supports are all there).
- **How:** `01_Newspaper_Mediearkivet/README.md` has the permalinks and the
  step-by-step.
- **Watch out:**
  - Mediearkivet defaults to "Last 30 days" — widen the range.
  - DN and Di are **print edition only**, ~24h delay. If one of the
    recommended pieces ran online-only it won't be there — that's most
    likely for the DN and Di **debate** articles (items 3 and 4), since
    debate pieces are often web-exclusive. **Check those two first.** If
    missing, swap in the SvD spares, then tell me and I'll rebalance the
    set so you still have ≥1 from each outlet.
  - Requirement is ≥1 from each of SvD, DN, Di. Minimum viable set is 3;
    you need 4–5.
- **Time:** 20–40 min.

### ☐ 1.2 Confirm the report is a report, not a literature essay (design decision)

The instructions accept two tracks:

1. **Structured:** 4–5 newspaper articles (Mediearkivet).
2. **Unstructured:** "Any information you can find in relation to your case,
   such as company websites, blogspots and any news articles etc."

Our draft does **1 + 2** (newspapers + agency reports + municipal guides).
That's the stronger reading. But your team should agree on it explicitly,
because §Methods claims both tracks.

**No action if you agree.** Flag it to your group so nobody is surprised at
the seminar.

### ☐ 1.3 Real names and team role (identity)

`main.tex` line ~48 says `Team XX`. Replace with real names.
Also: confirm who presents what in the 7-min slot — every member presents
the whole thing alone, so this is not a division-of-labour document.

### ☐ 1.4 The AI disclosure section — your call, your words

`05_ai_disclosure.tex` currently describes AI use honestly but generically.
**You must decide what is true for your group** and rewrite it. Three
specific things to settle:

- Did Cline/this assistant write the prose, or only the structure? Be
  precise — the current text says "drafting support ... initial versions",
  which is accurate for what happened but you may want to state more.
- Was AI used for the literature search? (It was, including the AJG
  lookups. Saying so costs you nothing and the honesty is the point.)
- The last bullet currently says AI was *not* used "for the selection or
  interpretation of the newspaper evidence". **That is only true if you
  actually do 1.1 yourself and read those articles.** If Cline picks the
  claims, this sentence becomes false. Fix it if so.

This is a graded section and a plausibility check. Do not leave it generic.

### ☐ 1.5 Decide the newspaper-source stance (a judgment call, not a task)

3 of the 5 recommended articles are **debate pieces**, not news. The
assignment explicitly permits "debate articles", so this is defensible — but
say so in Methods if you keep them, and note authors' interests (the
kommungräns authors sell AI tools; the civilminister is the minister).

**Either** keep them and label them, **or** swap in reporting. Decide, don't
drift into it.

### ☐ 1.6 Email Beatriz about the missing G2 slides (2-line task)

G2 (John Diklev, Flower) slides were never posted. `G2 - 11-12.md` says
"We have not received any slides from John (yet)."

**Does this block anything? No.** The draft cites G4 (King) only, which
satisfies "at least one guest lecture". This is optional enrichment — do it
if you want a second guest source, skip it if time is short.

### ☐ 1.7 Confirm the AJG 2024 rating yourself

I verified Public Administration = 4, PAR = 4\*, GIQ = 3 against two
independent mirrors of the AJG 2024 list. The instruction says you need to
create an account to access the list, which implies the examiner expects
students to have looked.

**5 minutes, free registration** at charteredabs.org. Spot-check those three.
If my mirror was wrong you want to know before submitting, not after.

---

## 2. CLINE — can do now, no dependency on you

### ☑ 2.1 Read and cite the 3 agency/regulatory PDFs

All present and text-extractable. Verified content:

- `FK2026_000930_AI_datadrivet_arbete.pdf` (16pp, 2026-03-09) — AI-based
  **document interpretation in scanning** (p.11), **masking tool** used in
  disclosure cases (p.11), **synthetic test data** in e-archive development
  (p.11), automation bias named explicitly (p.13), AI competence training +
  guideline for publicly available AI services (p.13), legal framework as
  the binding constraint (pp.14–15), staff survey showing generally
  positive attitude (p.15).
- `FK2025_016953_AI_verkstad_forutsattningar.pdf` (126pp, 2026-01-12) —
  Mörbylånga pilot, ch.3 pp.25–28; p.26 has the killer quote: *"AI-initiativ
  [riskerar] att förbli isolerade pilotprojekt snarare än skalbara och
  tillförlitliga lösningar"* = **"pilots without institutional learning"**,
  almost verbatim our Findings §3 claim.
- `Dir_2026_116_offentlighetsprincipen_AI.pdf` (6pp, 2026-09-03) — the
  public-access principle (offentlighetsprincipen) vs. AI, appointed
  inquiry. Supports the accountability argument in Reflections.

### ☑ 2.2 Cite the 2 municipal guidelines

Verified they are genuinely bottom-up, which is what Methods claims:

- `Kommunala_riktlinjer_generativ_AI.pdf` — compiled by municipal staff in
  **Malmö, Lund, Helsingborg, Höör, Skurup** (April 2024), shared via
  **AI Sweden's southern node**. Explicitly aims to avoid "reinventing the
  wheel" across all 290 municipalities.
- `Kommuner_vagledning_generativ_AI_anstallda.pdf` — practical user guide,
  same partnership, same date, v0.9.

That "avoid reinventing the wheel" line is *direct evidence* for the
institutional-learning gap. Strong for Findings.

### ☑ 2.3 Cite the 3 journal articles present

- `selten2023_street_level_trust_AI_PAR.pdf` (PAR 4*) — published version.
  Supports "perceived characteristics drive adoption" + gives Reflections a
  concrete risk (over-trust of confirming outputs).
- `cordella2024_regulating_generative_AI_GIQ.pdf` (GIQ 3) — published
  version, CC-BY. Supports Reflections §"governance wasn't built for this".
- `straub2023_AI_in_government_GIQ.pdf` (GIQ 3) — ⚠️ **preprint** (MD5 match
  with arXiv:2210.17218). Cline must **not** cite page numbers from it.

### ☑ 2.4 Rewrite the abstract to match actual evidence

`00_abstract.tex` currently claims "Evidence is assembled from Swedish
newspaper reporting" — not yet true. Cline should soften this until 1.1 is
done, then restore.

### ☑ 2.5 Build + verify

`latexmk`, word count, Type 3 fonts, dangling citations. All scripted in
`CLINE_PROMPT.md`.

### ☑ 2.6 Write `evidence-notes.md`

A page-referenced note file so every claim is traceable. Cline is told to
do this.

---

## 3. ALREADY DONE — nothing needed from you

- ☑ All course material downloaded, 13/13 course-literature PDFs verified.
- ☑ LaTeX report compiles clean: **7 pages, ~1130 body words, 0 Type 3
  fonts, 0 undefined citations**.
- ☑ 4 AJG articles selected + ratings verified + 3 PDFs retrieved.
- ☑ `CLINE_PROMPT.md` written (9kb, includes env traps and stop conditions).

---

## 4. Things that will bite you if nobody checks them

These are not tasks, they are traps I hit while building this:

1. **`harvard.sty` has no `\citeauthor`.** Use `\citeasnoun{}`. If Cline
   "fixes" a citation with `\citeauthor` the build dies.
2. **Never add a LaTeX package without `kpsewhich <pkg>.sty` first.**
   Confirmed missing: `booktabs`, `etoolbox`, `parskip`, `caption`,
   `xcolor`, `setspace`, `microtype`, `titlesec`, `enumitem`, `tocloft`.
   Present: `hyperref`, `natbib`, `biblatex` (but do **not** migrate).
3. **`lmodern` must stay loaded.** Without it you get Type 3 bitmap fonts,
   the text becomes unselectable, and plagiarism scanners extract garbage.
4. **The bibliography file must stay `references.bib`** with
   `\bibliographystyle{agsm}`. Migrating to biblatex means rewriting every
   `\cite` for zero benefit.
5. **Word budget: 1130/1500 used.** Cline has ~370 words of headroom. If it
   blows past 1500, something must be cut — likely the `Summary.` paragraph
   at the end of Findings, which partly duplicates the abstract.

---

## 5. You can start Cline NOW

Two things in §1 don't block a meaningful chunk of work: **1.1** (newspapers)
and **1.7** (rating check). Everything in §2 except 2.4 is independent of
them.

So the efficient order is:

1. **Kick off Cline now** with `CLINE_PROMPT.md` → it integrates the 5 PDFs
   in §2.1/2.2/2.3 into Findings + Reflections, writes `evidence-notes.md`,
   and leaves the 2 `[VERIFY]` markers untouched (the prompt explicitly
   tells it to).
2. **While that runs, you fetch the newspapers** (§1.1).
3. **Second Cline pass** → replace the 2 markers with real citations,
   un-soften the abstract, final build.

That's the shortest path. Doing it in the other order means Cline sits idle
waiting on Mediearkivet.

---

## 6. One honest warning

Your Findings section has two sentences that **no source currently
supports**:

- "adoption appears more rapid than where they were framed as replacing
  professional judgement"
- "The most consistent obstacle described across the material is not
  technical capability but the absence of settled guidance on data
  handling, disclosure of AI use in casework, and responsibility for errors"

The second is now *partly* supportable from the FK and AI-verkstad reports
(legal framework as binding constraint, pp.14–15). The first is a
comparative claim about relative speed that none of our sources measures.

**Cline may try to paper over this with primaries.** The prompt forbids it,
but check the diff. If a claim has no source, weaken the claim — don't
manufacture a citation. A hedging sentence is worth more marks than a
supporting reference that doesn't say what it's cited for.
