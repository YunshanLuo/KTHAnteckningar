# Evidence notes — ME2322 group report (Phase 1: evidence extraction)

Extracted 2026-11-20 from `07_New_Articles/` and `08_External_sources/`.
Method: every PDF was read with `pdftotext` (`-layout` where tables/columns matter).
Page numbers = PDF page order, counted by `\f` form-feed markers in the pdftotext
output (page 1 = first `\f` segment). Where a source carries its own printed
pagination (journal articles, FK reports), that is given too and is the one to cite.
Inside code fences, line breaks from the PDF layout are joined with spaces; nothing
else is altered. Swedish passages are quoted verbatim. Claims that could NOT be
verified are listed in "unconfirmed expectations" and marked NOT CONFIRMED in the
source records.

## Requirement context that affects citing (from the project's own manifests)

- `08_External_sources/01_Newspaper_Mediearkivet/README.md`: the assignment needs 4–5
  newspaper articles with **at least one each from SvD, DN, Di**, retrieved via
  Mediearkivet/KTH. The usable articles on disk are **1× DN, 2× SvD — there is NO
  Dagens Industri article yet** (the two remaining PDFs in `07_New_Articles/` are
  metadata captures, see "unusable files"). The ≥1-per-outlet requirement is therefore
  not yet met by these files.
- `08_External_sources/WHAT_YOU_MUST_DO.md` §6 warns that two sentences in the current
  Findings draft have no supporting source ("adoption appears more rapid where…" and the
  "most consistent obstacle…" sentence). Do not manufacture citations for them; weaken
  the claims instead. The second sentence is now *partly* supportable from FK2026_000930
  pp.14–15 and Dir 2026:116 p.3 (see below).
- `CLINE_PROMPT.md` (LaTeX traps, relevant when citing): `harvard.sty` has no
  `\citeauthor` (use `\citeasnoun`); keep `references.bib` + `\bibliographystyle{agsm}`;
  escape Swedish characters in BibTeX entries; keep `lmodern` loaded.
- `08_External_sources/03_Journal_articles/README.md` and `SOURCES.md` (verified
  2026-11-20): `straub2023` on disk is the **arXiv preprint**, MD5-identical to
  arXiv:2210.17218 — see the Straub record for the page-number prohibition.
  `references.bib` cites the published GIQ 40(4), 101881 version.

---

# NEWSPAPERS
## 1. DN Debatt — `a17d98cc-7e9a-4597-bac3-91a2183b4faa.pdf`

