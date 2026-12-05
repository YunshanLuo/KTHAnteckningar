# Fetch Status — ME2322 MuntaPrep

Fetched: 2026-12-04 (Canvas course 65438)

## ✅ COMPLETE — everything fetched
On retry the Canvas **Pages API** worked (`/api/v1/courses/65438/pages/<slug>?include[]=body`)
— the earlier "unauthenticated" responses were transient. All content is now downloaded.

### What was fetched
1. **All 33 course files** (Files API) → PeerReports / ReferencePapers / CourseInfo.
2. **All 17 Pages** (Pages API) → converted HTML→Markdown, saved by module folder.
3. **All 12 lecture / guest-lecture slide PDFs** embedded as links inside the lecture
   pages (these were NOT in the Files list) → `Lectures/`.

## Folder contents

### CourseInfo/
- `Course instructions and guidelines.md` — full course PM (readings, grading, exam rules)
- Utterback 1996 PDF (also in ReferencePapers)

### Lectures/
- `Intro - 10 -27.md` + `ME2322 20261027 Intro v5 shared.pdf`
- `L1 - 11 -3.md` + `ME2322 20261103 L1 shared.pdf`
- `L2 - 11 -4.md` + `ME2322 20261104 L2 shared.pdf`
- `L3 - 11 -5.md` + `ME2322 20251105 L3 v3.pdf`
- `L4 - 11 -19.md` + `L4 - Karakaya 20261119 v4.pdf`
- `G1 - 11 -10.md` + `G1 Intro by Beatriz.pdf`, `G1 Anna Wahlberg WWF OPP.pdf`
- `G2 - 11 -12.md` + `G2 - additional insights about OPP EK shared.pdf`
- `G3 - 11 -16.md` + `G3 -KTH guest lecture - Tandem by Tim 261116.pdf`, `G3 - Karakaya - Additional insights from an ongoing AI research project EK.pdf`
- `G4 - 11 -18.md` + `G4 - KTH lecture - Empowering King with AI - A case study in innovation diffusion-2.pdf`

### GroupWork/
- `Group work instructions.md`, `How to assign your team for a seminar -.md`, `Seminar instructions.md`

### OralExams/
- `Oral exam instructions.md` ⭐ (key for munta)
- `How to assign yourself for an oral exam time slot -.md`, `Tutorial (12 -1, drop-in session).md`

### IndividualReflection/
- `Instructions for individual reflections.md`

### ReferencePapers/
- Utterback (1996), Bresnahan (2023)

### MyGroupWork/
- `ME2322_GroupB_Team2_Yunshan_GroupWork.pdf` — **your own group's seminar report**
  (Group B–Team 2: "Adoption of Large Language Models in Swedish Public-Sector
  Knowledge Work — a diffusion-of-innovations perspective").
  The 31 other teams' submissions were removed as they're not relevant to prep.

## Nothing left to fetch manually. ✅
