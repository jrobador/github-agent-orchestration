# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard that helps Mona's contributors see which projects are active, who owns them, their status, recent activity, priority or risk, and a short contributor-friendly summary. The app must open as a dashboard from the **Run Project Pulse Dashboard** VS Code launch configuration.

## File assignments

| File | Owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder | Create the accessible page structure, load the project data, and render each project's name, owner, status, recent activity, priority, and summary in a project card. Link `styles.css` and use the `.dashboard` and `.project-card` hooks. |
| `app/styles.css` | Designer | Define the responsive visual system and polished card layout, including readable spacing and typography, visible status badges, clear priority treatment, contrast, rounded corners, and shadows. Include `.dashboard` and `.project-card` selectors. |
| `app/project-data.json` | Coder | Supply a top-level `projects` array with representative entries. Each entry must include `name`, `owner`, `status`, `recentActivity`, and `priority`, plus a short contributor-friendly summary for the dashboard. |
| `.vscode/launch.json` | Coder | Add strict JSON for **Run Project Pulse Dashboard**, serving from `${workspaceFolder}/app` and opening `index.html` rather than a directory listing. Use a deterministic local preview command and URL. |

## Agent responsibilities

- **Orchestrator:** Own the workflow, give the Designer and Coder these non-overlapping file scopes, pass the shared contracts below to both, sequence dependent integration, and verify and report the finished dashboard.
- **Planner:** Define implementation phases, dependencies, file ownership, edge cases, and validation expectations before the build begins.
- **Designer:** Own `app/styles.css` and specify the visual hierarchy, accessible and responsive treatment, and CSS hooks required by the page. Coordinate the agreed class names with the Coder without editing the Coder-owned files.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; implement the agreed markup/data contract, connect the stylesheet and data, and configure the runnable preview.

## Shared contracts and assumptions

- Keep this a static HTML, CSS, and JSON app; do not introduce a backend or build tooling.
- Use a top-level `projects` array. The page fetches `project-data.json` relative to `index.html`, so the preview must serve the `app/` directory.
- Each project card uses `.project-card`; the page's main dashboard container uses `.dashboard`. The Designer and Coder should agree on any additional hooks before parallel implementation.
- Display every required field, including the contributor-friendly summary, in an easy-to-scan card. Use semantic HTML, keyboard-accessible controls if any are added, and sufficient text/background contrast.
- Configure the preview to open `http://localhost:5500/index.html` (or an equivalent URL derived from the chosen port), not the server root.

## Dependencies and sequence

1. The Orchestrator shares the fixed data schema, required page fields, and CSS hooks with the Designer and Coder before they start.
1. The Designer can implement `app/styles.css` in parallel with the Coder creating `app/project-data.json` and the initial `app/index.html` structure because the file scopes do not overlap and the shared hooks are fixed.
1. The Coder must ensure the page's data rendering matches the JSON schema and the class names styled by the Designer. If the agreed contract changes, reconcile it before integration rather than allowing mismatched implementations.
1. The Coder can create `.vscode/launch.json` in parallel with those app files; its required `cwd` and entry URL are fixed by the plan. Run and integration validation must wait until all four assigned files exist.
1. The Orchestrator integrates the work, resolves any contract mismatch, then performs the runtime smoke test and final handoff.

## Parallel work decisions

- **Parallel:** Designer styles `app/styles.css`; Coder builds `app/index.html` and `app/project-data.json`; Coder configures `.vscode/launch.json`. These assignments do not overlap, and the agreed selectors, schema, app root, and preview URL provide the coordination contract.
- **Sequential:** Agree on the shared contracts before implementation; validate integration only after all files are complete; fix any mismatch before running the final preview check.

## Validation expectations

- Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
- Parse `app/project-data.json` and confirm it has a `projects` array whose entries contain `name`, `owner`, `status`, `recentActivity`, `priority`, and a contributor-friendly summary.
- Check that `app/index.html` has the exact title **Project Pulse**, links `styles.css`, loads `project-data.json`, and renders visible `.project-card` elements with each required field.
- Check that `app/styles.css` defines `.dashboard` and `.project-card` and provides polished, responsive styling with status/priority distinction, readable spacing, `border-radius`, and `box-shadow`.
- Parse `.vscode/launch.json` as strict JSON. Confirm the configuration is named **Run Project Pulse Dashboard**, serves from `app/`, and opens `index.html` at the local server URL rather than showing a directory listing.
- Launch the preview and verify the browser displays the dashboard, cards, and loaded data without console or fetch errors; stop the preview server after the smoke test.
