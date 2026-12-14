# Confluent - Employer Research Report

_Researched: 2026-05-25_

**Status: NOT RECOMMENDED** - Multiple criteria failures, IBM acquisition with mass layoffs

---

## Company Overview

Confluent is the commercial company behind Apache Kafka, offering two products:

- **Confluent Cloud** - fully managed, serverless Kafka-as-a-service (the growth engine)
- **Confluent Platform** - self-managed enterprise Kafka distribution

The platform is the dominant commercial data streaming infrastructure layer, with 120+ connectors, Apache Flink integration, Schema Registry, and its own cloud-native Kafka engine (Kora). Confluent had ~3,600 employees globally and roughly $1.1B in annualised subscription revenue as of late 2025.

**Critical development: IBM completed the acquisition of Confluent on 17 March 2026 for $11B ($31/share, all-cash). Confluent survives as a wholly-owned IBM subsidiary. Confluent's stock was delisted from NASDAQ immediately after close.**

---

## Criteria Evaluation

### Company Type and Culture

| Criterion | Assessment |
|-----------|------------|
| Own product (not consulting) | ✅ Pure product company - Confluent Cloud and Confluent Platform |
| Large, profitable, not VC-subsidised | ⚠️ Was a public company (NASDAQ: CFLT) but NOT profitable - consistently operating at a net loss. Now part of IBM (profitable, large). However, this creates new concerns (see IBM section below). |
| Glassdoor overall score | ❌ Overall 3.6/5 (global); software engineers specifically: **3.3/5** |
| SWE recommendation rate | ❌ Only **47% of SWEs** would recommend - down 37% in the past 12 months |
| Work-life balance | ❌ SWE-rated WLB: **2.8/5**. Reviews describe "expectations to be on Zoom calls until the evening" and "terrible WLB, though team-dependent" |
| Management | ❌ Management rated **3.2/5** - the lowest-rated category. Reports of toxic culture emerging under new leadership described as "from Oracle" |
| English-speaking environment | ✅ English-first, US-headquartered company |
| Stability (not VC runway risk) | ❌ Major concern: IBM acquired Confluent and immediately laid off 800+ employees (20-25% of global workforce). Described in employee forums as a "bloodbath". HashiCorp (another IBM acquisition) is cited as a cautionary parallel - slow cultural destruction over 6+ months |
| Regulated industry | N/A - data infrastructure, not regulated |

**Summary on culture/stability: FAIL on multiple counts.** Glassdoor scores for software engineers are weak (overall and WLB), work-life balance is rated poorly, and the IBM acquisition introduces acute instability - a 25% workforce cut within days of deal close is a major red flag.

### Kununu

Direct access to Kununu was blocked during research. No confirmed rating available. Given the US-origin of the company and relatively small German headcount, Kununu volume is likely low, making the score less meaningful even if available.

### German Legal Entity

✅ **Confirmed: Confluent Germany GmbH**
- Registration: HRB 235936, Amtsgericht München
- Registered address: Westendstr. 28, 60325 Frankfurt am Main
- Founded: 2017 (as Mondstein 400. GmbH, renamed)
- Managing directors: Omer Yuhjtman, Kong van Phan, Weilyn Lee Pa Wood
- Offices: München, Frankfurt, Köln, Berlin
- Corporate purpose: "Development, licensing and provision of software and related services"

German employment contracts through a local GmbH are available.

### Location

Munich office confirmed at: **Nymphenburger Str. 4 (Excellent Business Center, 5th Floor), 80335 München**

Note: This appears to be serviced/flexible office space, not a dedicated engineering hub. Confluent operates as remote-first globally, so Munich-based roles would likely be remote or occasional hub-access rather than a fixed office.

Nymphenburger Str. / Stiglmaierplatz area (U1/U7 Stiglmaierplatz). Note the office is a business centre, not a daily destination.

### Role Level and Type

| Criterion | Assessment |
|-----------|------------|
| Platform / backend / cloud engineering | ⚠️ Confluent is a data streaming infrastructure company. Platform engineering roles exist, but the core product is Kafka/Flink - a Java-heavy ecosystem. Python is secondary. |
| AI/ML engineering sweet spot | ❌ Not an AI/ML company. Confluent sells data streaming infrastructure; AI/ML is a downstream use case for customers, not the product itself. No MLOps, no model serving, no AI platform roles. |
| Python as primary language | ❌ Core Kafka and Flink codebases are Java/Scala. Python appears in tooling, clients, and data pipeline examples but is not the primary engineering language. |
| Rust / Go acceptable | N/A - not the primary stack here |
| No C/C++ required | ✅ No C/C++ roles visible |
| No embedded/hardware | ✅ |
| No on-call | ⚠️ Infrastructure/platform companies at this scale typically carry on-call expectations, especially in SRE and platform engineering roles |
| Staff/Senior level roles available | ✅ Senior and Staff-level roles posted in Germany (4 open roles as of research date) |

