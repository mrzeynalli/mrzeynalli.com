---
title: "Court Rolls Lead Generation Pipeline"
tagline: "Automated Python pipeline that turns Scottish sheriff court rolls into an enriched, ranked list of business leads every week."
description: "An automated Python pipeline built for Chamberlain McBain's business development team. It scrapes Scottish sheriff court rolls weekly, enriches each party through the Companies House API, and charts the most active pursuers, defenders, solicitors and industries. Still run weekly by the firm."
status: in-use
startDate: 2023-06-01
stack:
  - Python
  - pandas
  - requests
  - BeautifulSoup
  - Companies House API
  - matplotlib
  - Excel
featured: true
order: 20
---

I came up with this pipeline at Chamberlain McBain and built and automated it on
my own. The firm still runs it every week, and after my contract ended I kept
maintaining it as a freelancer when needed.

## What it does

- **Scrapes the court rolls.** Each week it collects the published Scottish
  sheriff court rolls and splits every case into pursuer and defender, with the
  solicitors involved. The dataset has grown past 11,000 cases.
- **Enriches every party.** Names are cleaned and looked up through the
  Companies House API to add the official company name, company status,
  officers and industry (SIC codes).
- **Ranks and charts.** It ranks pursuers, defenders, solicitors and
  industries by how often they appear, and draws bar and pie charts of the
  most active ones (matplotlib).
- **Delivers.** Results land in Excel files that the business development team
  works from each week.

The source code belongs to the firm, so it is not published here.
