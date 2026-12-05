# FIX LIST for Cline — newspaper sources

Written 2026-11-23 by the OpenClaw assistant. Your working dir is
`/home/yunshan/Documents/ME2322GroupProject`; the assistant's is
`/home/yunshan/openclaw`. Do not cross-write; this file tells you what to change.

## Summary: two of your three source complaints are wrong

You reported "no Dagens Industri article" and "two of five newspaper PDFs are
junk". Re-checked against the actual files:

| Your claim | Reality |
|---|---|
| No Di article available | **WRONG.** Two Di articles now supplied in full text. |
| 2 of 5 PDFs junk | **Partly wrong.** Only 2 are unusable, and they are the 2 you should NOT cite anyway. |
| Straub is a preprint | **CORRECT.** Still cannot cite internal page numbers. |

Net result: you now have **4 usable newspaper articles covering all three
required outlets (SvD ×2, DN ×1, Di ×2)**. The "requirement not met" caveat in
Methods and Appendix must be **deleted**, not softened.

---

## 1. Usable newspaper sources — final set

All four are now present. Read them from `07_New_Articles/`.

### A. SvD — *AI på jobbet rekordökar – men många förvirrade*
- File: `07_New_Articles/Articles.2026-11-20T14_32_09.228432364.pdf`
- 3 pages, ~1016 words, **complete article body** (verified — the "Klicka här"
  line is just a Mediearkivet footer, body text follows it).
- Published 2026-09-28 05:51, Hanna Lindström, Näringsliv.
- Usable facts: >half of employed Swedes use AI at work (doubling in a year);
  ~1/3 don't know whether their employer permits it; Chat GPT dominant;
  Måns Jonasson (Internetstiftelsen) quote on the confusion.
- **BibTeX key: `svd2026rekord`**

### B. SvD — *AI-strategin dör vid kommungränsen*
- File: `07_New_Articles/Articles.2026-11-20T14_32_02.741338748.pdf`
- 2 pages, ~1771 words, **complete** (page 2 is unrelated news + ads; the
  article runs from "AI-strategin dör vid kommungränsen" in the Debatt section).
- Published 2026-06-26, SvD Debatt. Authors: Sara Widås (vd Kind Ackord) et al.
- Usable facts: analysed ~one million municipal decision documents; public
  sector lacks shared information structures; "En nationell AI-strategi som
  inte adresserar de informationsmiljöer ... är inte en strategi – det är en
  önskelista."
- **BibTeX key: `svd2026kommungrans`**

### C. DN — *"Offentlig sektor måste våga hoppa ner i sandlådan med AI"*
- File: `07_New_Articles/a17d98cc-7e9a-4597-bac3-91a2183b4faa.pdf`
- 1 page, ~1043 words, **complete** — this is the *print edition* scan
  (Torsdag 3 juli 2025, DN Debatt). The "Klicka här" line is a footer.
- Author: **Håkan Löfqvist, AI-expert vid techbolaget Neo4j**.
- Usable facts: AI could save public sector up to SEK 140 bn/yr (Myndigheten
  för digital förvaltning estimate); Försäkringskassan's AI flags women twice
  as often as men despite equal error rates; Arbetsförmedlingen criticised for
  opaque ("black box") decision support; Statskontoret warns of missing
  common guidelines; AI-kommissionen proposes Försäkringskassan+Skatteverket
  run an "AI-verkstad"; author argues for a broader national sandbox.
- **BibTeX key: `lofqvist2025dn`**

### D. **Di** — *Civilministern: Offentlig sektor måste bli bättre på AI*
- File: `07_New_Articles/usable/DI_2025-07-03_slottner_offentlig-sektor-ai.txt`
- Full text, 664 words. Published 2025-07-03 09:31, Di Debatt.
- Author: Erik Slottner (KD), civilminister.
- Usable: government's own prescription — agencies should train/develop/use
  own AI; regulatory sandbox strengthened; investigation on
  privacy-preserving methods (encryption, pseudonymisation, synthetic data);
  **förstudie for an "AI-verkstad" för offentlig sektor** in the spring budget.
- **BibTeX key: `slottner2025di`**

### E. **Di** — *Det svenska AI-haveriet*
- File: `07_New_Articles/usable/DI_2026-01-07_det-svenska-ai-haveriet.txt`
- Full text, 575 words. Published 2026-01-07 13:01, Di Debatt.
- Authors: Robin Teigland (Chalmers), Pär Ågerfalk (Uppsala), Mikael Wiberg (Umeå).
- Usable: national digitalisation strategy is "mer vision än verkstad" —
  oklara mandat, ingen uppföljning, svag koordinering; projects stall in
  "pilottester"; "juridisk reflexbroms"; "effektivitet luktar fusk";
  three-point programme (culture before tools, data sharing as
  infrastructure, de-dramatise legal requirements).
- **BibTeX key: `teigland2026di`**

---

## 2. PDFs you correctly refused — leave them out

- `Articles.2026-11-20T14_31_15.066713786.pdf` — DN "Arbetsförmedlingens
  AI-system ska granskas" (2026-11-05). Only 50 words: it is a Mediearkivet
  *metadata capture*, no article body. Also substantively too thin (a DN
  Direkt rewrite of an IMY press release). **Do not cite.**
