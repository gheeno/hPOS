# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Product leadership, scope, triage | Leia Organa | Project scope, budget tradeoffs, `squad` issue triage, architecture decisions |
| Shopify frontend / UI | Lando Calrissian | Shopify storefront, theme and app integration, client-side UX |
| Spring Boot backend | Anakin Skywalker | APIs, order processing, database services, backend architecture |
| Testing & quality | Ahsoka Tano | Test plans, regression suites, QA automation, edge cases |
| DevOps, CI/CD, deployment | Obi-Wan Kenobi | Build pipelines, hosting, infrastructure, deployment automation |
| AI and automation | C-3PO | Prompt engineering, AI-assisted workflows, automation patterns |
| Technical writing | Mon Mothma | Docs, specs, onboarding guides, release notes |
| Scrum and process | Qui-Gon Jinn | Ceremonies, backlog grooming, sprint coordination |
| Session logging | Scribe | Automatic log capture, decision merging, session summaries |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Leia Organa |
| `squad:leia-organa` | Lead work that requires scope, prioritization, or architecture | Leia Organa |
| `squad:lando-calrissian` | Shopify frontend and UI issues | Lando Calrissian |
| `squad:anakin-skywalker` | Spring Boot backend, APIs, and integration issues | Anakin Skywalker |
| `squad:ashoka-tano` | Testing, QA, regression, and acceptance criteria | Ahsoka Tano |
| `squad:obi-wan-kenobi` | DevOps, build pipelines, hosting, deployment | Obi-Wan Kenobi |
| `squad:c-3po` | AI workflow, prompt engineering, automation | C-3PO |
| `squad:mon-mothma` | Documentation and technical writing | Mon Mothma |
| `squad:qui-gon-jinn` | Scrum, process, backlog, ceremonies | Qui-Gon Jinn |

### How Issue Assignment Works

1. When a GitHub issue gets the `squad` label, the **Lead** triages it — analyzing content, assigning the right `squad:{member}` label, and commenting with triage notes.
2. When a `squad:{member}` label is applied, that member picks up the issue in their next session.
3. Members can reassign by removing their label and adding another member's label.
4. The `squad` label is the "inbox" — untriaged issues waiting for Lead review.

### Session Scribe

- Session scribe is enabled. `Scribe` runs automatically after every substantial work batch.
- Scribe merges decision inbox entries into `.squad/decisions.md`, writes session logs, and preserves team history.
- All agents should treat `.squad/decisions.md` as the single source of truth for team decisions.

## Rules

1. Eager by default — spawn all agents who can usefully start work, including anticipatory downstream work.
2. Scribe always runs after substantial work, always in background. Never blocks.
3. Quick facts may be answered directly by the coordinator.
4. When two agents could handle a request, route to the one whose domain is primary.
5. `Team, ...` requests fan-out to relevant agents.
6. Issue label `squad` is the inbox for triage; `squad:{member}` labels assign work.
