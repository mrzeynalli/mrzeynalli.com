---
title: "Commercial Property Intelligence Pipeline"
tagline: "Automated Python pipeline that finds commercial properties for sale or let in Scotland and identifies their owners, rateable values and business-rates liability."
description: "An automated Python pipeline built for Chamberlain McBain's business development team. It scrapes four commercial property agents, matches every listing to the Scottish Assessors valuation roll, and calculates business-rates liability. Still run weekly by the firm."
status: in-use
startDate: 2023-06-01
stack:
  - Python
  - pandas
  - requests
  - BeautifulSoup
  - Selenium
  - fuzzywuzzy
  - Tableau
featured: true
order: 30
---

I came up with this pipeline at Chamberlain McBain and built and automated it on
my own. The firm still runs it every week, and after my contract ended I kept
maintaining it as a freelancer when needed.

## What it does

- **Collects listings.** Scrapers for four commercial property agents
  (requests, BeautifulSoup and Selenium) gather the current listings and
  combine them into one dataset.
- **Finds the owner.** Each listing is matched to the Scottish Assessors
  valuation roll (260,748 records) by postcode and fuzzy address similarity,
  which gives the owner and the rateable value of the property.
- **Estimates rates liability.** Net business-rates liability is calculated
  for each property after small-business relief.
- **Reports.** Each run emails a status report, and the merged data feeds a
  Tableau dashboard used by the business development team.

The source code belongs to the firm, so it is not published here.