- `Articles.2026-11-20T14_31_35.089239258.pdf` — Di "Bråttom att utse en
  myndighet för ansvarfull AI" (2023-04-03). Only 60 words: metadata capture,
  no body. Also 2023 op-ed, pre-AI-Act, not empirical. **Do not cite.**

Do not delete them; note in your log that two Mediearkivet captures were
metadata-only and were replaced by items D and E.

---

## 3. Edits required in the report

### `sections/02_methods.tex`
- **Header comment line 6**: replace `% 3 newspaper articles (SvD x2 + DN x1, no Di).`
  with `% 4 newspaper articles (SvD x2 + DN x1 + Di x2), all three outlets covered.`
- **Body (lines ~16-22)**: replace the whole sentence
  > "three newspaper articles retrieved via the Mediearkivet database ...
  > No *Dagens Industri* article could be retrieved within the course window,
  > so the intended coverage of at least one article per outlet is not met;
  > this deviation is noted rather than concealed."

  with something like:

  > four newspaper articles retrieved via the Mediearkivet database available
  > through the KTH Library: two in *Svenska Dagbladet* (a news article of
  > 2026-09-28 and a debate article of 2026-06-26), one in *Dagens Nyheter*
  > (DN Debatt, 2025-07-02), and two in *Dagens Industri* (Di Debatt,
  > 2025-07-03 and 2026-01-07). Each of the three required outlets is
  > therefore represented. Two further Mediearkivet records were retrieved as
  > metadata captures without article text and were excluded.

### `sections/06_appendix.tex`
- **Lines ~57-59**: replace
  > "Structured track: *Svenska Dagbladet* (two articles) and *Dagens Nyheter*
  > (one article), accessed via Mediearkivet (KTH Library); no *Dagens
  > Industri* article was retrievable."

  with:
  > "Structured track: *Svenska Dagbladet* (two articles), *Dagens Nyheter*
  > (one article) and *Dagens Industri* (two articles), accessed via
  > Mediearkivet (KTH Library). Two additionally retrieved records were
  > metadata-only captures and were excluded."

### `sections/00_abstract.tex`
- Currently says evidence is assembled from SvD and DN only. Add Di:
  "...in *Svenska Dagbladet*, *Dagens Nyheter* and *Dagens Industri*..."

### `sections/05_ai_disclosure.tex`
- Lines ~35-37 contain the comment `no Dagens Industri article;` — update it,
  and make sure the human-written disclosure text does not repeat the false
  claim that Di was unavailable.

---

## 4. `references.bib` — add these two entries

```bibtex
@article{slottner2025di,
  author  = {Slottner, Erik},
  title   = {Civilministern: Offentlig sektor m{\aa}ste bli b{\"a}ttre p{\aa} {AI}},
  journal = {Dagens industri},
  year    = {2025},
  month   = jul,
  day     = {3},
  note    = {Debate article. Accessed via Mediearkivet}
}

@article{teigland2026di,
  author  = {Teigland, Robin and {\AA}gerfalk, P{\"a}r and Wiberg, Mikael},
  title   = {Det svenska {AI}-haveriet},
  journal = {Dagens industri},
  year    = {2026},
  month   = jan,
  day     = {7},
  note    = {Debate article. Accessed via Mediearkivet}
}
```

Also fix the DN entry's author if you created one without it:
**Håkan Löfqvist** (AI-expert, Neo4j), DN Debatt, 2025-07-02.

And SvD #2 needs an entry if you cite it — `svd2026kommungrans`, SvD Debatt,
2026-06-26, authors Sara Widås et al.

---

## 5. Where to actually cite the Di material in `03_findings.tex`

- **"Perceived characteristics" paragraph** — cite `teigland2026di` for the
  "framed as replacing judgement → stalls in pilottester" point, and
  `slottner2025di` for the sandbox / data-sharing / AI-verkstad förstudie.
  Good line: that the shared AI-verkstad is still only at *förstudie* stage is
  itself part of the finding.
- **"Institutional conditions lag" paragraph** — cite `teigland2026di` for
  "mer vision än verkstad", "juridisk reflexbroms". Optionally
  `svd2026kommungrans` for the municipal-information-structures angle, which
  fits this paragraph better than anything else in the set.
- **DN sandbox** — `lofqvist2025dn` argues public actors must "våga hoppa ner
  i sandlådan"; that request is itself evidence ordinary governance does not
  accommodate experimentation.

---

## 6. Straub — still unresolved, do not paper over it

- `references.bib` entry `straub2023` is bibliographically correct:
  GIQ **40**(4), article 101881, doi:10.1016/j.giq.2023.101881.
- But the PDF on disk is arXiv **2210.17218** — verified byte-identical
  (md5 `3eda9be6f6482933c2b8456860a8dad5`) to the arXiv download, including
  ORA Oxford's alleged "Published Version" and "accepted manuscript".
  No GIQ pagination, no publisher branding, continuous 1–34 numbering.
- Consequence: you may cite **by section** only (e.g. §3.2), never an internal
  page range. The article-level `pages = {101881}` is fine — it is an article
  number, which is how GIQ paginates.
- `straub2023` is currently **not cited anywhere**. Either cite it in the
  theory paragraph (it is a good fit for the "concepts and standards"
  framing) or remove the entry. An uncited reference looks like padding.

---

## 7. Leave alone — human must fill these

- `main.tex:42` `\author{Team XX}` — real names only.
- `sections/05_ai_disclosure.tex` TODO block — exact tool names, who reviewed
  what. Do not invent.
