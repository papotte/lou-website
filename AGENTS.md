# Agent instructions — FindMyGlasses

## Project overview

I want a mock website that pretends to connect to my "smart" glasses and shows them on a map.

## Using `.agents/`

Material under `.agents/` (rules, optional subagents, optional skills) defines **how AI agents should work in this codebase**. Read those files before large edits; they carry stack- and repo-specific expectations that may go beyond this short summary.

## Stack & dependencies

Use **npm** (or the package manager documented in this repo). To align tooling with the selected guardrails, run:

```bash
npm install -D eslint typescript-eslint globals @eslint/js eslint-plugin-react-refresh eslint-plugin-sonarjs prettier prettier-plugin-tailwindcss @commitlint/cli @commitlint/config-conventional husky
```

## Coding standards

The following guardrails are in place and MUST be respected:

- **ESLint**: Run `npm run lint` before committing.
- **Prettier**: Code must be formatted using Prettier.
- **TypeScript**: Strict type checking is enabled. No `any` types.
- **SonarJS**: Avoid code smells and maintain high cognitive complexity standards.
- **Commitlint**: Use conventional commit messages (e.g. `feat: add login`).
- **Reusability**: Prioritize reusable components. Avoid duplication; use `src/components/ui` (or the repo's equivalent) for primitives.
- **Hooks & Context**: Follow React hook rules; use `useMemo` / `useCallback` where justified; prefer context only when appropriate.
- **Conventions**: Follow this repository's layout and naming—see `.agents/rules/` when sub-agents are enabled.
- **CI/CD**: A GitHub workflow may be active—ensure PRs pass lint and tests before merging.
## Development workflow

1. Implement the change.
2. Run the project’s lint/format and test commands (see README / CI).
3. Run unit tests (`npm test`, `flutter test`, `bin/rails test`, or the documented script).
4. Keep test coverage within project targets.
5. Add or update E2E tests for critical journeys when applicable.
6. Commit using conventional commits when the code-conventions guardrail includes commit message checks.

## Sub-agents (personas)

This repository ships **agent rules and personas** under `.agents/`. Treat them as the primary contract for how assistants should behave here.

- **Rules** (`.agents/rules/`): scoped standards (often `.mdc`)—follow them for matching paths.
- **Subagents** (`.agents/subagents/`): named specialists—read or delegate when the task fits their description.
- **Skills** (`.agents/skills/`): optional playbooks—use when relevant.

If project-specific instructions in `.agents/` conflict with generic stack advice, **prefer `.agents/`**.

