# Recare - Full Research Report

_Researched: 2026-12-03_

> **Disqualifiers**
> 1. **Profitability:** Loss-making every year on record (HGB Jahresfehlbetrag €2.7M to €3.5M a year, 2021-2025). VC and venture-debt funded, latest round up to €37M led by DNV (Jan 2026).
>
> Full report follows for completeness.

---

## Section 1: Company Fundamentals

| Criterion | Status |
|---|---|
| Founded | 2015 (registered as Veyo Care UG, Aug 2015; renamed Recare GmbH Nov 2017, Recare Deutschland GmbH Dec 2019). 11 years |
| Employees | ~120-210 globally (sources conflict: job postings say "around 100" and "around 120"; LinkedIn 207 associated members, band 51-200; Dealroom 210; Revelio Labs 285 in Mar 2026), plus 17 from the adexto acquisition (Oct 2026) |
| Revenue (FY2025) | Not disclosed. NorthData shows revenue as censored; the GmbH files abbreviated accounts |
| Profitability | Net loss every year: 2020 €-1.37M, 2021 €-2.66M, 2022 €-3.01M, 2023 €-3.09M, 2024 €-3.52M, 2025 €-2.79M (NorthData, HGB Jahresfehlbetrag) - **FAIL** |
| Ownership | Private, VC-backed. DNV (Norwegian assurance group) became largest shareholder in Jan 2026; CIBC Innovation Banking (venture debt) participated. Since Jun 2026 the shareholder list names Recare PPM Holding GmbH (Berlin, HRB 212946 B, MD Maximilian Greschke) |
| Software-centric | B2B SaaS platform for hospital discharge management plus AI agents for clinical documentation, medical coding and MD (Medizinischer Dienst) dispute management - **PASS** |

### Key People

