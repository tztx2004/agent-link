# Feature-Sliced Design (FSD)

Applies only when the project uses FSD (an `app/ pages/ widgets/ features/ entities/ shared/` layout or the project's instructions say so). Use the `feature-sliced-design` skill for the full rule set; this file keeps the points agents get wrong most often.

## Layers

```
src/
├── app/        # App-wide setup: providers, routing, global styles
├── pages/      # Route-level compositions
├── widgets/    # Self-contained UI blocks composed from features/entities
├── features/   # User interactions and business use cases
├── entities/   # Business domain objects (User, Order, Product…)
└── shared/     # Reusable utilities, UI kit, API clients, config
```

- **Import direction**: `app → pages → widgets → features → entities → shared`. A layer imports only from layers below it.
- **No cross-slice imports** within a layer (e.g. `features/auth` importing from `features/cart`).
- **Public API**: every slice exposes an `index.ts`; outside code imports only through it, never from internal segments.
- **Segments**: `ui/`, `model/`, `api/`, `lib/`, `config/` inside a slice.
- **Keep layers pure**: page-level routing logic belongs in `pages/`, not in a `features/` slice.

## Scaffold

```
features/user-profile/
  ui/UserProfile.tsx          # UI component
  model/useUserProfile.ts     # state and logic
  api/userProfileQueries.ts   # TanStack Query factories
  index.ts                    # public API — export only what consumers need
```

## Checks

When you add or move a slice, scan every slice under the rule, not just the one you touched:

```bash
grep -rn "from '../../features/" src/features/   # cross-slice imports
find src -maxdepth 3 -type d                      # layer/segment placement
```

Report violations as `[VIOLATION]`, `[MISPLACED]`, or `[MISSING]` with the path and the correct location.
