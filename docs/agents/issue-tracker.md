# Issue tracker: Seeds + Mulch

Issues, specs, and plans for this repo live git-natively in **Seeds** (`seeds`, `.seeds/`), which also provides dependency-graph analysis, topological triage ranking, and parallel track planning over `.seeds/`, and **Mulch** (`mulch`, `.mulch/`) recording structured expertise, decisions, failure resolutions, and session outcomes.

Never hand-edit `.seeds/*.jsonl` or `.mulch/expertise/*.jsonl`; always use the `seeds` and `mulch` CLIs (which handle file locking, schema validation, and deduplication).

## Session lifecycle

- **Start of session**: run `seeds prime` and `mulch prime` (or `mulch prime --files <paths...>`) to load tracker workflow rules and relevant expertise records; run `seeds triage --format json` (or `seeds graph --open-only`) when selecting or ordering ready work.
- **Before finishing**: close or file follow-up seeds (`seeds close`, `seeds create --from <id>`), record durable learnings or decisions in Mulch (`mulch learn`, `mulch record <domain> ... --evidence-seeds <id>`), and commit state changes when appropriate (`seeds sync`, `mulch sync`).

## Conventions (Seeds `seeds`)

- **Create an issue**: `seeds create --title "..." --type <task|bug|feature|epic> --priority <0-4> --description "..." --labels "l1,l2"`. Add `--from <id>` for non-blocking provenance when discovered while working on `<id>`.
  - For `/triage` category roles, use label `bug` (with `--type bug`) or `enhancement` (with `--type feature`).
- **Read an issue**: `seeds show <id> --format json` (or `seeds show <id> --format table`).
- **List / filter issues**:
  - Open / active: `seeds list --status open --format json`, `seeds list --status in-progress --format json`
  - Ready (open with no unresolved blockers): `seeds ready --format json`
  - Unlabeled: `seeds list --unlabeled --format json`
  - By label: `seeds list --label <label> --format json` (all labels) or `seeds list --label-any <l1>,<l2> --format json` (any label)
  - Search: `seeds search "<query>" --format json`
- **Claim work**: `seeds update <id> --claim --as <agent>` (atomically transitions `open` -> `in_progress` and sets `assignee`; fails if already claimed).
- **Apply / remove labels**: `seeds label add <id> <label>` and `seeds label rm <id> <label>` (or `seeds update <id> --add-label ... --remove-label ...`).
- **Comment / append triage notes or agent briefs**: Seeds stores issue text in `description` rather than a separate comments collection. Read the existing `description` via `seeds show <id> --format json`, append a dated section (`## Triage Notes`, `## Agent Brief`, or `## Comments`) preserving prior content, and write back with `seeds update <id> --description "..."`.
- **Parent-child (specs & plans)**: create the parent spec/epic with `seeds create --type epic ...`. Manage ordered child tickets with `seeds plan create <epic-id>` + `seeds plan adopt <plan-id> <child-ids...>` (or spawn children directly via `seeds plan submit <epic-id>`), and pass `--from <epic-id>` when creating children manually.
- **Blocking / dependencies**: `seeds dep add <child-id> <blocker-id>` (or `seeds block <child-id> --by <blocker-id>`); remove with `seeds dep rm <child-id> <blocker-id>` (or `seeds unblock <child-id>`). Inspect via `seeds dep list <id>` and `seeds blocked --format json`. `seeds ready` automatically excludes blocked issues.
- **Close**: append any final summary to `description` if needed, then `seeds close <id> --reason "..."`.
- **Commit tracker changes**: `seeds sync` stages and commits `.seeds/`.

## Graph analysis & prioritization (Seeds graph commands)

Run these from the checkout whose `.seeds/` you want to inspect:

