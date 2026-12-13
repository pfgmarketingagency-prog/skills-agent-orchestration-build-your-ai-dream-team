# Project Pulse Dashboard Implementation Plan

> **Planning only:** This document defines the implementation approach for Mona’s Project Pulse dashboard. The application must **not be built during this planning phase**. The Orchestrator will use this plan to coordinate the Designer and Coder in later phases.

## Summary

Project Pulse will be a lightweight, static dashboard for contributors. It will provide an at-a-glance view of active projects, owners, statuses, recent activity, and priority or risk levels through accessible, responsive project cards.

The implementation will use plain HTML, CSS, and JSON. No frontend framework or package installation is required. The dashboard will run through a deterministic VS Code launch configuration using Python’s built-in HTTP server.

## Dashboard Goal

Help contributors quickly answer:

- Which projects are active?
- Who owns each project?
- What is each project’s current status?
- What activity happened recently?
- Which projects have higher priority or risk?
- What is the short contributor-friendly summary of each project?

The first rendered view must clearly be a polished **Project Pulse** dashboard, not a server directory listing.

## Ordered Implementation Phases

### Phase 1: Confirm scope and handoff

**Owner:** Orchestrator
**Files:** None modified

1. Confirm this plan and the required file boundaries.
2. Provide the Designer with the UX and visual responsibilities below.
3. Provide the Coder with the implementation and runtime responsibilities below.
4. Ensure no agent modifies files outside its assigned scope.

**Dependency:** Must complete before implementation begins.

---

### Phase 2: Define the visual and accessibility direction

**Owner:** Designer
**Assigned files:** `app/index.html`, `app/styles.css`

The Designer should establish or implement:

- Clear Project Pulse title and introductory context.
- Strong information hierarchy for project name, owner, status, activity, and priority.
- Accessible semantic HTML, labels, headings, and meaningful text alternatives where applicable.
- Visible project cards using the `project-card` class.
- Status badges with sufficient contrast and text that does not rely on color alone.
- Clear priority or risk treatment.
- Readable spacing, typography, borders, rounded corners, and shadows.
- Responsive card layout for narrow and wide screens.
- Deterministic styling hooks including `.dashboard` and `.project-card`.
- A first viewport that visibly resembles a dashboard rather than an unstyled data dump.

The Designer must report design decisions, accessibility considerations, files touched, and validation recommendations to the Orchestrator.

**Dependency:** The Designer’s decisions should be available before final Coder integration. If the Designer directly edits implementation files, the Coder must work from that result rather than overwrite it.

---

### Phase 3: Create the project data contract

**Owner:** Coder
**Assigned file:** `app/project-data.json`

Create valid JSON with a top-level `projects` array. Each project object must include:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

Include multiple representative projects so the dashboard demonstrates its card layout. Values should be contributor-friendly and consistent with the visual treatment defined by the Designer.

The Coder should ensure:

- The JSON is strictly valid.
- Required fields are present for every project.
- Values are non-empty and readable.
- Status and priority values are predictable enough for deterministic rendering and styling.
- No secrets, credentials, or environment-specific data are included.

**Dependency:** The data contract must be agreed before the final HTML rendering logic is completed. This phase can run in parallel with initial CSS design.

---

### Phase 4: Implement the dashboard frontend

**Owner:** Coder, incorporating Designer direction
**Assigned file:** `app/index.html`

Implement the static dashboard page so that it:

- Uses the exact title **Project Pulse**.
- References `styles.css`.
- References or loads `project-data.json`.
- Renders visible project cards from the projects data.
- Uses the class `project-card` for each project card.
- Displays each project’s `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Uses semantic, accessible markup.
- Handles loading and data errors explicitly and informatively where client-side loading is used.
- Avoids displaying a directory listing or requiring a build step.

If JavaScript is used to fetch the JSON, it must work when served over HTTP and should present a useful fallback/error state if the data cannot be loaded. The implementation must not assume that opening the HTML directly via `file://` will support JSON loading.

**Dependencies:**

- Depends on the data shape from Phase 3.
- Depends on the Designer’s information hierarchy and accessibility direction.
- Must be coordinated with the CSS selectors from Phase 2.

---

### Phase 5: Finalize dashboard styling

**Owner:** Designer, with Coder integration as needed
**Assigned file:** `app/styles.css`

Finalize the visual system for the HTML structure and data states.