- Outlet/institution: Dagens Nyheter, section **DN Debatt** (debate page). Print header
  reads "TORSDAG 3 JULI 2025" with page indicator "5"; dateline in capture: **2025-07-03**.
  (ARTICLE_LINKS.md said 2025-07-02 updated 07-03; the capture says 2025-07-03 — cite
  the capture's date.)
- Title: "Offentlig sektor måste våga hoppa ner i sandlådan med AI"
- Author/byline: **Håkan Löfqvist**, byline at end: "Håkan Löfqvist, AI-expert vid
  techbolaget Neo4j"; standfirst: "skriver Håkan Löfqvist, AI-expert". DN Debatt editors
  printed on page: Amanda Johansson-Murie (redaktör), Soraya Hashim (biträdande redaktör).
- Pages: 1 (single PDF page). Language: Swedish.
- **TYPE FLAG: DEBATE article by an expert with a commercial affiliation (Neo4j).
  Label it as opinion when citing.**
- Quotable material (all p.1):
  - Standfirst (the "orättvisor/förtroende" sentence):
```
AI kan effektivisera myndigheternas arbete och spara miljarder, men felanvändning
riskerar att förstärka orättvisor och underminera förtroendet. Därför krävs en nationell
testmiljö – en så kallad sandlåda – för myndigheter, kommuner och andra där AI-lösningar
kan granskas och utvecklas tryggt innan de når medborgarna
```
  - AI-kommissionen proposal (FK + Skatteverket jointly run it) and the author's extension:
```
AI-kommissionen föreslår därför att Försäkringskassan och Skatteverket gemensamt ska
etablera och driva en så kallad ”AI-verkstad” för offentlig sektor. Det är ett mycket bra
initiativ, men låt oss gå ett steg längre. Sverige bör skapa en bredare AI-sandlåda, en
nationell testmiljö som även involverar kommuner, regioner, universitet och
forskningsinstitut.
```
  - Black box problem (verbatim, including the term):
```
Detta så kallade black box-problem är en stor utmaning eftersom det är avgörande för
förtroendet att kunna förstå och ifrågasätta besluten.
```
  - Concrete agency example (Försäkringskassan):
```
Försäkringskassans AI har visat sig flagga kvinnor dubbelt så ofta som män, trots att
män och kvinnor fuskar lika lite. Det är ett konkret exempel på hur AI kan förstärka
oönskade fördomar och skapa orättvisa om systemet inte granskas tillräckligt noga innan
det sätts i drift.
```
  - Accountability principle:
```
Svensk förvaltningsrätt är tydlig: myndigheterna är alltid ansvariga för sina beslut,
oavsett om AI används eller inte.
```
  - Attribution problem:
```
Vem bär egentligen ansvaret när en algoritm begår ett misstag? Är det myndigheten,
utvecklaren eller den enskilda handläggaren?
```
  - EU regulation and Statskontoret warning:
```
EU:s kommande AI-förordning, som träder i kraft i augusti 2025, ställer höga krav på
ansvarsfull AI-användning.
```
```
Statskontoret varnar också i en rapport för att det saknas gemensamma riktlinjer och
strategier hos våra myndigheter för hur AI bör implementeras på ett ansvarsfullt sätt.
```
  - Additional detail worth citing: Försäkringskassan has introduced AI "bland annat för
    att upptäcka felaktiga utbetalningar vid vab"; Arbetsförmedlingen uses AI to help case
    workers assess the unemployed's need for support but "har fått kritik"; a sandbox could
    "erbjuda juridiskt stöd och vägledning" and enable review of AI decision processes so
    that "transparensen säkerställas och risken för dolda bias minimeras".
## 2. SvD news — `Articles.2026-11-20T14_32_09.228432364.pdf`

- Outlet: Svenska Dagbladet (© Svenska Dagbladet Premium notice). Dateline:
  **2026-09-28 05:51**. Title: "AI på jobbet rekordökar – men många förvirrade".
- Author/byline: **no journalist byline visible in the capture**. The quoted expert is
  Måns Jonasson, "expert på Internetstiftelsen".
- Pages: 3 PDF pages. Language: Swedish. Type: news reporting.
- Source data: the article reports on Internetstiftelsen's report "Svenskarna och
  internet" (p.3 method box ends "Källa: Internetstiftelsen."). NOTE: the article text
  does **not** print a year for the report; it calls it "Internetstiftelsens nya rapport
  'Svenskarna och internet'" and compares "från/sedan förra året". The year 2026 is
  inferred from the article dateline — verify the report's year before citing
  "Svenskarna och internet 2026".
- Page 1 quotes/figures:
  - Lede:
```
Över hälften av svenskarna använder AI på jobbet – en dubblering på ett år. Samtidigt
saknar en tredjedel kunskap kring om deras arbetsgivare ens tillåter det. ”Det påminner
om när sociala medier slog igenom”, säger Måns Jonasson på Internetstiftelsen.
```
  - Core finding (working Swedes):
```
Enligt rapporten använder nu över hälften av förvärvsarbetande svenskar AI i sitt arbete
– en dubblering sedan förra året. Detta gäller både i privat och offentlig sektor.
```
  - The "third don't know" figure:
```
Samtidigt är många förvirrade kring om de ens får använda sig av AI-tjänster som Chat GPT
eller Copilot på jobbet. Nästan en tredjedel av svenskarna vet inte svaret på den frågan,
enligt rapporten.
```
  - Growth rates:
```
Från förra året har användningen av AI-tjänster ökat med runt 20 procentenheter – detta
sker efter flera år av en stadig ökning på runt fem procentenheter.
```
```
Numera vänder sig alltså över sex av tio svenskar till AI-tjänster som Chat GPT, Copilot
eller Claude. Uppemot fyra av tio använder AI-tjänster varje vecka. Nästan två av tio
varje dag.
```
  - "Employers always one step behind" — NOTE: this is the journalist's paraphrase of
    Jonasson, in the inset column, NOT a direct quote:
```
Måns Jonasson, expert på Internetstiftelsen, menar att förvirringen, trots att AI varit
med i några år nu, speglar den höga takt som utvecklingen sker i. Arbetsgivare kommer i
princip alltid att ligga ett steg efter.
```
- Page 2 quotes (direct, attributed to Jonasson unless noted):
```
– Siffrorna visar väldigt tydligt att folk kommer att använda AI vare sig företagen vill
det eller inte. Då behöver man kanske fundera på hur man ska göra det på ett säkert och
bra sätt snarare än att ta tid på sig för att tänka ut hur man ska tillåta det.
```
```
– Det här är nog en sådan där tjur som man måste ta vid hornen.
```
```
– Än så länge så skulle jag säga att det går bra att vara anti, alltså ett tag till. Men
jag tror att på sikt så kommer man att hamna efter och bli mindre anställningsbar helt
enkelt.
```
  - Reported statements on p.2: "Samtidigt kommer det att bli svårare och svårare att
    helt förbjuda AI på jobbet, menar han."; "Av dem som använder AI på jobbet är
    effektivitet den främsta fördelen som pekas ut."; reasons given by those who do not
    want AI at work: "Dubbelarbete, miljöförstöring och att man gör sig själv dummare är
    några av dem."; "Men när AI blir allt mer integrerat i arbetslivet, kommer AI-positiva
    och AI-kunniga att ha en fördel – och de som ställer sig tvekande riskerar i stället
    att hamna efter." Jonasson also warns (p.2): if an employee uses a private account and
    posts company sensitive information or personal data, "då blir det ju en väldigt
    komplex och svår situation både för den anställda, men också för företaget".
- Page 3: method box "Så definieras 'AI-tjänst' i rapporten" — survey question verbatim:
```
“Om du bortser från AI-genererade sökresultat från sökmotorer, vilka av följande
AI-tjänster har du använt de senaste 12 månaderna?” och därefter listat ett tiotal
AI-tjänster som ChatGPT, Copilot och Gemini som fasta svarsalternativ – samt haft ett
öppet svarsalternativ där respondenten kunnat skriva in ytterligare AI-tjänster.
```
  - Followed by "Källa: Internetstiftelsen."
## 3. SvD debate — `Articles.2026-11-20T14_32_02.741338748.pdf`

- Outlet: Svenska Dagbladet, debate page. Capture dateline **2026-06-26**; print page
  header "04. Svenska Dagbladet fredag 26 juni 2026". (ARTICLE_LINKS.md said 2026-06-24
  for the online URL; the capture's print edition is dated 26 June 2026.)
- Title: "AI-strategin dör vid kommungränsen" (published under the topic label
  "Debatt | Kommunala beslut"). Debattredaktör: Carina Stensson.
- Authors exactly as printed: **Sara Widås, "vd för Kind Ackord"**; **Nisse Örnberg,
  "grundare av AI-bolaget Kommunkompasssen"**. CAUTION: the text layer spells the
  company "Kommunkompasssen" (probably a typo for "Kommunkompassen" in the print
  edition) — verify against the paper before citing the company name.
- Pages: 2 PDF pages. Language: Swedish. PDF p.1 is the SvD front-page teaser; the
  debate article sits on PDF p.2 = SvD print page 4 (same page also carries an unrelated
  debate article "Människohandeln måste stoppas" — do not mix them up).
- **TYPE FLAG / CONFLICT OF INTEREST: debate article by authors whose companies develop
  AI tools for public-sector processes — say so explicitly when citing:**
```
Våra bolag utvecklar verktyg som syftar till att förenkla offentliga processer med hjälp
av AI.
```
- Quotable material (SvD print p.4 = PDF p.2):
  - The core claim (≈one million municipal decision documents; cannot learn from own
    experience):
```
Vi har analyserat nära en miljon kommunala beslutsdokument och kan berätta om en
offentlig sektor som saknar verktyg för att lära av egna erfarenheter. Konsekvensen
riskerar att bli att Sveriges AI-strategi stannar vid kommungränsen.
```
  - Institutional learning gap:
```
Sveriges offentliga sektor saknar de gemensamma strukturer för information som gör
institutionellt lärande möjligt. AI synliggör den bristen.
```
  - National strategy reference:
```
Regeringen lanserade i februari en strategi med syftet att Sverige ska bli en av världens
tio främsta AI-nationer.
```
  - Language heterogeneity blocks reuse:
```
Tekniken har möjliggjort en effektiv analys av offentliga beslut. Den visar tydligt att
språket i de offentliga handlingarna skiljer sig så kraftigt att både avancerade
språkmodeller och människor har svårt att tolka informationen. När en detaljplan går
igenom en planprocess i Västerås kan endast en begränsad del av erfarenheterna
återanvändas i Lund.
```
  - "Wish list, not strategy":
```
En nationell AI-strategi som inte adresserar de informationsmiljöer genom vilka Sveriges
investeringar planeras och tillståndsprövas är inte en strategi – det är en önskelista.
```
  - Proposed fix / conclusion:
```
Kommunala beslut som använder samma språk är en förutsättning för effektiva processer.
Det stärker Sveriges investeringsklimat och ger AI-strategin den institutionella grund
den idag saknar.
```
  - Also on the page: "Näringslivet har starka incitament att finansiera ett konsortium
    för kommunal datastandardisering." and "Kapital investeras där processerna är
    förutsägbara. När Estland, Finland eller Danmark levererar tydlighet väljer kapitalet
    dem."

---

# AGENCY / REGULATORY DOCUMENTS
## 6. Försäkringskassan — `FK2026_000930_AI_datadrivet_arbete.pdf` (16 pp.)

- Institution: Försäkringskassan. Title: "Rapport – Öka förmågan att använda AI och ny
  teknik genom datadrivet arbete" (cover: "Svar på regeringsuppdrag"; "Försäkringskassan
  2026"). Case fields: **Datum 2026-03-09**, **Dnr FK 2026/000930**, Version 1.0,
  Informationsklass Öppen (printed on every page header). 16 pages ("16 (16)" footer).
  Language: Swedish. Decision line (p.16): "Beslut i detta ärende har fattats av
  generaldirektör Nils Öberg i närvaro av avdelningschef Stefan Blom, rättschef Ingrid
  Utne och avdelningschef Peter Haglind, samt verksamhetsutvecklare Maria Kristiansson
  och jurist Såma Kader, de senare som föredragande."
- Expected finding check — **p.11** (AI applications in the 2.4 table), all confirmed:
  - Synthetic test data (verbatim table entry):
```
Användning av syntetiska testdata i utvecklingen av e-arkivet.
```
    result column: "Möjliggör en mer effektiv testning och utveckling genom säker
    hantering av testdata utan exponering av känslig information." Status: I drift.
  - AI-based document interpretation in scanning (verbatim):
```
Införande av AI-baserad dokumenttolkning i skanningsprocessen.
```
    result column: "Automatiserar tolkning och extraktion av information ur inkommande
    dokument, vilket effektiviserar handläggningsprocessen och minskar manuellt arbete."
    Status: I drift.
  - Masking tool for disclosure cases (verbatim):
```
Maskning.
```
    result column: "Verktyg för att upptäcka och maskera viss typ av information.
    Tjänsten används vid utlämningsärenden, där maskering av bl.a. personuppgifter krävs,
    vilket minskar det manuella arbetet och ökar effektiviteten och kvaliteten. Tjänsten
    erbjuds även i försöksverksamheten inom ramen för AI-verkstaden." Status: I drift.
- Expected finding check — **p.13** (section 3.2/3.3), all confirmed:
  - Automation bias named explicitly (verbatim, §3.3):
```
En särskild risk med automation och AI-system är att människor tenderar att lita på och
okritiskt följa utfallet från systemet, ett fenomen känt som automation bias. Det innebär
att det krävs hög grad av självständighet och kompetens hos de människor som använder
och övervakar systemet. Denna risk ökar i takt med att transparensen i systemet minskar.
```
  - AI competence training (verbatim, §3.2):
```
Försäkringskassan har tagit fram en grundutbildning i AI för att öka kompetensen kring AI
och därigenom möjliggöra för medarbetare att använda AI på ett ansvarsfullt sätt.
Utbildningar har även tagits fram i AI och teknik, AI och juridik samt AI, diskriminering
och etik.
```
  - Guideline for publicly available AI services (verbatim, §3.2 + footnote 10):
```
Myndigheten har även tagit fram riktlinjer för användandet av allmänt tillgängliga
AI-tjänster i arbetet
```
    footnote 10: "Riktlinjer 2025:01, Användning av allmänt tillgängliga AI-tjänster."
    (Also listed in the p.8 governance table as "Riktlinje 2025:01, Användning av
    allmänt tillgängliga AI-tjänster".)
- Expected finding check — **pp.14–15** legal framework as constraint: SUBSTANTIALLY
  CONFIRMED, but note the document never uses the English phrase "binding constraint".
  What it says (§4, "Hinder och framgångsfaktorer", p.14):
```
Det finns rättsliga och strukturella förutsättningar som påverkar utvecklingstakten.
Flera av dessa utgör både hinder och framgångsfaktorer, beroende på hur de hanteras och
utvecklas.
```
```
Som tidigare nämnts, sätter rättsliga regelverk en central ram för hur data får samlas
in, delas, kombineras och användas.
```
  Supporting phrasings elsewhere: p.3 (summary) "Arbetet med data och AI omfattas av
  komplexa och omfattande regelverk som kräver löpande rättsliga ställningstaganden. Den
  rättsliga ramen påverkar i stor utsträckning om och hur olika datadrivna tillämpningar,
  AI och ny teknik kan användas."; p.6 "Rättsliga förutsättningarna sätter ramen för vad
  som är möjligt att uppnå." Also p.14 on the AI Act: "AI-förordningen innebär
  ytterligare rättsliga ramar. Bland annat aktualiseras förbudet mot social poängsättning,
  vilket begränsar hur uppgifter får användas som grund för risk- och urvalsprofiler.
  Samtidigt ger AI-förordningen möjlighet att behandla personuppgifter för utveckling,
  träning och testning, även om de ursprungligen och lagligen samlats in för andra syften,
  förutsatt att det sker i en AI-regulatorisk sandlåda med ett antal villkor uppfyllda."
- Expected finding check — **p.15** staff survey: CONFIRMED (§4.2 Strukturella
  förutsättningar, verbatim):
```
En genomförd medarbetar- och chefsundersökning visar en generellt positiv inställning
till AI och dess möjligheter att bidra till verksamhetsutveckling och effektivitet.
Resultaten pekar även på behov av fortsatt kompetensutveckling och förändringsstöd, bland
annat kopplat till arbetssätt och roller.
```
- Other citable material: p.4 states the assignment came in the 2026 regleringsbrev
  ("Öka förmågan att använda Al och ny teknik genom datadrivet arbete"); p.10 pilot:
  "en lägesbild pekade på att 8 procent står för 80 procent av de medvetna felaktiga
  utbetalningarna" (risk-based selection profile pilot); p.13 transparency/explainability:
  "Brister avseende transparens och förklarbarhet riskerar att minska allmänhetens
  förtroende för myndigheten och försvåra för allmänheten att tillvarata och utöva sina
  demokratiska rättigheter."; p.13 (footnote 12) cross-references the AI-verkstad report
  (Dnr FK 2025/016953, SKV 8-8583-2026).

## 7. Försäkringskassan & Skatteverket — `FK2025_016953_AI_verkstad_forutsattningar.pdf` (126 pp.)

- Institution: Försäkringskassan and Skatteverket. Title (cover, p.1): "Svar på
  regeringsuppdraget att utreda förutsättningarna för en AI-verkstad för den offentliga
  förvaltningen (Fi 2025/01523)". Case fields: **Datum 2026-01-12**, **Dnr FK 2025/016953**
  and **SKV 8-8583-2026** (every page header). 126 pages ("126" footers). Language:
  Swedish. Signed in the Förord (p.7): "Katrin Westling Palm, Skatteverket" and
  "Nils Öberg, Försäkringskassan". Förord also says: "I juni 2025 fick Försäkringskassan
  och Skatteverket i uppdrag att utreda förutsättningarna för att etablera en så kallad
  AI-verkstad för offentlig förvaltning." and "Vår uppfattning är att en AI-verkstad,
  såsom den idén presenterades i AI-kommissionens slutrapport Färdplan för Sverige,
  (SOU 2025:12), är nödvändig."
- TOC: ch.3 "Vilka insikter har försöksverksamheten inom ramen för uppdraget gett?"
  runs pp.25–28; ch.4 starts p.28. (Confirmed from the document's own TOC, p.3 of 126.)
- ⚠️ **Expected "p.26" quote is NOT on p.26 — it is on p.14.** Ch.3 pp.25–28 is entirely
  about the pilot (no such sentence there). The verbatim sentence sits in ch.2, section
  "Data och information är grunden för AI", p.14 (of 126), with footnote markers 19–20
  (superscripts omitted here):
```
Utan grundläggande byggstenar i form av delade data och gemensamma standarder och
lösningar, riskerar AI-initiativ att förbli isolerade pilotprojekt snarare än skalbara
och tillförlitliga lösningar.
```
  (Context sentence: "Vidare är delning av data inom och mellan myndigheter avgörande
  för att AI ska kunna användas strategiskt, samtidigt som många myndigheter har
  utmaningar som rör just datahantering och datadelning." — same p.14.)
- Related quotable passage on **p.23** (ch.2, "Nödvändigt med en kultur som stödjer
  förändring och innovation"):
```
Teknik och resurser till trots – om inte organisationskulturen stödjer förändring och
innovation kommer AI-satsningar att bromsas. Det är nödvändigt att kunna utföra
pilotprojekt och tester, annars fastnar diskussionen lätt i hypotetiska resonemang. I
offentliga verksamheter kan en kultur av försiktighet dominera.
```
- **Ch.3, the Mörbylånga pilot, pp.25–28** — facts as stated by the document:
  - p.25 (ch.3 opening): "Försäkringskassan och Skatteverket har inom ramen för
    uppdraget genomfört en försöksverksamhet. Försöksverksamheten visar att AI-verkstaden
    kan leverera värde tidigt…" and "Under uppdraget har en kommun deltagit i
    försöksverksamheten och fått åtkomst till en AI-tjänst."
  - p.25 (what was tested): "Den tjänst som deltagaren i försöksverksamheten fick prova
    var en AI-tjänst för att identifiera och maskera personuppgifter i text.
    Maskningstjänsten har utvecklats och tränats på Försäkringskassan och är i operativ
    drift där." It masks "personnamn och organisationsnamn, personnummer och
    samordningsnummer, telefonnummer och e-postadresser, platsnamn, organisationsnummer,
    kontonummer och IBAN". Offered as web interface and API; PDF import supported.
  - p.26 (data handling): "All den information som en användare tillför tjänsten i
    samband med att en text matas in för maskning, såväl som den färdigmaskerade texten,
    raderas efter att resultatet har returnerats till användaren och lagras således inte.
    Tjänsten utgör ett AI-system enligt AI-förordningen och har klassificerats som ett
    system med låg risk."
  - p.26 (who participated): "Den aktör som har getts tillgång till miljön och tjänster
    är Mörbylånga kommun." / "Mörbylånga kommun valdes mot bakgrund av att det är en
    utvecklingsorienterad kommun och exempel på en mindre aktör. Att etablera en
    försöksverksamhet med en kommun sågs också som prioriterat."
  - p.26 (legal/contractual barriers handled): "Innan Mörbylånga gavs åtkomst till
    AI-tjänsten gjordes en rättslig analys utifrån en rad rättsliga regelverk, bland
    annat dataskydd, sekretess och konkurrensrätt. Även AI-förordningen beaktades." and
    "Mörbylånga kommun har tecknat en avsiktsförklaring och ett avtal."
  - p.26 (outcome): "Mörbylånga kommun beskriver deltagandet i testverksamheten som
    mycket positivt. De lyfter särskilt att de fått en konkret bild av hur en framtida
    AI-verkstad skulle kunna stötta kommunen i att accelerera sin AI-användning…"
  - p.26 (barrier/insight — the whole chain must hold): "Ur kommunens perspektiv blev
    det tydligt hur viktigt det är att hela kedjan hänger samman – från det rättsliga
    stödet i att bedöma om en AI-tjänst kan användas, vidare till avtalshanteringen, den
    tekniska anslutningen och slutligen det praktiska stödet i hur tjänsten ska användas."
  - p.27 (Sammanfattning): "En mindre kommun, Mörbylånga, deltog och provade en AI-tjänst
    för maskning av personuppgifter i text, vilket gav erfarenheter utifrån hela kedjan,
    från juridiskt stöd och avtal till teknisk anslutning och praktiskt användarstöd.
    Kommunen upplevde deltagandet som mycket positivt och ser stor potential i
    AI-verkstaden som stöd för att accelerera sin AI-användning."
  - p.27 (next steps): "Försäkringskassan och Skatteverket rekommenderar att
    försöksverksamheten fortsätter att vidareutvecklas under AI-verkstadens etablering.
    Försöksverksamheten kan då utökas med fler tjänster… Om försöksverksamheten fortsätter
    kan aktörer även få åtkomst till en labbmiljö." and (p.27) "Därtill kan
    försöksverksamheten utökas med fler deltagande aktörer med andra förutsättningar och
    behov än den initiala deltagarens."
## 8. Regeringen — `Dir_2026_116_offentlighetsprincipen_AI.pdf` (6 pp.)

- Institution: Regeringen (Government of Sweden), kommittédirektiv issued by
  Justitiedepartementet (p.6). Directive number: **Dir. 2026:116**. Date: **"Beslut vid
  regeringssammanträde den 3 september 2026"** (p.1). Title (p.1): "En analys av
  tillämpningen av offentlighetsprincipen vid myndigheters användning av artificiell
  intelligens". 6 pages ("2 (6)" … "6 (6)" footers). Language: Swedish.
- Key task statements with page numbers:
  - p.1 (Sammanfattning):
```
En särskild utredare ska beskriva och analysera vissa rättsliga förutsättningar för att
använda artificiell intelligens och externa molntjänster inom myndigheter.
```
```
Syftet med utredningen är därför att klarlägga hur denna informationshantering förhåller
sig till offentlighetsprincipen.
```
  - p.1, the two summary bullets (also repeated in full on p.4):
```
beskriva och analysera på vilket sätt myndigheter och andra aktörer som omfattas av
tryckfrihetsförordningens regler om allmänna handlingar använder AI, inklusive AI-verktyg
i externa molntjänster, och analysera i vilken utsträckning upptagningar som genereras
eller lagras genom AI-verktyg och externa molntjänster utgör allmänna handlingar.
```
  - p.1: "Uppdraget ska redovisas senast den 15 november 2027." (repeated p.5).
  - p.4, the four formal task bullets:
```
• beskriva och analysera på vilket sätt myndigheter och andra aktörer som omfattas av
  tryckfrihetsförordningens regler om allmänna handlingar använder AI, inklusive
  AI-verktyg i externa molntjänster,
• analysera i vilken utsträckning upptagningar som genereras eller lagras genom
  AI-verktyg och externa molntjänster utgör allmänna handlingar,
• analysera och redogöra för hur allmänhetens tillgång till allmänna handlingar påverkas
  av användningen av AI-verktyg och externa molntjänster, och
• bedöma och prognosticera hur användningen av AI-verktyg och externa molntjänster
  generellt kan komma att utvecklas inom den offentliga förvaltningen, särskilt i
  relation till allmänhetens tillgång till allmänna handlingar.
```
- Accountability-argument support (why the law is unsettled for AI):
  - p.3:
```
Det saknas vägledande avgöranden kring myndigheternas användning av AI i förhållande
till offentlighetsprincipen. Osäkerhet om hur befintliga regelverk ska tolkas kan vidare
hämma utvecklingen och användningen av AI i den offentliga sektorn.
```
  - p.3 (end of the TF analysis): "Även om regleringen på många sätt har tagit höjd för
    en teknikutveckling, är det inte självklart hur bestämmelserna i
    tryckfrihetsförordningen förhåller sig till den informationshantering som uppkommer i
    samband med användandet av AI och molntjänster."
  - p.4 (external cloud case law): "När det gäller molntjänster har Högsta
    förvaltningsdomstolen i ett avgörande tillämpat undantaget i tryckfrihetsförordningen
    för teknisk bearbetning eller lagring. I avgörandet bedömdes att en handling som en
    grupp medarbetare vid Riksrevisionen gemensamt arbetade med i en extern molntjänst
    inte blev allmän när den överlämnades från myndigheten till molntjänsten (HFD 2024
    not. 6)."
  - p.4 (why analysis is needed): "För att främja utvecklingen och användningen av AI
    behövs en analys av på vilket sätt myndigheter använder AI, hur information i sådana
    fall hanteras och i vilken utsträckning som detta inbegriper användning av externa
    molntjänster." … "I sammanhanget är det särskilt av intresse att närmare belysa hur
    användningen av AI påverkar allmänhetens tillgång till allmänna handlingar, t.ex.
    genom att handlingar som tidigare inte bedömdes allmänna med den nya tekniken
    bedöms vara det."
  - p.5 (consultation duty): the utredare must consult "Försäkringskassan, Myndigheten
    för digital förvaltning, Post- och telestyrelsen, Skatteverket, Statistiska
    centralbyrån, ett representativt urval av kommuner och regioner…".
- Context statistics printed in the directive (p.2): "I december 2025 gav regeringen
  över 100 myndigheter i uppdrag att på olika sätt redovisa hur de kan öka sin förmåga
  att använda AI och ny teknik genom datadrivet arbete." and (SCB): "Enligt den
  officiella statistiken använde nästan 23 procent av enheterna inom offentlig sektor AI
  under 2019, vilket ökade till nästan 27 procent 2021 (SCB, AI-användning i företag och
  offentlig sektor, 2023)."

---

# MUNICIPAL GUIDANCE
## 9. Municipal guidelines — `Kommunala_riktlinjer_generativ_AI.pdf` (8 pp.)

- Institution: jointly produced municipal document, "sammanställs och delas av AI Swedens
  södra nod" (p.3). Title (cover): "ANVÄNDNING AV GENERATIV AI I KOMMUNER – gemensamt
  framtagna riktlinjer". Version line: **"Version 0.9, uppdaterad 26 april 2024."**
  8 PDF pages. Language: Swedish. No printed page numbers in the text layer — cite PDF
  pages 1–8. (Caution: the TOC on PDF p.2 references printed pages 3–9; PDF p.8 contains
  the TOC items for printed pp.7–9, i.e. the PDF page numbering and the document's
  internal numbering do not align 1:1.)
- Expected finding check — partnership/names/date: CONFIRMED on PDF p.3 ("Bakgrund och
  syfte"), with an important nuance: the document distinguishes (a) whose prior work it
  builds on and (b) who compiled it:
```
Dokumentet, som bygger på gediget arbete kring frågan i kommuner runt om i Sverige: Lund,
Kungsbacka, Jönköping, Helsingborg, Höör, och Uddevalla, med flera, syftar också till att
komplettera kommunens befintliga policydokument kring informationssäkerhet och
digitalisering
```
```
Dokumentet är bearbetat av kommunkollegor i Malmö, Lund, Helsingborg, Höör och Skurup i
April 2024, och sammanställs och delas av AI Swedens södra nod
```
- Expected finding check — reuse rationale ("reinventing the wheel" across all 290
  municipalities): CONFIRMED verbatim on PDF p.3:
```
Sveriges alla 290 kommuner står inför samma frågeställningar, och detta dokument syftar
till att kraftsamla kring detta högaktuella ämne och då undvika att hjulet uppfinns gång
på gång.
```
- Other quotable material:
  - p.4 (DIGG estimate): "DIGG, myndigheten för digital förvaltning, har uppskattat att
    den årliga besparingen i offentlig sektor med användningen av AI skulle kunna uppgå
    till 140 miljarder kronor, cirka 6% av den totala offentliga budgeten."
  - p.4 (AI as collaboration tool): "Samtidigt är det viktigt att komma ihåg att
    generativ AI inte är ett sätt att helt ersätta mänskliga medarbetare, utan att det
    bör ses som ett samarbetsverktyg."
  - p.7 (decisional use forbidden): "I dagsläget är det inte tillåtet att använda
    generativ AI för att fatta viktiga beslut."
  - p.7: "Det är viktigt att verktyget du använder kan förklara varför det gett det svar
    som det har gjort, ett krav som också EU-lagstiftningen ställer på kommande verktyg."
  - p.8 (pointer to the staff guide): "Som ett komplement till detta dokument har en
    användarguide för praktisk användning av generativ AI tagits fram. Användarguide: för
    dig som vill utforska generativ AI i kommunal verksamhet syftar till att ge praktisk
    vägledning till dig som är nyfiken på att använda generativ AI i den kommunala
    verksamheten."
  - p.7 (OSL): "Offentlighets- och sekretesslagen (OSL) gäller, vilket innebär att du
    inte får samköra data mellan förvaltningar i olika nämnder hur som helst."
  - p.8 (personal responsibility): "Det är viktigt att vara medveten om detta, då du som
    individ bär ett personligt ansvar att följa likabehandlingsprinciperna i din
    användning av olika generativa verktyg."

## 10. Municipal staff guide — `Kommuner_vagledning_generativ_AI_anstallda.pdf` (7 pp.)

- Title (cover): "ANVÄNDARGUIDE: För dig som vill utforska generativ AI i kommunal
  verksamhet – ett gemensamt framtaget dokument". Version line: **"Version 0.9,
  uppdaterad 26 april 2024."** 7 PDF pages. Language: Swedish. Audience and purpose
  (p.2): "Syftet med detta dokument är att ge praktisk vägledning till dig som är
  nyfiken på att använda generativ AI i den kommunala verksamheten."
- Expected finding check — "same partnership and date, v0.9": PARTLY CONFIRMED.
  Version/date confirmed (v0.9, 26 April 2024 — NOTE: the guidelines document 9 is also
  v0.9 of the same date; the version is not unique to the staff guide). The
  partnership (Malmö, Lund, Helsingborg, Höör, Skurup / AI Sweden's southern node) is
  **NOT mentioned anywhere in this guide** — the only authorship statement is
  "– ett gemensamt framtaget dokument" (cover). NOT CONFIRMED for this file; the
  partnership claim must be cited to document 9, not 10.
- What it covers:
  - p.2: cross-reference to the guidelines: "Innan du börjar använda dig av generativa
    verktyg rekommenderar vi också att du läser igenom dokumentet Riktlinjer för
    generativ AI." and the accountability bullets: "Du ansvarar för den information du
    matar in till AI-verktyget" / "Du ansvarar för hur resultatet från AI-verktyget
    används".
  - p.3: what data may be entered — GDPR, OSL ("dela inte persondata om dig själv eller
    andra"), "sunt förnuft" test, and: "När du använder generativa verktyg som är
    allmänt tillgängliga är det viktigt att komma ihåg att den data du matar in till
    verktyget oftast lagras av de olika tjänsteleverantörerna."
  - p.4: AI-generated text is a draft: "Text som är genererad av AI ska ses som ett
    utkast snarare än en färdig produkt" and "Du tar fullt ansvar för de texter du
    genererar med AI, som om du hade skrivit dem helt själv."
  - p.5: source criticism: "Var källkritisk. Överlåt inte din yrkesmässiga bedömning
    till ett generativt verktyg. AI-genererade texter är baserade på sannolikhet och
    mönster i träningsdata och kan därför innehålla faktafel."
  - pp.6–7: AI-generated images — EU copyright point: "det inom EU, i regel, bara kan
    uppstå upphovsrätt hos en människa som har skapat ett verk utifrån fria val"; label
    AI-generated images ("ange att det är en helt eller delvis AI-genererad bild");
    avoid stereotypes via inclusive prompts.
---

# JOURNAL ARTICLES

## 11. Selten, Robeer & Grimmelikhuijsen (2023) — `selten2023_street_level_trust_AI_PAR.pdf`

- Bibliographic record (repository cover page): Selten, Friso; Robeer, Marcel;
  Grimmelikhuijsen, Stephan. "'Just like I thought': Street-level bureaucrats trust AI
  recommendations if they confirm their professional judgment." **Public Administration
  Review, vol. 83, no. 2, pp. 263–278** (2023). DOI: 10.1111/puar.13602. Publisher
  version from the Utrecht University Repository. Open access (CC BY). Language: English.
  File: 17 PDF pages = 1 repository cover + printed pp.263–278. Cite the PRINTED page
  numbers (263–278), which are embedded in the PDF.
- Expected finding check — "trust AI more when it confirms their own judgment
  (confirmation + automation bias)": CONFIRMED for the main finding, with an important
  mechanism nuance (see p.271). Abstract (p.263):
```
We found that police officers trust and follow AI recommendations that are congruent
with their intuitive professional judgment. We found no effect of explanations on trust
in AI recommendations. We conclude that police officers do not blindly trust AI
technologies, but follow AI recommendations that confirm what they already thought.
```
  - p.263 (design): "We experimentally tested a realistic mock predictive policing
    system in a sample of Dutch police officers using a 2 × 2 factorial design."
  - p.263 (theory framing): "We test two prominent and competing theories from
    psychology to better understand how professional knowledge and AI recommendations
    interact: automation bias and confirmation bias."
  - p.263 (Evidence for practice bullets): "Street-level bureaucrats trust and follow AI
    recommendations that are congruent with their intuitive professional judgment." and
    "AI systems do not overturn intuitive professional judgments, even if they are
    well-explained."
- Quantified results (p.270):
  - H1 (congruence → trust), supported: "police officers statistically significantly
    perceive AI recommendations that are congruent with their professional knowledge as
    more trustworthy than AI recommendations that are incongruent with their judgment
    (β = .377 [ .622, .132], p = .003)." — NOTE: the confidence-interval bounds are
    negative in the original ("[−.622, −.132]"); the minus signs are lost in text
    extraction. Quote the β and p only, or re-check the PDF image.
  - H2 (explainability → trust), NOT supported: "(β = .133 [ .400, .134], p = .328)."
  - Interaction congruence×explanation, n.s.: "(β = .259 [ .888, .371], p = .42)."
  - H3 (trust → following): "An increase in perceived trustworthiness is statistically
    significantly related to an increase in the likelihood of police officers following
    the AI recommendation (β = .243 [.006, .480], p = .045)."
  - Sample (p.266): "Consequently, the final sample consists of 124 police officers.
    Together, they completed 294 vignettes, as some…" (population-based sample,
    repeated-measures factorial vignette experiment).
- Mechanism nuance — p.271 (Discussion and Conclusion):
```
The first conclusion is that the risk of automation bias appears to be less prominent in
frontline decision-making than in other domains that are automated, instead street-level
bureaucrats appear to be prone to confirmation bias when interpreting AI recommendations.
```
  → For the report: the article supports "officers trust AI more when it confirms their
    own professional judgment", and frames the mechanism as **confirmation bias**, while
    finding **automation bias LESS prominent** than in other automated domains. Do not
    cite this study as evidence of automation bias. p.263 also frames the double-edged
    reading: "This highlights the potential of street-level discretion in correcting
    faulty AI recommendations on the one hand, but, on the other hand, poses serious
    limits to the hope that fair AI systems can correct human biases."
## 12. Cordella & Gualdi (2024) — `cordella2024_regulating_generative_AI_GIQ.pdf`

- Bibliographic record (LSE Research Online cover): Cordella, Antonio & Gualdi,
  Francesco (2024). "Regulating generative AI: The limits of technology-neutral
  regulatory frameworks. Insights from Italy's intervention on ChatGPT." **Government
  Information Quarterly, 41(4), 101982**. DOI: 10.1016/j.giq.2024.101982. Published
  version; **CC BY 4.0**. Received 27 Mar 2024; accepted 13 Nov 2024; available online
  23 Nov 2024. Language: English. File: 16 PDF pages = 1 LSE cover + article pp.1–15
  (article page numbers are the footers 1–15). Cite article page numbers.
- Italy ChatGPT intervention case (article p.4, case selection):
```
This paper focuses on the Italian regulation of ChatGPT, marking the first instance in
which a public entity – the Italian Data Protection Authority (Garante per la protezione
dei dati personali, hereinafter “Garante”) – implemented a binding normative measure on
the provision of generative AI services.
```
```
In this case, the Garante applied a technology-neutral framework (the GDPR) to regulate
generative AI, in the absence of any technology-specific regulatory framework.
```
- Case facts (article pp.5–6): "On March 30, 2023, the Garante launched an investigation
  into ChatGPT due to suspected violations of the GDPR." OpenAI proactively geo-blocked
  ChatGPT in Italy March 30 – April 28, 2023; the Garante revoked the suspension order on
  April 11, 2023; "ChatGPT services were fully restored in the Italian territory on
  April 28, 2023"; the investigation concluded in January 2024 "revealing OpenAI's
  non-compliance with the GDPR". Identified GDPR problems: "insufficient transparency
  about data collection, challenges in ensuring data fairness and accuracy, lack of
  legitimate basis for employing data in training algorithms, and insufficient measures
  for verifying users' age, specifically articles 5, 6, 8, 13, and 25… of the GDPR."
- Garante interview quote (article p.6): "This was one of those cases where either you
  try to enforce the law, or the technology becomes the law" (Garante, interview).
- Why technology-neutral regulation fails for generative AI (discussion, article p.7):
```
The Garante's 2023 decision to apply the GDPR in addressing privacy concerns related to
ChatGPT arose due to the absence of AI-specific legal frameworks, as the EU's AI Act had
been approved but was not yet enforced.
```
- Conclusions (article p.10) — directly usable for "governance was not built for this
  class of tool":
```
These efforts illuminate the struggle of traditional, technology-neutral regulations to
adapt to the specific technological features of generative AI, which relies on
algorithmic rather than data modelling logic. This regulatory misalignment, demonstrated
in the Italian context, serves as a cautionary tale for policymakers focused on
developing AI-specific norms or guidance (such as Canada, the EU, the US, and the UK).
```
```
Although the GDPR principles are ideally suited for technologies that do not change
post-deployment and lack generative capabilities, the evolving datasets and generative
nature of systems like ChatGPT reveal the shortcomings of this technology-neutral
framework in the context of generative AI.
```
```
The Garante's pioneering steps to regulate ChatGPT mark a world-first attempt to
navigate the complexities inherent in generative AI, shedding light on a global
challenge for regulators.
```
- Abstract-level claim (article p.1): "The paper offers relevant implications to
  practice arguing that until this tension is effectively addressed, public regulatory
  interventions are likely to underachieve their intended objectives."
- Practical recommendations (article p.11): transparency via data-provenance tools;
  purpose alignment; "Strengthening accountability mechanisms for AI-driven decisions.
  Responsibility for AI-generated decisions should be shared between service providers
  and organizations using the technology."
## 13. Straub, Morgan, Bright & Margetts — `straub2023_AI_in_government_GIQ.pdf` ⚠️ ARXIV PREPRINT

- ⚠️ **This file is the arXiv preprint, NOT the published GIQ version.** Verified
  2026-11-20: the local file's MD5 (3eda9be6f6482933c2b8456860a8dad5) is identical to
  the freshly downloaded arXiv:2210.17218 PDF (same MD5; both 1,691,477 bytes).
  **Page numbers from this file must NEVER be cited.** Section layout and page numbers
  differ from the published article. `07_Report/references.bib` (entry `straub2023`)
  cites the published version: Government Information Quarterly, vol. 40, no. 4, article
  101881, DOI 10.1016/j.giq.2023.101881 — read that via KTH before quoting any page.
  This record therefore gives concepts/substance only, with preprint page numbers
  labelled "preprint p.X" as locators for re-checking, not for citation.
- Title/authors (preprint p.1): "Artificial intelligence in government: Concepts,
  standards, and a unified framework". Vincent J. Straub, Deborah Morgan, Jonathan
  Bright, Helen Margetts (Alan Turing Institute / University of Bath / Oxford Internet
  Institute). Language: English. 34 preprint pages.
- What the paper offers (abstract, preprint p.1): an integrative literature review
  "to identify and cluster 69 key terms that frequently co-occur in the
  multidisciplinary study of AI", and "three new multifaceted concepts for understanding
  and analysing AI-based systems for government (AI-GOV) in a more unified way:
  (1) operational fitness, (2) epistemic alignment, and (3) normative divergence",
  used "as dimensions in a conceptual typology of AI-GOV and connecting each with
  emerging AI technical measurement standards".
- Definitional substance:
  - AI-GOV framing (preprint p.5): "we further employ 'AI-GOV' to emphasize that all
    government AI systems operate within social and institutional contexts"; AI-GOV is
    treated "as a type of 'human-machine network'".
  - General-purpose-technology framing (preprint p.2): "scholars have increasingly
    framed AI as a general-purpose technology, one that will have a protracted impact by
    identifying solutions in one sector that are generalizable to problems in other
    sectors".
  - The three dimensions, formal definitions (preprint p.17):
```
Operational fitness — The degree to which the composition and functions of a government
system incorporating an AI application (or set of applications) aligns with (1) codified
standards of organisation, system construction and functioning required to operate in a
particular environment, and the extent to which it can be expected to (2) outperform
other agents at a specific cognitive task (or set of tasks).
```
```
Epistemic alignment — The degree to which (1) data and information about the composition
of a government system incorporating an AI application (or set of applications) align
with standards of knowledge sharing, and (2) its behaviour in every circumstance is
known by all affected parties.
```
```
Normative divergence — The degree to which the observed behaviour of a government system
incorporating an AI application (or set of applications) in its current environment,
including the consequences of the system's behaviour, diverges from (1) formal
institutional standards and (2) affected parties' perceptions of acceptable behaviour.
```
  - Affected parties (preprint p.17): "Affected parties of an AI-based system are likely
    to include developers (designers, engineers, and domain experts), managers (public
    administrators and street-level bureaucrats), and end-users affected by the AI-based
    system at a systemic, societal level (citizens)."
  - Typology (preprint pp.18 ff., Table 3): each dimension has levels
    (basic/standard/advanced for operational fitness and epistemic alignment;
    convergence/maintenance/divergence for normative divergence) linked to example
    measurement standards (e.g., NIST, ISO).
- Use in the report: good for defining terms (AI-GOV, dimensions, standards) and for the
  general-purpose-technology argument — but only cite the published GIQ 40(4), 101881
  version, or explicitly cite this as the arXiv preprint (arXiv:2210.17218).

---

# UNUSABLE FILES (must not be cited)

1. `07_New_Articles/Articles.2026-11-20T14_31_15.066713786.pdf` — 1 page;
   `pdftotext <file> - | wc -c` = **469** characters (473 with -layout). Content is a
   Mediearkivet metadata capture only: headline "Arbetsförmedlingens AI-system ska
   granskas", dateline 2026-11-05 11:18, one truncated lede sentence, a Bonnier
   copyright notice, and "Klicka här för att läsa webartikeln." **Not an article — do
   not cite.**
2. `07_New_Articles/Articles.2026-11-20T14_31_35.089239258.pdf` — 1 page;
   `pdftotext <file> - | wc -c` = **484** characters (488 with -layout). Content is a
   Mediearkivet metadata capture only: headline "Debatt: Bråttom att utse en myndighet
   för ansvarfull AI", dateline 2023-04-03 12:53, one truncated lede sentence, the same
   copyright notice, and "Klicka här för att läsa webartikeln." **Not an article — do
   not cite.**

Neither file contains article text, author names, or page numbers. To use either story,
the team must fetch the full PDF via Mediearkivet/KTH.
---

# UNCONFIRMED EXPECTATIONS (every expected finding that could not be verified as stated)

1. **FK2025_016953 "p.26" quote — WRONG PAGE.** Expected verbatim on p.26; the sentence
   is on **p.14 of 126** (ch.2, "Data och information är grunden för AI"), not in ch.3
   pp.25–28. Ch.3 pp.25–28 contains only the pilot description. Wording is otherwise
   confirmed verbatim: "Utan grundläggande byggstenar i form av delade data och
   gemensamma standarder och lösningar, riskerar AI-initiativ att förbli isolerade
   pilotprojekt snarare än skalbara och tillförlitliga lösningar." (footnote superscripts
   19 and 20 omitted). If the report cites this sentence, the page must be **p.14**.
2. **SvD debate article date.** Expected 2026-06-26 (brief) and 2026-06-24
   (ARTICLE_LINKS.md). The capture prints **2026-06-26** ("Fredag 26 juni 2026",
   "04. Svenska Dagbladet fredag 26 juni 2026"). Cite 2026-06-26 as captured.
3. **SvD AI-at-work article — report year.** Expected source "Internetstiftelsen
   'Svenskarna och internet' 2026". NOT CONFIRMED: the article prints only
   "Internetstiftelsens nya rapport 'Svenskarna och internet'" — no report year appears
   in the captured text. The year 2026 is inferred from the article dateline
   (2026-09-28). Verify the report year before citing it as "2026".
4. **SvD AI-at-work article — "kommer i princip alltid att ligga ett steg efter".** This
   is the journalist's PARAPHRASE of Måns Jonasson (p.1 inset column), not a direct
   quote. The verbatim Jonasson quotes are the "Siffrorna visar väldigt tydligt…" one
   (p.2) and "Det här är nog en sådan där tjur…" (p.2). All other expected content
   (over half of working Swedes use AI, doubling in one year, ~a third don't know if
   the employer permits) is CONFIRMED on p.1 with exact figures recorded above.
5. **SvD debate byline spelling.** Byline reads "Nisse Örnberg, grundare av AI-bolaget
   Kommunkompasssen" in the text layer — likely a typo for "Kommunkompassen"; cannot be
   visually confirmed from the text layer. Verify against the print edition before
   naming the company.
6. **Municipal guides — partnership for the STAFF guide.** Expected that the staff guide
   (document 10) carries the same municipal partnership. NOT CONFIRMED: the guide names
   no municipalities and no AI Sweden node; only "– ett gemensamt framtaget dokument"
   (cover). The Malmö/Lund/Helsingborg/Höör/Skurup + AI Sweden södra nod statement is
   in the GUIDELINES document (9), PDF p.3. Version/date match (both documents say
   "Version 0.9, uppdaterad 26 april 2024") — so v0.9 is not unique to the staff guide.
7. **Municipal guides — SOURCES.md municipality list.** SOURCES.md says the guidelines
   were "Built by Lund, Kungsbacka, Jönköping, Helsingborg, Höör, Uddevalla". The
   document itself (p.3) says it "bygger på gediget arbete" in those six, but was
   "bearbetat av kommunkollegor i Malmö, Lund, Helsingborg, Höör och Skurup i April
   2024". Cite the document's own wording (recorded verbatim above), not SOURCES.md.
8. **FK2026_000930 "legal framework is the binding constraint".** NOT CONFIRMED
   verbatim — the phrase "binding constraint" never appears. The substantively
   equivalent statements are on p.3, p.6 and pp.14–15 and are quoted verbatim above
   ("sätter rättsliga regelverk en central ram…", "Den rättsliga ramen påverkar i stor
   utsträckning om och hur…"). Cite with the actual phrasing and pages.
9. **Selten et al. "confirmation + automation bias".** PARTLY NOT CONFIRMED: the
   finding itself is confirmed (trust higher for congruent recommendations, p.263,
   p.270), but the article's conclusion attributes it to **confirmation bias** and
   finds **automation bias LESS prominent** in frontline decision-making (p.271). Do
   not cite Selten as an automation-bias source; FK2026_000930 p.13 is the correct
   source for automation bias.
10. **DN Debatt author/date/title.** All CONFIRMED (2025-07-03, Håkan Löfqvist, title,
    "förstärka orättvisor och underminera förtroendet", AI-kommissionen→FK+Skatteverket,
    "black box-problem"). One addition: the byline identifies Löfqvist as "AI-expert vid
    techbolaget Neo4j" — a commercial affiliation worth naming when the debate article
    is cited. Print page indicator in the capture is "5"; the page footer also shows
    "•A4" (DN Debatt page label) — cite as DN, 3 July 2025, DN Debatt, p.5 with caution.
11. **Dir. 2026:116.** All expected elements CONFIRMED (number, date "Beslut vid
    regeringssammanträde den 3 september 2026", title, cloud-services inclusion, tasks,
    deadline 15 November 2027). It supports the accountability argument primarily via
    the p.3 statement that no guiding case law exists and that interpretive uncertainty
    may hinder AI development.
12. **Newspaper outlet coverage.** The assignment needs ≥1 article from each of SvD, DN
    and Di. The usable files give 1× DN and 2× SvD; there is **no Dagens Industri
    article** among the usable files. This requirement remains unmet.
13. **SvD debate "2pp" and page attribution.** The PDF has 2 pages, but PDF p.1 is the
    front-page teaser; the article itself is on PDF p.2 = SvD print page 4
    ("04. Svenska Dagbladet fredag 26 juni 2026"). Cite the print page, not "p.2 of 2".
14. **Straub GIQ version.** The file on disk is the arXiv preprint (MD5-verified
    identical to arXiv:2210.17218). Page numbers from it must NEVER be cited. The
    bibliography cites GIQ 40(4), 101881 — the published version must be read via KTH
    before page-number citations.
---

# CITATION-READY FACTS (for the bibliography writer)

| Source key (file) | Outlet / institution | Author | Date | Pages | One-line quotable claim |
|---|---|---|---|---|---|
| a17d98cc…b4faa.pdf | Dagens Nyheter, DN Debatt | Håkan Löfqvist (AI-expert, Neo4j) | 2025-07-03 | 1 p. (print p.5) | Debate: Sweden needs a national AI "sandlåda"; AI-kommissionen proposes FK + Skatteverket jointly run an "AI-verkstad"; wrong use of AI risks "förstärka orättvisor och underminera förtroendet"; names the "black box-problem". |
| Articles.…14_32_09….pdf | Svenska Dagbladet | (no byline; quotes Måns Jonasson, Internetstiftelsen) | 2026-09-28 | 3 pp. | Over half of working Swedes use AI at work (doubled in a year); ~a third don't know if their employer permits it; Jonasson: "Siffrorna visar väldigt tydligt att folk kommer att använda AI vare sig företagen vill det eller inte." (p.2). |
| Articles.…14_32_02….pdf | Svenska Dagbladet (debate) | Sara Widås (vd, Kind Ackord), Nisse Örnberg (grundare, AI-bolaget Kommunkompassen — text layer spells it "Kommunkompasssen"; verify) | 2026-06-26 | 2 pp. (art. on print p.4) | Debate: authors analysed "nära en miljon kommunala beslutsdokument"; public sector "saknar verktyg för att lära av egna erfarenheter"; commercial interest must be flagged. |
| FK2026_000930….pdf | Försäkringskassan | (agency report; decided by GD Nils Öberg) | 2026-03-09 | 16 pp. (Dnr FK 2026/000930) | p.11: AI document interpretation in scanning, masking for disclosure cases, synthetic test data — all "I drift"; p.13: "automation bias" named; p.14: legal rules "sätter … en central ram" for data use; p.15: staff survey "generellt positiv inställning till AI". |
| FK2025_016953….pdf | Försäkringskassan & Skatteverket | (joint agency report; signed Katrin Westling Palm, Nils Öberg) | 2026-01-12 | 126 pp. (Dnr FK 2025/016953; SKV 8-8583-2026) | p.14: "riskerar AI-initiativ att förbli isolerade pilotprojekt snarare än skalbara och tillförlitliga lösningar"; ch.3 pp.25–28: Mörbylånga municipality piloted FK's AI masking service — very positive, but "hela kedjan" (law→contracts→tech→support) must hold. |
| Dir_2026_116….pdf | Regeringen (Justitiedepartementet) | (kommittédirektiv) | 2026-09-03 | 6 pp. (Dir. 2026:116) | Inquiry into offentlighetsprincipen vs agency AI incl. external cloud; "Det saknas vägledande avgöranden…" (p.3); report due 2027-11-15. |
| Kommunala_riktlinjer….pdf | Malmö/Lund/Helsingborg/Höör/Skurup + AI Sweden södra nod | (municipal staff, compiled) | v0.9, 2024-04-26 | 8 pp. | Shared guidelines to avoid reinventing the wheel in "alla 290 kommuner": "undvika att hjulet uppfinns gång på gång" (p.3); "I dagsläget är det inte tillåtet att använda generativ AI för att fatta viktiga beslut" (p.7). |
| Kommuner_vagledning….pdf | (municipal, jointly produced; no names in file) | (municipal staff) | v0.9, 2024-04-26 | 7 pp. | Staff user guide: input rules (GDPR/OSL), AI text is a draft, "Överlåt inte din yrkesmässiga bedömning till ett generativt verktyg" (p.5), image rules. |
| selten2023….pdf | Public Administration Review 83(2), 263–278 | Selten, Robeer, Grimmelikhuijsen | 2023 (DOI 10.1111/puar.13602) | 17 PDF pp. = printed 263–278 | Officers trust AI more when it confirms their professional judgment (β = .377, p = .003; p.270); mechanism = confirmation bias, automation bias less prominent (p.271); n=124 officers, 294 vignettes. |
| cordella2024….pdf | Government Information Quarterly 41(4), 101982 | Cordella & Gualdi | 2024 (DOI 10.1016/j.giq.2024.101982) | 16 PDF pp. = article pp.1–15 | Italy's ChatGPT suspension (Garante, GDPR) shows technology-neutral regulation "struggle[s] to adapt" to generative AI — "a cautionary tale for policymakers" (p.10). CC BY 4.0. |
| straub2023….pdf | arXiv preprint 2210.17218 (bibliography cites GIQ 40(4), 101881) | Straub, Morgan, Bright, Margetts | preprint | 34 pp. — NEVER cite page numbers | Offers the AI-GOV framework: operational fitness, epistemic alignment, normative divergence + typology linked to measurement standards. |