**The one Germany-visible role found:** Software Engineer - Resiliency (Remote - Germany). This is a backend infrastructure role focused on scalability and fault tolerance for Confluent Cloud - core engineering, not AI/ML.

### Salary

levels.fyi Germany-specific data for Confluent is thin. The available data suggests €218K-€334K total compensation range, but this figure is likely heavily influenced by equity (RSUs). Post-IBM acquisition, RSU grants are now IBM stock rather than CFLT - a fundamentally different risk/reward profile and vesting dynamic.

Kununu and Glassdoor Germany-specific salary ranges were not extractable from available sources. The Glassdoor overall compensation rating for SWEs is 3.6/5 - below average relative to the company's own overall score.

For Staff SWE in the target range, Confluent Germany could likely match this given the US-scale compensation philosophy, but there is no confirmed Germany-specific data point.

---

## The IBM Acquisition - Key Risk

This deserves its own section because it fundamentally changes the evaluation.

- **Deal closed:** 17 March 2026
- **Layoffs:** 800+ employees cut (reported variously as 20-25% of global headcount) within 48 hours of close
- **Precedent cited:** IBM's HashiCorp acquisition - characterised by employee forum discussions as a "slow death by mass exodus, periodic layoffs, and soul-sucking cultural shifts"
- **Leadership:** Confluent's Chief Revenue Officer resigned the day before deal close. New leadership dynamics under IBM ownership are unclear
- **Cultural shift:** IBM is a deeply traditional enterprise technology company. Confluent built its identity around developer-friendly, community-oriented, open-source-adjacent culture. These are historically poor fits
- **Strategic rationale:** IBM positions Confluent as the real-time data streaming layer for enterprise generative AI. Whether this translates into investment in the product or extraction of the customer base is an open question

Joining a freshly IBM-acquired company that just cut 25% of staff is a high-risk move. The role landscape, remaining headcount, and working culture at Confluent Germany specifically are in a period of acute uncertainty.

---

## Summary Scorecard

| Criterion | Result |
|-----------|--------|
| Own product company | ✅ |
| Profitable / stable | ❌ Was loss-making; IBM acquisition with mass layoffs |
| German GmbH | ✅ Confirmed |
| Glassdoor overall | ❌ 3.6 overall, **3.3 for SWEs** |
| SWE WLB | ❌ **2.8 for SWEs** |
| SWE recommend % | ❌ **47% recommend** (down 37% YoY) |
| Kununu | ⚠️ Not confirmed |
| English-speaking | ✅ |
| Munich-accessible | ✅ Remote-first, serviced office available |
| Role fit (AI/ML, Python) | ❌ Java-based data streaming infra, not AI/ML |
| No on-call | ⚠️ Likely expected for infrastructure roles |
| Salary range | ⚠️ Unconfirmed for Germany; RSU profile changed post-IBM |

**Overall fit: LOW**

The Glassdoor scores alone disqualify Confluent. The IBM acquisition and immediate 25% layoffs make this a poor choice for someone prioritising stability. The role fit is also off: Confluent is a data infrastructure company (Kafka/Flink/Java).

---

## Sources

- [IBM Agrees to Acquire Confluent for $11 Billion](https://mlq.ai/news/ibm-set-to-acquire-confluent-for-11-billion-post-strong-earnings/)
- [IBM to Acquire Confluent - IBM Newsroom](https://newsroom.ibm.com/2025-12-08-ibm-to-acquire-confluent-to-create-smart-data-platform-for-enterprise-generative-ai/)
- [IBM completes $11bn Confluent acquisition - Yahoo Finance](https://finance.yahoo.com/news/ibm-completes-11bn-confluent-acquisition-101728540.html)
- [Confluent Layoffs 2026: 800 Employees Affected](https://www.interviewpal.com/layoffs/confluent)
- [IBM Bought Confluent For Real-Time AI - The Layoffs Show The Cost](https://saasocalypse.com/analysis/ibm-confluent-acquisition-real-time-ai-layoffs)
- [Confluent Software Engineer Reviews - Glassdoor](https://www.glassdoor.com/Reviews/Confluent-Software-Engineer-Reviews-EI_IE1048428.0,9_KO10,27.htm)
- [Working at Confluent - Glassdoor](https://www.glassdoor.com/Overview/Working-at-Confluent-EI_IE1048428.11,20.htm)
- [Confluent Germany GmbH - Northdata](https://www.northdata.com/Confluent%20Germany%20GmbH,%20M%C3%BCnchen/HRB%20235936)
- [Confluent Salaries - Levels.fyi Germany](https://www.levels.fyi/companies/confluent/salaries/software-engineer/locations/germany)
- [Confluent Careers - Germany](https://careers.confluent.io/jobs/germany)
- [Confluent Q3 FY2025 Earnings - SEC Filing](https://www.sec.gov/Archives/edgar/data/0001699838/000169983825000011/cflt-20250930xexx991.htm)