Required characteristics include:

- `.dashboard` selector.
- `.project-card` selector.
- `border-radius`.
- `box-shadow`.
- Responsive layout behavior.
- Readable contrast and spacing.
- Distinct but accessible status and priority treatments.
- Styling for loading, empty, and error states if those states are implemented in HTML.

**Dependency:** Must follow the final DOM/class structure in `app/index.html`. If Designer and Coder both need to modify this file, their work must be sequential and explicitly handed off to avoid conflicts.

---

### Phase 6: Add the runnable VS Code configuration

**Owner:** Coder
**Assigned file:** `.vscode/launch.json`

Create strict JSON with no comments. Add a configuration named:

> `Run Project Pulse Dashboard`

The configuration must:

- Serve from `${workspaceFolder}/app`.
- Use `python3 -m http.server 5500`.
- Open `index.html`, not the app directory root.
- Use `serverReadyAction` to open:
  `http://localhost:%s/index.html`.
- Avoid exposing a directory listing as the primary launch result.
- Use deterministic command, port, working-directory, and URL settings.

**Dependency:** Can be created in parallel with frontend implementation because it depends only on the known app directory and launch contract. Runtime verification must occur after all app files exist.

---

### Phase 7: Integrated validation and handoff

**Owner:** Orchestrator, with Designer and Coder reports
**Files reviewed:** All assigned files

1. Review the plan against the completed implementation.
2. Confirm all four required files exist.
3. Validate JSON syntax and launch configuration syntax.
4. Inspect the rendered page using the launch configuration.
5. Confirm the browser opens `index.html`, not a directory listing.
6. Confirm visible cards and all required fields.
7. Confirm responsive and accessibility expectations.
8. Record files changed, checks run, unresolved risks, and any limitations.

**Dependency:** Must run after Phases 2–6 are complete.

## Exact File Assignments

| File | Primary owner | Responsibilities |
|---|---|---|
| `app/index.html` | Coder, guided by Designer | Page structure, exact Project Pulse title, stylesheet/data references, accessible dashboard markup, visible `project-card` elements, rendering of all required project fields, loading/error handling |
| `app/styles.css` | Designer | Dashboard visual design, responsive layout, spacing, typography, status/priority treatment, `.dashboard`, `.project-card`, `border-radius`, and `box-shadow` |
| `app/project-data.json` | Coder | Valid top-level `projects` array and complete `name`, `owner`, `status`, `recentActivity`, and `priority` values for every project |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named `Run Project Pulse Dashboard`, serving `${workspaceFolder}/app` with Python HTTP server on port 5500 and opening `index.html` |

No agent should modify `docs/project-pulse-plan.md` during implementation unless explicitly asked to update the plan.

## Designer Responsibilities

The Designer is responsible for:

- Translating the dashboard goal into a clear information hierarchy.
- Defining the card layout and responsive behavior.
- Ensuring status and priority are easy to scan.
- Applying accessible contrast, typography, spacing, and semantic structure.
- Providing or implementing polished styling rather than a bare HTML page.
- Maintaining deterministic selectors required by the exercise.
- Coordinating CSS assumptions with the final HTML structure.
- Reporting design decisions, files touched, validation results, and remaining risks.

The Designer must remain within the file scope assigned by the Orchestrator.

## Coder Responsibilities

The Coder is responsible for:

- Implementing the static dashboard behavior and data contract.
- Keeping control flow clear, deterministic, and testable.
- Ensuring all required project fields are rendered.
- Providing explicit loading, empty, and data-error behavior where applicable.
- Creating `.vscode/launch.json` when assigned.
- Using strict JSON without comments for the launch configuration.
- Validating HTML references, JSON syntax, and runtime behavior.
- Reporting files changed, checks run, and remaining risks.

The Coder must not change design-only files unless the Orchestrator explicitly assigns them.

## Dependencies

1. The dashboard data contract must be established before final rendering logic is validated.
2. HTML class names and semantic structure must align with the CSS selectors.
3. CSS finalization depends on the final HTML structure.
4. The launch configuration depends on the fixed `app/` directory and `index.html` entry point.
5. Runtime validation depends on all app files and `.vscode/launch.json` being present.
6. Agents must not concurrently edit the same file unless the Orchestrator explicitly sequences and reconciles the work.

## Parallel Work

The following work can run in parallel after Phase 1:

