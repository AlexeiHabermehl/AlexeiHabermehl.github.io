---
title: "Graduate Admissions Dashboard (Tableau)"
collection: obhr
type: "Dashboard"
permalink: /obhr/graduate-admissions-dashboard
venue: "American University"
date: 2026-12-17
location: "Washington, DC"
excerpt: "An interactive Tableau dashboard of a graduate program's admissions funnel, with separate views for the provost and for graduate program staff."
---

<style>
  .dash-figure { margin: 1.5em 0 2em; }
  .dash-figure img { display: block; width: 100%; border: 1px solid var(--global-border-color); border-radius: 6px; box-shadow: 0 6px 18px rgba(0,0,0,0.12); }
  .dash-figure figcaption { margin-top: 0.6em; font-size: 0.8em; color: var(--global-text-color-light); text-align: center; }
</style>

An interactive Tableau dashboard that tracks a graduate program's admissions funnel, from submitted applications to admitted and enrolled students, and shows which recruitment channels bring in students and at what cost.

<figure class="dash-figure">
  <img src="/images/obhr/graduate-admissions-dashboard.png" alt="Tableau dashboard titled Graduate Admissions Dashboard, viewing as Provost for 2017, showing a 49.17% acceptance rate, a 69.66% yield rate, a bar chart of acceptance rate by lead source, and a bar chart of cost per enrollment by lead source">
  <figcaption>The dashboard in its Provost view, filtered to 2017. It was built in Tableau Cloud, so it is shown here as a screenshot.</figcaption>
</figure>

**What it shows:**
- **Acceptance rate** (admitted ÷ submitted) and **yield rate** (enrolled ÷ admitted) as headline tiles, each with the counts behind it.
- **Acceptance rate by lead source** (webinar, direct apply, web, email, paid social, paid search, display, other).
- **Cost per enrollment by lead source**: total lead cost ÷ students enrolled.

**Design choices:**
- A **View Mode** parameter switches the dashboard between a Provost view and a Graduate Program Staff view, and a **Year** filter limits every chart to the selected year(s).
- Every bar is labeled with its sample size (*n* submitted or *n* enrolled), so small groups are visible at a glance. In the 2017 view, for example, webinar leads show a 100% acceptance rate but only 2 applications.
- Channels with no recorded lead cost (web and direct apply) are noted in the chart subtitle rather than left to look free.

**Tools:** Tableau Cloud (calculated fields, parameters, filters, dashboard layout containers).
