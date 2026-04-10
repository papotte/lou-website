---
description: Components — DRY, SOLID, reuse ui/ primitives, composition
globs: src/components/**/*.tsx
alwaysApply: false
---

# Components

- **DRY:** Reuse primitives from `src/components/ui/` (Button, Dialog, Table, Input, etc.). Use `cn()` from `@/lib/utils` and CVA where the project already uses them.
- **SOLID:** Single responsibility; keep components small and composable.
- **Composition:** Prefer composition over inheritance.
- **Path alias:** Use `@/` for imports (e.g. `@/components/ui/button`).
- **Existing patterns:** Data tables use **`columns.tsx` + `data-table.tsx`** wired from a page. **Create/edit flows use dialogs.** Check `src/components/ui/` and feature folders (e.g. `components/farms/`, `components/measures/`) — don’t duplicate UI patterns.

Reference `src/components/ui/` and feature components under `src/components/` for conventions.