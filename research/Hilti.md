# Hilti - Full Research Report

_Researched: 2026-12-09_

> **Disqualifiers / hard concerns** (full report follows for completeness)
> 1. **No Munich engineering office.** Every German software, IoT and R&D role sits on the Kaufering campus (Landkreis Landsberg am Lech), roughly 50 km west of Munich. Postings tagged "München" resolve to "Kaufering nahe München".
> 2. **Not a software company, and not Python-centric.** Hilti is a construction-tools manufacturer. The German software work is embedded C/C++ for power tools and IoT devices plus a Java/Spring Boot product-cloud team on AWS. Most group IT and application development sits in Malaysia and India.
> 3. **Senior pay is below the Munich bracket and the variable part has been clawed back.** In 2024 Hilti Deutschland cut the bonus of above-tariff (AT) staff across departments and demanded repayments (reported by WirtschaftsWoche, Sep 2024). A senior engineer would be AT.

---

## 1. Company Fundamentals

| Criterion | Status |
|---|---|
| Founded | 1941, Schaan, Liechtenstein (85 years) |
| Employees | 34,420 globally (31 Dec 2025); ca. 3,000-3,400 in Germany |
| Revenue (FY2025) | CHF 6,297M (-2.1% in CHF, +1.9% in local currencies). Jan-Aug 2026: CHF 4.24bn (+1.9% in CHF) |
| Profitability | Net income CHF 516M (FY2025, -8.0%), operating result CHF 728M, ROS 11.6%. Jan-Aug 2026 net income CHF 389M (+26%), guidance raised twice in 2026 - **PASS** |
| Ownership | Private. All shares of Hilti AG held by the Martin Hilti Family Trust. No listing, no external investors |
| Software-centric | Hardware manufacturer (power tools, anchors, firestop, measuring). Software is a growing segment (ARR +28% in 2025, 25,000+ software customers) built largely through acquisitions (Fieldwire, 4PS) - **BORDERLINE** |

### Key People

- **Jahangir Doongaji**, CEO Hilti Group (since 2023). LinkedIn not verified.
- **Jochen Olbert**, Vorsitzender der Direktion and Präsident des Verwaltungsrates, Hilti Deutschland AG (per Impressum). LinkedIn not verified.
- **Olaf Schadoffsky**, Geschäftsführer, Hilti Entwicklungsgesellschaft mbH (per NorthData). LinkedIn not verified.

### Business Model

Hilti sells tools, consumables, fastening and firestop systems, and services directly to construction contractors (direct sales force, roughly two thirds of staff are in sales or customer-facing engineering). Software is sold as subscriptions: ON!Track (asset/tool tracking, IoT), Fieldwire (jobsite management, San Francisco based, acquired 2021), CrewCenter (workforce management), 4PS (ERP for construction, Netherlands), PROFIS Engineering (design software). Fleet management (tool leasing with connected tools) links the hardware and software businesses.

### Software-Centric Assessment

- **Revenue mix:** software ARR growth of 28% is reported, but software revenue is not broken out. It remains a small share of CHF 6.3bn sales, which are overwhelmingly hardware and consumables.
- **Where software is built:** the "software competence centers" named in postings are Germany (Kaufering), India (Pune, Vadodara, Gurgaon) and Malaysia (Petaling Jaya / Kuala Lumpur, Hilti Asia IT Services). The current global search for "software" on the careers site returns 300 postings, dominated by Petaling Jaya and Pune. Fieldwire engineering is US-based and 4PS is Dutch.
- **Kaufering's share:** the Kaufering campus hosts the "Software Kompetenz Zentrum" for embedded and IoT software (connected tools, battery platform, motor control, ON!Track devices) plus at least one Java product-cloud team (Fleet and After Market services). R&D for the tools themselves (mechatronics, drives, electronics) dominates the open-role list.
- **Conclusion:** software is a strategic priority but an adjunct to a hardware business. In Germany the work is mostly embedded/IoT engineering inside a mechatronics R&D organisation. **BORDERLINE**.

---

## 2. Local Commercial Entity in Germany

| Entity | Registration | Address | Purpose |
|---|---|---|---|
| **Hilti Deutschland AG (Liechtenstein), Zweigniederlassung Deutschland** | Amtsgericht Augsburg HRB 26728 (parent: Öffentlichkeitsregister FL-0001.069.755-9, seat Schaan) | Hiltistraße 2, 86916 Kaufering | Development, manufacture, industrial processing, import and distribution of products of the metal and plastics processing industry and construction chemicals, especially fastening and demolition technology, building protection and maintenance, plus related services |
| **Hilti Entwicklungsgesellschaft mbH** | Amtsgericht Augsburg HRB 16295 | Hiltistr. 6, 86916 Kaufering | "Forschung und Entwicklung insbesondere auf dem Gebiet der Befestigungs- und Montagetechnik sowie verwandter gewerblicher und industrieller Zweige" |
| Hilti GmbH Industriegesellschaft für Befestigungstechnik | Not verified on NorthData | Kaufering | Production plant (fastening technology, firestop) |

**Verification:** Hilti Entwicklungsgesellschaft mbH is a genuine German R&D company. Its registered purpose is research and development, it files annual accounts (latest: 31.12.2025, published 17.11.2026, total assets €75.9M), and the embedded/IoT software postings name it as the contracting HR contact ("Kontakt: Hilti Entwicklungsgesellschaft mbH I Human Resources"). Sales, IT and some digital roles are contracted through the German branch of Hilti Deutschland AG, which is legally a Liechtenstein AG with a registered German branch. Both entities offer direct, permanent ("unbefristetes Arbeitsverhältnis") German employment contracts. No PEO/EOR.

**Verdict:** **PASS**

---

## 3. Office Location

