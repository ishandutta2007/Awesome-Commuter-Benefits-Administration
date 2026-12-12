![Awesome Commuter Benefits Administration Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚇 Awesome Commuter Benefits Administration

## 🌟 Top Commuter Benefits Administration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects for Pre-Tax Transit, Parking Stipends & IRC §132(f) Payroll Deductions**

*Focused on Pre-Tax Transit & Parking Stipends, IRS Section 132(f) Payroll Deductions, Commuter Benefit Cards, and Mobility Expense Reimbursement*

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Commuter Benefits Administration**. These tools automate monthly pre-tax transit and qualified parking payroll deductions (IRS Section 132(f)), manage recurring employee commuter stipends, process transit receipt reimbursements, and comply with municipal commuter benefit ordinances (NYC, SF Bay Area, Seattle, Chicago, Washington D.C.).

**Examples** include Gusto Commuter Benefits, HealthEquity & WageWorks, Edenred Benefits, Benefit Resource (BRI), Benepass, Forma, Navia Benefit Solutions, TASC, and Flores & Associates.

**Open-source emphasis**: Dedicated open-source commuter-only repositories are uncommon because pre-tax transit compliance intersects payroll tax engines, card issuing, and receipt substantiation; therefore, this section includes open-source HRIS/payroll suites (`Frappe HR`, `Odoo`, `Horilla`), expense & receipt reimbursement systems (`Paperless-ngx`, `Firefly III`, `Akaunting`), recurring stipend/ledger engines (`Lago`, `Kill Bill`, `Formance`), and GTFS/transit mobility calculators needed to build self-hosted commuter benefit programs.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The broader global third-party benefits administration (TPA) and employee benefits market is estimated at over **$517 billion** (with benefits administration software specifically accounting for **$2.2 billion–$3.4 billion** and workplace commute management spanning **$6 billion+**). The sector is **highly fragmented**—split among enterprise TPAs, payroll/HRIS giants, insurance carriers, and modern card-first fintech startups—driving steady M&A consolidation as platforms bundle commuter accounts with HSAs, FSAs, and lifestyle stipends.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Gusto Commuter Benefits](https://gusto.com)** | Automated pre-tax transit and parking benefit administration built directly into Gusto Payroll, handling monthly election deductions and debit card funding. | ~$9.3B valuation; >$1B ARR | $4/participant/month ($20/mo min + $200/yr service fee; requires Gusto Payroll) | No free tier or free trial for commuter benefits (paid add-on only; demo/quote available) |
| **[HealthEquity & WageWorks](https://healthequity.com)** | Leading enterprise consumer-directed benefits administrator offering nationwide pre-tax transit passes, vanpool, and commuter parking accounts via dedicated smart cards. | ~$8.1B–$8.3B market cap; $1.31B annual revenue | Custom PEPM quote (not publicly listed; enterprise TPA rates) | No free tier or self-serve free trial; live demo & custom proposal upon request |
| **[Edenred Benefits (Commuter Benefit Solutions)](https://edenredbenefits.com)** | Global employee benefits and commuter voucher specialist providing pre-tax transit cards, direct-to-agency fare loading, and municipal ordinance compliance. | ~$6.2B–$6.4B market cap; €2.96B (~$3.47B USD) annual revenue | Custom PEPM quote (not publicly listed; often offset by employer FICA tax savings) | No free tier or self-serve free trial; custom consultation & demo available |
| **[TASC (Total Administrative Services Corporation)](https://tasconline.com)** | Cloud-based benefits administration platform featuring Universal Benefit Account transit/parking wallets, compliance guarantees, and automated payroll deductions. | ~$130M–$330M estimated annual revenue (private) | Custom PEPM quote (not publicly listed; bundled Universal Benefit Account) | No free tier or self-serve free trial; custom quote & demo upon request |
| **[Benepass](https://getbenepass.com)** | Modern card-first benefits platform combining pre-tax commuter accounts with flexible employer-funded mobility, wellness, and remote-work stipends. | ~$100M–$250M estimated valuation ($75M total funding) | Starts at ~$4–$12 PEPM (plus benefit funding pool) | No free tier or self-serve free trial; custom demo & pilot discussions available |
| **[Navia Benefit Solutions](https://naviabenefits.com)** | Full-service employee benefits administrator delivering pre-tax transit and parking plans with mobile receipt submission and recurring transit pass orders. | ~$65.4M estimated annual revenue | Starts at $2.50–$5.50 PEPM (100+ participants) or $5.00 PEPM + $600/yr ($50/mo min) | No free tier or self-serve free trial; custom proposal & demo upon request |
| **[Benefit Resource (BRI)](https://benefitresource.com)** | Specialized pre-tax benefits third-party administrator (TPA) offering Beniversal commuter cards, transit pass fulfillment, and automated payroll sync. | ~$42.6M estimated annual revenue (acquired by Millennium Trust) | Custom PPPM/PEPM quote (not publicly listed; often offset by FICA savings) | No free tier or self-serve free trial; custom cost-benefit proposal upon request |
| **[Flores & Associates](https://flores247.com)** | Third-party administrator providing automated IRC Section 132(f) commuter benefit administration, debit card substantiation, and employer compliance tracking. | ~$25M–$53M estimated annual revenue (private) | Custom PEPM quote (not publicly listed; bundled TPA administration) | No free tier or self-serve free trial; custom quote & demo upon request |
| **[Forma](https://joinforma.com)** | Customizable employee lifestyle and pre-tax benefits platform supporting commuter stipends, automated receipt substantiation, and global wallet allowances. | ~$15M estimated annual revenue ($57.6M total funding) | Starts at ~$6–$12 PEPM (+ $1–$4/module; $2,000–$5,000+ onboarding) | No free tier or self-serve free trial; custom demo & sandbox walkthrough available |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Workflow automation engine for connecting HRIS employee elections, monthly IRS statutory limit checks, payroll CSV exports, and Slack/email reminders.

- **[Odoo HR & Expenses](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP and HR platform enabling automated employee transit/parking stipend rules, expense receipt approvals, and payroll integration.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Self-hosted document management system using Tesseract OCR and ML auto-tagging to archive and substantiate employee parking and transit receipts for tax audits.

- **[Firefly III](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  Self-hosted personal and small-team financial manager with automated rule engines for categorizing recurring transit, metro, and parking expenses.

- **[Lago](https://github.com/getlago/lago)** [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and recurring billing engine adaptable for managing monthly employer commuter stipend allocations, usage caps, and wallet top-ups.

- **[Akaunting](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software supporting employee expense reimbursements, recurring vendor bills, and payroll journal entries.

- **[ERPNext (Frappe HR)](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  Full-featured open-source HR and payroll suite supporting recurring pre-tax/post-tax salary components, employee benefit claims, and automated monthly payroll deductions.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Open-source subscription and recurring payment platform suitable for administering recurring monthly transit pass allocations and employee co-pay splits.

- **[OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner)** [![GitHub_Stars](https://img.shields.io/github/stars/opentripplanner/OpenTripPlanner?style=social&color=white)](https://github.com/opentripplanner/OpenTripPlanner/stargazers)  
  Open-source multi-modal trip planning engine combining GTFS public transit schedules and OpenStreetMap data to calculate employee commute eligibility and transit routes.

- **[Horilla HRMS](https://github.com/horilla-opensource/horilla)** [![GitHub_Stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  Modern open-source HR management system built with Django featuring employee allowance management, payroll deduction structures, and reimbursement workflows.

- **[Formance Ledger](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Open-source programmable financial ledger engineered for tracking multi-wallet employee stipends, monthly commuter rollovers, and pre-tax vs. post-tax balances.

- **[OrangeHRM](https://github.com/orangehrm/orangehrm)** [![GitHub_Stars](https://img.shields.io/github/stars/orangehrm/orangehrm?style=social&color=white)](https://github.com/orangehrm/orangehrm/stargazers)  
  Widely deployed open-source HR management platform supporting employee benefit tracking, custom expense workflows, and compliance reporting.

- **[Docassemble](https://github.com/jhpyle/docassemble)** [![GitHub_Stars](https://img.shields.io/github/stars/jhpyle/docassemble?style=social&color=white)](https://github.com/jhpyle/docassemble/stargazers)  
  Open-source guided interview and document assembly system for generating compliant commuter benefit election forms and written plan documents.

- **[MobilityData GTFS Validator](https://github.com/MobilityData/gtfs-validator)** [![GitHub_Stars](https://img.shields.io/github/stars/MobilityData/gtfs-validator?style=social&color=white)](https://github.com/MobilityData/gtfs-validator/stargazers)  
  Open-source transit data specifications and validation tools for verifying eligible public mass-transit agencies and commuter rail operators.

**Frameworks for building custom systems**: Combine **Frappe HR / Odoo** (payroll deductions), **Formance Ledger** (monthly pre-tax wallet balances & rollovers), **Paperless-ngx** (parking receipt substantiation), and **n8n** (automated monthly IRS cap checks) for an auditable commuter benefits stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Commuter-Benefits-Administration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Commuter-Benefits-Administration&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Commuter Benefits Administration**! If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your organization
- 📢 **Share** it with HR teams, payroll administrators, and HRTech developers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pre-tax commuter benefits in the US are governed by **IRS Code Section 132(f)** (which sets strict annual inflation-adjusted monthly maximums for transit/vanpool and qualified parking, prohibits cash refunds of unused pre-tax funds, and enforces substantiation rules) as well as local city ordinances (NYC, San Francisco, Seattle, Washington D.C., etc.).
- Self-hosted open-source workflows must enforce proper payroll tax withholding rules and secure PII/financial handling, and should be reviewed by qualified tax or employee benefits counsel.

---

**Made for HR teams, payroll administrators, benefits managers, and HRTech developers.**  
Let's make employee commuter benefits more transparent, sustainable, and open.
