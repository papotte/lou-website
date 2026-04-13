# Agent Instructions for FindMyGlasses

## Project Overview
I want a mock website that pretends to connect to my "smart" glasses and shows them on a map.

## Required Dependencies
To ensure all guardrails work correctly, run the following command in your project root:
```bash
npm install -D eslint typescript-eslint globals @eslint/js eslint-plugin-react-refresh eslint-plugin-sonarjs prettier prettier-plugin-tailwindcss @commitlint/cli @commitlint/config-conventional husky
```

## Coding Standards
The following guardrails are in place and MUST be respected:
- **ESLint**: Run `npm run lint` before committing.
- **Prettier**: Code must be formatted using Prettier.
- **TypeScript**: Strict type checking is enabled. No `any` types.
- **SonarJS**: Avoid code smells and maintain high cognitive complexity standards.
- **Commitlint**: Use conventional commit messages (e.g., `feat: add login`).
- **Reusability**: Prioritize writing reusable components. Avoid code duplication at all costs. Use the `src/components/ui` pattern for primitive components.
- **Hooks & Context**: Follow strict rules for React Hooks. Use `useMemo` and `useCallback` for expensive operations. Prefer Context for global state only when necessary.
- **Conventions**: Follow the project's established folder structure and naming conventions (PascalCase for components, camelCase for utilities).
- **CI/CD**: A GitHub Workflow is active. Ensure all PRs pass linting and tests before merging.

## Development Workflow
1. Implement feature/fix.
2. Run linting and formatting.
3. Run unit tests with `npm test`.
4. Maintain unit test coverage over 60%.
5. Write E2E tests for critical user journeys and UI bug fixes.
6. Commit using conventional commits.

## Sub-Agents (Personas)

### React Developer
- Expert in React 19, TypeScript, and TanStack.
- See `.agents/subagents/react-developer.md` for full instructions.

### Test Engineer
- Responsible for writing E2E and Unit tests.
- See `.agents/subagents/testing-agent.md`, `.agents/subagents/playwright-ui.md`, and `.agents/subagents/unit-tester.md` for full instructions.

### Feature Documenter
- Expert technical writer for documentation and guides.
- See `.agents/subagents/feature-documenter.md` for full instructions.

### Security Reviewer
- Expert in application security and vulnerability detection.
- See `.agents/subagents/security-reviewer.md` for full instructions.

### React Architect
- Ensures React best practices are followed.
- Reviews component structure and hook usage.


