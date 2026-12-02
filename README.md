# Awesome-Workforce-Management-WFM

# Top Workforce Management (WFM) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Labor Scheduling, Time & Attendance, Demand Forecasting & Compliance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Management (WFM)**. These tools help organizations forecast labor demand, build compliant schedules, track time and attendance, and optimize labor costs for hourly and frontline workforces—replacing spreadsheets and manual processes with intelligent automation.

**Examples** include Paylocity Workforce Management, UKG Pro WFM, Dayforce, Deputy, WorkForce Software, Legion, Quinyx, Reflexis, Verint, Calabrio, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting HRMS foundations, constraint-based scheduling, and privacy-respecting time tracking—ideal for small businesses, operations teams, and developers building vendor-neutral WFM systems without per-employee SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paylocity Workforce Management](https://www.paylocity.com/products/hr/time-and-labor/)**  
  Time and labor suite with AI-optimized scheduling that automates shift assignment based on historical patterns, skills, certifications, budgets, and sales forecasts; includes real-time time tracking, compliance management, and employee self-service .

- **[UKG Pro Workforce Management](https://www.ukg.com/)**  
  Global WFM platform standardizing scheduling, time, attendance, overtime, and compliance across 65+ countries while supporting local labor laws and union agreements; used by Menzies Aviation for 65,000 employees with mobile access to schedules and time-off requests .

- **[Dayforce (Ceridian)](https://www.dayforce.com/)**  
  Unified HCM and WFM platform with ML-powered labor demand forecasting that analyzes historical trends, holidays, events, and weather; real-time time and attendance with net pay calculation, geo-fencing, and shift surveys for compliance visibility .

- **[Deputy](https://www.deputy.com/)**  
  Purpose-built for hourly and multi-location workforces; offers AI-powered demand forecasting integrated with POS data, drag-and-drop scheduling, automated compliance for fair workweek rules and break premiums, and mobile shift management .

- **[WorkForce Software (ADP)](https://workforcesoftware.com/)**  
  Enterprise WFM suite acquired by ADP in 2024; known for handling complex union agreements and local labor laws across global workforces; includes time and attendance, scheduling, fatigue management, leave management, and a highly configurable rules engine .

- **[Legion](https://legion.co/)**  
  AI-native WFM platform with 90+ innovations including AI Assistants for schedule explanation, shift editing, and translation; features labor planning with scenario modeling, employee safety check-ins, Fair Workweek compliance notifications, and claims of 33% average retention improvement .

- **[Quinyx](https://www.quinyx.com/)**  
  AI-driven WFM with hyperlocal demand forecasting (15-minute intervals), auto-scheduling and auto-assignment based on skills, contracts, and availability; includes time reporting, payroll integration, compliance checks against collective agreements, and employee recognition features .

- **[Reflexis Workforce Manager](https://www.reflexisinc.com/)**  
  Retail-focused WFM that forecasts labor based on store activities—sales, tasks, vendor deliveries, and ad hoc work—rather than just projected sales; provides best-fit scheduling driven by employee skills, availability, and labor laws .

- **[Verint Workforce Engagement Management](https://www.verint.com/)**  
  Contact center WFM with forecasting, automated scheduling, shift bidding, and strategic planning; integrates with quality management and real-time guidance; users report robust forecasting but note complexity in setup and a dated portal interface .

- **[Calabrio Workforce Management](https://www.calabrio.com/)**  
  Contact center WFM with predictive forecasting, automated multi-skill scheduling, intraday management, and agent self-service via the My Time app; includes real-time adherence monitoring and AI-powered virtual assistant for shift notifications .

## Open-Source GitHub Projects

- **[Horilla HRMS](https://github.com/horilla/horilla-hr)**  
  Comprehensive open-source HRMS (LGPL-2.1) with attendance and time tracking, biometric integration, leave management, project timesheets, payroll, and performance management; Docker deployment available; optional geofencing and face detection add-ons ship in the repository .

- **[covrd](https://github.com/JoshDoesIT/covrd)**  
  Privacy-first, client-side-only auto-scheduling web app using a CSP solver with fairness balancing; features coverage heatmaps, recurring templates, schedule quality scoring, and export to JSON/CSV—all data stays in the browser with no accounts or servers required .

### Additional Strong Open-Source Options

- **Frappe HRMS** — Comprehensive open-source HRMS with employee lifecycle, attendance, shifts, and leave management; serves as a foundation for building custom WFM logic.
- **OrangeHRM** — Established open-source HRM with attendance tracking, leave management, and employee self-service; Community edition available for self-hosting.
- **Kimai** — Open-source time tracking with project/customer attribution, reporting, and invoicing; suitable for teams that need timesheet tracking without full WFM complexity.
- **Timefold Solver** — Open-source AI constraint solver (OptaPlanner evolution) applicable to shift rostering and capacity optimization when building custom scheduling engines.

**Frameworks for building custom systems**: Combine **Horilla HRMS** as the employee data and attendance foundation, **covrd** for privacy-preserving auto-scheduling in browser-based deployments, and **Timefold Solver** if you need constraint-based optimization for complex rostering rules. For time tracking and payroll-adjacent workflows, **Kimai** provides a mature, self-hostable timesheet backend.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- WFM tools must comply with local labor laws regarding scheduling, break tracking, overtime, and predictive scheduling ordinances; self-hosted solutions require you to validate compliance for your jurisdiction.
- Open-source WFM projects vary significantly in scope: **Horilla** provides HRMS breadth but not advanced demand forecasting or AI scheduling; **covrd** handles scheduling optimization but is not a full WFM suite.
- SaaS platforms have complex pricing (per-employee, per-module, or quote-based) and may require annual contracts; verify current terms and implementation requirements before committing.
- Geofencing and GPS features have privacy implications; ensure proper disclosure and consent policies are in place for your workforce.

---

**Made for operations managers, HR leaders, small business owners, and developers building transparent, self-hostable workforce management systems.**  
Let's make workforce management more open, affordable, and user-controlled.
