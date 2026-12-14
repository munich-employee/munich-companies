# Bentley Systems - Research Report

_Researched: 2026-03-12_

**Verdict**: EXCLUDE - Salary far below target, C++/.NET stack, no AI roles in Germany

## Company Basics
- **Founded**: 1984 (42 years old), Exton, Pennsylvania, USA
- **Ticker**: NASDAQ: BSY (IPO 2020)
- **Employees**: ~5,000
- **Revenue**: FY2025 $1.5B; FY2026 guided $1.685-1.715B (+11-13% YoY constant-currency)
- **Profitability**: GAAP profitable - 24.1% operating margin, dividend payer
- **Ownership**: Family-controlled (Bentley brothers), publicly listed
- **Business model**: Subscription + perpetual-license software for infrastructure engineering (MicroStation, OpenRoads, SYNCHRO, ProjectWise, iTwin platform). Serves AEC - architecture, engineering, construction, and operations of roads, bridges, rail, water, utilities, buildings, mining, industrial
- **Recent acquisitions**: Cesium (3D geospatial, Sept 2024), Talon Aerolytics + Pointivo (asset analytics/AI, Dec 2025)

## German Entity

- **Entity**: Bentley Systems Germany GmbH (HRB 107837)
- **Address**: Birketweg 21, 80639 München (Neuhausen-Nymphenburg)
- **Engineering presence**: Unclear. The GmbH is confirmed, but Munich is not a primary engineering hub. Primary engineering hubs are Exton PA, Vilnius/Kaunas (Lithuania), Dublin (Ireland), and India. The Munich office likely hosts a mix of sales/support and some engineering. No Munich-specific engineering roles were visible on jobs.bentley.com at time of research. Risk of sales entity masquerading as engineering office exists but is less clear-cut.

## Location

- Birketweg 21, 80639 München (Neuhausen-Nymphenburg)

## Remote Policy

Bentley operates an **IEWP (Infrastructure Empowered Workforce Plan)**:
- Three modes: Office-based, Hybrid, Home-based (fully remote)
- **30%+ of colleagues classified as Home-based/fully remote**
- No blanket RTO mandate - business unit leaders set their own strategy
- Philosophy explicitly champions flexibility over mandated return
- Whether Munich-based engineering roles specifically qualify for home-based status is **unverified**

This is genuinely good if applicable to German engineering roles.

## Glassdoor & Culture

- **Overall**: 4.0/5 (1,378 reviews)
- **Software Engineer**: 4.1/5 (147 reviews) - passes
- **Work-Life Balance**: 4.4/5 - strong
- **Compensation & Benefits (SWE)**: 3.1/5 - 17.6% below company average, consistently flagged as below market
- **Recommend to friend**: 81% overall, 79% SWE
- **SWE rating trend**: **Declined 10% in past 12 months** - caution signal
- **Munich-specific**: Insufficient review volume for a location-specific breakdown

**Kununu**: **3.2/5** (Bentley Systems Germany GmbH). One reference mentions "100% recommendation rate" and FOCUS Top Employer recognition, but likely based on very few reviews - treat with caution.

**Review themes**:
- Positive: supportive colleagues, flexibility, WLB
- Negative: below-market pay, layoffs, constant restructuring

## Compensation - CRITICAL FAILURE

| Data Point | Amount |
|------------|--------|
| Senior SWE Munich (Glassdoor estimate) | **~€94K/yr total** |
| Senior SWE US H1B (2025, best data points) | $122-138K base |
| Principal SWE US (Glassdoor, top) | up to $196K |
| SWE Manager US (levels.fyi) | $170K total |
| AI Engineer Lithuania (posted role) | **from €4,800/mo gross (~€58K/yr)** |
| Engineering dept avg (US, levels.fyi) | $142K total |
| SWE Compensation rating | **3.1/5** |

Munich Senior SWE estimate of ~€94K is far below the target. Even the top US Principal SWE at ~$196K (~€180K) suggests the European equivalent at Staff/Senior level would cap around €100-110K. The Lithuania AI Engineer role starting at €58K gross confirms a very conservative European compensation philosophy.

## AI/ML Strategy

Bentley is genuinely investing in AI:
- **Bentley Copilot**: AI assistant integrated into OpenSite+ (civil site design), not tied to a single LLM - abstraction layer allows provider switching. Expanding to more products early 2026
- **ProjectWise AI**: AI-powered search across project data, early access Dec 2025, GA 2026
- **AI Agents**: automated drawing annotation (GA Nov 2025), site-grading optimization, hydraulic calculations, coding assistance, data discovery
- **Asset Analytics**: AI-powered damage detection, digital twin analytics via Talon/Pointivo acquisitions
- **iTwin platform**: digital twin infrastructure with AI layers

However, the investment is real but the footprint is small and geographically concentrated outside Germany.

## Open Roles (as of 2026-03-12)

