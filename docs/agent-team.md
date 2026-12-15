# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a custom team of agents for Mona's Project Pulse dashboard.

## Orchestrator

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, turns the implementation plan into phases, assigns file scopes, delegates work, checks that the integrated result hangs together, and reports the final outcome.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces a practical plan for the Orchestrator.
- **Definition:** `.github/agents/planner.agent.md`

## Designer

- **Model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard experience, visual hierarchy, accessibility, responsive behavior, and polished styling. The Designer creates the Project Pulse look and feel, including visible project cards, status badges, priority treatment, `.dashboard`, and `.project-card`.
- **Definition:** `.github/agents/designer.agent.md`

## Coder

- **Model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the assigned HTML, CSS, JSON, and runnable support files with clear, testable behavior. For Project Pulse, the Coder builds the dashboard files and the VS Code launch configuration.
- **Definition:** `.github/agents/coder.agent.md`

## How the team builds Project Pulse

The Orchestrator will first get an implementation plan from the Planner, then delegate separate, non-overlapping scopes to the Designer and Coder. The Designer owns the UI and accessibility direction, while the Coder implements the dashboard and launch setup. The Orchestrator will coordinate phases, validate the integrated result, and hand off Mona's completed Project Pulse dashboard.