- **Maximilian Greschke:** founder, CEO and sole managing director (Geschäftsführer since 2015). LinkedIn URL not verified.
- **Charles Cote:** co-founder (per Dealroom). LinkedIn URL not verified.
- **Moritz Küpper:** Prokurist (authorised signatory) since Sep 2022.
- **Director of Technology:** named in the Lead Security Engineer posting as acting CISO; name not disclosed.
- Company LinkedIn: [linkedin.com/company/recare](https://www.linkedin.com/company/recare/about/)

### Funding History

| Date | Event | Amount | Valuation |
|---|---|---|---|
| 2015-2019 | Early rounds as Veyo Care / Recare | UNKNOWN | UNKNOWN |
| Jan 2021, Jun 2021 | Seed-stage entries (CB Insights) | UNKNOWN | UNKNOWN |
| Summer 2023 | Acquisition of Pflegeplatzmanager GmbH (merged into Recare Deutschland Feb 2024) | Undisclosed | n/a |
| Apr 2024 | Existing investors plus Gilion (incl. a €2M loan facilitated by Gilion) | €3.2M | UNKNOWN |
| Jan 2026 | Growth round led by DNV, with CIBC Innovation Banking and others; DNV becomes largest shareholder (CB Insights labels it Series B, $35.97M) | Up to €37M (incl. €7M option) | UNKNOWN |
| Oct 2026 | Acquisition of adexto GmbH (Hamburg, 17 billing and MD-management experts) | Undisclosed | n/a |

Total disclosed funding: ~€40M+. AI Market Watch reports €50.2M in total (aggregator, no primary source).

### Business Model

Recare started as a digital discharge management marketplace: hospitals search for and book aftercare places (rehab clinics, nursing homes, homecare providers) on the platform. It reports that around two-thirds of German hospitals (one posting says ~75% of acute hospitals), 650+ rehab clinics and 25,000-26,000 care providers use it. Named customers include Vivantes, Sana Kliniken, München Klinik, Hannover Medical School and Essen University Hospital.

Since 2025 the company repositions itself as "AI infrastructure for hospital administration": an AI agent for documentation (medical letters, handover protocols, data extraction from PDFs and scans), **Recare Coding** (AI coding proposals after discharge) and **Recare MD Management** (drafting appeals against insurer audits), launched Sep 2026 with Artemed, Alexianer and EVK Mettmann as development partners. The adexto acquisition (Oct 2026) adds a human billing and receivables service team whose know-how is meant to feed the coding and MD-management agents. Revenue is subscription SaaS.

### Consulting-Adjacency Assessment

Not consulting-adjacent for engineering. Recare does not self-identify as a consultancy, engineers build an internal multi-tenant product, and the careers track uses product-engineering titles. The one service-like element is adexto (17 billing and MD-management experts, a hospital service provider) and the WMC Healthcare partnership that can supply coding staff to hospitals; neither touches engineering contracts. The "Forward Deployed Platform Engineer" title describes an internal platform role supporting AI engineers, not client placement.

---

## Section 2: Local Commercial Entity in Germany

| Entity | Registration | Address | Purpose |
|---|---|---|---|
| **Recare Deutschland GmbH** | HRB 169691 B, Amtsgericht Charlottenburg (Berlin); EUID DEF1103R.HRB169691B; VAT DE304972741 | Alexanderufer 3-7, 10117 Berlin | "The development and operation of software and web platforms in the extended medical and home service area as well as the care of the elderly." |
| **Recare PPM Holding GmbH** (shareholder since Jun 2026) | HRB 212946 B, Amtsgericht Charlottenburg (Berlin) | Alexanderufer 3-7, 10117 Berlin | Management of own assets, acquisition and management of shareholdings |
| Recare Deutschland GmbH, French registration | SIREN 948194089 (registered 1 Feb 2023, "Société étrangère non immatriculée au RCS") | France | Foreign company registration, used for staff or business in France |

The registered purpose explicitly covers software development and operation, so the operating GmbH is not a sales shell. The Impressum names Recare Deutschland GmbH as the operator, and all engineering postings are issued from the careers site of the same entity, hiring directly in Germany (plus Austria, Spain, Portugal, Italy, Poland, France, the Netherlands, UK depending on the role). No PEO/EOR is mentioned for Germany. Annual accounts are filed regularly (latest: FY2025, published 15 Sep 2026).

**Verdict:** PASS

---

## Section 3: Office Location

- **Office address:** Alexanderufer 3-7, 10117 Berlin, Friedrich-Wilhelm-Stadt, district Mitte (Impressum; register address since 2025). Nominatim geocodes it to 52.5240, 13.3735, on the Spree between Hauptbahnhof and the Charité campus. The careers page still lists an older office at Alt-Moabit 103, 10559 Berlin; an earlier register address was Bertha-Benz-Str. 5, 10557 Berlin. No Munich office exists.
- **Nearest public transport** (Overpass, 700 m radius):
  - Bus stop Futurium: 97 m
  - S+U Hauptbahnhof/Washingtonplatz bus stops: 200-235 m
  - **Berlin Hauptbahnhof**: 256-311 m. S-Bahn S3, S5, S7, S9; U-Bahn U5; regional and long-distance rail; trams M5, M8, M10 at S+U Hauptbahnhof (375 m). Overpass nodes carried no route tags; line list from the BVG network.
  - U Bundestag (U5): 435 m
- **Work model:** Fully remote. Postings: "the role is fully remote within the European time zone", "remote-first company... 100% remotely from Germany, Spain, Portugal, Italy, Poland, France and Austria", workations by arrangement. Remote from Munich is allowed (Germany is on every hiring list). Kununu reviewers confirm "Remote first, sehr flexible Arbeitszeiten" and the Homeoffice benefit (76% of reviewers). In-person contact is through team meetups and company events.

---

## Section 4: Reviews

**GPTW:** No Great Place to Work certification found for Recare (greatplacetowork.de search and web search returned nothing). No Kununu Top Company badge on the profile.

### Glassdoor

Glassdoor currently shows 9 reviews in total (English and German), so all figures are directional only. Munich and the Software Engineer title return 0 reviews. Country and city subsets are only 5 and 4 reviews; their overall score and sub-ratings are not internally consistent (sub-ratings average well above the overall), which reflects Glassdoor's weighting of a tiny sample.

| Metric | Global (9 reviews) | Germany (5 reviews) | Munich (0 reviews) | Software Engineers (0 reviews) |
|---|---|---|---|---|
| **Overall** | 3.5 | 3.6 | n/a | n/a |
| **WLB** | 3.7 | 4.5 | n/a | n/a |
| **Culture & Values** | 3.4 | 4.2 | n/a | n/a |
| **Comp & Benefits** | 3.3 | 3.7 | n/a | n/a |
| **Career Opportunities** | 3.0 | 3.5 | n/a | n/a |
| **Senior Management** | 3.5 | 4.2 | n/a | n/a |
| **Diversity & Inclusion** | 3.6 | 4.2 | n/a | n/a |
| **% Recommend** | 58% | 69% | n/a | n/a |
| **CEO Approval** | 66% (Maximilian Greschke) | 67% | n/a | n/a |
| **Business Outlook** | 44% positive | 41% positive | n/a | n/a |

Berlin filter (4 reviews, for reference): overall 3.3, WLB 4.3, Culture 4.0, Comp 3.6, Career 3.1, Recommend 61%, CEO 59%, Business Outlook 26% positive.

Closest engineering signal: two individual engineering reviews, one AI engineer (5.0, Oct 2026) and one Frontend developer (2.0, Jan 2026). The other seven come from sales, partner management, HR or anonymous staff.

### Kununu

Fetched via CDP from [kununu.com/de/recare-deutschland](https://www.kununu.com/de/recare-deutschland).

- **Overall score:** 4.6 / 5.0 (Medizin/Pharma industry average: 3.5)
- **Recommendation rate (Weiterempfehlung):** 100% (last 2 years); 91% across all employee reviews
- **Total reviews:** 66 (employee reviews: 34, since 2019; 37 reviews in the last 2 years incl. applicants)
- **Sub-scores:** Karriere & Gehalt 4.5, Unternehmenskultur 4.6, Arbeitsumgebung 4.5, Vielfalt 4.7
- **Most confirmed benefits:** Homeoffice 76%, flexible Arbeitszeiten 65%, Mitarbeiter-Events 62%
- **Salaries:** 11 entries, none for software roles
- **Kununu Top Company:** NO (no badge shown)

The employer has not answered recent reviews; the last employer comment dates from Jan 2023. Most Kununu reviewers work in Vertrieb / Verkauf (sales) or Marketing / Produktmanagement; one is from Forschung / Entwicklung.

### Blind / Teamblind

No company page: `teamblind.com/company/Recare` returns "Page not found". No posts found. Expected for a ~150-person German healthtech.

### Review Themes (2021-2026)

**Positives:**

- **Remote-first flexibility and trust.** "Remote first, sehr flexible Arbeitszeiten & trotzdem wird der Zusammenhalt gefördert" (Kununu, Feb 2026, Führungskraft, Marketing / Produktmanagement, Berlin). "Great working hours with a lot of flexibility. Working from Home makes everything very convenient and I personally appreciate the trust." (Kununu, Nov 2024, Angestellte/r oder Arbeiter/in, Marketing / Produktmanagement, Berlin)
- **Supportive engineering team and onboarding.** "Really welcoming and supportive team, with a strong engineering culture and plenty of opportunities to learn and grow. The onboarding is well structured" (Glassdoor, Oct 2026, current AI engineer, Leipzig, less than 1 year). "Supportive colleagues, good communication, helpful onboarding process" (Glassdoor, May 2026, Anonymous current employee).
- **Engineering retention.** "A lot of my team mates have been in the company for long time" (Kununu, Jun 2025, Angestellte/r oder Arbeiter/in, Forschung / Entwicklung, Berlin).
- **Flat hierarchy, no fear culture.** "Sehr entspannte Atmosphäre und keine Angstkultur. Viel Vertrauen und Freiraum" (Glassdoor, Nov 2021, current Partner manager, Berlin, less than 1 year). "Flache Hierarchien, hilfsbereite Kollegen, klar strukturierte Arbeitsabläufe" (Kununu, Jan 2025, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Berlin).
- **International team and purpose.** "International and diverse, competitive salary, remote" (Glassdoor, Jan 2026, former Frontend developer, Berlin). "Job mit Purpose und absolutem Mehrwert für die Gesellschaft" (Kununu, Jan 2025, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Berlin).
- **Structured internal communication.** "monatliche, unternehmensweite Meetings" and a half-yearly anonymous online feedback survey (Kununu, Aug 2024, Ex-Angestellte/r oder Arbeiter/in, worked until 2022, Berlin).

**Negatives:**

- **Fast growth after the DNV round, products oversold, departments dissolved.** "Mit dem Investor im Rücken zu schnell gewachsen Produkte sind nicht fertig es wird sehr visionär verkauft Mittlerweile 2 Abteilungen aufgelöst" (Glassdoor, Jun 2026, former Account Executive, Berlin, less than 1 year). Overlaps with the **layoffs / restructuring** red flag.
- **Probation-period dismissals tied to numbers, pressure, rushed releases.** "Wenn es mit den Zahlen und etwaigen Inverstoren nicht läuft wie gewünscht werden Menschen in Probezeit (trotz guter Leistungen) entlassen. Viel Druck auf allen Ebenen. Alle sind überarbeitet. Produkte werden überhastet released." (Glassdoor, Nov 2025, former Sales manager, less than 1 year). Overlaps with **silent firings** and **WLB**.
- **CEO-centric decisions.** "Alles wird dem Ego und der Vision es CEOs untergeordnet. Sein Wille entscheidet" (same review). "Einen Gründer, der arbeitet und nicht nur auf Bühnen und Podcasts gut ist" and "Stabile Führung" as improvement wishes (Kununu, Sep 2025, Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Berlin, rated 3.3).
- **Communication gaps.** "Lack of communication, unclear, a mess" (Glassdoor, Jan 2026, former Frontend developer, Berlin). "Teilweise unzureichende Kommunikation in andere Teams" (Glassdoor, Nov 2021, current Partner manager, Berlin). Overlaps with **communication breakdown**.
- **Turnover and workload in some departments.** "Teilweise hohe Mitarbeiterfluktuation in manchen Abteilungen" and "Die Arbeitsbelastung kann jedoch auch hoch sein" (Kununu, Aug 2024, Ex-Angestellte/r oder Arbeiter/in, until 2022, Berlin).
- **Leadership quality in sales and operations.** "kein Miteinander & schlechte Führungsriege" (Kununu, Jan 2023, Ex-Angestellte/r oder Arbeiter/in, Vertrieb / Verkauf, Berlin, rated 1.3). "Director of Operations ist unprofessionell" (Glassdoor, Apr 2022, former Sales manager, Berlin).
- **Thin benefits.** "I wish I had better benefits like gym membership" (Kununu, Jun 2025, Forschung / Entwicklung, Berlin). Low business outlook on Glassdoor (44% global, 26% Berlin).

The negative reviews cluster in sales and customer-facing roles and in 2025-2026, around the DNV round and the AI pivot. The two engineering-department reviews on Kununu (2024-2025) and the Oct 2026 AI engineer review are positive; the one negative engineering review (frontend, Jan 2026) cites communication.

### Toxic Leadership Assessment

| Pattern | Assessment & Quotes |
|---|---|
| Toxic Leadership | Founder-centric decision-making reported by sales staff: "Alles wird dem Ego und der Vision es CEOs untergeordnet" (Glassdoor, Nov 2025, former Sales manager). "Stabile Führung" and "Führungskräfte, die was von ihrem Job verstehen" requested (Kununu, Sep 2025, Vertrieb / Verkauf). No engineering reviewer reports it. |
| 24/7 Work Expectation | Not reported. Postings and reviews stress flexible hours. |
| Internal Surveillance | No signals found. |
| Fear-driven Management | Mixed. "keine Angstkultur" (Glassdoor, Nov 2021, Partner manager) vs. "Viel Druck auf allen Ebenen" (Glassdoor, Nov 2025, Sales manager). |
| Communication Breakdown | Recurring at moderate level: "Lack of communication, unclear, a mess" (Glassdoor, Jan 2026, former Frontend developer, Berlin); "unzureichende Kommunikation in andere Teams" (Glassdoor, Nov 2021). Counter-signal: monthly all-hands and anonymous surveys (Kununu, Aug 2024). |
| Unpaid Overtime | Not reported explicitly. "Alle sind überarbeitet" (Glassdoor, Nov 2025, Sales manager) and "Arbeitsbelastung kann... hoch sein" (Kununu, Aug 2024). |
| Silent Firings | One report of probation-period dismissals "trotz guter Leistungen" when numbers or investors disappoint (Glassdoor, Nov 2025, Sales manager), and "2 Abteilungen aufgelöst" (Glassdoor, Jun 2026, Account Executive). No works council (Section 8). |
| Work-Life Balance issues | Not systemic. Glassdoor WLB 3.7 global / 4.5 Germany; Kununu reviewers praise WLB; the overwork complaints come from sales. |

**Risk level: MODERATE.** No sign of (a) systemic toxicity across the company. The pattern is (c) localized dysfunction in sales and go-to-market: founder-driven pressure, probation dismissals and dissolved departments as the company re-tooled for AI after the 2026 round. Engineering reviews are positive but few (three in total). The absence of a works council removes the formal check against quiet probation-period exits.

---

## Section 5: Compensation

### Salary Data

| Source | Title | Base (€) | Stock/yr (€) | Bonus (€) | Total Comp (€) | Data Points |
|---|---|---|---|---|---|---|
| Glassdoor (Germany) | Software Engineer | ~€59-63K | n/a | n/a | ~€59-63K | 2 |
| Glassdoor (Germany) | Software Developer | ~€50K | n/a | n/a | ~€50K | 2 |
| Glassdoor (Germany) | Software Engineer, Backend | ~€51-55K | n/a | n/a | ~€51-55K | 1 |
| Glassdoor (Germany) | BI Analyst | ~€58-63K | n/a | n/a | ~€58-63K | 2 |
| Kununu (Berlin) | Software roles | none | | | | 0 |
| levels.fyi | Recare | no company page (404) | | | | 0 |
| Job postings | All engineering roles | no salary range disclosed | | | | - |

The Glassdoor engineering entries are not levelled and probably reflect mid-level or older hires. No senior or staff data point exists.

**Munich reference (levels.fyi, Dec 2026):**

| Level | 25th | Median | 75th | 90th |
|---|---|---|---|---|
| Senior Software Engineer, Munich (300+ salaries) | €81.8K | €97.3K | €120K | €163K |
| Software Engineer all levels, Munich (600+ salaries) | €68.4K | €84.4K | €106K | €138K |

### Equity / Stock

Not disclosed. No posting mentions equity, VSOP or options, and no review mentions them. German startups at this stage typically use virtual shares (VSOP) that pay out only at an exit; with DNV as the largest, strategic shareholder, a trade sale to DNV is a plausible exit path. Liquidity risk is high. Listed benefits are modest: Edenred card / €50 a month vouchers or Urban Sports Club (Germany), birthday off, learning budget, equipment budget, variable pay for sales.

### Verdict

Recare's known engineering data points (€50-63K) sit below the Munich all-levels 25th-to-median range, and the company hires remote engineers across Southern and Eastern Europe, which usually means pan-European bands rather than Munich bands. A senior AI/ML hire (8+ years required) may be paid more, but no data shows it. Glassdoor Comp & Benefits is 3.3 globally; Kununu reviewers in sales call salaries fair.

**BELOW** (UNVERIFIED for senior and staff levels; ask for the band in the first call)

---

## Section 6: AI/ML & Tech Stack

### AI Strategy

The AI investment is real and is the stated use of the 2026 round. Named products:

- **AI agent / Recare Docs, Gen, Extract, Voice, Admissions** (EU trademarks filed 2025): drafts medical letters and handover protocols, extracts structured data from PDFs, scans and free text, voice documentation.
- **Recare Coding** and **Recare MD Management** (launched Sep 2026 with Artemed, Alexianer, EVK Mettmann): coding proposals after discharge and drafted appeals against insurer audits, trained and validated on anonymised hospital cases. Market timing: insurer audit quotas rise from 15% to 40% in 2027.
- **adexto acquisition** (Oct 2026): domain experts whose know-how is meant to be "durch KI-Agenten skalierbar" (turned into agent services).
- **Desktop automation / RPA:** an in-house engine (TypeScript, Electron, Node, native Windows bindings, OCR over Citrix) that types data into hospital information systems.

Engineering practice shown in postings: agentic systems with routing, tool calls, context management and grounding; evaluation with golden datasets, LLM-as-a-judge and an eval harness of expert-reviewed cases as a CI gate; GenAI observability (Langfuse, OTel, Datadog); SageMaker and Bedrock inference on the AWS European Sovereign Cloud; human-in-the-loop by design, EU-only inference, no patient data in logs. A potential Class IIa medical device (MDR) certification is mentioned. This is applied, production LLM engineering, not marketing, and not model research (fine-tuning is mentioned only as a judgement call).

### Tech Stack

Derived from the 7 current engineering postings on careers.recaresolutions.com (Senior AI/ML Engineer, Senior Backend Engineer (Go), Senior Data Engineer, Senior Forward Deployed Platform Engineer, Lead Security Engineer, Software Engineer Desktop Automation / RPA, Tech Lead Medical Coding Agents), plus the GitHub organisation `recare` (27 repositories, incl. a fork of `golang-fhir-models` and `redux-data-fetching`).

| Category | Technologies |
|---|---|
| **Primary language(s)** | Go (entire core backend), Python (AI/ML, inference, data, FastAPI), TypeScript (React frontend, Node.js, Electron RPA engine) |
| **AI/ML** | LLM agents and RAG, AWS Bedrock, SageMaker (custom inference containers, Hugging Face / OSS models), ClearML, Langfuse, LLM-as-a-judge evals, OCR, speech-to-text; nice-to-have vLLM / Nvidia Triton, MLflow |
| **Cloud** | AWS, European Sovereign Cloud partition (CloudFormation, IAM, ECR, S3, SQS, DynamoDB, RDS, KMS) |
| **Infrastructure** | Kubernetes (EKS, kustomize, HPA, KEDA, GPU nodes), Docker, GitHub Enterprise Cloud with Actions, CircleCI, SonarCloud, Datadog, OpenTelemetry, CloudWatch, on-premise gateway for hospital integrations |
| **Data** | Postgres (GORM), Snowflake (EU), dbt, Airflow or Dagster (being introduced), Looker, QuickSight, HubSpot, Chargebee |
| **Other** | FHIR, HL7, DICOM (nice to have), Windows UI Automation, Java Access Bridge, SAP GUI Scripting, Citrix image automation, ISO 27001, C5 Type II |

**Summary:** Polyglot, with a Go-centric core backend (a single structured Go codebase on Postgres, not microservices), a Python layer for AI agents, inference and data (FastAPI, Bedrock, SageMaker, Snowflake/dbt), and TypeScript for the frontend and the RPA engine. Runs on AWS European Sovereign Cloud with EKS and Datadog. Applied, production LLM engineering in a regulated healthcare domain.

---

## Section 7: Language

All engineering postings and the careers site are in English. Requirements: "Clear communication in English", "Fluent English, written and spoken". German is listed as **nice to have** in every engineering posting, with explicit reasons: "our customers are German-speaking", "the catalogues, the coding rules and much of the work with our experts are in German" (Medical Coding), "comfortable working with German-language software" (RPA). The team hires from seven to eight European countries; LinkedIn shows a large non-German contingent. The company and German-market roles (sales, customer success, HR) post in German.

Practical impact: English is the engineering working language, but the domain (hospital documents, ICD/OPS codes, MD audit letters) is German, so reading German medical content is an advantage in AI and coding roles.

**Verdict:** PASS

---

## Section 8: Stability

### Financial Position

| Year | Net result (HGB Jahresfehlbetrag) | Total assets |
|---|---|---|
| 2020 | €-1.37M | €1.12M |
| 2021 | €-2.66M | €4.58M |
| 2022 | €-3.01M | €8.09M |
| 2023 | €-3.09M | €10.6M |
| 2024 | €-3.52M | €14.4M |
| 2025 | €-2.79M | €17.4M |

Source: NorthData chart data from filed annual accounts (FY2025 published 15 Sep 2026). Revenue and employee counts are censored (abbreviated small-company filing). Losses are modest and stable relative to headcount, which implies meaningful recurring revenue (rough estimate €8-12M in 2025, see model below). The 2025 loss narrowed. Total assets grew by about €3-4M a year despite the losses, consistent with regular capital and debt inflows. Not profitable; trend slightly improving before the 2026 AI expansion.

### Financial Runway

**Online sources:** NorthData shows the loss history and total assets, but the balance sheet detail (cash line) is premium-only. The Bundesanzeiger no longer holds filings for small companies (deposit in the Unternehmensregister, behind a request). No press article states runway or burn. The DNV press release gives use of funds: rollout of the AI agent and international expansion.

**Cash assumption:** No cash figure is published. Total assets at 31 Dec 2025 were €17.4M (cash share unknown). The round of up to €37M (incl. a €7M option, part of it CIBC venture debt) closed in Jan 2026. Assumed cash at hand in early 2026: **~€30M** (round net of option and fees plus a share of year-end assets), reduced by the undisclosed adexto purchase in Oct 2026. Observed date: model as of Dec 2026.

**Bottom-up burn (2026 run-rate, estimated):**

| Cost line | Annual estimate |
|---|---|
| Staff (~150 employees incl. adexto × ~€85K fully loaded, blended Berlin and Southern/Eastern Europe) | ~€12.8M |
| Cloud, LLM inference, SaaS tooling (AWS, Bedrock, SageMaker, Datadog, Snowflake) | ~€1.5M |
| Sales and marketing (AI Summit with ~1,200 attendees, events, campaigns) | ~€1.5M |
| G&A, legal, ISO 27001 / C5 audits, possible MDR certification | ~€1.0M |
| International expansion | ~€1.0M |
| **Total gross burn** | **~€17.8M/year** |

| Revenue source | Est. annual inflow |
|---|---|
| SaaS subscriptions (hospitals and care providers): 2025 cost base ~€12M minus €2.8M loss suggests ~€9-10M in 2025; ~25% growth | ~€11.5M/year |
| adexto services (17 experts) | ~€1.5M/year |
| **Total revenue offset** | **~€13M/year** |

| Scenario | Net burn | Cash at hand | Runway | Next round needed by |
|---|---|---|---|---|
| Optimistic (AI products sell, revenue ~€15M) | ~€3M/year | ~€30M | ~10 years (de facto self-funding) | not required |
| Base case | ~€5M/year | ~€30M | ~6 years | ~2031-2032 |
| Stress (hiring continues, AI revenue slips, venture debt repaid) | ~€10M/year | ~€25M | ~2.5 years | ~2028-2029 |

Cash figure is an estimate (no published cash line); all scenarios are UNVERIFIED. Even the stress case leaves runway into 2028. A strategic owner (DNV) increases the chance of follow-on funding or an acquisition.

### Layoffs

| Date | Event | Scale | Notes |
|---|---|---|---|
| ~2025-2026 | "Mittlerweile 2 Abteilungen aufgelöst" (Glassdoor, Jun 2026, former Account Executive, Berlin) | UNKNOWN | Two departments dissolved; which ones and how many people is not stated. No press coverage. |
| ~2025 | Probation-period dismissals "trotz guter Leistungen" when numbers or investors disappointed (Glassdoor, Nov 2025, former Sales manager) | UNKNOWN | Individual exits in sales; no announced programme. |

No announced layoffs in press, TrueUp-style trackers or web search. Headcount grew overall (Revelio: +87 year over year to Mar 2026; 13 open roles in Dec 2026, 7 of them engineering).

### Works Council & Collective Agreement

| Item | Finding | Evidence |
|---|---|---|
| Works council (Betriebsrat) | NO (none found) | No mention in Kununu or Glassdoor reviews; LinkedIn people search "Recare Betriebsrat" returns no results; web search returns nothing. |
| Collective agreement | NONE | No "Tarif" or "AT-Vertrag" in postings; pay set individually, variable pay for sales. |
| European works council (multinationals) | N/A | Single-country company with staff spread across Europe. |
| Conflict signals | None found | No union-busting or council-election disputes reported. |

Neither a works council nor a collective agreement exists. That is common for a startup of this size, but here it combines with a review reporting probation-period dismissals tied to investor numbers and two dissolved departments, and with a fully remote, multi-country workforce that makes a council election harder.

**Verdict:** CAUTION

---

## Section 9: Regulated Industry

- **Health data:** GDPR Art. 9 special-category data, patient secrecy, ISO 27001 and BSI C5 Type II already in place; EU-only inference and "no patient data in logs" are hard constraints. Pseudonymisation and deletion propagation are explicit data-engineering requirements.
- **Medical device:** The Lead Security Engineer posting mentions "the security case for a potential upcoming Class IIa medical device (MDR)". The AI/ML posting lists "AI products certified as medical devices" as a plus. If an AI product is certified, affected teams work under IEC 62304, ISO 14971 and MDR design controls.
- **EU AI Act and Cyber Resilience Act:** named in postings as upcoming.
- **Billing domain:** coding and MD-management agents touch German hospital reimbursement law (DRG, MD audits); outputs must be audit-proof ("append-only decision log").

Practical impact: documentation and security reviews, customer security questionnaires, human-in-the-loop design, and possibly formal design controls for one product line. The core SaaS and most AI tools are positioned as administrative support with human release, not as medical devices.

**Verdict:** CAUTION

---

## Section 10: On-Call

- No engineering posting for the target roles (AI/ML, Backend, Data) mentions on-call, Rufbereitschaft or 24/7 duty.
- The Lead Security Engineer posting says: "We're too small for a SOC, so you design on-call that fits a company our size. Product incidents and platform bugs have their own owners in engineering." This implies an incident ownership structure in engineering, possibly an on-call rotation.
- The Forward Deployed Platform Engineer role keeps AI inference "reliable and performant for hospitals and aftercare providers who depend on it daily" and asks for RCA and staying "cool headed" under stress. The Data Engineer owns pipelines with alerting and SLAs. The Backend posting says "developers are owners of the code they write until it gets to production".
- The product serves hospitals during working hours mainly (discharge planning, documentation); the RPA engine runs inside hospital desktops.

**Verdict:** CAUTION (team-dependent). Platform and data roles likely carry incident duty; AI/ML and backend roles are unverified. Ask directly in the interview.

---

## Section 11: Interview Process

| Metric | Value |
|---|---|
| Difficulty | 2.75 / 5 (Glassdoor) |
| Positive experience | 70% (25% negative) |
| Average duration | ~20 days (fastest: 1 day, Senior Frontend Developer; slowest: 42 days, Junior Customer Success Manager) |
| Rounds | ~3-4 |

Based on 20 Glassdoor interview reports (individual texts did not render). Stages reported: phone interview 30%, one-on-one interview 21%, skills test 17%, group interview 13%, presentation 11%, background check 2%. 72% applied online, 17% via a recruiter. Junior DevOps Engineer and Team Lead interviews were rated very hard; HR Operations Manager and Senior Frontend Developer very easy.

The careers page describes the standard process: (1) application with CV and cover letter, (2) short recruiter phone call, (3) 30-40 minute Google Meet with the hiring manager, (4) 30-minute call with 1-2 team members, (5) offer. Engineering candidates should expect an additional technical step (skills test or case presentation). The process is experience- and conversation-focused, not LeetCode-heavy; the AI/ML posting signals the discussion will centre on production LLM systems "real users depended on" and how they were evaluated.

---

## Section 12: Summary Assessment

| Criterion | Summary |
|---|---|
| Software-centric | **PASS**: B2B SaaS plus AI agents; adexto adds a small service arm |
| Not consulting | **PASS**: internal product engineering |
| Profitable | **FAIL**: losses of €2.7-3.5M a year 2021-2025; VC and venture-debt funded |
| Employee count | ~120-210 (+17 adexto) |
| English-speaking | **PASS**: English engineering language; German nice to have, German domain content |
| Local entity + engineering contracts | **PASS**: Recare Deutschland GmbH, HRB 169691 B, software development purpose, direct hiring |
| Location / work model | **PASS**: fully remote from Germany incl. Munich; HQ Alexanderufer 3-7, Berlin-Mitte, 260 m from Hauptbahnhof |
| Glassdoor | 3.5 (9 reviews), 58% recommend, 44% positive outlook; Germany 3.6 (5); Munich and SWE 0 reviews |
| Kununu | 4.6 (34 employee reviews), 100% recommend (last 2 years), no Top Company badge |
| Salary | **BELOW** (UNVERIFIED for senior): Glassdoor engineers €50-63K vs. Munich senior median €97K |
| AI/ML content | **PASS**: production LLM agents, evals, Bedrock/SageMaker, coding and MD-management agents |
| Computer-language/Tech-stack | Polyglot: Go core backend, Python for AI/data, TypeScript frontend and RPA; AWS European Sovereign Cloud |
| No on-call | **CAUTION**: not in AI/ML or backend postings; incident ownership in engineering implied |
| WLB / Stability | **CAUTION**: WLB praised; loss-making but long runway after the 2026 round; dissolved departments reported |
| Works council / collective agreement | **CAUTION**: neither found |
| Regulated industry | **CAUTION**: health data, ISO 27001 / C5, potential Class IIa MDR device |
| Review themes | Engineering reviews positive; sales reviews report CEO-centric pressure and probation dismissals |
| Acquisition / ownership risk | DNV as largest strategic shareholder; trade sale to DNV plausible |

---

## Section 13: Verdict

**Recommendation: Monitor.** Recare fails one hard criterion (profitability), but otherwise is one of the closer matches among healthtech startups: real production AI work, a fully remote setup that includes Munich, and a strong Kununu profile.

**Strengths:**

- Production LLM engineering with real users: agents, evaluation harnesses as CI gates, observability, EU-sovereign AWS inference, human-in-the-loop design. The Senior AI/ML Engineer role is Python-first (FastAPI) and senior IC with technical-direction scope.
- Market position: platform used by about two-thirds of German hospitals, which gives the AI products distribution and real data partners (Artemed, Alexianer, EVK Mettmann).
- Fully remote from Germany with flexible hours; Kununu 4.6 with 100% recommendation over the last two years.
- Moderate, stable losses (~€3M a year) against a ~€30M round give a long runway; DNV is a strategic, healthcare-focused owner.
- English working language, direct employment through the German GmbH.

**Hard blockers:**

1. **Profitability (FAIL):** Recare Deutschland GmbH posted net losses of €-2.66M (2021), €-3.01M (2022), €-3.09M (2023), €-3.52M (2024) and €-2.79M (2025). It depends on investor capital (up to €37M in Jan 2026, partly venture debt) and plans to spend it on AI rollout and international expansion, so profitability is not expected soon.

**Secondary concerns:**

- **Compensation:** the only engineering data points (€50-63K) are far below the Munich senior median (€97K) and 75th percentile (€120K); pan-European remote hiring suggests below-Munich bands. Equity is undisclosed and illiquid.
- **Leadership and restructuring signals:** CEO-centric decision-making, probation-period dismissals "trotz guter Leistungen", and "2 Abteilungen aufgelöst" in 2025-2026 reviews, with no works council. These come from sales, but they show how the company handles missed targets.
- **Glassdoor:** 3.5 with 44% positive business outlook (26% in Berlin), on very few reviews.
- **On-call:** incident ownership sits with engineering; platform and data roles likely carry it.
- **Regulation:** possible Class IIa MDR certification would bring formal design controls to at least one product line.
- **Polyglot stack:** the core product is Go; Python is concentrated in the AI, inference and data layers.

**Recommendation:** Do not apply now under the profitability criterion. Monitor for (a) a profitability milestone or an acquisition by DNV, and (b) senior Python AI/ML openings. If the profitability criterion is relaxed, the Senior AI/ML Engineer (Python, agents, evals) role is the strongest fit. Verify early in the process:

- the salary band for senior and staff IC levels (and whether Munich-based hires get German or pan-European bands)
- VSOP terms
- whether AI/ML engineers join an incident or on-call rotation
- which teams the medical-device (MDR) scope would cover
- which two departments were dissolved in 2025-2026 and whether engineering was affected

---

## Sources

- [Kununu: Recare Deutschland GmbH overview](https://www.kununu.com/de/recare-deutschland)
- [Kununu: Recare Deutschland reviews](https://www.kununu.com/de/recare-deutschland/kommentare)
- [Kununu: Recare Deutschland salaries](https://www.kununu.com/de/recare-deutschland/gehalt)
- [Glassdoor: Recare reviews (global)](https://www.glassdoor.de/Bewertungen/Recare-Bewertungen-E2145485.htm)
- [Glassdoor: Recare reviews, Germany](https://www.glassdoor.de/Bewertungen/Recare-Deutschland-Bewertungen-EI_IE2145485.0,6_IL.7,18_IN96.htm)
- [Glassdoor: Recare reviews, Berlin](https://www.glassdoor.de/Bewertungen/Recare-Berlin-Bewertungen-EI_IE2145485.0,6_IL.7,13_IC2622109.htm)
- [Glassdoor: Recare reviews, Munich](https://www.glassdoor.de/Bewertungen/Recare-M%C3%BCnchen-Bewertungen-EI_IE2145485.0,6_IL.7,14_IC4990924.htm)
- [Glassdoor: Recare reviews, Software Engineer](https://www.glassdoor.de/Bewertungen/Recare-Software-Engineer-Bewertungen-EI_IE2145485.0,6_KO7,24.htm)
- [Glassdoor: AI engineer review, Oct 2026](https://www.glassdoor.de/Bewertungen/Bewertungen-Recare-E2145485-RVW105960782.htm)
- [Glassdoor: Account executive review, Jun 2026](https://www.glassdoor.de/Bewertungen/Bewertungen-Recare-E2145485-RVW104529092.htm)
- [Glassdoor: Sales manager review, Nov 2025](https://www.glassdoor.de/Bewertungen/Bewertungen-Recare-E2145485-RVW101058924.htm)
- [Glassdoor: Frontend developer review, Jan 2026](https://www.glassdoor.de/Bewertungen/Bewertungen-Recare-E2145485-RVW102229202.htm)
- [Glassdoor: Recare interviews](https://www.glassdoor.de/Vorstellungsgespr%C3%A4ch/Recare-Fragen-im-Vorstellungsgespr%C3%A4ch-E2145485.htm)
- [Glassdoor: Recare compensation and benefits](https://www.glassdoor.de/Verguetung-und-Zusatzleistungen/Recare-E2145485)
- [Glassdoor: Recare salaries](https://www.glassdoor.de/Gehalt/Recare-Geh%C3%A4lter-E2145485.htm)
- [NorthData: Recare Deutschland GmbH](https://www.northdata.com/Recare%20Deutschland%20GmbH,%20Berlin/Amtsgericht%20Charlottenburg%20(Berlin)%20HRB%20169691%20B)
- [NorthData: Recare PPM Holding GmbH](https://www.northdata.com/Recare%20PPM%20Holding%20GmbH,%20Berlin/Amtsgericht%20Charlottenburg%20(Berlin)%20HRB%20212946%20B)
- [NorthData: FY2025 annual report entry (premium)](https://www.northdata.com/?id=6487794220400640)
- [Handelsregister: HRB 169691 B](https://www.handelsregister.de/rp_web/search.do?registergericht=F1103&registerArt=HRB&registerNummer=169691B)
- [Bundesanzeiger search](https://www.bundesanzeiger.de/pub/de/suche)
- [Recare Impressum](https://recareai.com/impressum)
- [Recare careers portal](https://careers.recaresolutions.com)
- [Posting: Senior AI/ML Engineer](https://careers.recaresolutions.com/o/senior-aiml-engineer-mwd)
- [Posting: Senior Backend Engineer (Go)](https://careers.recaresolutions.com/o/senior-backend-engineer-go-mwd)
- [Posting: Senior Data Engineer](https://careers.recaresolutions.com/o/senior-data-engineer-mfd)
- [Posting: Senior Forward Deployed Platform Engineer](https://careers.recaresolutions.com/o/senior-forward-deployed-platform-engineer-mwd)
- [Posting: Lead Security Engineer](https://careers.recaresolutions.com/o/lead-security-engineer-mwd)
- [Posting: Software Engineer, Desktop Automation / RPA](https://careers.recaresolutions.com/o/software-engineer-desktop-automation-rpa-mwd)
- [Posting: Tech Lead (Medical Coding Agents)](https://careers.recaresolutions.com/o/tech-lead-medical-coding-agents-mwd)
- [Recare press page](https://recareai.com/en/press)
- [Recare: €37M financing press release](https://recareai.com/en/pressemitteilung/recare-sichert-sich-37-mio-euro)
- [Recare: acquisition of adexto (Oct 2026)](https://recareai.com/en/pressemitteilung/recare-ubernimmt-adexto-und-starkt-kliniken-bei-der-erlossicherung)
- [Recare: launch of Recare Coding and MD Management (Sep 2026)](https://recareai.com/en/pressemitteilung/recare-bringt-gemeinsam-mit-krankenhausern-ki-gestutzte-kodierung-und-md-management-an-den-start)
- [Recare: AI Summit follow-up (Apr 2026)](https://recareai.com/en/pressemitteilung/nachbericht-recare-ai-summit)
- [DNV: DNV becomes the largest shareholder in Recare](https://www.dnv.com/news/2026/dh_recare-closes-eur-37-million-investment-led-by-dnv-to-scale-ai-platform-for-hospitals-and-care-facilities/)
- [EU-Startups: Recare closes €37M round](https://www.eu-startups.com/2026/01/german-healthtech-startup-recare-closes-e37-million-funding-round-to-scale-ai-platform-and-expand-internationally/)
- [heise: Recare develops AI agents for clinic administration](https://www.heise.de/en/news/Digital-Health-Recare-develops-AI-agents-for-clinic-administration-11161255.html)
- [FinTech Global: Recare secures up to €37m](https://fintech.global/2026/01/30/healthtech-recare-secures-up-to-e37m-to-scale-ai-care-platform/)
- [Startbase: Recare sichert sich 37 Millionen Euro](https://www.startbase.com/news/recare-sichert-sich-37-millionen-euro/)
- [Trending Topics: Recare sammelt 37 Mio. Euro ein](https://www.trendingtopics.eu/recare-deutsches-healthtech-startup-sammelt-37-mio-euro-ein/)
- [Pulse 2.0: DNV becomes largest shareholder in Recare](https://pulse2.com/dnv-becomes-largest-shareholder-in-recare-after-up-to-e37-million-growth-round/)
- [IT Brief: Recare raises €37m](https://itbrief.co.uk/story/recare-raises-eur-37m-to-expand-hospital-ai-agent)
- [Silicon Canals: Recare secures €3.2M](https://siliconcanals.com/recare-secures-3-2m/)
- [Startbase: Recare sichert sich 3,2 Millionen Euro](https://www.startbase.com/news/recare-sichert-sich-32-millionen-euro)
- [CB Insights: Recare financials](https://www.cbinsights.com/company/recare/financials)
- [Dealroom: Recare](https://dealroom.co/companies/recare-solutions/)
- [AI Market Watch: Recare](https://www.ai-market-watch.com/company/recare)
- [Revelio Labs: Recare Deutschland employees](https://www.reveliolabs.com/companies/recare-deutschland/employees)
- [Welcome to the Jungle: Recare](https://app.welcometothejungle.com/companies/Recare)
- [ai.berlin: Recare AI Summit 2026](https://ai.berlin/events/event/recare-ai-summit-2026-rebooting-the-health-system)
- [LinkedIn: Recare company page](https://www.linkedin.com/company/recare/about/)
- [LinkedIn: Recare people](https://www.linkedin.com/company/recare/people/)
- [GitHub: recare organisation](https://github.com/recare)
- [levels.fyi: Recare (no company page)](https://www.levels.fyi/companies/recare/salaries)
- [levels.fyi: Senior Software Engineer, Munich](https://www.levels.fyi/t/software-engineer/levels/senior/locations/munich-deu)
- [levels.fyi: Software Engineer, Munich](https://www.levels.fyi/t/software-engineer/locations/munich-deu)
- [Teamblind: Recare (not found)](https://www.teamblind.com/company/Recare)
- [Great Place to Work Germany: search](https://www.greatplacetowork.de/?s=recare)
- [Nominatim: Alexanderufer 3, 10117 Berlin](https://nominatim.openstreetmap.org/search?q=Alexanderufer+3,+10117+Berlin&format=json&addressdetails=1)
- [Overpass API](https://overpass-api.de/api/interpreter)
