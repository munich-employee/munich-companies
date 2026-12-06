# adjoe - Full Research Report

_Researched: 2026-12-05_

> **Disqualifiers** (the full report follows for completeness):
> 1. **No Munich presence and no remote option.** adjoe GmbH has one German engineering site: An der Alster 42, Hamburg. Every engineering posting is located in Hamburg (data science research roles in Berlin) and offers "relocation support to Hamburg, Germany". The work model is office-first: a 3:2 hybrid at best, and 2026 engineering reviews on Glassdoor describe it as "Onsite only, no remote policy". A Munich-based hire is not possible without relocating.
> 2. **Go-centric engineering.** Backend postings describe a "+99% Go microservice architecture". Python appears only in the data science / ML research track.
> 3. **Compensation below the Munich bracket.** Glassdoor Senior Software Engineer (10 salaries, all Hamburg): average base €75K plus ~€10.5K variable, against a levels.fyi Munich senior median of ~€103K total compensation.

---

## Section 1: Company Fundamentals

| Criterion | Status |
|---|---|
| Founded | adjoe GmbH registered 22 Mar 2018 (8 years); parent applike group founded 2015 with Gruner + Jahr (11 years) |
| Employees | 260+ across 31 nationalities (adjoe careers page, Dec 2026); ~284 (Revelio Labs, Jun 2026); Kununu bracket 100-250; GPTW survey listed 83 in Germany (2024 certification cycle) |
| Revenue (FY2025) | Not disclosed for adjoe alone. applike group: "more than €100 million" in 2021 ("low three-digit million range"); organic growth ~180% in 2024, "strong organic growth" in 2025 (+29% in H1 2025), +54% organic in H1 2026 (all per Bertelsmann). The Bertelsmann Next unit, mostly AppLike plus HR tech, pharma tech and India, reported €451M revenue in H1 2026. |
| Profitability | applike group "highly profitable for several years" (Bertelsmann, Apr 2022); Bertelsmann CFO: "Our 'Next' businesses grew profitably in 2024" and "achieved profitable growth in 2025". adjoe's result flows to AppLike Group GmbH under a profit-transfer agreement (Gewinnabführungsvertrag), so it publishes no standalone P&L. **PASS** |
| Ownership | Corporate subsidiary: adjoe GmbH → AppLike Group GmbH → RM Hamburg Holding GmbH → Bertelsmann SE & Co. KGaA (Bertelsmann Investments / Bertelsmann Next). The founders hold minority stakes in the holding. |
| Software-centric | Own ad-tech platform (Playtime / Playtime Arcade rewarded ads, adjoe Ads programmatic, SDKs, bidding/ML) - **PASS** |

