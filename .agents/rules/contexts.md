---
description: Contexts — single responsibility, useX pattern
globs: src/contexts/**/*.tsx
alwaysApply: false
---

# Contexts

- **Single Responsibility:** Each context should manage a specific piece of global state.
- **useX Pattern:** Provide a custom hook (e.g., `useAuth`) to access the context.
- **Performance:** Use `useMemo` to stabilize context values.
