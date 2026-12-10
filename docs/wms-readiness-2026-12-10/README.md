# Warehouse implementation readiness and cost analysis

**Portfolio case study | Ronald “RJ” Johnson | Evidence captured December 10, 2026**

> **Synthetic portfolio simulation.** All warehouse names, personnel, dates, task progress, financial amounts and readiness outcomes in the December 7 reporting snapshot are fictional. The Power BI report work is a real portfolio/academic exercise; it is not a commercial WMS deployment or employer outcome.

## Business question

How can an IT project manager identify which warehouse sites are eligible for launch, locate incomplete acceptance work and understand forecast cost exposure before a sponsor makes a go/no-go decision?

This companion exercise extends the warehouse-scanning concept in [Project Pulse AI PR #2](https://github.com/RotaFlareFly99/project-pulse-ai/pull/2). The AI MVP accepts qualitative project updates and produces executive-facing summaries. The Power BI exercise uses a separate synthetic dataset to quantify project performance. No data connection, API integration, or automated transfer between them is demonstrated. The original AI demo reports no current overrun and only a conditional delay; the separate Power BI snapshot has a forecast overrun. These are different scenarios, not inconsistent measurements of one deployment.

## Evidence of report development

| Evidence | Demonstrated capability | Boundary |
| --- | --- | --- |
| KPI cards (December 10) | Task counts, completion rate, budget, forecast and variance | Screen values are rounded for currency |
| Forecast cost decomposition tree | Expanded four breakdown levels: Region → SiteName → Workstream → TaskName | Expansion is visible; collapse-on-click behavior and runtime tests are not established |
| Site Performance matrix/table view | Site-level comparisons and total reconciliation | A workstream hierarchy, chart tooltip and cross-filter behavior are not established |
| December 8 build guide and source workbooks | Designed readiness rule, relational model and weekly snapshot preparation | Guide instructions are not proof of completed PBIX transformations or measures |

### Implementation overview

![Power BI KPI cards showing 120 total tasks, 80 completed, 66.7% completion and rounded cost cards](images/kpi-cards.jpg)

### Forecast cost analysis

![Power BI decomposition tree expanded from forecast cost through East, Atlantic Hub, Deployment and task names](images/forecast-cost-tree.jpg)

The expanded path reconciles to $493,450 total → East $168,400 → Atlantic Hub $84,550 → Deployment $23,400. Four deployment task forecasts are Cutover approval $6,500; Confirm support coverage $6,000; Train operators $5,750; Validate rollback plan $5,150. These sum to $23,400. The hierarchy allocates forecast cost, not forecast variance, and does not establish causation. Atlantic Hub’s overall $11,050 variance is a different measure.

### Site performance

![Power BI site performance view comparing six hubs with task counts and cost metrics](images/site-performance.jpg)

Images are cropped from original December 10 camera photographs of the report in Power BI Desktop, not generated mockups. Cropping removes surrounding hardware and unrelated interface elements; no chart values were altered.

## Source-data reconciliation (synthetic USD)

The December 8 source workbooks contain a December 7, 2026 snapshot. Independently aggregated named Excel tables yield 120 work items, 80 completed, 25 in progress, 12 not started and 3 blocked; 66.7% of tasks completed. Budget $459,000; incurred spend $364,464; forecast at completion $493,450; forecast variance +$34,450 (7.51% above budget). These are fictional amounts. Forecast includes incurred cost; do not add actual spend to forecast.

| Site | Complete / total | Completion | Open gates | Blocked | Budget | Forecast | Variance | Derived readiness |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Panhandle | 20/20 | 100% | 0 | 0 | $71,500 | $71,400 | -$100 | Ready |
| River | 20/20 | 100% | 0 | 0 | $77,500 | $77,400 | -$100 | Ready |
| Plains | 16/20 | 80% | 1 | 0 | $81,500 | $84,600 | +$3,100 | Hold |
| Piedmont | 11/20 | 55% | 3 | 1 | $75,500 | $83,850 | +$8,350 | Hold |
| Atlantic | 7/20 | 35% | 4 | 1 | $73,500 | $84,550 | +$11,050 | Hold |
| Gulf | 6/20 | 30% | 4 | 1 | $79,500 | $91,650 | +$12,150 | Hold |
| Total | 80/120 | 66.7% | 12 | 3 | $459,000 | $493,450 | +$34,450 | 2 Ready / 4 Hold |

Ready = all five required gates Complete and no Blocked tasks. The result is a deterministic simulation rule, not a production approval. Progress is not readiness; Plains has 80% completion but an incomplete cutover approval gate. The screenshot shows completion and financial measures, while readiness was independently computed from Excel, not verified in a PBIX.

## Model design and reproducibility

- `Site_Master.xlsx` / `tblSites`: 6 site records, key `SiteID`.
- `Implementation_Tracking.xlsx` / `tblWorkItems`: 120 task records, key `WorkItemID`, foreign key `SiteID`; costs at task grain.
- Same workbook / `tblWeeklyProgress`: 120 rows × 12 weekly columns, intended to unpivot to 1,440 task-week snapshots. A date dimension would filter the weekly table. Avoid summing cumulative progress over weeks or duplicating task costs into snapshots.
- Intended relationships: Sites (1) → WorkItems (*), WorkItems (1) → WeeklyProgress (*), Dates (1) → WeeklyProgress (*). Use the guide to check filters and relationships in Desktop.
- Definitions: Completed Task Rate = completed tasks / total tasks; Forecast Variance = forecast at completion − budget. The guide specifies conditional schedule health, cost-variance arithmetic, unpivoting, readiness evaluation independent of task/workstream filters, and a matrix tooltip. Actual final PBIX implementation and interaction validation remain pending.

## Proposed PM decision and controls

This is a manually authored recommendation for the simulated snapshot, not an AI-generated app response or authorized launch decision.

1. Keep four sites on Hold until all required gates close and blocked work resolves. Validate evidence and obtain sponsor approval even for the two rule-ready sites.
2. Prioritize Gulf and Atlantic: together +$23,200, approximately 67.3% of net forecast variance. Ask accountable leads to reconcile estimated cost to complete, confirm blockers and assess recovery tradeoffs.
3. Review integration acceptance, UAT and cutover approval at Piedmont; confirm Plains cutover approval before launch despite 80% task completion.
4. Record each issue in RAID with an accountable owner, target date, dependency, acceptance evidence and escalation path. Obtain vendor commitments and reserve technical/testing capacity. Use change control for any revised baseline or additional spending; do not treat a forecast as an approved budget.
5. At the next readiness review, update the snapshot, reconcile totals, inspect gate evidence and capture the sponsor’s go/no-go decision. Consider staged release only with explicit approval and support/rollback coverage.

## Professional positioning

I bring inventory-management and field implementation experience in industrial environments, including inventory systems, equipment setup, verification, troubleshooting and operational coordination. This academic/portfolio exercise demonstrates how I apply that domain knowledge to IT project controls, reporting and launch decision support. It does not establish that I have independently managed an enterprise WMS implementation, a commercial budget of this size, or achieved these financial results.

## Evidence status and next validation

- [x] Observed six KPI cards, four-level forecast-cost decomposition and site-level performance view.
- [x] Independently reconciled source task counts, cost totals and readiness by site.
- [ ] Obtain final PBIX and verify source refresh, relationships, Power Query steps, DAX filter context and date grain.
- [ ] Capture a dedicated readiness view with open gates, blocked tasks, Ready/Hold and owner actions; verify gate logic remains whole-site under workstream filters.
- [ ] Verify collapse interaction, matrix hierarchy/chart tooltip and navigation; retain screenshots of tests.
- [ ] Capture actual Project Pulse AI output separately, with exact input, model metadata and review notes, following PR #2’s evaluation plan. Do not claim app model accuracy or production readiness.
- [ ] Publish sanitized source workbooks, guide and PBIX only after a separate review/approval of contents and redistribution rights. They are not included in this proposed repository change.

## Source provenance

- December 10 Power BI camera photographs: KPI overview (`IMG_76B8ABC2-E5F5-49A2-AFE1-215A631CAE89.webp`), cost decomposition (`IMG_CD4A70D5-9832-4F03-A3D4-5C4E9906A47D.jpeg`), site view (`IMG_94CA35D2-ABF5-412C-A09E-423FBD518452.jpeg`).
- December 8 project files: `Site_Master.xlsx`, `Implementation_Tracking.xlsx`, `GoLive_Readiness_Build_Guide.docx`; synthetic reporting date December 7, 2026. Source files reviewed locally, not published here.
- [Project Pulse AI documentation PR #2](https://github.com/RotaFlareFly99/project-pulse-ai/pull/2), draft head `0030d231bfffdce51eb58b0c47a0244b35d6e753`, reviewed December 10, 2026. [Original demo source](https://github.com/RotaFlareFly99/project-pulse-ai/blob/65dc01e2d642b37dd957366119d0ab80f1042da4/lib/constants.ts).
