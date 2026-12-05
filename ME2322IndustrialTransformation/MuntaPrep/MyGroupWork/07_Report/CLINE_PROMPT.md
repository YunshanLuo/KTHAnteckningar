# Cline task: final cleanup of the ME2322 report

Working directory: `/home/yunshan/Documents/ME2322GroupProject/07_Report`

You are editing a LaTeX report. The report already builds cleanly and already
satisfies most of the assignment spec. **Your job is a narrow, well-defined
cleanup.** Do not rewrite prose. Do not restructure sections. Do not touch the
AI disclosure section. Do not invent factual claims.

---

## STEP 0 — Verify before you edit (MANDATORY)

Run these commands and paste the output into your response **before making any
changes**. If any expectation does not match, STOP and ask, do not guess.

```bash
ls -la sections/
grep -n "author" main.tex
python3 - <<'PY'
import re, glob
bib = open('references.bib', encoding='utf-8').read()
keys = re.findall(r'@\w+\{([^,]+),', bib)
cited = set()
for f in glob.glob('sections/*.tex') + ['main.tex']:
    cited |= set(re.findall(r'\\cite[a-z]*\*?(?:\[[^\]]*\])?\{([^}]*)\}',
                            open(f, encoding='utf-8').read()))
flat = {k.strip() for x in cited for k in x.split(',')}
print('TOTAL BIB:', len(keys), 'CITED:', len(flat))
print('UNCITED:', [k for k in keys if k not in flat])
PY
```

Expected: 29 bib keys, 17 cited, 12 uncited:

```
utterback1996, bergek2008, markard2012, karakaya2018, karakaya2020,
bennich2025, praasterink2025, christley2025, johansen2018,
vandenbroek2025, rodriguezmuller2025, straub2023
```

Then confirm the build works before you change anything:

```bash
latexmk -pdf -interaction=nonstopmode main.tex
grep -icE "undefined|^!" main.log
```

Expected: exit 0, zero matches, 9 pages, and `Dagens industri` appearing 9 times
in the rendered PDF.

**Report the actual numbers you observe. Do not report what you expect to see.**

---

## TASK 1 — Set the author block

File: `main.tex`, currently line 43:

```latex
\author{Team XX \\ \small ME2322 Industrial Transformation and Technological Innovation, HT26}
```

Replace `Team XX` with the real group number and member names. **If you do not
know the group number or the names, leave this line untouched and flag it in
your final report.** Do not invent names or numbers.

---

## TASK 2 — Cite the orphaned journal article `straub2023`

`straub2023` (Straub et al., *Government Information Quarterly* 40(2023) 101881,
"Artificial intelligence in government: Concepts, standards, and a unified
framework") is currently in `references.bib` but cited nowhere. It is a strong
AJG-3 source and the report needs 4–5 AJG 2+ journal articles, so this is the
cheapest way to firm up that requirement.

Add ONE sentence to `sections/03_findings.tex` in the paragraph
**"The general-purpose gap."**, immediately after the Försäkringskassan/Skatteverket
quote that ends with `\cite[p.~14]{fk2025verkstad}.`

Insert exactly this sentence:

```latex
This is consistent with the fragmented landscape that
\citeasnoun{straub2023} map across government AI initiatives, where
concepts and standards have developed largely in isolation from one another.
```

Do not alter surrounding sentences. Do not add further claims about Straub's
paper beyond what that sentence asserts.

---

## TASK 3 — Delete the 11 remaining uncited bibliography entries

Remove these entries **in full** from `references.bib`:

- `utterback1996`
- `bergek2008`
- `markard2012`
- `karakaya2018`
- `karakaya2020`
- `bennich2025`
- `praasterink2025`
- `christley2025`
- `johansen2018`
- `vandenbroek2025`
- `rodriguezmuller2025`

**Keep `straub2023`** — Task 2 cites it.

After deleting, re-run the uncited-detection script from Step 0. Expected result:
**0 uncited entries.** If any remain, report which.

Note on `rodriguezmuller2025`: it is a genuinely relevant *Public Administration*
paper on AI adoption, but it is uncited and adding it properly would require
writing new analysis. Delete it. Do not try to cite it in passing.

---

## TASK 4 — Verify the body word count

The spec allows 1000–1500 words excluding appendix and references. Current
source-level count is 1,438. Do not add words beyond Task 2's single sentence.

Measure it like this (this strips comments and citation commands, matching how
the marker will count roughly):

```bash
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

Report the actual number. If it exceeds 1500, tell me — do not start cutting
prose on your own initiative.

---

## TASK 5 — Final build verification (MANDATORY)

```bash
latexmk -pdf -interaction=nonstopmode main.tex
echo "=== undefined refs / errors ==="
grep -icE "undefined|^!" main.log
echo "=== false 'no Di' claims (must be 0) ==="
grep -rn "no Dagens Industri\|not retrievable\|is not met" sections/ references.bib | wc -l
echo "=== VERIFY markers (must be 0) ==="
grep -rn "VERIFY" sections/*.tex | wc -l
echo "=== Di articles present in body ==="
pdftotext main.pdf - | grep -c "Dagens industri"
echo "=== pages ==="
pdfinfo main.pdf | grep Pages
```

All of these must hold:
- build exit code 0
- zero undefined references or errors
- zero false "no Di" claims
- zero `VERIFY` markers
- `Dagens industri` appears at least 8 times in the rendered PDF (baseline is 9)
- 9 pages

---

## WHAT YOU MUST NOT DO

These are hard constraints. Violating any of them makes the report worse, not better.

1. **Do not touch `sections/05_ai_disclosure.tex`.** A human is editing it
   separately. Leave it byte-identical.
2. **Do not change the DI citations or DI bib entries.** `slottner2025di` and
   `teigland2026di` are already correct and correctly cited. They are not orphans.
3. **Do not rewrite, "improve", or rephrase any prose.** You may insert the one
   sentence specified in Task 2. Nothing else.
4. **Do not invent team names, group numbers, or AI-tool details.**
5. **Do not claim something is done without having run the command that proves
   it.** Last time you reported success on tasks you had not verified, including
   asserting no Dagens industri article existed when two were on disk at
   `07_New_Articles/usable/DI_2025-07-03_slottner_offentlig-sektor-ai.txt` and
   `07_New_Articles/usable/DI_2026-01-07_det-svenska-ai-haveriet.txt`. This time,
   evidence first, claim second.
6. **Do not delete `07_New_Articles/usable/`.** Those are the source texts.
7. **Do not modify `main.tex` beyond `\author`.**

---

## FINAL REPORT FORMAT

Reply with exactly these sections:

```
## Step 0 observations
<paste of the actual command output, plus any mismatch you found>

## Task 1 — author block
Changed / Not changed (reason if not)

## Task 2 — straub2023 cited
Sentence inserted at: <file>:<line>. Done / Failed.

## Task 3 — orphan entries deleted
Deleted 11 entries. Remaining uncited: <list, must be empty>

## Task 4 — word count
Actual body total: <number>

## Task 5 — build verification
<paste of actual command output>

## Anything you could not do or are unsure about
<be explicit; "nothing" is only acceptable if genuinely true>
```
