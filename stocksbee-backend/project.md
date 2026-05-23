# project.md — Product Goals (always loaded)

## What we're building
[One paragraph describing the product — who uses it, what problem it solves]

## User personas
- **[Persona A]**: [role, main goal, key pain point]
- **[Persona B]**: [role, main goal, key pain point]

## MVP feature list
- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3

## Out of scope (v1)
- Feature X
- Feature Y

## Key screens / routes
| Route | Screen | Auth required |
|-------|--------|---------------|
| `/` | Landing / dashboard | No |
| `/login` | Login | No |
| `/dashboard` | Main app | Yes |
| `/[resource]` | [Resource] list | Yes |
| `/[resource]/:id` | [Resource] detail | Yes |

## Definition of done (per feature)
1. Component renders without console errors
2. Loading and error states handled
3. Mobile responsive (sm: breakpoints)
4. At least one RTL smoke test passing
5. No TypeScript errors (`tsc --noEmit` clean)
