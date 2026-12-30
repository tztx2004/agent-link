# Behavior-Preserving Refactoring

Applies when the task is to restructure existing code without changing what it does: decomposing an oversized component, replacing boolean-prop proliferation with compound components, separating model and UI, removing `useEffect`-derived state, or cleaning up a module before a feature lands.

## Rules

- **Behavior does not change.** No new features, no removed functionality. If a change in behavior seems necessary, stop and report it.
- **Prove it with tests.** If the code has no test covering its observable behavior, write characterization tests first, then refactor. A green run before and after is the evidence.
- **Leaves before parents.** Plan changes in dependency order; refactor leaf units before the components that use them.
- **Route toward shared primitives.** Extract into existing shared hooks, components, and utils before creating new ones.
- **Keep concerns separable.** Type fixes, decomposition, and async optimizations are kept as distinguishable steps so each can be reviewed on its own.

## Typical order

1. Extract types — remove `any`, add type guards.
2. Separate model and UI (`react_patterns.md` §2–3), extract hooks.
3. Flatten conditionals into lookup maps or compound components.
4. Decompose large components; lift shared state into providers.
5. Parallelize independent async work (`Promise.all`) and remove waterfalls.

```tsx
// Before — the same branch repeated
function getMessage(role: string) {
  if (role === "admin") return "Full access granted";
  if (role === "editor") return "Edit access granted";
  return "No access";
}

// After — lookup with a fallback
const ROLE_MESSAGE: Record<string, string> = {
  admin: "Full access granted",
  editor: "Edit access granted",
};
function getMessage(role: string) {
  return ROLE_MESSAGE[role] ?? "No access";
}

// Class names from lookups still go through cn() (style_guidelines.md §3)
const STATUS_COLOR: Record<Status, string> = { active: "bg-green-600", inactive: "bg-gray-400" };
const className = cn(STATUS_COLOR[status], SIZE_TEXT[size]);
```

## Checks

Type-check, lint, and run the related tests before and after. For every pattern the refactor claims to remove, grep the changed files and show the empty result.
