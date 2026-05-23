# memory.md — Project Identity (always loaded)

## Project
- **Name**: [YourAppName]
- **Type**: Full-stack web app
- **Monorepo layout**: `/frontend` (React/Vite) · `/backend` (Express) · `/docs` (shared md files)

## Tech stack
- Frontend: React 18, Vite, TypeScript, Tailwind CSS, React Router v6
- State: Zustand (global) · React Query (server state) · local useState (component-only)
- Forms: React Hook Form + Zod validation
- Testing: Vitest, React Testing Library, MSW
- Backend: Node.js, Express, MongoDB, Mongoose
- Auth: JWT (access + refresh tokens)

## Naming conventions
- Components: PascalCase (`UserCard.tsx`)
- Hooks: camelCase prefixed with `use` (`useAuthUser.ts`)
- Stores: camelCase suffixed with `Store` (`authStore.ts`)
- API functions: camelCase, verb-first (`fetchUsers`, `createOrder`)
- Files: kebab-case for non-component files (`api-client.ts`)
- Constants: SCREAMING_SNAKE_CASE

## Absolute constraints (never break these)
- No `any` types — use `unknown` and narrow, or define a proper interface
- No inline styles — Tailwind classes only
- No direct DOM manipulation — always go through React state
- No API calls inside components — use hooks or React Query
- No `.then()` chains — always async/await
- Every new component must have a named export AND a default export
- Never commit `.env` files