- Designer’s initial visual/accessibility design for `app/index.html` and `app/styles.css`.
- Coder’s creation of `app/project-data.json`.
- Coder’s creation of `.vscode/launch.json`.

These tasks have separate primary file scopes and do not require the completed dashboard to begin.

## Sequential Work

The following work must be sequential:

1. Planning and scope confirmation before implementation.
2. Data contract definition before final data-driven rendering validation.
3. Designer/Coder handoff before finalizing `app/index.html`.
4. HTML structure before final CSS integration.
5. All implementation before integrated runtime validation.
6. Runtime validation before final handoff reporting.

If both Designer and Coder edit `app/index.html` or `app/styles.css`, they must do so in separate phases with an explicit handoff to prevent conflicting changes.

## Edge Cases and Risks

- **JSON loading from `file://`:** Browser security may block `fetch()` for local JSON. Validate through the configured HTTP server.
- **Missing or malformed JSON:** Show a readable error state rather than leaving an empty dashboard.
- **Empty `projects` array:** Show an informative empty-state message.
- **Missing project fields:** Avoid rendering undefined text; use safe fallbacks or report invalid data.
- **Long names or activity text:** Ensure cards wrap without breaking the layout.
- **Narrow screens:** Prevent horizontal scrolling and preserve readable card content.
- **Low contrast or color-only status:** Use text labels and accessible contrast in addition to color.
- **Directory listing launch:** Ensure the URL ends in `/index.html`.
- **Port conflicts:** Port 5500 may already be occupied; report this as an environment issue rather than changing the agreed deterministic configuration without approval.
- **Strict JSON requirements:** Do not include comments or trailing commas in `project-data.json` or `.vscode/launch.json`.
- **Scope conflicts:** Designer and Coder must not overwrite each other’s work without an explicit handoff.
- **No framework assumptions:** Do not introduce npm dependencies or a build pipeline unless the Orchestrator approves a scope change.

## Validation Expectations

### Static validation

- Confirm these files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Parse `app/project-data.json` with `python3 -m json.tool`.
- Parse `.vscode/launch.json` with `python3 -m json.tool`.
- Confirm the data has a top-level `projects` array.
- Confirm every project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Confirm `index.html` contains:
  - `Project Pulse`
  - `styles.css`
  - `project-data.json`
  - `project-card`
  - `status`
  - `recentActivity`
  - `priority`
- Confirm `styles.css` contains:
  - `.dashboard`
  - `.project-card`
  - `border-radius`
  - `box-shadow`
- Confirm `launch.json` contains:
  - `Run Project Pulse Dashboard`
  - `index.html`
  - the app working directory
  - the Python HTTP server command
  - the `serverReadyAction` URL pattern

### Runtime validation

- Start **Run Project Pulse Dashboard** from VS Code Run and Debug.
- Confirm the browser opens `http://localhost:5500/index.html`.
- Confirm the Project Pulse dashboard is displayed immediately.
- Confirm multiple project cards are visible.
- Confirm owner, status, recent activity, and priority are readable on each card.
- Confirm the page does not show a directory listing.
- Resize the viewport to verify responsive behavior.
- Check keyboard navigation and visible focus.
- Check status and priority readability without relying solely on color.
- Stop the preview server after validation.

### Reporting validation

The Orchestrator’s final report should identify:

- Orchestrator, Planner, Designer, and Coder participation.
- How this plan was applied.
- Designer contributions.
- Coder implementation.
- Files changed.
- Static and runtime checks completed.
- Remaining risks or limitations.

## Open Questions

- Should the initial dashboard use only static HTML generated from known data, or should it fetch and render the JSON dynamically? The implementation should choose one approach explicitly; dynamic loading requires tested loading and error states.
- Are there preferred brand colors or typography beyond the repository’s current exercise brief? No existing product style guide was found, so the Designer should choose an accessible, polished visual system.
- Should priority values be limited to a fixed vocabulary such as `Low`, `Medium`, and `High`? A constrained vocabulary is recommended for deterministic styling, but the exact labels should be confirmed before implementation.
- Is browser-based visual validation available in the learner’s Codespace? If not, complete all static checks and document runtime validation as pending rather than claiming it passed.

## Completion Boundary

This document is the complete implementation plan only. **Do not create or modify the dashboard files during the planning phase.** Implementation begins only when the Orchestrator delegates the later Designer and Coder phases.
