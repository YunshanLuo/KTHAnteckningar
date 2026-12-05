# Verified source inventory

Everything below was checked on 2026-11-20. Status labels matter — read them.

- **DOWNLOADED** — file is in this folder, verified as a valid PDF.
- **VERIFIED METADATA** — source is real and the citation details are correct,
  but the full text is paywalled and you must fetch it yourself.
- **CANDIDATE** — real and on-topic, but I have not read the full text, so
  do not cite a specific claim from it until you have.

---

## 1. Primary documents — DOWNLOADED

`02_Primary_documents_public_sector/`

| File | Source | Notes |
|---|---|---|
| `FK2026_000930_AI_datadrivet_arbete.pdf` | Försäkringskassan (2026), *Öka förmågan att använda AI och ny teknik genom datadrivet arbete*, dnr FK 2026/000930 | 16 pp. Reports concrete AI use in case handling: document interpretation, masking, synthetic test data. **Best single source for the case.** |
| `FK2025_016953_AI_verkstad_forutsattningar.pdf` | Försäkringskassan & Skatteverket (2026), *Förutsättningarna för en AI-verkstad för den offentliga förvaltningen*, FK 2025/016953 / SKV 8-8583-2026 | 126 pp. National AI-workshop proposal. Read ch. 7 (governance) and the Mörbylånga pilot. |
| `Dir_2026_116_offentlighetsprincipen_AI.pdf` | Regeringen (2026), *En analys av tillämpningen av offentlighetsprincipen vid myndigheters användning av AI*, Dir. 2026:116 | 6 pp. The public-access principle vs. AI. Directly supports the accountability argument. |

`04_AI_guides_and_policy/`

| File | Source | Notes |
|---|---|---|
| `Kommunala_riktlinjer_generativ_AI.pdf` | AI Sweden / municipal collaboration (2024), *Användning av generativ AI i kommuner – gemensamt framtagna riktlinjer* | 8 pp. Built by Lund, Kungsbacka, Jönköping, Helsingborg, Höör, Uddevalla. Evidence of bottom-up guideline development. |
| `Kommuner_vagledning_generativ_AI_anstallda.pdf` | AI Sweden (2024), *Användning av generativ AI i kommuner – för anställda* | 7 pp. Practical staff guidance. |

These are the **unstructured data track** required by the assignment.

---

## 2. Newspaper articles — YOU MUST FETCH (4–5 required)

`01_Newspaper_Mediearkivet/README.md` has the search protocol.

**Why I can't do this:** Mediearkivet requires KTH login. There is no
legitimate way for me to authenticate as you. The articles must come through
your KTH account.

**Hard requirement:** at least one article from each of SvD, DN, Di.

Direct entry links (from KTH Library, verified):
- Mediearkivet general: <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/fhpolk/alma99356012002456>
- **Dagens Industri:** <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99609083402456>
- **Dagens Nyheter:** <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99726688402456>
- **Svenska Dagbladet:** <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99609064802456>

⚠️ Two constraints I confirmed in the KTH documentation:
1. Mediearkivet defaults to "Last 30 days" — **change the date range**.
2. For Bonnier titles (Di, DN), the KTH subscription covers the **print
   edition only**, added ~24h after publication. Purely online articles show
   only headline + intro. So pick articles that ran in print.

---

## 3. Journal articles

`03_Journal_articles/` now holds the four self-selected public-sector
articles (see section 3b). The course-reading list is still paywalled as
described below.

| Article | AJG | Status |
|---|---|---|
| Bresnahan (2024), *What innovation paths for AI to become a GPT?*, JEMS 33(2) | 3 | **Bronze OA** — free on Wiley, but Cloudflare blocks scripted download. Open in your own browser and save. |
| Wejnert (2002), *Integrating models of diffusion of innovations*, Annual Review of Sociology 28 | 4 | Paywalled |
| Bergek et al. (2008), *Analyzing the functional dynamics of TIS*, Research Policy 37(3) | 4* | Paywalled |
| Susur & Karakaya (2021), *A reflexive perspective...*, EIST 39 | 3 | OA via UPM repository, blocked by bot check |
| Lai & Karakaya (2024), *Rethinking the sustainability of transitions*, ERSS 113 | 2 | Paywalled |
| van den Broek (2025), *Unpacking AI at work*, Information and Organization 35(3) | 3 | OA |

The remaining articles are already in your
`~/Documents/ME2322GroupProject/06_Course_literature/` — use those copies
rather than downloading again.

### 3b. Self-selected public-sector articles — DONE (AJG verified)

AJG 2024 ratings verified 2026-11-20 against two independent copies of the
liste; both agree. Nothing here is assumed from memory.

| Article | Journal | AJG | File / access |
|---|---|---|---|
| Rodriguez Müller, Tangi & Lerusse (2025), *Understanding the adoption of AI in local government decision-making* | Public Administration | **4** | Not downloadable — no repository copy. Read via KTH. DOI `10.1111/padm.70033` |
| Selten, Robeer & Grimmelikhuijsen (2023), *'Just like I thought'* | Public Administration Review | **4\*** | ✅ `selten2023_street_level_trust_AI_PAR.pdf` (published version, Utrecht repository) |
| Cordella & Gualdi (2024), *Regulating generative AI* | Government Information Quarterly | **3** | ✅ `cordella2024_regulating_generative_AI_GIQ.pdf` (published version, LSE repository, CC-BY) |
| Straub, Morgan, Bright & Margetts (2023), *AI in government: concepts, standards, and a unified framework* | Government Information Quarterly | **3** | ⚠️ `straub2023_AI_in_government_GIQ.pdf` — see warning below |

⚠️ **The Straub file is the arXiv preprint, not the published article.**
The Oxford repository copy is byte-identical to arXiv:2210.17218 (same
MD5). Section structure and page numbers differ from GIQ 40(4), 101881.
Read the journal version via KTH before quoting anything with a page
number, or cite it as a preprint.

All four entries are in `07_Report/references.bib` and compile cleanly.
They are **not yet cited in the body text** — citing them is a separate
step (see CLINE_PROMPT.md).

---

## 4. Guest lecture — already available

G4 (King) is cited in the draft. G2 (Flower) slides were never posted;
email Beatriz if you need a second one.