- **Office address:** Hilti campus, Hiltistraße 2-6, 86916 Kaufering (Landkreis Landsberg am Lech, Upper Bavaria). Confirmed by the Impressum, the Kaufering careers location page ("Central Europe regional office, production plant, and R&D center all on-site") and Nominatim (48.0833, 10.8611, "Hilti Deutschland AG, 2, Hiltistraße, Kaufering"). Kaufering is roughly 50 km west of Munich city centre. No Munich engineering office was found: careers-site searches for "München" and "Munich" return only Kaufering roles labelled "Kaufering nahe München".
- **Nearest public transport:** Kaufering station (Bahnhofstraße), about 520 m straight-line from the campus (Nominatim). Hilti states "5 minutes on foot". DB Regio services: RE 70 and RE 72 (München Hbf - Buchloe - Lindau/Memmingen via Geltendorf), RB 68 (München Hbf - Füssen), RE 76 / RB 74 (Buchloe), RB 69 (Augsburg - Kaufering - Landsberg). Planner sites give about 36 minutes München Hbf to Kaufering on the RE. The "Kaufering, Bahnhof" bus stop is about 500 m away. (The Overpass API refused requests from this host, so stops were resolved with Nominatim; line data from the station's Wikipedia service table.)
- **Work model:** Hybrid. The careers site offers "hybrid working with office and home office days"; Hilti's Kununu profile says home office is "abhängig von der Funktion". A recent embedded-software posting allowed up to 50% remote and part-time (30-32 h). IoT/test roles require regular presence in the Kaufering test labs. No fully remote option for Germany was found. Benefits include free parking (500 spaces), EV charging, canteen, gym, and public-transport subsidies.

---

## 4. Reviews

**GPTW:** Strong group-level record. Hilti ranks **#11 on the Fortune 100 Best Companies to Work For in Europe 2026** and **#24 on the World's 25 Best Workplaces 2025**. Germany: Hilti Deutschland placed #2 (2021) and #3 (2018) in "Deutschlands Beste Arbeitgeber"; its Kununu profile states it was recognised again in 2026, and a secondary source lists it at #53 among German employers in 2026 (not confirmed on greatplacetowork.de). Treat GPTW as a positive signal, but note the gap between GPTW results and the 2024-2026 Kununu sentiment below.

### Glassdoor

Employer profile: "Hilti Group" (E545773). Hilti North America is a separate profile (3.6, 1,622 reviews) and is excluded here.

| Metric | Global (3,620 ratings) | Germany (123 ratings / 78 written) | Munich (14 ratings / 10 written) | Software Engineer title (18 ratings) |
|---|---|---|---|---|
| **Overall** | 3.8 | 4.2 | 4.4 | 3.7 |
| **WLB** | 3.8 | 4.7 | 4.8 | 3.6 |
| **Culture & Values** | 4.0 | 4.5 | 4.7 | 3.9 |
| **Comp & Benefits** | 3.6 | 3.8 | 4.3 | 3.5 |
| **Career Opportunities** | 3.6 | 4.1 | 4.1 | 3.6 |
| **Diversity & Inclusion** | 4.1 | 4.5 | 4.5 | 4.4 |
| **Senior Management** | 3.3 | 3.7 | 4.5 | 3.3 |
| **% Recommend** | 72% | 65% | 99% | 41% |
| **CEO Approval** | 80% | 95% | 100% | Insufficient data |
| **Business Outlook** | 55% positive | 56% positive | 99% positive | 2% positive |

- Munich (14) and Software Engineer (18) are below 20 ratings: **directional only**. Glassdoor's Munich filter mixes Kaufering staff who list Munich with Munich-area sales staff.
- The Software Engineer filter is dominated by reviewers in Petaling Jaya, Gurgaon and Kaufering; only one written SWE review is from Kaufering.
- Germany (4.2 overall, 4.7 WLB) clears the project's Glassdoor floors (3.8 overall / 3.7 WLB); global (3.8 / 3.8) clears them narrowly.

### Kununu

Profile: [kununu.com/de/hilti-deutschland](https://www.kununu.com/de/hilti-deutschland) (covers Hilti Deutschland AG, Hilti Entwicklungsgesellschaft and the Kaufering plant).

- **Overall score:** 3.5 / 5.0 (last 2 years, 1,314 ratings)
- **Recommendation rate (Weiterempfehlung):** 57%
- **Total reviews:** 2,195 employee reviews (plus 804 salary entries, 722 culture entries)
- **Best factor:** Kollegenzusammenhalt 4.0. **Worst factor:** Kommunikation 3.2. Karriere/Weiterbildung 3.2. Salary satisfaction 54%.
- **IT department filter:** 3.6, 75% recommendation, 12 reviews (directional).
- **Kununu Top Company:** **NO** (no badge shown on the profile)
- Review volume is dominated by sales ("Vertrieb / Verkauf"); no usable "Forschung / Entwicklung" filter could be applied, and logged-out access limited full review text to the newest entries.

### Blind / Teamblind

Hilti: **4.1** overall (30 reviews). Career Growth 3.9, Work Life Balance 4.5, Compensation/Benefits 3.1, Company Culture 4.2, Management 3.4. Small sample, mostly non-engineering titles (content developer, logistics, project manager); Compensation is again the weakest category.

### Review Themes (2024-2026)

**Positives:**
- **Team cohesion and colleagues** are the most consistent positive on every platform: "Tolle Mitarbeiter in meinem Team" (Glassdoor, Oct 2025, current Area Sales Manager, Koblenz); Kununu's best-rated factor is Kollegenzusammenhalt (4.0).
- **Work-life balance outside sales:** "Work Life Balance ist gut" (Glassdoor, Aug 2026, Anonymous Employee, current); "Good WLB but sometimes there is no transparency on direction" (Blind, Nov 2026, current Senior Content Developer). Glassdoor Germany WLB 4.7, Blind WLB 4.5.
- **Benefits and employer brand:** "Positiv hervorgehoben werden das weiterhin gute Unternehmensimage sowie Leistungen wie betriebliche Altersvorsorge, Unfallversicherung und zusätzliche Benefits" (Kununu AI summary, May 2026). "The salary and benefits are good" (Glassdoor, Aug 2025, former Simulation Engineer, Kaufering).
- **Engineering quality focus (older, engineering voices):** "Quality goes first, a lot of experienced colleagues to learn from, the company continuously improving the processes and infrastructure to favor more state-of-the art sw development" (Glassdoor, Jan 2021, current Software Developer, location not shown). "Family owned company. Core values are held in high regard. You feel cared for and looked after." (Glassdoor, Dec 2023, current Software Engineer, Kaufering).

**Negatives:**
- **2024 pay cut and clawback for AT staff (multi-platform, press-confirmed):** "Mit der aktuellen Entscheidung, den AT-Mitarbeitern den Bonus zu streichen und Rückzahlungen einzufordern, hat die Stimmung den absoluten Tiefpunkt erreicht." and "Für mich bedeutet das im Vergleich zu den Vorjahren eine fünfstellige Gehaltseinbuße" (Kununu, Sep 2024, Angestellte/r oder Arbeiter/in, Finanzen / Controlling, Hilti Deutschland AG, Kaufering). The same reviewer: "AT-Mitarbeiter in allen Bereichen betroffen sind, wie z.B. Marketing, HR, Finanzen, Controlling, Technik, Support, Vertrieb". WirtschaftsWoche (19 Sep 2024): "Hilti: Mitarbeitern des Werkzeugherstellers droht Bonus-Rückzahlung". Follow-up: "Nach der desaströsen Gehaltskürzung der AT-MA vor 2 Jahren, bis hin zu Presseberichten, wurde nun ein neues AT-Gehaltssystem vorgestellt. Fazit: Intransparent und schlecht kommuniziert" (Kununu, Oct 2026, reviewer details not shown in the profile summary).
- **Below-market pay:** "Hilti zahlt sehr konservativ, im Wettbewerbsvergleich eher schlechter als die Wettbewerber" (Kununu, Nov 2026, Ex-Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Hilti Deutschland AG, Kaufering, until 2026). "Das Gehalt ist bei nahezu allen Wettbewerbern besser und vor allem sicherer" (Kununu, Sep 2024, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Hilti Deutschland AG Zweigniederlassung Deutschland, Kaufering).
- **Pressure and deteriorating climate in sales since the construction downturn:** "Derzeit extrem angespannt. Man merkt in welcher wirtschaftlichen Situation wir uns befinden und alle versuchen panisch die falschen Hebel zu betätigen." (Kununu, Nov 2026, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Hilti Deutschland AG, München). "druck, stress der von oben kommt" (Glassdoor, Aug 2026, former Vertriebsmitarbeiter, Berlin, less than 1 year).
- **Unfilled positions instead of layoffs:** "Die Geschäftsführung wird munter ausgebaut, während alle anderen um ihre Jobs fürchten und Stellen nicht mehr nach besetzt werden." (Kununu, Oct 2026, reviewer details not shown in the profile summary). "mittlerweile 13 Gebiete unbesetzt sind und auch bleiben. Stellenabbau auf Kosten der da gebliebenen." (Kununu, Jul 2026, reviewer details not shown in the profile summary).
- **Communication and HR transparency** (Kununu worst factor, 3.2): "Wenig transparente Kommunikation zu den Mitarbeitern" (Glassdoor, Aug 2026, Anonymous Employee, current). "Die HR-Abteilung agiert sehr einseitig arbeitgeberorientiert" (Kununu, Aug 2026, reviewer details not shown in the profile summary).
- **Engineering-specific negatives (non-German locations):** "Company will try to quiet fire employees to avoid layoffs formal (E.g. No career progression etc)" and "Management are focusing on India location" (Glassdoor, Jan 2025, former Software Engineer, more than 1 year, location not shown; context suggests Malaysia). "some leader are unrealistically ambitious" (Glassdoor, Feb 2026, current Software Engineer, Petaling Jaya).
- **Local IT dependency on central IT:** "IT wird zentral in der Schweiz und Kuala Lunpur vorgegeben. Vor Ort soll man umsetzen und Supporten, hat kaum Handlungsspielraum." (Kununu, Sep 2018, Ex-Angestellte/r oder Arbeiter/in, IT, Hilti Deutschland, Kaufering; old but consistent with the current org split).

Hard red-flag overlap: unpaid overtime (AT contracts), silent firings (one non-German engineering review), and management pressure (sales). See the table below.

### Toxic Leadership Assessment

| Pattern | Assessment & Quotes |
|---|---|
| Toxic Leadership | Localised, concentrated in the sales line organisation: "Leider schlecht. Zu viel Druck von VL und VG Ebene... Empathie und Menschlichkeit leider Fehlanzeige." (Kununu, Nov 2026, Vertrieb / Verkauf, Hilti Deutschland AG, München). "Mikromanagement, vollkommen abgehobene und realitätsfremde Führung" (Kununu, Sep 2026, reviewer details not shown). No R&D-specific pattern found. |
| 24/7 Work Expectation | Not found. |
| Internal Surveillance | Sales-specific activity tracking: "Prioritäten sind leider nur noch auf Tracking á la Salesforce, WIN App und Marge ausgelegt" (Kununu, Nov 2026, Vertrieb / Verkauf, Kaufering). Not relevant to R&D roles; no reports for engineering. |
| Fear-driven Management | Present in sales since 2024: "jetzt wo es vermeintlich etwas schwieriger wird, gibt es nur noch Druck, Kündigungen und Mitarbeitenden werden Teile von Gehalt gestrichen" (Kununu, Sep 2024, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Hilti Deutschland AG, Bielefeld). |
| Communication Breakdown | Recurrent; Kununu's lowest factor (3.2, 434 ratings). The 2024 AT pay change was communicated "nur einem Teil der Mitarbeiter" without euro figures (Kununu, Sep 2024, Finanzen / Controlling, Kaufering). |
| Unpaid Overtime | Yes for AT staff by contract design: "Überstunden ohne Ausgleich (ist ja Bestandteil des Vertrags) werden erwartet." (Kununu, Sep 2024, Finanzen / Controlling, Hilti Deutschland AG, Kaufering). Sales: "kaum noch ohne wirkliche Überstunden zu schaffen" (Kununu, Nov 2026, Vertrieb / Verkauf, München). Common for AT contracts in Germany, but relevant because a senior engineer would be AT. |
| Silent Firings | One explicit claim from an engineer outside Germany (Glassdoor, Jan 2025, former Software Engineer, quoted above). In Germany the pattern is attrition and non-replacement rather than push-outs. |
| Work-Life Balance issues | Sales only. Glassdoor Germany WLB 4.7 and Blind WLB 4.5 indicate good WLB for office and R&D functions. |

**Risk level: MODERATE.** The pattern is (b) large-company bureaucracy and centralisation, plus (c) localised pressure in the German sales organisation during the construction downturn. The one systemic issue is HR/compensation governance: the 2024 unilateral bonus clawback for AT staff across all departments, including technical functions, and its opaque communication. No evidence of systemic toxicity in R&D.

---

## 5. Compensation

### Salary Data

| Source | Title | Base (€) | Stock/yr (€) | Bonus (€) | Total Comp (€) | Data Points |
|---|---|---|---|---|---|---|
| Glassdoor (Germany) | Senior Software Engineer | n/a | 0 | n/a | €95.6K-€125.4K | 2 |
| Glassdoor (Germany) | Software Engineer | n/a | 0 | n/a | €45.6K-€80.5K | 6 |
| Glassdoor (Germany) | Software Developer | n/a | 0 | n/a | €67.6K-€76.8K | 2 |
| levels.fyi (Germany) | Software Engineer (all levels) | n/a | 0 | n/a | €93.5K median | few |
| levels.fyi (Munich, Nov 2023) | L3, Distributed Systems (Back-End) | €90K | 0 | ~€14K | €104K | 1 |
| Kununu (Kaufering) | Entwicklungsingenieur:in | n/a | 0 | incl. | Ø €77.3K | 9 |
| Kununu (Kaufering) | Teamleiter:in | n/a | 0 | incl. | Ø €95.3K | n/a |
| Kununu (Kaufering) | Ingenieur:in | n/a | 0 | incl. | Ø €72.7K | 20 |

No German posting publishes a salary band; postings ask for "Gehaltsvorstellung".

**Munich reference (levels.fyi, Software Engineer, Munich, 600+ salaries, Dec 2026):** median €88.4K total comp, 75th percentile €106K, 90th percentile €138K.

**Pay structure:** AT pay is a low base plus a variable "Mitarbeiterbeteiligung am Unternehmenserfolg" pool: "Aktuell hat man als ATler ein sehr geringes Grundgehalt, das durch einen Bonus auf ein einigermaßen faires Gesamtgehalt angehoben wurde. Wie sich der Bonus zusammensetzt oder berechnet, kann einem nicht einmal der Vorgesetzte erklären" (Kununu, Sep 2024, Finanzen / Controlling, Kaufering). In 2024 the pool fell below 100%, target income dropped and repayments were demanded (WirtschaftsWoche, Sep 2024). A new AT pay system with fixed annual raises was introduced in 2026, described by reviewers as intransparent.

### Equity / Stock

**None.** Hilti AG is wholly owned by the Martin Hilti Family Trust; there are no RSUs, options or ESPP. The only equity-like element is the profit-participation bonus, which has proven downside risk (2024 clawback). Employer-funded company pension (betriebliche Altersversorgung) is offered.

### Verdict

The few Senior SWE data points (€95.6K-€125.4K total) and the €104K L3 back-end point sit between the Munich median (€88.4K) and the 75th percentile (€106K), with a meaningful variable share that can go to zero or negative. R&D engineer averages on Kununu (€72.7K-€77.3K) and the reported 54% salary satisfaction point lower. A large profitable Munich-area employer would be expected at or above the 75th percentile for senior roles; Hilti is not, and there is no equity.

**BELOW** (at best COMPARABLE to the Munich median, with higher variable-pay risk)

---

## 6. AI/ML & Tech Stack

### AI Strategy

- **Product AI:** Fieldwire "Field Intelligence" (an AI RFI editor that rewrites questions; customer data not used for training without permission); Fieldwire's 2026 vision names "AI for the jobsite" as one of three pillars. Track3D integration (Feb 2026) brings AI reality capture into Fieldwire. Jaibot (ceiling-drilling construction robot) and the Hilti Research SLAM challenges (with ETH Zurich and Trimble) are the visible robotics/perception work.
- **Applied ML / GenAI:** a Lead Data Scientist posting (expired) described generative AI for automating design and engineering tasks for customers, with LangChain / OpenAI API experience. Data science roles currently open are in Petaling Jaya (Operations Research) and India.
- **Investment:** Hilti Venture's main bets are software and robotics, especially AI for jobsite productivity. Group R&D spend was CHF 459M in 2025 (7.3% of sales), most of it hardware.
- **Germany:** AI at Kaufering appears as tooling inside roles (AI-assisted test analysis in IoT system testing; an "IT Infrastructure Engineer mit Schwerpunkt KI oder Automatisierung" doing Power BI, low-code and M365 automation). No German ML platform or MLOps team was found.

Assessment: genuine but small applied-AI effort, concentrated in Fieldwire (US), research (Schaan/Zurich) and the Asian IT hubs. In Kaufering, AI is a productivity add-on, not a product line.

### Tech Stack

Sources: Kaufering job postings (Senior Embedded Software Engineer/Architect IoT, Lead IoT Software Product Owner, Electronics Engineer IoT, Embedded Software Engineer Motor Control, Software Engineer Product Cloud, DevOps for Embedded, System Test Connected Tool Services, IT Infrastructure Engineer KI), group IT postings in Petaling Jaya, GitHub organisations Hilti-Research and hilti-labs, Glassdoor interview reports.

| Category | Technologies |
|---|---|
| **Primary language(s)** | C, C++ (embedded, motor control, IoT devices); Java with Spring Boot (product cloud, group IT); Python as a scripting language in embedded teams and for research; .NET/C# in group IT and older hilti-labs repos; TypeScript/Angular (older web work) |
| **AI/ML** | LLM APIs (OpenAI, LangChain) in a data-science posting; AI-assisted test analysis; Python research code (SLAM, visual-inertial navigation) |
| **Cloud** | AWS (event-driven architectures, Lambda, EKS, Terraform, account/cost/network foundations in Malaysian platform team) |
| **Infrastructure** | Kubernetes (EKS), Terraform/IaC, Jenkins, GitLab, Git; Linux server platform in Kuala Lumpur |
| **Data** | SQL/NoSQL (product cloud), Power BI, Salesforce Data Cloud, SAP S/4HANA |
| **Other** | RTOS (Keil RTX), embedded Linux; IoT protocols MQTT, CoAP, LwM2M, REST; formats ASN.1, CBOR, JSON; BLE, NFC, Wi-Fi, NB-IoT, LTE-M; TLS/DTLS; Jira, Confluence, Enterprise Architect, IBM Jazz, SAP ECTR; Tricentis Tosca; SAP ABAP; OpenText Exstream |

**Summary:** In Germany, C/C++-centric embedded and IoT engineering for connected power tools, with a Java/Spring Boot product-cloud layer on AWS. Python appears only as a supporting scripting language. Group IT and application development (Java, .NET, SAP, Salesforce, AWS) sits mostly in Malaysia and India. Applied production engineering for physical products, not research.

---

## 7. Language

- Embedded/IoT software postings in Kaufering are published in English or German and explicitly accept English: "Gute Englischkenntnisse in Wort und Schrift, Deutsch ist ein Plus aber nicht Voraussetzung" (Senior Embedded Software Engineer/Architect IoT); "Englisch fließend, Deutsch ist ein Plus, aber nicht zwingend erforderlich" (System Test Connected Tool Services); "Good knowledge of English language... Knowledge of German is a plus" (Electronics Engineer IoT).
- The R&D teams are described as international ("Teil eines internationalen Teams in unserem Software Kompetenz Zentrum in Kaufering"), with regular collaboration with India and Malaysia.
- Local IT and the sales/HR organisation are German-first: the current IT Infrastructure Engineer posting requires "Sehr gute Deutsch- und Englischkenntnisse", and most Kaufering postings and reviews are in German.

**Verdict:** **CONDITIONAL** (PASS for R&D/IoT software roles, which accept English only; FAIL for local IT and most non-R&D roles on campus)

---

## 8. Stability

### Financial Position

- **FY2025:** sales CHF 6,297M, operating result CHF 728M, net income CHF 516M, ROS 11.6%, ROE 10.4%, ROCE 11.8%.
- **Balance sheet:** equity ratio 63% of total assets (61% in 2024). Operating cash flow CHF 1,013M, free cash flow CHF 545M. Dividend CHF 257M to the family trust.
- **Trend:** 2024-2025 earnings were squeezed by the strong Swiss franc and the European construction downturn (Europe -1.9% in local currencies in 2025). 2026 is recovering: Jan-Aug net income +26%, all three regions growing double digit in local currencies, guidance raised twice.
- **Credit rating:** none published (no public debt found).

### Financial Runway

Not applicable: profitable, cash-generative, family-trust owned, not VC/PE-backed.

### Layoffs

| Date | Event | Scale | Notes |
|---|---|---|---|
| Sep 2024 | Bonus cut and repayment demand for AT staff, Hilti Deutschland | All AT employees in support, marketing, HR, finance, technical and specialist roles (headcount not disclosed) | Reported by WirtschaftsWoche (19 Sep 2024) and many Kununu reviews. Pay, not headcount, reduction. Sales staff had income protection |
| 2024-2026 | Non-replacement of leavers in German sales | Not disclosed ("13 Gebiete unbesetzt", Kununu Jul 2026) | Attrition-based reduction, no announced programme |
| 2025-2026 | Global | None announced | Group headcount flat (+67 in 2025). Hilti North America states "No layoffs were made" (Glassdoor employer reply, Feb 2026) |

No formal layoff programme was found for Germany or the group in 2024-2026.

### Works Council & Collective Agreement

| Item | Finding | Evidence |
|---|---|---|
| Works council (Betriebsrat) | **YES** | Kununu (Mar 2022, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Kaufering): "Vom Betriebsrat hat man nicht das Gefühl, dass sie einen helfen möchten, eher vertritt der BR die Meinung der Geschäftsführung". A Hilti HR Business Partner posting for the southern sales region describes partnership-based work with the works council. Separate councils per entity (sales AG branch, Entwicklungsgesellschaft, plant) not verified. |
| Collective agreement | **Tariff grid exists, type UNKNOWN** (likely Bavarian metal and electrical industry for the plant, unverified) | Kununu (Oct 2026): "Das neue Modell gilt nur für die AT-Mitarbeiter... Warum das gleiche Modell für uns Tarifmitarbeiter dann einfach unverändert weiterläuft". Postings do not mention "tarifgebunden" or IG Metall. Senior engineers would be paid außertariflich (AT), outside the grid. |
| European works council (multinationals) | **UNKNOWN** | No public EWC agreement found for Hilti. |
| Conflict signals | Council perceived as management-aligned (one 2022 review); no union-busting reports, legal disputes or blocked elections found. The 2024 AT pay change went ahead despite the council. | Kununu; press search |

Board-level co-determination does not apply to Hilti Deutschland AG, which is a Liechtenstein company. Whether Hilti Entwicklungsgesellschaft mbH has one-third employee representation was not verified.

**Verdict:** **CAUTION.** A works council exists and tariff employees are covered, which favours negotiated, announced processes over silent firings. But AT staff, the group a senior engineer would join, carried the 2024 cost cut through a variable-pay design that the works council apparently could not prevent.

---

## 9. Regulated Industry

Power tools and connected devices fall under EU product regulation, not under sector regulators: CE marking under the Machinery Directive / new Machinery Regulation (applies from Jan 2027), IEC 62841 tool safety, the Radio Equipment Directive with its cybersecurity delegated act (in force since Aug 2025), the EU Battery Regulation, and the Cyber Resilience Act (reporting from Sep 2026, full obligations Dec 2027) for connected products. Construction products (anchors, firestop) need approvals (ETA, building authority approvals), which affects product engineering more than software. Engineering impact: formal stage-gate development process ("gemäß dem Hilti Entwicklungsprozess"), requirements and documentation tooling (IBM Jazz, SAP ECTR, Enterprise Architect), certification testing with external labs, and growing secure-development and vulnerability-handling duties for IoT firmware. No safety-integrity certification of software comparable to ISO 26262 or EN 50128 was found.

**Verdict:** **PASS** (moderate product-compliance overhead, rising with the Cyber Resilience Act for IoT work)

---

## 10. On-Call

- None of the Kaufering embedded, IoT, R&D or test postings mention on-call, Bereitschaft or incident duty.
- The Software Engineer Product Cloud role builds backend services for Fleet and After Market on AWS; production support is plausible there. A Singapore SWE interview report notes questions on "production support".
- Group IT operations (Linux, DevSecOps, platform) sit in Kuala Lumpur, which reduces the likelihood of operational on-call in Germany.
- The works council co-determines on-call rules (§87(1) Nr. 2-3 BetrVG).

**Verdict:** **CAUTION (team-dependent).** Embedded/IoT R&D: PASS. Product-cloud backend: UNVERIFIED, ask during interviews.

---

## 11. Interview Process

| Metric | Value |
|---|---|
| Difficulty | 3.0 / 5 (Glassdoor, 945 ratings: sum 2,841) |
| Positive experience | 64% (17% negative), 965 interviews. Software Engineer subset: 50% positive, 10% negative, 10 interviews |
| Average duration | ~3-4 weeks for software roles in reported cases (2, 3 and 4 weeks; one 2-month recruiter process); graduate programmes up to ~6 months. Glassdoor average not shown, **UNVERIFIED** |
| Rounds | ~3-4 |

Typical process: HR phone screen, interview with the hiring manager, then a technical and/or panel interview (one candidate met "multiple head of department"), sometimes a final culture/behavioural conversation with HR. Questions are mostly experience-based: past projects, backend/API work, troubleshooting in production, .NET/Java/cloud, plus behavioural questions on values (integrity, courage, teamwork, commitment) and handling disagreement. One Jan 2026 report mentions screen-sharing past projects and "sometimes required to do coding on the spot". **Not LeetCode-heavy; experience- and culture-fit-focused**, with occasional live coding. Kaufering R&D candidates report a site visit ("Bei Ihrem Vorstellungsgespräch werden Sie einige Zeit mit uns verbringen").

---

## 12. Summary Assessment

| Criterion | Summary |
|---|---|
| Software-centric | BORDERLINE. Hardware manufacturer; software ARR +28% but mostly built in the US (Fieldwire), NL (4PS), Malaysia and India |
| Not consulting | PASS. Product company, no client billing |
| Profitable | PASS. CHF 516M net income 2025, 63% equity ratio, 2026 profits up 26% |
| Employee count | PASS. 34,420 globally, ~3,000-3,400 in Germany |
| English-speaking | CONDITIONAL. R&D/IoT software accepts English only; local IT and the wider campus are German-first |
| Local entity + engineering contracts | PASS. Hilti Entwicklungsgesellschaft mbH (HRB 16295, R&D purpose) and Hilti Deutschland AG German branch (HRB 26728), direct permanent contracts |
| Location / work model | FAIL for Munich: Kaufering campus ~50 km west, ~36 min by RE from München Hbf plus 5-7 min walk. Hybrid, up to ~50% remote in some roles, lab presence for IoT |
| Glassdoor | Global 3.8 (WLB 3.8), Germany 4.2 (WLB 4.7), SWE title 3.7 (18 ratings, mostly Asia) |
| Kununu | 3.5, 57% recommendation, not a Top Company; Communication 3.2 |
| Salary | BELOW. Senior SWE €95.6K-€125.4K (2 pts), L3 €104K, no equity, variable pay clawed back in 2024 |
| AI/ML content | LOW in Germany. AI concentrated in Fieldwire, research and Asian hubs |
| Computer-language/Tech-stack | C/C++-centric embedded IoT plus Java/Spring Boot on AWS; Python secondary |
| No on-call | CAUTION. None for embedded R&D; unverified for product cloud |
| WLB / Stability | Strong financial stability, good WLB outside sales; pay governance is the weak point |
| Works council / collective agreement | CAUTION. Works council and tariff employees exist; AT staff took the 2024 cut |
| Regulated industry | PASS. Product compliance (CE, RED cyber, CRA), no software safety certification |
| Review themes | Team cohesion, benefits and brand vs. 2024 AT pay clawback, sales pressure, intransparent communication |
| GPTW | Positive: Fortune Best Workplaces Europe 2026 #11, World's Best 2025 #24, German top-employer history |

---

## 13. Verdict

**Recommendation: Exclude** for a senior/staff software role based in Munich, unless a specific Kaufering IoT/cloud position turns up that is worth the commute.

**Strengths:** Hilti is one of the most financially stable employers in the region: family-trust owned, consistently profitable, 63% equity ratio, with earnings recovering strongly in 2026 and no layoff programme. It has a real German R&D entity with an IoT/embedded software competence centre, English-friendly R&D postings, hybrid work, a works council, a strong GPTW record and good work-life balance for non-sales staff. The interview process is experience-based rather than LeetCode-driven.

**Hard blockers:**
1. **Location.** All German engineering is in Kaufering, about 50 km west of Munich. There is no Munich office; "München" in postings means the Kaufering campus. The commute is ~36 minutes on the RE from München Hbf plus a short walk, longer from other parts of the city, several days a week given lab and office presence.
2. **Tech stack and software centricity.** The German software work is C/C++ embedded firmware for tools and IoT devices plus a Java/Spring Boot product cloud on AWS. Python appears only as a scripting language. Application and data development, AI, and most software hiring are concentrated in Malaysia, India, the US (Fieldwire) and the Netherlands (4PS).
3. **Compensation.** Senior SWE data points (€95.6K-€125.4K total, two points; one €104K L3 back-end point) sit between the Munich median (€88.4K) and the 75th percentile (€106K), below what a large profitable employer should pay at senior level, with no equity. The AT model is a low base plus a profit-pool bonus that in 2024 fell below target and triggered repayment demands across departments, including technical ones.

**Secondary concerns:**
- Kununu 3.5 / 57% with communication as the weakest factor, and a visible 2024-2026 decline in sentiment (driven mainly by sales).
- AT contracts include overtime without compensation.
- The works council did not prevent the 2024 AT pay change; the tariff type is unknown, and senior engineers sit outside it anyway.
- One engineering review (outside Germany) alleges quiet firing and a shift of engineering opportunities to India.
- The Cyber Resilience Act will add documentation and vulnerability-handling overhead to IoT firmware work from 2026-2027.
- On-call for product-cloud services is unverified.

**What would need to change:** a Munich-based or genuinely remote-first software role (none exists today), a Python-centred team (none in Germany), and a fixed-salary offer at or above the Munich 75th percentile (€106K+) with a contractually protected variable part.

**If pursued anyway, verify during interviews:** the exact fixed/variable split under the new 2026 AT pay system and whether variable pay can again be clawed back; home-office days actually permitted in the team; on-call or production-support duties for any cloud role; the share of the team's work done by the India/Malaysia centres; and whether the team works in English day to day.

---

## 14. Sources

- [Hilti 2025 Annual Report: Financial performance](https://reports.hilti.group/2025/financial-performance)
- [Hilti 2025 Annual Report: Message from the CEO](https://reports.hilti.group/2025/lets-talk/message-from-the-ceo)
- [Hilti 2025 Annual Report: Review of the Year 2025](https://reports.hilti.group/2025/lets-talk/review-of-the-year-2025)
- [Hilti 2024 Annual Report: Financial performance](https://reports.hilti.group/2024/financial-performance)
- [Hilti media release: 2025 business result](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/media-releases/2025-business-result.html)
- [Hilti media release: 2025 sales result](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/media-releases/2025-sales-result.html)
- [Hilti media release: 2024 business result](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/media-releases/2024-business-result.html)
- [Hilti media release: 2026 first four months sales](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/media-releases/2026-1-4-sales.html)
- [Mynewsdesk: Hilti Group achieves sales of CHF 6.3 billion in 2025](https://www.mynewsdesk.com/uk/hilti/pressreleases/hilti-group-achieves-sales-of-chf-6-dot-3-billion-in-2025-3437172)
- [blue News: Hilti 2025 with profit decline, strong franc weighs on earnings](https://www.bluewin.ch/en/news/hilti-2025-with-profit-decline-strong-franc-weighs-on-earnings-li.3141753)
- [blue News: Hilti reports higher revenue and significant profit increase after eight months](https://www.bluewin.ch/en/news/hilti-reports-higher-revenue-and-a-significant-increase-in-profit-after-eight-months-li.3611369)
- [cash.ch: Hilti nach acht Monaten mit Umsatzplus und klarem Gewinnanstieg](https://www.cash.ch/news/hilti-nach-acht-monaten-mit-umsatzplus-und-klarem-gewinnanstieg-971231)
- [cash.ch: Hilti 2025 mit Gewinnrückgang](https://www.cash.ch/news/hilti-2025-mit-gewinnruckgang-starker-franken-belastet-918326)
- [Wikipedia: Hilti](https://en.wikipedia.org/wiki/Hilti)
- [WirtschaftsWoche: Hilti-Mitarbeitern droht Bonus-Rückzahlung (Sep 2024)](https://www.wiwo.de/unternehmen/handel/bauwerkzeughersteller-hilti-mitarbeitern-droht-bonus-rueckzahlung-/29998926.html)
- [NorthData: Hilti Entwicklungsgesellschaft mbH, HRB 16295](https://www.northdata.de/Hilti%20Entwicklungsgesellschaft%20mbH,%20Kaufering/Amtsgericht%20Augsburg%20HRB%2016295)
- [NorthData: Hilti Deutschland AG, FL-0001.069.755-9 / HRB 26728](https://www.northdata.de/Hilti%20Deutschland%20AG,%20Schaan/FL-0001.069.755-9)
- [NorthData: search "Hilti Deutschland"](https://www.northdata.de/Hilti%20Deutschland)
- [Hilti careers Impressum (Hilti Deutschland AG)](https://careers.hilti.group/de-de/impressum)
- [Hilti Stammdaten Hilti Deutschland AG (PDF)](https://www.hilti.ch/content/dam/documents/e3/e3_de/Stammdaten-Hilti-Deutschland-AG.pdf)
- [Hilti careers: Kaufering location](https://careers.hilti.group/en/where-we-are/kaufering-germany/)
- [Hilti careers: Software](https://careers.hilti.group/en-us/what-we-do/digital/software/)
- [Hilti careers: Kuala Lumpur location](https://careers.hilti.group/en/where-we-are/kuala-lumpur-malaysia/)
- [Hilti careers: job search "software"](https://careers.hilti.group/en/jobs/?search=software)
- [Hilti careers: job search "Kaufering"](https://careers.hilti.group/en/jobs/?search=Kaufering)
- [Posting: IT Infrastructure Engineer mit Schwerpunkt KI oder Automatisierung (Kaufering)](https://careers.hilti.group/en/jobs/20858-de/it-infrastructure-engineer-mit-schwerpunkt-ki-oder-automatisierung-m-w-d/)
- [Posting: Werkstudent System Test für Connected Tool Services (Kaufering)](https://careers.hilti.group/en/jobs/22566-de/werkstudent-m-w-d-im-system-test-fur-connected-tool-services-in-kaufering-bei-munchen/)
- [Posting (LinkedIn, expired): Senior Embedded Software Engineer/Architect IoT, Kaufering](https://de.linkedin.com/jobs/view/senior-embedded-software-engineer-architect-iot-m-f-d-at-hilti-deutschland-ag-3335955936)
- [Posting (LinkedIn, expired): Lead IoT Software Product Owner, Kaufering](https://de.linkedin.com/jobs/view/lead-iot-software-product-owner-m-f-d-at-hilti-deutschland-ag-3574178121)
- [Posting (LinkedIn, expired): Electronics Engineer IoT, Kaufering](https://de.linkedin.com/jobs/view/electronics-engineer-iot-m-f-d-at-hilti-deutschland-ag-3871685709)
- [Posting (expired): Software Engineer Product Cloud, Kaufering](https://careers.hilti.group/da/jobs/56165-en/software-engineer-product-cloud-m-f-d)
- [Posting (expired): Embedded Software Engineer Motor Control, Kaufering](https://careers.hilti.group/en/jobs/17643-en/embedded-software-engineer-motor-control-m-f-d/)
- [Posting (expired): Software Engineer IoT Cloud, Kaufering](https://careers.hilti.group/en/jobs/47470-en/software-engineer-iot-cloud-m-f-d/)
- [Posting (expired): SW Developer Engineer DevOps](https://hilticareers.avature.net/es_ES/careersmarketplace/JobDetail/SW-Developer-Engineer-DevOps-JDB/17063)
- [Posting (expired): Lead Data Scientist](https://careers.hilti.group/en/jobs/14763-en/lead-data-scientist/)
- [Posting: Lead Software Engineer (AWS & Terraform), Petaling Jaya](https://careers.hilti.group/en/jobs/18409-en/lead-software-engineer-aws-terraform/)
- [Posting: DevSecOps Engineer, Petaling Jaya](https://careers.hilti.group/en/jobs/wd-0037052-en/devsecops-engineer)
- [Posting: IT Software Engineer, Petaling Jaya](https://careers.hilti.group/en/jobs/19302-en/it-software-engineer/)
- [Posting: IT Software Engineer OMS, Petaling Jaya](https://careers.hilti.group/en/jobs/18043-en/it-software-engineer-oms/)
- [GitHub: Hilti-Research](https://github.com/Hilti-Research)
- [GitHub: hilti-labs](https://github.com/hilti-labs)
- [Glassdoor: Hilti Group overview](https://www.glassdoor.com/Overview/Working-at-Hilti-Group-EI_IE545773.11,22.htm)
- [Glassdoor: Hilti Group reviews (global)](https://www.glassdoor.de/Bewertungen/Hilti-Group-Bewertungen-E545773.htm)
- [Glassdoor: Hilti Group reviews, Germany](https://www.glassdoor.de/Bewertungen/Hilti-Group-Deutschland-Bewertungen-EI_IE545773.0,11_IL.12,23_IN96.htm)
- [Glassdoor: Hilti Group reviews, Munich](https://www.glassdoor.de/Bewertungen/Hilti-Group-M%C3%BCnchen-Bewertungen-EI_IE545773.0,11_IL.12,19_IC4990924.htm)
- [Glassdoor: Hilti Group reviews, Software Engineer](https://www.glassdoor.de/Bewertungen/Hilti-Group-Software-Engineer-Bewertungen-EI_IE545773.0,11_KO12,29.htm)
- [Glassdoor: Hilti Group reviews, Senior Software Engineer](https://www.glassdoor.de/Bewertungen/Hilti-Group-Senior-Software-Engineer-Bewertungen-EI_IE545773.0,11_KO12,36.htm)
- [Glassdoor: Hilti Group salaries, Germany, software](https://www.glassdoor.de/Gehalt/Hilti-Group-Deutschland-Geh%C3%A4lter-EI_IE545773.0,11_IL.12,23_IN96.htm?filter.jobTitleFTS=software)
- [Glassdoor: Hilti Group interviews](https://www.glassdoor.de/Vorstellungsgespr%C3%A4ch/Hilti-Group-Fragen-im-Vorstellungsgespr%C3%A4ch-E545773.htm)
- [Glassdoor: Hilti Group Software Engineer interviews](https://www.glassdoor.de/Vorstellungsgespr%C3%A4ch/Hilti-Group-Software-Engineer-Fragen-im-Vorstellungsgespr%C3%A4ch-EI_IE545773.0,11_KO12,29.htm)
- [Glassdoor: Hilti North America "layoff" reviews](https://www.glassdoor.com/Reviews/Hilti-North-America-layoff-Reviews-EI_IE18516.0,19_KH20,26.htm)
- [Kununu: Hilti Deutschland](https://www.kununu.com/de/hilti-deutschland)
- [Kununu: Hilti Deutschland reviews](https://www.kununu.com/de/hilti-deutschland/kommentare)
- [Kununu: Hilti Deutschland reviews, IT department](https://www.kununu.com/de/hilti-deutschland/kommentare?department=it)
- [Kununu: Hilti Deutschland salaries](https://www.kununu.com/de/hilti-deutschland/gehalt)
- [Kununu review: "Der Fisch stinkt vom Kopf!" (Sep 2024)](https://www.kununu.com/de/hilti-deutschland/bewertung/de8bf34c-4e3b-4666-8613-0483e7b40fc3)
- [Kununu review: "Hilti im Sturzflug" (Sep 2024)](https://www.kununu.com/de/hilti-deutschland/bewertung/01fa0bb1-805c-4af4-8b0c-893c4357240a)
- [Kununu review: "Die eigenen Werte mit Füßen getreten" (Sep 2024)](https://www.kununu.com/de/hilti-deutschland/bewertung/0bf74ed4-92b6-4fc6-b2ce-1e83739d9db8)
- [Kununu review: "Jedes Jahr wird's schlimmer" (Mar 2022)](https://www.kununu.com/de/hilti-deutschland/bewertung/1bcffae8-0106-482d-acac-5bf46aa86e8b)
- [Kununu: HiltiDeutschland AG (secondary profile)](https://www.kununu.com/de/hiltideutschland)
- [Teamblind: Hilti reviews](https://www.teamblind.com/company/Hilti/reviews)
- [levels.fyi: Hilti Software Engineer, Germany](https://www.levels.fyi/companies/hilti/salaries/software-engineer/locations/germany)
- [levels.fyi: Hilti Software Engineer](https://www.levels.fyi/companies/hilti/salaries/software-engineer)
- [levels.fyi: Software Engineer salaries, Munich](https://www.levels.fyi/t/software-engineer/locations/munich-deu)
- [GPTW: Fortune 100 Best Companies to Work For Europe 2026](https://www.greatplacetowork.com/press-releases/fortune-100-best-europe-2026-list)
- [Fortune: Hilti Best Companies](https://fortune.com/company/hilti/best-companies/)
- [GPTW: World's Best Workplaces profile, Hilti](https://greatplacetowork.com/worlds-best-profile/hilti)
- [Connexion Emploi: Top 100 employers in Germany 2026](https://connexion-emploi.com/de/a/decouvrez-les-25-meilleurs-employeurs-d-allemagne)
- [Hilti press release: GPTW Germany 2021, rank 2 (PDF)](https://www.hilti.de/content/dam/documents/e3/e3_de/pressemitteilungen-/PI_Hilti_GPTW_2021_Platz2_20210506.pdf)
- [Hilti press release: GPTW 2018 (PDF)](https://www.hilti.de/content/dam/documents/e3/e3_de/pressemitteilungen-/Hilti_PI_GPTW2018_20180319.pdf)
- [Hilti Group: Hilti recognized as best employer](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/media-releases/hilti_recognized_as_best_employer.html)
- [Hilti Group: Software portfolio](https://www.hilti.group/content/hilti/CP/XX/en/products/software/software.html)
- [Hilti Group: Corporate venture capital and the future of construction](https://www.hilti.group/content/hilti/CP/XX/en/company/media-relations/hilti-stories/corporate-venture-capital-future-construction.html)
- [Hilti 2024 Annual Report: Helping customers succeed with software](https://reports.hilti.group/2024/our-stories/helping-customers-succeed-with-software)
- [Mynewsdesk: Hilti plans acquisition of 4PS Group](https://www.mynewsdesk.com/uk/hilti/pressreleases/hilti-plans-acquisition-of-4ps-group-to-expand-its-software-portfolio-3264067)
- [Fieldwire: Vision for 2026 and beyond](https://fieldwire.com/webinar-fieldwire-vision-2026)
- [Construction Dive: Track3D and Fieldwire integration (Feb 2026)](https://constructiondive.com/press-release/20260210-track3d-and-fieldwire-by-hilti-announce-strategic-integration-connecting-r-1)
- [SMACNA: Improve jobsite efficiency with Field Intelligence](https://www.smacna.org/news/news-archive/article/2026/06/23/improve-jobsite-efficiency-with-field-intelligence)
- [Equipment World: Hilti partners with Fieldwire, Trackunit](https://www.equipmentworld.com:443/technology/article/15289909/hilti-partners-with-tech-companies-fieldwire-trackunit)
- [Wikipedia: Kaufering station](https://en.wikipedia.org/wiki/Kaufering_station)
- [bahnhof.de: Kaufering](https://www.bahnhof.de/kaufering)
- [Omio: Munich to Kaufering](https://www.omio.com/travel/munich/kaufering-ihdte)
- [Nominatim: Hiltistraße 2, Kaufering](https://nominatim.openstreetmap.org/search?q=Hiltistra%C3%9Fe+2,+86916+Kaufering&format=json&addressdetails=1)
- [Nominatim: Kaufering Bahnhof](https://nominatim.openstreetmap.org/search?q=Kaufering+Bahnhof&format=json&limit=5)
