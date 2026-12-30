# Code Style Guidelines

## 1. TypeScript Standards

- **No `any`**: use explicit types; use `unknown` and narrow it with a type guard when the type is truly dynamic.
- **Strict typing**: keep strict null checks on and avoid non-null assertions (`!`). Avoid `as` assertions unless no type guard can express the check.
- **Interfaces vs. types**: use `interface` for component props, public APIs, and object shapes; use `type` for unions, intersections, and primitives.
- **Naming**: components `PascalCase`, functions and variables `camelCase`; `.tsx` files PascalCase, `.ts` files camelCase.

## 2. React Basics

- **Component declaration**: function declarations for components (`export function UserCard(...)`), not `React.FC` or arrow functions. Arrow functions are fine for handlers, hooks, and callbacks.
- **Server-first frameworks (default — Next.js / RSC); skip on Vite SPAs:**
  - **Server Components**: keep them thin; move complex logic to utilities or Server Actions.
  - **Client Components**: use `'use client'` sparingly, at leaf nodes.
  - **Server Actions**: group related actions in an `actions.ts` file with clear async boundaries.
- Patterns beyond these basics live in `react_patterns.md`.

## 3. Styling (default: Tailwind CSS v4)

> Applies when the project uses Tailwind. Projects on Panda CSS follow `panda_css.md` instead, and this section does not apply. Match the Tailwind major version the project actually has installed.

- **Utility-first**: compose styles from utility classes in JSX. Reach for custom CSS only when utilities genuinely cannot express the rule.
- **CSS-first theme**: design tokens live in the CSS `@theme` block (v4). Prefer theme tokens (`text-primary`, `p-4`) over arbitrary values (`text-[#123]`, `p-[13px]`) whenever a token exists.
- **No inline styles**: never use `style={{}}`. Dynamic values that cannot be a utility use a CSS variable or a variant.
- **Conditional classes via `cn()`**: merge or conditionalize classes through `cn()` (clsx + tailwind-merge) — never raw string concatenation or template literals, which break `tailwind-merge` conflict resolution.
- **Variants with `tv()` / `cva`**: use `tailwind-variants` (`tv()`) or `cva` for variant-based components. Keep `base` separate from `variants`; expose variants as explicit props, not boolean soup.
- **Class ordering**: let the Prettier Tailwind plugin order classes rather than ordering by hand.

```tsx
const button = tv({
  base: "rounded-md px-4 py-2 font-semibold",
  variants: {
    variant: { primary: "bg-blue-500 text-white", ghost: "bg-transparent text-blue-500" },
  },
  defaultVariants: { variant: "primary" },
});

function Card({ active, className }: CardProps) {
  return <div className={cn("rounded-xl bg-white p-6 shadow-md", active && "ring-2 ring-blue-500", className)} />;
}
```

## 4. Maintenance & Quality

- **Self-documenting code**: code explains "what"; comments explain "why".
- **Small functions**: keep functions focused on a single task.
- **Loading and error states**: use the framework's conventions — `loading.tsx` / `error.tsx` in the Next.js App Router; per-section `Suspense` + `ErrorBoundary` in Vite SPAs.
