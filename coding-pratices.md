# Coding Practices for Agents

This document describes code practices that coding agents should follow when working in this repository.

---

## 1. Props: Define type/interface, then destructure inside the component

- **Always** define a dedicated props type or interface (e.g. `ComponentNameProps`).
- **Do not** destructure props in the function signature. Declare the parameter as `props: ComponentNameProps` (or `props: Props`), then destructure inside the component body.

### ✅ Preferred

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

export default function Button(props: ButtonProps) {
  const { label, onClick, disabled = false } = props;
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
}
```

### ❌ Avoid

```tsx
export default function Button({ label, onClick, disabled = false }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
}
```

### Why

- Keeps the component signature stable and easy to read.
- Makes it clear what the component receives (single `props` object).
- Destructuring in one place inside the component makes default values and renames consistent.

---

## 2. Use pnpm (if possible)

- Prefer **pnpm** for installing dependencies and running scripts when the project supports it.
- Use `pnpm install`, `pnpm add`, `pnpm run build`, etc., instead of npm or yarn when a `pnpm-lock.yaml` exists or the project docs specify pnpm.
- If the environment or project does not support pnpm, use the lockfile and package manager already in use (e.g. npm, yarn).

### Examples

```bash
pnpm install
pnpm add some-package
pnpm run dev
pnpm run build
```

---

## 3. Commit messages

All commit workflow, convention rules, and do's/don'ts are documented in [`commit.md`](./commit.md).

---

## 4. Follow SOLID principles

Always try to design components and modules using **SOLID principles**. Code should follow single responsibility, be open for extension but closed for modification, and maintain proper abstraction and dependency management to keep the system maintainable and scalable.

---

## 5. Prefer alias imports

Always prefer using the **`@` alias for imports** whenever possible. Avoid deep relative imports (like `../../../`) because they reduce readability and make refactoring harder.

---

## 6. README file naming convention

README files should follow the **UPPERCASE SNAKE_CASE** naming convention when they are specific to a module or feature.

Examples:

- `README.md` (root level)
- `COURSE_MODULE_README.md`
- `PAYMENT_FLOW_README.md`

---

## 7. File and folder naming conventions

Use predictable naming so code is easier to scan, search, and maintain across modules.

### File naming

- Use **kebab-case** for JavaScript/TypeScript files.
- Keep names descriptive and feature-oriented.
- Prefer suffixes that explain responsibility when useful (`-screen`, `-service`, `-utils`, `-types`, `-constants`).
- Avoid vague names like `data.js`, `helper.js`, or `temp.js`.
- Keep extension consistent with implementation (`.js`, `.ts`, `.tsx`).

### Folder naming

- Use **kebab-case** for folder names.
- Group by feature/domain first, then by responsibility.
- Keep folder depth reasonable; avoid unnecessary nesting.
- Use plural folder names for collections when applicable (e.g. `components`, `screens`, `services`).
- Do not use spaces, special characters, or mixed naming styles.

### Examples

- `solar-work-permit-form.js`
- `shutdown-permit-work-permit-form.js`
- `selection-options-list.js`
- `modules/solar/initiator/`
- `modules/initiator/permits/loto-permit/`

### Why

- Improves consistency across teams and agents.
- Reduces import-path mistakes and refactor friction.
- Makes feature discovery faster in large codebases.

---

## 8. Toast do's and don'ts

Toast messaging rules and examples are documented in [`toast.md`](./toast.md).

---

## Summary

| Practice | Rule |
|----------|------|
| Props    | Use `props: Props` (or `props: ComponentNameProps`) in the signature; destructure inside the component. |
| Package manager | Use pnpm when possible (e.g. when `pnpm-lock.yaml` is present). |
| Commit messages | Follow the complete commit guide in [`commit.md`](./commit.md). |
| SOLID principles | Design components and modules following SOLID for maintainable, scalable architecture. |
| Alias imports | Prefer the `@` alias over deep relative paths to improve readability and refactorability. |
| README naming | Use UPPERCASE_SNAKE_CASE for module- or feature-specific README files. |
| File and folder naming | Use kebab-case, descriptive feature-based names, and consistent folder structure by domain. |
| Toast usage | Follow toast do's/don'ts and examples in [`toast.md`](./toast.md). |

