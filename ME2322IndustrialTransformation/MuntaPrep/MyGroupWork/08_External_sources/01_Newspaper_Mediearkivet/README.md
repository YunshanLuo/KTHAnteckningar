# Newspaper articles — fetch protocol

**Status: EMPTY. You must fill this folder.**

The report cannot be submitted without 4–5 real newspaper articles. I cannot
retrieve these: Mediearkivet needs KTH authentication, and there is no honest
way around that.

## Requirement

- 4–5 articles total
- From *Svenska Dagbladet*, *Dagens Nyheter*, *Dagens Industri*
- **At least one from each of the three**
- Retrieved via Mediearkivet (Retriever Research), through KTH Library

## Step by step

1. Log in to KTH Library / Primo with your KTH account.
2. Open the Mediearkivet link for the outlet you want:
   - **Dagens Industri** → <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99609083402456>
   - **Dagens Nyheter** → <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99726688402456>
   - **Svenska Dagbladet** → <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/1es43m/alma99609064802456>
   - Or search across all: <https://kth-ch.primo.exlibrisgroup.com/permalink/46KTH_INST/fhpolk/alma99356012002456>
3. **Change the date range** — it defaults to "Last 30 days".
   Use roughly 2023-01-01 to 2026-11-20.
4. Search, then save the **PDF** version of each article into this folder.

## Search terms

| Swedish | Gloss |
|---|---|
| `AI offentlig sektor` | AI public sector |
| `generativ AI myndighet` | generative AI government agency |
| `ChatGPT kommun` | ChatGPT municipality |
| `AI Försäkringskassan` | AI at the social insurance agency |
| `AI Skatteverket` | AI at the tax agency |
| `AI handläggare` | AI case handler |
| `AI verkstaden` | the AI workshop initiative |
| `AI effektivisering förvaltning` | AI efficiency public administration |

Combine with outlet names if searching the combined index.

## Selection criteria (these are what Section 2 of the report claims)

A good pick satisfies all three:
1. Concerns **public-sector** use of AI, not private-sector deployment.
2. Reports **concrete organisational practice** — a named agency, municipality,
   pilot or decision. Not a forecast or opinion piece.
3. You have at least **one positive and one critical** article overall, so the
   findings can discuss competing framings.

## Naming

Save as: `SVD_2026-03-14_AI-i-handlaggningen.pdf`, `DN_...`, `DI_...`

## After you have them

Add each to `07_Report/references.bib`:

```bibtex
@article{svd2026handlaggning,
  author  = {{Svenska Dagbladet}},
  title   = {Exact headline, in Swedish},
  journal = {Svenska Dagbladet},
  year    = {2026},
  month   = {March},
  day     = {14},
  note    = {Retrieved via Mediearkivet, KTH Library}
}
```

Then in `07_Report/sections/03_findings.tex`, replace each `[VERIFY]` marker
with `\cite{yourkey}` — but only after you have read the article and the
sentence actually reflects what it says.

## Known useful leads (verify in Mediearkivet — do not cite unread)

These are real, dated events that Swedish business press has covered.
Search for them by name:

- **AI-verkstaden** — national AI workshop led by Skatteverket +
  Försäkringskassan, pilot opened 1 July 2026, ten pilot organisations
  including Region Halland and Mörbylånga kommun.
- **Dir. 2026:116** — September 2026 inquiry into the public-access principle
  and AI (offentlighetsprincipen). Generated wide commentary.
- **IMY warning on shared AI chats** — July 2026, Integritetsskyddsmyndigheten
  warned that ~96,000 AI chats had become public after users shared them.
  DN covered this; likely the easiest DN hit.
- **Regeringen AI budget** — autumn 2025, 479 mkr for 2026 announced in a
  Dagens industri debate article. Likely a DI hit.