**Key People**
- Jonas Thiemann: co-founder, CEO (Glassdoor CEO rating holder), managing director of adjoe GmbH. LinkedIn profile URL not verified.
- Carlo Kolja Szelinsky: co-founder, managing director of adjoe GmbH and AppLike Group GmbH. LinkedIn profile URL not verified.
- Eric Jangor: managing director since Mar 2026 (replaced Thorsten Wiesner, MD Apr 2025 to Mar 2026).
- Engineering leadership named on the careers page: "Omoloro, VP of Technology, Engineering" and "Farhad, VP of Technology, Cloud Engineering". A CTO appears in interview reports (final round).
- Company page: [linkedin.com/company/adjoe](https://linkedin.com/company/adjoe)

**Funding History** (applike group level; adjoe has never raised externally)

| Date | Event | Amount | Valuation |
|---|---|---|---|
| 2015 | applike founded by Thiemann and Szelinsky with Gruner + Jahr (Bertelsmann) | G+J funded, undisclosed | n/a |
| 2018-2020 | adjoe GmbH spun up under G+J, then (Mar 2020) moved under W.S.D. Apps GmbH, later renamed AppLike Group GmbH | intra-group | n/a |
| Apr 2022 | Strategic expansion financing from shareholder Bertelsmann Investments | €100M | €500M (applike group, set by Bertelsmann) |
| 2025 | "Unicorn status" claim surfaced via a Business Wire release reproduced on Simplify Jobs | n/a | **UNVERIFIED**: not confirmed in any Bertelsmann publication |

**Business Model:** adjoe runs a two-sided ad marketplace. Publishers (consumer apps, fintech, loyalty, QSR, gaming) embed the Playtime / Arcade SDK for free. Users play advertised mobile games inside the host app and earn in-app rewards. Advertisers (mostly mobile game studios) pay per install or per engagement milestone, and adjoe shares the revenue with the publisher. A second product, adjoe Ads, covers programmatic in-app advertising, and a data science research team builds the bidding and auction mechanics. The company claims reach of 770-880M users and "13% of the world's smartphones".

**Consulting-Adjacency Assessment:** Not consulting. Engineers build one multi-tenant product (SDKs, Go ad-serving backend, ML ranking). Client-facing Solution Architect and Technical Account Manager roles exist, but they form a separate Client Solutions track. **PASS.**

---

## Section 2: Local Commercial Entity in Germany

| Entity | Registration | Address | Purpose |
|---|---|---|---|
| **adjoe GmbH** | HRB 150840, Amtsgericht Hamburg (LEI 529900Y3ZC9NB0EJYP23; VAT DE317044355) | An der Alster 42, 20099 Hamburg | "Entwicklung und Vermarktung von Technologien für Drittanbieter von mobilen Apps zur Optimierung der Verbreitung derartiger mobilen Apps, der Erhöhung der Kundenbindung oder der Generierung von zusätzlichen Erlösen für diese Drittanbieter" |
| AppLike Group GmbH (parent, formerly W.S.D. Apps GmbH) | HRB 160393, Amtsgericht Hamburg | An der Alster 42, 20099 Hamburg | Building companies, platforms and business models in mobile apps, digital marketing and digital publishing, plus shared service functions for subsidiaries |

**Verification:** The registered purpose of adjoe GmbH explicitly starts with *development* ("Entwicklung") of app technologies, so it is not a sales shell. The Impressum names adjoe GmbH as the website operator, with managing directors Jonas Thiemann, Carlo Szelinsky and Eric Jangor. Engineering postings are employer-branded adjoe GmbH, list Hamburg as the location and offer Blue Card relocation, which is consistent with direct German employment contracts (no PEO/EOR). Control and profit-transfer agreements: adjoe → AppLike Group GmbH (since Mar 2022), and AppLike Group → RM Hamburg Holding GmbH (Dec 2024), with Bertelsmann SE & Co. KGaA as shareholder of record (NorthData).

**Verdict:** **PASS** for the entity. The entity is in Hamburg, though, not in the city of interest (see Section 3).

---

## Section 3: Office Location

- **Office address:** An der Alster 42, 20099 Hamburg, district St. Georg (Bezirk Hamburg-Mitte), on the eastern shore of the Außenalster. The Impressum confirms it, as does the Kununu employer profile ("great new office (An der Alster)"). Nominatim resolves it to 53.5590, 10.0094 (St. Georg, Hamburg-Mitte, 20099).
- **Other offices:** Boston, Singapore, Tokyo, Seoul, Beijing and São Paulo (careers page: "offices in Hamburg, Boston, Singapore, Tokyo, and more"). Berlin appears as the location of two Data Science Research postings, but those postings still advertise "relocation support to Hamburg". **No Munich office.** Built In lists 2 offices in total.
- **Nearest public transport** (OSM Overpass, straight-line distance from the office):
  - Bus stop **Gurlittstraße**: ~210 m
  - Bus stop **AK St. Georg**: ~350 m
  - **Hauptbahnhof Nord** (U2, U4): ~580 m
  - **Hamburg Hauptbahnhof** (S-Bahn, U-Bahn, regional RE/RB, long-distance ICE including ICE 18/28 to München): ~670 m
  - **Lohmühlenstraße** (U1): ~680 m
  - Routes through stops within 700 m include MetroBus 6, 12, 16, 17 and 18, and night buses 607 and 608.
- **Work model:** Office-first hybrid, not remote.
  - A company culture page describes a "3:2 hybrid model" (office at least 3 days a week, up to 2 remote).
  - "remote days (2 days per week + 3 remote weeks yearly)" (Glassdoor, Mar 2024, current Account Growth Manager, Hamburg, 2 years).
  - "Flexible working hours and being able to work from home two days a week" (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Hamburg).
  - Recent engineering reviews describe a stricter reality: "Onsite only, no remote policy" (Glassdoor, Jun 2026, current Software Engineer, Hamburg, <1 year); "limited/no remote work" (Glassdoor, Sep 2026, current Go Backend Developer, Hamburg, <1 year); "Strict policy for office days" (Glassdoor, Jul 2026, former Senior Software Engineer, Hamburg).
  - Probation restrictions: "You 'can' work from home but if you do it before your probation you risk being fired" (Glassdoor, Feb 2024, former Software Engineer, location not shown, 1 year).
  - Remote eligibility: none advertised. All postings recruit to Hamburg with relocation support.

---

## Section 4: Reviews

**GPTW:** adjoe GmbH has a Great Place to Work Germany profile, with a "Certified" seal dated **June 2024** (83 employees in Germany). Survey statements: 95%, 93%, 91%, 91% and 91% agreement on age fairness, welcome for newcomers, building/facilities, time off and adaptability. No current (2025/2026) certification and no placement in "Deutschlands Beste Arbeitgeber" lists was found. Treat this as a past positive signal whose currency is unverified.

#### Glassdoor

The employer ID is E2297473. glassdoor.de applies a German-language default filter (13 reviews), so all reviews were pulled through Glassdoor's own review endpoint with the worldwide filter and all languages: **58 of 59 reviews** retrieved. Glassdoor's headline figures are recency-weighted. The other columns are simple means computed from the individual reviews. "Germany" equals the Hamburg-tagged reviews (no other German location appears); 20 reviews carry no location.

| Metric | Global, Glassdoor headline (56 rated) | Global, raw mean (58) | Germany / Hamburg (32) | Munich (0) | Software Engineers, all years (18) | Software Engineers, 2024+ (12) |
|---|---|---|---|---|---|---|
| **Overall** | 3.9 | 4.19 | 4.31 | n/a | 3.78 | 3.42 |
| **WLB** | 4.0 | 4.22 | 4.29 | n/a | 3.86 | 3.50 |
| **Culture & Values** | 3.8 | 4.20 | 4.39 | n/a | 3.86 | 3.60 |
| **Comp & Benefits** | 3.7 | 3.94 | 4.11 | n/a | 3.36 | 3.10 |
| **Career Opportunities** | 3.7 | 4.00 | 3.97 | n/a | 3.36 | 2.91 |
| **Diversity & Inclusion** | 4.4 | 4.52 | 4.71 | n/a | 4.57 | 4.40 |
| **Senior Leadership** | 3.3 | 3.96 | 4.04 | n/a | 3.29 | 2.70 |
| **% Recommend** | 67% | 79% (n=47) | 81% (n=26) | n/a | 71% (n=14) | 60% (n=10) |
| **CEO Approval** | 80% (Jonas Thiemann) | 72% (n=39) | 65% (n=23) | n/a | 57% (n=14) | 40% (n=10) |
| **Business Outlook** | 74% positive | 86% positive (n=42) | 87% positive (n=23) | n/a | 85% positive (n=13) | 78% positive (n=9) |

Notes:
- The overall sample is small (fewer than 60). Every filtered column has fewer than 20 reviews except Germany/Hamburg, so treat those scores as **directional**.
- The trend is clearly downward. The recency-weighted 3.9 sits below the all-time mean of 4.19, and engineers since 2024 average 3.42, with Senior Leadership at 2.70 and CEO approval at 40%.
- A cluster of 1-2 star reviews in Aug-Sep 2026 comes from the **Singapore / APAC** commercial organisation. It is not about Hamburg engineering.
- Munich: no reviews (no office).

#### Kununu

Profile: [kununu.com/de/adjoe](https://www.kununu.com/de/adjoe) (adjoe GmbH, Hamburg).

- **Overall score:** 3.8 / 5.0, below the "Internet" industry average of 4.1
- **Recommendation rate (Weiterempfehlung):** 84% over the last 2 years; 76% in the review-list header (all reviews)
- **Total reviews:** 67 (50 employee reviews, plus applicant reviews); 17 salary entries
- **Sub-scores:**
  - Karriere & Gehalt 3.6; Unternehmenskultur 3.8; Arbeitsumgebung 3.9; Vielfalt 4.1
  - Best factor: Arbeitsbedingungen 4.2. Worst factor: Gehalt/Benefits 3.4. 57% are satisfied with their salary.
- **Most-confirmed benefits:** Mitarbeiter-Events (58%), Hund erlaubt (52%), Flexible Arbeitszeiten (48%)
- **Employer engagement:** the employer has commented on 21 reviews
- **Kununu Top Company:** **NO** (the Awards section of the profile is empty)

#### Blind / Teamblind

No company page exists: `teamblind.com/company/adjoe` returns "Page not found", and web searches surface only unrelated threads (Adobe, Adjust). **No data.** This is expected for a ~280-person Hamburg-centred company, since Blind skews toward US big tech.

#### Review Themes (2023-2026)

**Positives:**
- **Colleagues, international team and relocation:**
  - "They relocate you from anywhere. Even Iran. A lot of employees from all over the world ... If you want to move to Germany, they are applicable for the Blue Card. Great gym in the office." (Glassdoor, Jul 2026, former Senior Software Engineer, Hamburg, tenure displayed as 10+ years)
  - "I had a smooth relocation process with support for Visa" (Glassdoor, Jun 2025, current Frontend Developer, location not shown, <1 year)
- **Tech scale and openness:**
  - "Great people & culture, strong tech, fast growth" (Glassdoor, Sep 2026, current Go Backend Developer, Hamburg, <1 year)
  - "Tech is open and very few gatekeeping" (Glassdoor, Jun 2026, current Software Engineer, Hamburg, <1 year)
  - "Nice and helpful colleagues Great tech stack Opportunity to work on various stuff" (Glassdoor, Jul 2025, current Devops Engineer, Hamburg, 4 years)
  - "Lots of opportunities to work with modern, cuttingedge technologies" (Kununu, May 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg)
- **Office and perks:**
  - Gym, snacks, weekly breakfast, monthly lunch, HVV ticket.
  - "The office itself and the perks we get -incl all the snacks and the gym - are amazing." (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Hamburg)
- **Ownership and learning through growth:**
  - "Even if people don't officially change their job titles, what they do today often looks completely different from a year ago." (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Hamburg)
- **Diversity:** consistently the highest-rated category on both platforms (Glassdoor D&I 4.4-4.7; Kununu Vielfalt 4.1).

**Negatives:**
- **Pay below market relative to revenue** (both platforms, every year):
  - "Multimillionen-Dollar-Unternehmen mit Gehältern auf Start-up-Niveau." (Kununu, Sep 2024 (aktualisiert), position not shown, Hamburg)
  - "Every week you see revenue, but don't expect to get any of that. No bonuses, no higher salaries." (Kununu, Jul 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg)
  - "The salary is below average." (Glassdoor, Jul 2026, former Senior Software Engineer, Hamburg)
  - "Salary Tech debt Not enough experienced developers to learn from" (Glassdoor, Aug 2024, current Senior Software Developer, Hamburg, 4 years)
  - Counter-signal: "I make 80K as a junior developer. No one else pays this much." (Kununu, Jan 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg)
- **Management quality and promotion without pay:**
  - "Most of the management are incompetent (Leads, Directors, MD), grew with the company, given a role based on nepotism" (Glassdoor, Jun 2026, current Software Engineer, Hamburg, <1 year)
  - "Very difficult to get a promotion. A common case is when they simply promote your title and add responsibilities." (Glassdoor, Dec 2025, former Senior Software Engineer, Hamburg, 2 years)
  - "Rapid growth means some leadership roles have been filled by less experienced employees" (Glassdoor, Aug 2025, current Event Manager, Hamburg, 1 year)
- **Office attendance tightening:** see Section 3. Mentioned in Glassdoor reviews from 2023 to 2026 (by engineers and non-engineers) and on Kununu: "hybrides Unternehmen, das immer strenger wird, und es würde mich nicht wundern, wenn sie am Ende die Home-Office-Tage abschaffen würden." (Kununu, Sep 2024 (aktualisiert), position not shown, Hamburg)
- **Micro-management and probation strictness:** "Micro-management ... Stricts rules in probation period Poor feedback loop" (Glassdoor, Feb 2025, former Frontend Engineer, Hamburg, 1 year)
- **Tech debt:** "The codebase is completely cumbersome, unmaintainable, and incredibly overcomplicated." (Glassdoor, Dec 2025, former Senior Software Engineer, Hamburg, 2 years)
- **Burnout / pressure** (overlaps a hard red flag, WLB):
  - "lots of burnout that managers are aware of and don't care about" (Kununu, Jan 2025, Angestellte/r oder Arbeiter/in, Hamburg, department not shown)
  - "they expect you to work 8-9h without any pauses" (Kununu, Jul 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg)
- **APAC regional leadership** (commercial, not engineering):
  - "Good Business, Toxic Leadership ... The biggest concern, was the local VP and the culture that developed under her leadership" (Glassdoor, Aug 2026, former Anonymous Employee, Singapore, <1 year)
  - "VPs criticise each other behind each other's backs" (Glassdoor, Sep 2026, former Anonymous Employee, Singapore, 1 year)

#### Toxic Leadership Assessment

| Pattern | Assessment & Quotes |
|---|---|
| Toxic Leadership | **Localized.** It is explicit in the APAC commercial org (three 1-3 star Singapore reviews, Aug-Sep 2026). In Hamburg engineering the theme is promoted-from-within leads with weak people skills, not abuse: "worst. Zero empathy. People are just tools." (Kununu, Jul 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg); "Casual racism from the founders" (Glassdoor, Feb 2024, former Software Engineer, location not shown, 1 year), a single uncorroborated report. |
| 24/7 Work Expectation | Not reported. "The workload is quite heavy, but it's manageable, no overtime is required" (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Marketing / Produktmanagement, Hamburg). |
| Internal Surveillance | Not reported directly. Office-presence enforcement is strict ("You get the feeling that you're not trusted to work remotely", Glassdoor, Jun 2023, current Anonymous Employee, location not shown, 2 years). |
| Fear-driven Management | Some signals: "1:1 meetings made only for you to hear unfair comments from your leads" (Kununu, Jul 2025, Angestellte/r oder Arbeiter/in, IT, Hamburg); probation remote-work threat (Glassdoor, Feb 2024). |
| Communication Breakdown | Recurring at moderate level: "Communication, feedback culture, performance reviews" and "Some suspicious secrecy and lack of honesty" (Kununu, Jan 2025, Angestellte/r oder Arbeiter/in, Hamburg); "With the company growing so fast, this is getting a bit more complicated." (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Hamburg). |
| Unpaid Overtime | Not reported. |
| Silent Firings | Not reported. The probation-period dismissal risk is mentioned once (Glassdoor, Feb 2024). |
| Work-Life Balance issues | Mixed. Glassdoor WLB 4.0 headline, but 3.5 for engineers since 2024; burnout cited on Kununu (Jan 2025, Jul 2025). |

**Risk level: MODERATE.** The pattern is (c) localized dysfunction: an immature, fast-grown middle management and an APAC leadership problem, combined with growth-stage pressure. It is not systemic toxicity, and it is not big-company bureaucracy. Hamburg engineering reviews mostly praise colleagues and technology and criticise management, pay and office rules.

---

## Section 5: Compensation

#### Salary Data

| Source | Title | Base (€) | Stock/yr (€) | Bonus (€) | Total Comp (€) | Data Points |
|---|---|---|---|---|---|---|
| Glassdoor (Germany, all Hamburg) | Senior Software Engineer | ~€75K avg (range €70-85K) | n/a | ~€10.5K avg (range €1-20K) | ~€85K | 10 |
| Glassdoor, individual entries 2025-2026 | Senior Software Engineer | n/a | n/a | n/a | €79-91K (4-6 yrs, Apr 2026); €83-97K (4-6 yrs, Jan 2026); €97-112K (10-14 yrs, Aug 2025); €70-81K (7-9 yrs, Jun 2025) | 4 |
| Glassdoor (Germany) | Go Backend Developer | ~€65K avg (range €57-70K) | n/a | €0 | ~€65K | 7 |
| Glassdoor (Germany) | Software Developer | ~€62.5K avg (range €51-69K) | n/a | €0 | ~€62.5K | 4 |
| Kununu | DevOps Engineer | ~€67.5K avg | n/a | n/a | ~€67.5K | 4 |
| levels.fyi | adjoe | No company page (404) | n/a | n/a | n/a | 0 |

**Reference brackets, levels.fyi Senior Software Engineer (total comp):**

| City | 25th | Median | 75th | 90th |
|---|---|---|---|---|
| Munich | €81.8K | €103.4K | €122K | €165K |
| Hamburg | €70.8K | €84.6K | €91.5K | €99.7K |

No posting publishes a salary band. Glassdoor has no Staff-level data. The Staff Go Backend Developer posting asks for 7+ years and org-wide architecture ownership; adjoe pay for that level is likely above the Senior average above, but there is no data to confirm it.

#### Equity / Stock

- A **VSOP** (virtual stock option programme) is listed as a benefit by one reviewer: "VSOP Relocation package" (Glassdoor, Feb 2025, former Frontend Engineer, Hamburg, 1 year). Terms (grant size, vesting, eligibility by level) are **UNVERIFIED**.
- adjoe is a wholly controlled Bertelsmann subsidiary with no IPO or sale signalled. Virtual shares typically pay out only on an exit event, so the liquidity risk is high and the realistic cash value should be treated as near zero.
- **Bonus:** inconsistent reports. "there's some bonus system" (Kununu, Jun 2026, Angestellte/r oder Arbeiter/in, Marketing / Produktmanagement, Hamburg) against "No bonuses" (Kununu, Jul 2025, IT, Hamburg). Glassdoor shows ~€10.5K average variable pay for Senior SWEs.

#### Verdict

The Senior Software Engineer average of ~€85K total sits at the **Hamburg** median (€84.6K) but near the **Munich 25th percentile** (€81.8K), about €18K below the Munich median. The best single 2025-2026 data point (€97-112K for 10-14 years of experience) only reaches the low end of the Munich interquartile range. Pay complaints recur on both platforms in every year.

**BELOW** (against Munich); **COMPARABLE** (against Hamburg).

---

## Section 6: AI/ML & Tech Stack

#### AI Strategy

ML is core to the product, not marketing:
- **Engagement prediction / ranking:** "deep learning models that predict individual user engagement", trained on a "1PB+ behavioral data lake". TensorFlow and PyTorch for training, NVIDIA Triton serving at "p99 latency of 100ms across 100,000+ predictions per second", with a Flink-based feature store and A/B experimentation (Senior Data Engineer posting).
- **Data Science Research (Berlin):** reinforcement learning, control theory and large-scale Bayesian inference for real-time bidding, budget pacing and auction design. A separate "AI & Generative Recommendation" research scientist role exists. The team is positioned as the "internal science bar raiser".
- **Backend integration:** the Staff Go posting tasks backend engineers to "architect the runtime infrastructure that serves predictive models ... directly within our sub-millisecond real-time ad targeting engine".
- **Other applied AI:** "AI-based anomaly detection on infrastructure costs" (DevOps posting), LLM-assisted forensics in Fraud Operations, an engineering-blog post on building an anomaly detection system (Jul 2026), and a public `adjoe-playtime-ai-toolkit` repository (Nov 2026).

This is genuine applied/production ML (ad ranking and bidding). The ML work sits in Data Science teams. Backend engineers serve the models in Go but do not build them.

#### Tech Stack

Sources:
- Current adjoe postings (Staff Go Backend Developer, Senior Go Backend Developer, (Senior) DevOps Engineer, Senior Data Engineer, Senior/Staff ML Scientist, Tech Lead Anti-Fraud), the most reliable source
- The public GitHub organisation [adjoeio](https://github.com/adjoeio)
- The adjoe Engineers' blog
- Glassdoor interview reports

| Category | Technologies |
|---|---|
| **Primary language(s)** | **Go** ("+99% Go microservice architecture"; own open-source Go framework `gosoline`, plus `go-druid` and `djoemo` for DynamoDB). TypeScript/React frontend (gRPC from React). Kotlin/Java (Android SDK), Swift/Objective-C (iOS SDK), Flutter/React Native/Cordova SDK wrappers. **Java** for data engineering ("Strong Java required; Go or Python a plus"). **Python** for DS/ML research. |
| **AI/ML** | PyTorch, TensorFlow, NVIDIA Triton, MLflow, Kubeflow, JupyterHub, GPU infrastructure, reinforcement learning / Bayesian inference |
| **Cloud** | AWS (EKS, DynamoDB, SNS, SQS, Kinesis, Lambda, Athena, IAM), with a stated move to cloud-agnostic, self-hosted open source and "Kubernetes clusters across data centers" |
| **Infrastructure** | Kubernetes with Karpenter and event-driven autoscaling, Terraform, Docker, GitLab CI, Grafana, Prometheus, Kibana, Elasticsearch, Fluentbit, Pyroscope (continuous profiling), chaos-engineering drills |
| **Data** | Kafka, Apache Flink, Apache Druid, Trino, Spark, Airflow (100+ jobs), dbt (Medallion architecture), DynamoDB, MySQL, ScyllaDB, Athena, S3 data lake (1PB+), Querybook |
| **Other** | Fraud tooling (Magisk, Xposed, KernelSU, Apple DeviceCheck), Adjust / AppsFlyer MMP postbacks, OAuth2 / mTLS / HMAC partner payout integrations |

**Summary:** Go-centric backend engineering (event-driven Go microservices on Kafka/SQS with DynamoDB, MySQL and Druid) on AWS and Kubernetes, with a TypeScript/React frontend and native mobile SDKs. A Java/Flink data platform and a Python/PyTorch/TensorFlow ML layer (Triton serving, RL for bidding) sit beside it. This is applied, production ad-tech engineering at high throughput (5.5B daily ad requests, 150K+ requests per second peaks), with a research group in Berlin.

---

## Section 7: Language

- Every engineering posting is written in English and requires that candidates "communicate fluently and precisely in spoken and written English".
- The team spans 31-40+ nationalities, with worldwide relocation and Blue Card support. One reviewer notes the workplace is "well-prepared with all necessary things prepared in English" (Glassdoor, Sep 2024, current Anonymous Employee, Hamburg, <1 year).
- The careers page mentions German courses as a benefit.
- The only German requirement found is on a client-facing role: "(Senior) Solution Architect - German speaker".

**Verdict:** **PASS**

---

## Section 8: Stability

#### Financial Position

- **2021:** applike group revenue >€100M ("low three-digit million range"), "highly profitable for several years", with the US its largest market at >1/3 of revenue (Bertelsmann press release, Apr 2022).
- **2024:** AppLike organic revenue growth of **~180%**, the main driver of Bertelsmann Investments' 59.5% organic growth. BI revenue €563M, adjusted operating EBITDA €75M (up from €21M). "Our 'Next' businesses grew profitably in 2024."
- **2025:** BI revenue €623M (+19% organic), adjusted operating EBITDA €84M. "Applike continued its strong organic growth worldwide in 2025 and expanded further in Asia"; the Next businesses "achieved profitable growth in 2025". AppLike's H1 2025 organic growth was 29%.
- **H1 2026:** AppLike organic growth of 54%. Bertelsmann Next revenue rose to €451M (H1 2025: €280M).
- **adjoe level:** adjoe reports 140% revenue growth in LATAM and 1,000% YoY growth in South Korea (press release, Jun 2026).
- **Disclosure:** no standalone adjoe or AppLike revenue is disclosed. adjoe GmbH's last visible standalone filing on NorthData is the Jahresabschluss to 29 Feb 2020. Since then it has been covered by profit-transfer agreements (to AppLike Group GmbH since 2022, which in turn transfers to RM Hamburg Holding GmbH, Bertelsmann). This typically allows exemption from publishing standalone accounts (§264(3) HGB).
- **Credit standing:** backed by Bertelsmann SE & Co. KGaA (investment-grade group, ~€19-20B revenue).

**Trend:** improving, with rapid profitable growth.

#### Financial Runway

**Not applicable.** adjoe is not VC-backed and not loss-making. It is a profitable subsidiary inside a Bertelsmann profit-transfer chain, so any losses would be absorbed by the parent under the Beherrschungs- und Gewinnabführungsvertrag. No burn-rate model is warranted.

**Concentration risk** (no runway risk):
- The rewarded-ads model depends on Google Play and Apple App Store policies on incentivised installs and on mobile-game UA budgets.
- Bertelsmann Next could sell or restructure AppLike at any time. That is a strategic risk, not a solvency risk.

#### Layoffs

| Date | Event | Scale | Notes |
|---|---|---|---|
| none found | No layoff, Stellenabbau or restructuring reports for adjoe or applike group | n/a | Headcount grew from ~79 (2023, Revelio) to 260+ (2026); 40 open positions in Dec 2026. The 2022-2023 ad-tech layoffs found in search (Adjust/AppLovin, AdColony) concern other companies. |

The one related restructuring signal is in management: three managing-director changes since 2023 (Kurschinski in and out, Wiesner in and out, Jangor in), plus the APAC leadership turmoil described in Glassdoor reviews from Aug-Sep 2026.

#### Works Council & Collective Agreement

| Item | Finding | Evidence |
|---|---|---|
| Works council (Betriebsrat) | **UNKNOWN**, likely NO | No mention in 16 Kununu reviews loaded or in 58 Glassdoor reviews; web search for "adjoe Betriebsrat" / "works council" returned nothing company-specific; no posting or careers page mentions one |
| Collective agreement | **NONE** found | No "Tarif", "tarifgebunden" or "AT-Vertrag" in postings or reviews; pay is individually negotiated, and reviewers complain about salary-band opacity ("The lack of transparency regarding salaries can sometimes lead to being underpaid", Glassdoor, Jul 2023, current Senior Frontend Developer, location not shown, <1 year) |
| European works council (multinationals) | UNKNOWN for adjoe coverage | Bertelsmann is a multinational group, but whether its group-level employee representation covers adjoe GmbH was not verified |
| Conflict signals | None found | n/a |

There is no works council and no tariff in evidence. Combined with reports of probation-period dismissal pressure and tightening office rules, there is no institutional counterweight on working-time or monitoring rules. Bertelsmann ownership gives financial stability but no co-determination at site level.

**Verdict:** **CAUTION**

---

## Section 9: Regulated Industry

Mobile ad tech is not a heavily regulated sector in the sense of the criteria (no BaFin/DORA, MDR/IVDR, ISO 26262 or ITAR). Applicable rules:
- GDPR / ePrivacy and the DSA
- App-store policy (Apple ATT, Google Play rewarded-offer rules)
- COPPA-style child-protection rules for game advertising
- IAB TCF consent strings (the public `Consent-String-SDK-Swift` repo)

The practical engineering impact is privacy and consent handling and fraud prevention. There are no formal safety cases or slow release gates: postings stress shipping "multiple times a day".

**Verdict:** **PASS**

---

## Section 10: On-Call

- **Postings:** none of the engineering postings read (Staff Go, Senior Go, DevOps, Senior Data Engineer, Tech Lead Anti-Fraud, ML Scientist) mention on-call, Rufbereitschaft or pager duty explicitly.
- **Nature of the product:** a 24/7 global real-time ad-serving platform.
  - "At our scale, system latency is a business failure: downtime means advertisers stop spending, users stop earning rewards, and publisher revenue stalls." (Staff Go posting)
  - The Staff role must "define org-level SLIs/SLOs" and own "reliability".
  - The Cloud Engineering team is "making sure it all stays online", and a blog post covers "Preparing our infrastructure for Super Bowl traffic".
  - The Fraud Operations unit acts "as the escalation point for BI, Product, and Support".
- **Reviews:** no reviewer on Glassdoor or Kununu mentions on-call, night incidents or weekend work.

Backend (Demand Core, Supply Integrations), Cloud Engineering/DevOps and Fraud Ops likely carry some incident duty. Data Science research roles likely do not.

**Verdict:** **CAUTION (team-dependent) / UNVERIFIED.** Ask explicitly in interviews.

---

## Section 11: Interview Process

Based on 74 Glassdoor interview reports (34 engineering/data roles), retrieved through Glassdoor's interview endpoint.

| Metric | Value |
|---|---|
| Difficulty | 2.82 / 5 (all roles); 2.94 / 5 (engineering/data subset) |
| Positive experience | 47% (35 of 74) positive, 41% negative, 12% neutral; engineering subset 53% positive (18/34) |
| Average duration | ~22 days (median 14); engineering subset ~19 days |
| Rounds | 4-5 |

**Typical process** (Senior Backend Engineer, Hamburg, Sep 2026, accepted offer): "Screening call - Case Study - Technical Interview - Cultural Fit interview - CEO Call. Nothing special. Case study with event-driven architecture and AWS. Then solution discussion with several Go questions."

1. **Talent-acquisition screen** (~30 min). It often includes rapid-fire technical questions: Go channels and deadlocks, git/Linux, SQL vs NoSQL. Several candidates found this odd for an HR call, and some report multiple-choice style questions (Senior Android, Nov 2026).
2. **Take-home** (2-4 hours): a Go task (message queues; event-driven AWS design; "detailed questions to be implemented in Golang", Senior SWE, Nov 2024) or Minikube/Terraform for platform roles. Public `go-test-task` and `java-test-task` repos exist on GitHub.
3. **Technical + product interview** (~1 h) with the Director of Engineering or a VP plus a product manager, discussing the take-home and the CV stack.
4. **Culture-fit / team-lead interview.**
5. **CEO / co-founder / CTO call.**

**Style:** experience- and take-home-based; **not LeetCode-heavy**. Recurring complaints concern disorganisation rather than difficulty:
- no-shows and wrong test cases (2023)
- ghosting after take-homes (2024, 2026)
- rushed or interrupting interviewers ("The interviewer constantly tried to rush my answers and jumped between topics", Glassdoor, Sep 2026, Senior Platform Engineer, Hamburg, no offer)
- early rejection of senior candidates after the screen (2025)

---

## Section 12: Summary Assessment

| Criterion | Summary |
|---|---|
| Software-centric | PASS: own ad-tech platform, SDKs and ML ranking/bidding |
| Not consulting | PASS: single multi-tenant product |
| Profitable | PASS: applike group profitable for years; Bertelsmann Next "profitable growth" in 2024 and 2025 |
| Employee count | ~260-285 globally; ~80-200 in Hamburg |
| English-speaking | PASS: English-only engineering, 31-40+ nationalities |
| Local entity + engineering contracts | PASS: adjoe GmbH, HRB 150840 Hamburg, purpose includes development; direct employment with relocation |
| Location / work model | **FAIL: Hamburg only (An der Alster 42), no Munich office, office-first 3:2 hybrid trending to on-site, no remote eligibility** |
| Glassdoor | 3.9 headline (59 reviews), declining; engineers since 2024: 3.4, leadership 2.7 |
| Kununu | 3.8 / 5, 84% recommend (2 years), 50 reviews, below industry 4.1; no Top Company |
| Salary | BELOW Munich: Senior SWE ~€75K base / ~€85K total against a Munich median of €103K; VSOP of uncertain value |
| AI/ML content | Strong and genuine (deep learning ranking, Triton serving, RL bidding), but concentrated in DS/Research; backend serves models in Go |
| Computer-language/Tech-stack | Go-centric (99% of services); Java for data, Python for DS only; AWS, Kubernetes, Kafka, Druid |
| No on-call | CAUTION / UNVERIFIED: 24/7 ad serving with SLO ownership; not stated in postings |
| WLB / Stability | Financially very stable (Bertelsmann, fast profitable growth, no layoffs); WLB mixed, with burnout mentions and tightening office rules |
| Works council / collective agreement | CAUTION: none found |
| Regulated industry | PASS: privacy and app-store policy only |
| Review themes | Colleagues, tech and relocation praised; management maturity, below-market pay, office strictness and tech debt criticised; APAC leadership turmoil (2026) |
| Parent-company strategic risk | AppLike sits in Bertelsmann's "Next" growth unit: sale or restructuring at Bertelsmann's discretion; app-store policy dependency of the rewarded-ads model |

---

## Section 13: Verdict

**Exclude.** adjoe is a financially strong, fast-growing and genuinely technical ad-tech company, but it fails the location criterion outright and is misaligned on pay and language stack.

**Strengths:**
- A rare profile for a scale-up: profitable, fast-growing (+180% in 2024, +54% organic in H1 2026) and fully owned by Bertelsmann, so there is no funding-round or runway risk.
- Real high-throughput engineering (5.5B daily ad requests, sub-millisecond Go decision engine, 1PB data lake) with production ML: Triton-served deep learning ranking and an RL bidding research team.
- English-first and highly international, with strong relocation support.
- No layoffs, and a regulation-light domain.

**Hard blockers:**
1. **Location and work model.**
   - There is no office in Munich. All engineering roles are in Hamburg (An der Alster 42), and research roles are in Berlin with relocation to Hamburg.
   - The policy is office-first (3 office days at best), and 2026 engineering reviews report "Onsite only, no remote policy" and "limited/no remote work". Remote employment from Munich is not offered in any posting.
2. **Compensation below the Munich bracket.**
   - The Glassdoor Senior Software Engineer average is ~€75K base and ~€85K total (10 data points, Hamburg). That is near the Munich 25th percentile (€81.8K) and ~€18K below the Munich median (€103.4K). The best recent data point, €97-112K for 10-14 years of experience, only reaches the lower half of the Munich interquartile range.
   - Equity is a VSOP in a non-listed Bertelsmann subsidiary with no visible liquidity path.
   - Comp & Benefits is the lowest-rated factor on Kununu (3.4) and averages 3.1 for engineers on Glassdoor since 2024.
3. **Go-centric backend.** Postings describe a "+99% Go" microservice estate, and Python is confined to the Data Science / Research track (where Java is required for data engineering and PhD-level research depth for the ML Scientist roles).

**Secondary concerns:**
- Engineering sentiment is declining: since 2024 engineers average 3.4 overall, 2.7 senior leadership and 40% CEO approval. The criticism focuses on promoted-from-within management, titles raised without pay, tech debt and micro-management.
- No works council or collective agreement.
- Office rules have been tightening since 2023, including reported probation-period pressure.
- On-call is unverified for a 24/7 ad-serving platform with SLO-owning Staff roles.
- Interview logistics are inconsistent: ghosting after take-homes and rushed interviewers.
- Managing directors have turned over frequently (three changes since 2023), and APAC leadership turmoil was reported in 2026.

**Recommendation:** Do not pursue. No further research is warranted unless adjoe opens a Munich office or offers fully remote employment within Germany. Even then, the salary band would need to be confirmed at or above the Munich median (≥€100K base for Staff), on-call status checked per team, and VSOP terms obtained in writing.

---

## Sources

- [adjoe Imprint](https://adjoe.io/imprint/)
- [adjoe Careers](https://adjoe.io/careers/)
- [adjoe posting: Staff Go Backend Developer (Demand Core)](https://adjoe.io/careers/open-positions/8220883e-b58a-419f-9ded-254fc0130c70/)
- [adjoe posting: Senior Go Backend Developer (Supply Integrations)](https://adjoe.io/careers/open-positions/edd0b04a-2b9f-46b4-8fe8-46cf61bbb58d/)
- [adjoe posting: (Senior) DevOps Engineer (Cloud Engineering)](https://adjoe.io/careers/open-positions/b3da0e2e-c23f-4897-8ee6-22d15d7aaa19/)
- [adjoe posting: Senior Data Engineer (Playtime Data Science)](https://adjoe.io/careers/open-positions/5c1d70f8-e163-424f-b9af-91745beb1e06/)
- [adjoe posting: Senior/Staff ML Scientist - Bidding & Optimization](https://adjoe.io/careers/open-positions/eb11d043-70aa-47fd-9042-9157d71aeace/)
- [adjoe posting: Tech Lead (Anti-Fraud Solutions)](https://adjoe.io/careers/open-positions/83fd0870-ddba-43b7-8489-f9ceccdb6da3/)
- [adjoe Engineers' blog](https://adjoe.io/engineer-blog/)
- [adjoe culture page (3:2 hybrid)](https://adjoe.io/company/adjoe-culture/)
- [adjoe GitHub organisation (adjoeio)](https://github.com/adjoeio)
- [GitHub API: adjoeio repositories](https://api.github.com/orgs/adjoeio/repos?per_page=50)
- [NorthData: adjoe GmbH, HRB 150840](https://www.northdata.de/adjoe+GmbH,+Hamburg/HRB+150840)
- [NorthData: AppLike Group GmbH, HRB 160393](https://www.northdata.de/AppLike+Group+GmbH,+Hamburg)
- [Bertelsmann: Bertelsmann Investments and applike group invest €100m (Apr 2022)](https://www.bertelsmann.com/en/media/news/bertelsmann-investments-and-applike-group-invest-100m-in-global-expansion-of-app-platform.html)
- [Bertelsmann: BI organic growth of more than 59 percent in 2024](https://www.bertelsmann.com/en/media/news/bertelsmann-investments-reports-organic-growth-of-more-than-59-percent-in-2024.html)
- [Bertelsmann: 2025 financial year, BI 19 percent organic growth](https://www.bertelsmann.com/en/media/news/2025-financial-year-bertelsmann-investments-delivers-19-percent-organic-revenue-growth-expands-venture-capital-activities.html)
- [Bertelsmann: BI organic growth of 18.1 percent after H1 2025](https://www.bertelsmann.com/en/media/news/bertelsmann-investments-reports-organic-growth-of-18-1-percent-after-first-six-months-of-2025.html)
- [Bertelsmann Investments division page](https://www.bertelsmann.com/en/divisions/bertelsmann-investments/)
- [Bertelsmann: apps for the world](https://www.bertelsmann.com/en/media/news/apps-for-the-world.html)
- [Startbase: Bertelsmann Investments steigert Umsatz auf 451 Mio. Euro (H1 2026)](https://www.startbase.de/news/bertelsmann-investments-steigert-umsatz-auf-451-millionen-euro-und-investiert-mehr-als-100-millionen-euro/)
- [Pulse 2.0: BI revenue jumps to €451 million (H1 2026)](https://pulse2.com/bertelsmann-investments-revenue-jumps-to-e451-million-as-organic-growth-hits-45-1-and-portfolio-ebit-reaches-e122-million/)
- [Startbase: Applike Group erhält 100 Millionen Euro](https://www.startbase.de/news/applike-group-erhaelt-100-millionen-euro/)
- [W&V: G+J-Tochter Applike wird zur Applike Group](https://www.wuv.de/tech/g_j_tochter_applike_wird_zur_applike_group)
- [Business Wire: adjoe expands in Latin America following 140% revenue growth (Jun 2026)](https://www.businesswire.com/news/home/20260609707871/en/adjoe-Expands-in-Latin-America-Following-140-Revenue-Growth-Appoints-Ricardo-Feldman-as-Regional-Lead)
- [Intelligent CIO LATAM: adjoe expands in Latin America](https://www.intelligentcio.com/latam/2026/06/15/adjoe-expands-in-latin-america-following-140-revenue-growth/)
- [adjoe news: AppsFlyer Performance Index 2025](https://adjoe.io/news-insights/adjoe-recognized-as-a-top-performer-in-appsflyers-performance-index-2025-edition/)
- [CMOtech UK: adjoe secures 41 spots in AppsFlyer 2025 index](https://cmotech.uk/story/adjoe-secures-41-spots-in-appsflyer-2025-index)
- [Pocket Gamer.biz: adjoe hires fresh management team](https://www.pocketgamer.biz/adjoe-plans-to-open-up-new-markets-as-they-hire-fresh-management-team/)
- [Global Games Forum: adjoe expands to APAC](https://www.globalgamesforum.com/ctv/atech-firm-adjoe-expands-to-apac-region)
- [CB Insights: adjoe](https://www.cbinsights.com/company/adjoe)
- [CB Insights: applike group](https://www.cbinsights.com/company/applike-group)
- [Tracxn: adjoe](https://tracxn.com/d/companies/adjoe/__x3uJIKUfF_nWs3zTCxlDafcunT6YXwiuDqlEnwQwwtE)
- [Revelio Labs: adjoe employees](https://www.reveliolabs.com/companies/adjoe/employees)
- [Built In: adjoe](https://builtin.com/company/adjoe)
- [Built In: adjoe benefits](https://builtin.com/company/adjoe/benefits)
- [Simplify Jobs: adjoe](https://simplify.jobs/c/Adjoe)
- [LinkedIn: adjoe](https://linkedin.com/company/adjoe)
- [Great Place to Work Germany: adjoe GmbH](https://greatplacetowork.de/beste-arbeitgeber/adjoe-gmbh/)
- [Kununu: adjoe overview](https://www.kununu.com/de/adjoe)
- [Kununu: adjoe reviews](https://www.kununu.com/de/adjoe/kommentare)
- [Glassdoor: adjoe reviews (E2297473)](https://www.glassdoor.de/Bewertungen/adjoe-Bewertungen-E2297473.htm)
- [Glassdoor: adjoe interviews](https://www.glassdoor.de/Vorstellungsgespr%C3%A4ch/adjoe-Fragen-im-Vorstellungsgespr%C3%A4ch-E2297473.htm)
- [Glassdoor: adjoe salaries](https://www.glassdoor.de/Gehalt/adjoe-Geh%C3%A4lter-E2297473.htm)
- [Glassdoor: adjoe Senior Software Engineer salaries](https://www.glassdoor.de/Gehalt/adjoe-Senior-Software-Engineer-Geh%C3%A4lter-E2297473_D_KO6,30.htm)
- [Glassdoor: adjoe Go Backend Developer salaries](https://www.glassdoor.de/Gehalt/adjoe-Go-Backend-Developer-Geh%C3%A4lter-E2297473_D_KO6,26.htm)
- [Glassdoor: adjoe Software Developer salaries](https://www.glassdoor.de/Gehalt/adjoe-Software-Developer-Geh%C3%A4lter-E2297473_D_KO6,24.htm)
- [Glassdoor review: "Worst work experience I've had in 10 years as a developer"](https://www.glassdoor.ca/Reviews/Employee-Review-adjoe-E2297473-RVW84003259.htm)
- [Glassdoor review: "Challenging work, best people to help with it."](https://www.glassdoor.com/Reviews/Employee-Review-adjoe-E2297473-RVW101175906.htm)
- [Glassdoor review: "A Toxic Work Culture" (Product Manager)](https://www.glassdoor.ie/Reviews/Employee-Review-adjoe-E2297473-RVW54403813.htm)
- [Glassdoor: Software Developer interview questions](https://www.glassdoor.ca/Interview/adjoe-Software-Developer-Interview-Questions-EI_IE2297473.0,5_KO6,24.htm)
- [LeetCode: Senior Software Engineer, adjoe Hamburg interview experience](https://leetcode.com/discuss/interview-experience/6048635/Senior-Software-Engineer-or-Adjoe-or-Hamburg-Germany/)
- [Dataford: adjoe backend engineer interview guide](https://dataford.io/interview-guides/adjoe/backend-engineer)
- [levels.fyi: adjoe company page (404)](https://www.levels.fyi/companies/adjoe)
- [levels.fyi: Senior Software Engineer, Munich](https://www.levels.fyi/t/software-engineer/levels/senior/locations/munich-deu)
- [levels.fyi: Senior Software Engineer, Hamburg](https://www.levels.fyi/t/software-engineer/levels/senior/locations/hamburg-deu)
- [Teamblind: adjoe company page (not found)](https://www.teamblind.com/company/adjoe/reviews)
- [Nominatim: An der Alster 42, Hamburg](https://nominatim.openstreetmap.org/search?q=An+der+Alster+42,+20099+Hamburg&format=json&addressdetails=1)
- [Overpass API (mirror used: maps.mail.ru)](https://maps.mail.ru/osm/tools/overpass/api/interpreter)
- [Simmons & Simmons: no works council election for app/AI organisations (Hamburg LAG context)](https://www.simmons-simmons.com/en/publications/cmirila8x00fmura46gyg2njb/no-works-council-election-for-app-ai-organisations)
- [Indeed: adjoe company page](https://de.indeed.com/cmp/Adjoe)
- [Business of Apps: adjoe](https://www.businessofapps.com/marketplace/adjoe/)
- [TechList.ai: adjoe revenue estimate](https://techlist.ai/adjoe.io)
