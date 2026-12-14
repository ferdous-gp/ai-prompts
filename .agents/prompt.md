## Guideline:

1. Prepare the design token / typography from the site
2. Prepare a planning to develop the shop site rebuild using the design token
3. plan should include the UI components, each component to have own QA checks. Components to compose the pages. 4. prepare 4 agents in main directory to orchestrate the development:
    - `Architect`: using Fable 5.2 effort medium
    - `Sr. Front Dev`: using Opus 5.5 effort medium
    - `Sr. Back Dev`: using Sonnet 5.5 effort high
    - `QA`: using Sonnet 5.5 effort high
    - `Orchestrator`: to keep the status updated

Initial step would be to plan and prepare the checklist of tasks.

## Documentation:

use /docs to keep the required artifacts and checklist.md with the plan and status.md to share the latest status for tasks with a table above showing the tasks count for each agents. do not plan too rigorously, I have token limitations, so won't be using fable after planning.

- `README.md` — setup and common commands
- `docs/architecture/` — context, components, data flows
- `docs/discovery/` — inventory of existing pages, modules, database, integrations
- `docs/migration/` — scope, mapping, backlog, exclusions, reconciliation
- `docs/testing/` — strategy, cases, results, evidence
- `docs/security/` — findings and accepted risks
- `docs/operations/` — Docker, logs, backups, deployment, rollback
- `docs/decisions/` — architecture decision records
- `docs/progress/CURRENT-STATUS.md` — session handover

Once development starts, I need first 5 pages at least to confirm the flow