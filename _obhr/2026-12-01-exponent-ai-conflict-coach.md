---
title: "AI Conflict Coach: A Digital Transformation Plan for Exponent Inc."
collection: obhr
type: "Business case and client presentation"
permalink: /obhr/exponent-ai-conflict-coach
venue: "Digital Transformation (ITEC-616), American University"
date: 2026-12-01
location: "Washington, DC"
excerpt: "Built the business case, rollout plan, and change-management strategy for bringing an agentic AI workplace-conflict tool into Exponent Inc.'s HR function, and presented it to a four-judge panel of senior partners."
---

<style>
  .dt-facts { display: flex; flex-wrap: wrap; gap: 1em; margin: 1.5em 0 2em; padding: 1.25em 1.5em; background: var(--global-footer-bg-color); border: 1px solid var(--global-border-color); border-radius: 6px; }
  .dt-fact { flex: 1 1 120px; }
  .dt-fact span { display: block; font-size: 0.7em; letter-spacing: 0.1em; text-transform: uppercase; color: var(--global-text-color-light); }
  .dt-fact strong { font-size: 1.3em; }
  .dt-figure { margin: 1.5em 0 2em; }
  .dt-figure img { display: block; width: 100%; border: 1px solid var(--global-border-color); border-radius: 6px; }
  .dt-figure figcaption { margin-top: 0.6em; font-size: 0.8em; color: var(--global-text-color-light); text-align: center; }
  .dt-phases { list-style: none; margin: 1em 0 2em; padding: 0; border-left: 3px solid var(--global-border-color); }
  .dt-phases li { position: relative; margin: 0 0 1.1em; padding-left: 1.25em; }
  .dt-phases li::before { content: ""; position: absolute; left: -8px; top: 0.45em; width: 13px; height: 13px; border-radius: 50%; background: var(--global-link-color); }
  .dt-phases strong { display: block; }
  .dt-phases em { font-size: 0.85em; color: var(--global-text-color-light); }
</style>

Exponent Inc. is an engineering and scientific consulting firm whose main asset is its people: most of its ~1,000 consultants hold PhDs across 90+ disciplines. Yet employee reviews describe the culture as toxic and disconnected, and turnover is a recurring weakness. Over a semester of milestone memos and a final client presentation, I recommended that Exponent's HR function adopt the **AI Conflict Coach** by GoalsHabitsSkills, an agentic AI tool that walks employees through workplace conflicts and difficult conversations before they escalate.

<div class="dt-facts">
  <div class="dt-fact"><span>5-year ROI</span><strong>1,517%</strong></div>
  <div class="dt-fact"><span>Break-even</span><strong>0.98 years</strong></div>
  <div class="dt-fact"><span>5-year net gain</span><strong>~$14.1M</strong></div>
  <div class="dt-fact"><span>Project cost</span><strong>$0.93M</strong></div>
  <div class="dt-fact"><span>Hours recovered</span><strong>~38,490 / yr</strong></div>
</div>

### How the coach works

The coach is a large language model placed inside a structured, eight-step workflow, with a separate agent and set of instructions for each step: sizing up the situation, walking through what happened, looking at all sides, putting it in words, setting your approach, practicing and initiating, listening and exploring, and aligning on a resolution. Each step requires specific information before the user can move on, and every agent shares the same safety rules: if a conversation shows signs of harassment or risk, the coach pauses and refers the user to HR or an employee assistance program.

To evaluate it, I used agentic AI to run the tool through simulated conflict scenarios (managing up, managing down, and peer conflicts), mapping its workflow, and assessed it against the ISO/IEC 25010 product quality model.

### Why it creates value

I tied the coach to Exponent's HR support activity in Porter's value chain and mapped how earlier, more constructive conflict resolution flows through to revenue, costs, and Exponent's mission, drawing on the conflict, satisfaction, turnover, and psychological safety literature.

<figure class="dt-figure">
  <img src="/images/obhr/ai-conflict-coach-benefits.png" alt="Diagram tracing the AI Conflict Coach's initial impacts, such as conflicts addressed earlier and more constructive communication, through better collaboration, morale, and a healthier workplace, to three outcomes: increased revenue, decreased costs, and nonfinancial benefits">
  <figcaption>How the coach's initial impacts lead to Exponent's financial and nonfinancial outcomes.</figcaption>
</figure>

### The business case

I built a 5-year pro forma in Excel from Exponent's 10-K and the research literature:

- **Hours lost to conflict:** ~4.1 hours per employee per week, from absenteeism (~1.22), presenteeism (~0.10), and time spent dealing with conflict (~2.8).
- **Conservative assumption:** the coach cuts conflict time by 20%, freeing ~38,490 hours a year across 973 technical employees.
- **Benefits:** new client work billed in the freed hours (net of hourly billing lost on faster projects), labor savings, and fewer conflict-driven departures. Five-year totals: $8.57M in added revenue and $6.43M in lower operating costs.
- **Costs:** Exponent staff time for the rollout plus GoalsHabitsSkills seats and CHRO coaching, $0.93M over five years with no capital expenditure.
- **Scenario:** at a 40% reduction in conflict time, ROI rises to 3,133% with a 0.65-year break-even.

### Rollout

<ul class="dt-phases">
  <li><strong>Setup and planning</strong><em>Year 1, Q1–Q2</em><br>Sign the contract, build a KPI dashboard, start CHRO training, and run baseline anonymous psychological safety surveys.</li>
  <li><strong>Pilot in two offices</strong><em>Year 1, Q3–Q4</em><br>Team leads run one-hour demo workshops; compare pilot offices' psychological safety scores with non-pilot offices and collect early wins.</li>
  <li><strong>Expand to half of offices</strong><em>Year 2, Q1–Q2</em><br>Link usage to team psychological safety scores, add the coach to onboarding, and interview team leads where usage is low.</li>
  <li><strong>Full U.S./U.K. rollout</strong><em>Year 2, Q3–Q4</em><br>Integrate the coach into HR processes and shift focus to organization-level KPIs.</li>
  <li><strong>Ongoing use</strong><em>Years 3–5</em><br>Quarterly results to the CHRO, expansion to Exponent's German, Swiss, and Chinese offices, and renewal if benefits are realized.</li>
</ul>

### Change management

I identified the change leaders (the CHRO, CEO, and HR business partners) and the likely resistors: employees worried about confidentiality, team leads who might feel targeted by a tool that helps subordinates raise issues, HR business partners concerned about being replaced, and executives skeptical of hard-to-measure benefits. The adoption plan answers each with a communication campaign, incentives for team leads, and early measurable wins from the pilot. Success is tracked at three levels: hours of use per quarter (individual), team psychological safety (team), and net revenue per technical employee (organization).

**Frameworks:** SWOT, Porter's value chain, Moore's positioning statement, ISO/IEC 25010, adoption readiness factors, change management, and a risk register covering low utilization and data leaks.

**Tools:** Excel, Lucidchart, PowerPoint, D&amp;B, and agentic AI for testing the product.