- **Rank ready work**: `seeds triage --format json [--limit <n>]` — ranks unblocked issues using PageRank, betweenness centrality, and critical-path length. Use this when answering "what's ready for agents to pick up?" or choosing the highest-leverage next ticket.
- **Inspect dependency trees & bottlenecks**:
  - `seeds graph --open-only` (or `--format json` / `--dot`) — dependency tree of open issues
  - `seeds graph --critical-path` — longest dependency chain
  - `seeds graph --bottlenecks` — high-betweenness blockers holding up downstream work
- **Plan parallel execution tracks**: `seeds tracks --format json` — partitions work into independent parallel tracks (ideal before dispatching disjoint Orca workers).
- **Audit priority vs. topology**: `seeds priority --format json` — flags issues whose `P0`–`P4` priority under-weights their blocking impact in the graph.
- **Validate graph health & metrics**: `seeds insights --format json` — checks cycles, density, articulation points, slack, and centrality metrics after decomposing specs into tickets.
- **Board & history views**: `seeds kanban --format json` for status columns; `seeds diff --format json [<git-ref>]` to compare graph state against a prior git ref.

## Expertise & outcome tracking (Mulch `mulch`)

- **Query prior context**: `mulch prime`, `mulch prime --domain <domain> --render markdown`, or `mulch search "<query>"`.
- **Record insights / decisions / failures**:
  `mulch record <domain> --type <convention|pattern|failure|decision|reference|guide> --description "..." --evidence-seeds <id>`
  (for `decision`, prefer `--title "..." --rationale "..."`; for `failure`, provide `--description "..." --resolution "..."`).
- **Commit expertise changes**: `mulch sync` validates, stages, and commits `.mulch/`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Pull requests are managed through `gh-ops` and repository PR workflows rather than Seeds triage.)_

## When a skill says "publish to the issue tracker"

Create the issue(s) in Seeds via `seeds create` (wiring any parent plan via `seeds plan` and blockers via `seeds dep add`). When publishing a multi-ticket dependency graph (e.g. `/to-tickets`), run `seeds insights --format json` and `seeds priority --format json` to verify there are no dependency cycles and priorities align with critical-path blockers. Record accompanying domain or tactical decisions in Mulch with `--evidence-seeds <id>`, and sync `.seeds/` / `.mulch/` per repository commit rules.

## When a skill says "fetch the relevant ticket"

Read it with `seeds show <id> --format json` (and check linked Mulch records with `mulch search <id>` and dependency context with `seeds dep list <id>` / `seeds graph --open-only`).

## Wayfinding operations

Used by `/wayfinder`. The **map** is an epic seed + plan with **child** seeds as tickets.

- **Map**: `seeds create --type epic --labels wayfinder:map --title "..." --description "..."`, paired with `seeds plan create <map-id>` to track child ordering.
- **Child ticket**: `seeds create --type task --labels wayfinder:<type> --from <map-id> --title "..." --description "..."` (`wayfinder:research` / `wayfinder:prototype` / `wayfinder:grilling` / `wayfinder:task`), adopted into the map plan via `seeds plan adopt <plan-id> <child-id>`.
- **Blocking**: `seeds dep add <child-id> <blocker-id>` (verify acyclic structure and critical path with `seeds graph --open-only --critical-path` / `seeds insights --format json`).
- **Frontier query**: inspect `seeds plan show <map-id> --json` alongside `seeds ready --label-any wayfinder:research,wayfinder:prototype,wayfinder:grilling,wayfinder:task --format json` and `seeds triage --format json` (or `seeds tracks --format json` when fanning out parallel tracks); pick the first open, unblocked, unassigned (`status == "open"` and no `assignee`) child by plan order (breaking ties by `seeds triage` score).
- **Claim**: `seeds update <id> --claim --as <agent>`, the session's first write.
- **Resolve**: append the answer under `## Answer` in the child's description (`seeds update <id> --description "..."`), close with `seeds close <id> --reason "<gist>"`, append a context pointer under `## Decisions so far` on `<map-id>`, and record durable learnings in Mulch (`mulch record <domain> ... --evidence-seeds <id>`).
