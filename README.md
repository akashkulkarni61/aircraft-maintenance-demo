# HangarOps — Aircraft Maintenance Planning Demo

A responsive React + TypeScript + Vite frontend prototype for an aviation aircraft maintenance planning system. It uses local sample data and is intended for demonstration and product exploration, not operational maintenance control.

## Included modules

- **Aircraft overview** — fleet serviceability, status, utilization, next maintenance, and health indicators.
- **Maintenance schedule** — task list, due status, limits, text search, and status filtering.
- **Flight-hour tracking** — sample flight hours/cycles and a monthly utilization chart.
- **Inspection history** — recent inspections, references, performers, and findings status.
- **Technical documentation** — sample controlled-document list and revision/status labels.
- **Maintenance alerts** — prioritized sample notifications and alert summary.
- **Maintenance analytics** — sample availability, workload, work-order status, and on-time completion metrics.

Navigation between modules is available from the sidebar. Buttons provide demo feedback and do not write data. Search filters schedule tasks. The layout adapts to mobile screens.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To verify a production build:

```bash
npm run build
npm run preview
```

## Notes

- All records and metrics are illustrative local mock data; there is no backend, persistence, authentication, or airline-system integration.
- Dates, aircraft identifiers, task limits, document revisions, and maintenance statuses are fictitious demo content and must not be used for real maintenance decisions.
- This prototype does not establish airworthiness, determine regulatory compliance, replace approved maintenance programs, or replace authorized human review and sign-off.