- **AI Engineer** - Lithuania + 2 other locations - **already filled** (Jan 2026)
- **Principal Computer Vision & AI Engineer** - location not specified in posting. Leads team of 5, defines AI strategy for 3D reality data / digital twins. Python and/or C++, PyTorch/TensorFlow, CUDA. MLOps (automated training/inference pipelines). **Requires PhD in CV/AI/ML** and 10+ years SWE with 5+ years leading teams. Deep ML research role - not a platform/infra position.
- **AI Software Development Intern** - Vilnius, Lithuania
- Various Software Engineer roles in Lithuania (Kaunas), Ireland (Dublin), India, US

The engineering job board showed 25 engineering positions total. The Principal CV & AI Engineer role is a genuine senior AI leadership position, but location is unspecified (likely Lithuania or US given engineering hub distribution) and the PhD requirement places it firmly in the "deep ML research" category.

## Tech Stack

- **Core products**: C++, .NET/C# (MicroStation, OpenRoads, SYNCHRO are native desktop applications)
- **Cloud/platform**: Azure, iTwin.js (TypeScript)
- **AI-adjacent**: Python appears in AI roles but is not the primary language
- **Interview technical focus**: C++, SQL Server, Azure, DevOps

**Python is secondary.** The dominant engineering language is C++/.NET.

## Layoffs & Stability

- **Layoffs confirmed in 2023-2024**: described as "massive" and "indiscriminate" in Glassdoor reviews
- Company described as in "constant state of restructuring" to increase perceived shareholder value
- Post-layoff reviews flag culture deterioration
- SWE Glassdoor rating dropped 10% in 12 months - likely reflects post-layoff sentiment
- Recent acquisitions and revenue growth (+11-13% guided) suggest expansion mode now
- Family-controlled structure provides some stability vs. pure PE/activist-driven companies
- No specific headcount numbers for layoff rounds found

## Interview Process

- Typically **3 rounds**: HR screen → Technical (coding challenge or video call, often C++) → Presentation discussion
- Average timeline: 23 days general, but SWE roles averaged **180 days** - extremely slow
- Technical interviews lean C++/systems - not Python/AI
- Behavioral round evaluates soft skills, teamwork, problem-solving
- Final round may involve onsite or video with multiple stakeholders

## Criteria Evaluation

| Criterion | Status |
|-----------|--------|
| Software-centric, not consulting | **PASS** |
| Age  | **PASS** (42 years) |
| Profitable (GAAP) | **PASS** (24.1% operating margin, dividend payer) |
| Number of employees | **PASS** (~5,000) |
| English-speaking | **PASS** |
| Glassdoor | **PASS** (4.0 overall, 4.1 SWE) - declining trajectory |
| German GmbH with engineering contracts | **UNCERTAIN** - GmbH confirmed, engineering presence unclear |
| Location / work model | Birketweg 21 (Neuhausen-Nymphenburg); remote eligibility for German engineering roles unverified |
| Salary | **FAIL** - Munich Senior SWE ~€94K |
| Python primary | **FAIL** - C++/.NET/C# dominant |
| AI/ML role available | **PARTIAL** - Principal CV & AI Engineer exists but requires PhD, location unclear |
| No C/C++ requirement | **FAIL** - C++ dominant; AI roles list "Python and/or C++" |
| WLB & stability | **MIXED** - WLB 4.4 strong, but recent layoffs and rating decline |
| No on-call | Unknown |
| Staff/Senior level | **PARTIAL** - Principal CV & AI role exists but PhD-gated |
| PhD required | **FAIL** - Principal CV & AI role requires PhD in CV/AI/ML |
| Deep ML research stretch | **YES** - role requires independent CV/3D geometry expertise, not platform engineering |

## Summary

Bentley Systems passes the structural criteria (age, profitability, software-centric, Glassdoor) but fails on three compounding hard criteria:

1. **Salary** - Munich Senior SWE ~€94K, well below the target. Compensation rated 3.1/5 by SWEs. Even at Principal level, the target appears unreachable in Germany.
2. **Tech stack** - Core engineering is C++/.NET/C#, not Python. AI roles list "Python and/or C++".
3. **Role fit** - A Principal Computer Vision & AI Engineer role exists (team lead, AI strategy, MLOps, digital twins) but requires a PhD in CV/AI/ML and deep 3D vision expertise. This is a deep ML research leadership role, not AI platform engineering. Location unspecified, likely not Munich.

Additional concerns: recent "massive" layoffs in 2023-2024, SWE rating declining 10% YoY, Munich office may be primarily sales/support, remote eligibility unconfirmed, 180-day average SWE hiring timeline.

The remote policy (30%+ home-based) and genuine AI investment (Copilot, ProjectWise AI, asset analytics acquisitions) are positives. The Principal CV & AI role shows Bentley is building real AI capability, but lists the PhD gate, C++ requirement, salary ceiling, and unknown location. **Monitor for future Python-primary AI platform/MLOps roles that don't require PhD.**
