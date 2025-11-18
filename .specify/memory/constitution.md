<!--
  Sync Impact Report
  ==================
  Version Change: NONE → 1.0.0 (initial constitution)

  Changes:
  - Created initial constitution for Next.js 16 App Router project
  - Established 5 core principles for modern React/Next.js development
  - Defined Next.js-specific technical standards
  - Set testing and quality gates

  Templates Status:
  ✅ plan-template.md - Constitution Check section present, aligns with principles
  ✅ spec-template.md - Mandatory sections align with user-centric approach
  ✅ tasks-template.md - Task phases align with component-first, testing principles

  Follow-up Items: None
-->

# SpecKit Demo Constitution

## Core Principles

### I. Component-First Architecture

All features MUST be built as composable React components following the Single
Responsibility Principle. Each component must be:

- **Self-contained**: Manage its own state and side effects
- **Reusable**: Designed for multiple contexts, not single-use scenarios
- **Testable**: Can be tested in isolation without mounting entire app
- **Documented**: Include JSDoc comments explaining props, behavior, and usage

Components should follow the App Router conventions: Server Components by
default, Client Components only when interactivity or browser APIs required.

**Rationale**: Modular components reduce coupling, enable parallel development,
simplify testing, and support incremental feature delivery.

### II. Type Safety (NON-NEGOTIABLE)

TypeScript MUST be used with strict mode enabled. All code must:

- **Type all props and state**: No implicit `any` types allowed
- **Define interfaces**: Reusable types in dedicated type definition files
- **Validate external data**: Use Zod or similar for runtime type validation
- **Zero type errors**: Build must pass `tsc --noEmit` before commits

**Rationale**: Type safety catches bugs at compile time, serves as living
documentation, and enables safer refactoring. In a Next.js project with
Server and Client Components, types prevent data serialization errors.

### III. Server-First Rendering

Leverage Next.js App Router's server-first architecture. Follow these rules:

- **Default to Server Components**: Only use `"use client"` when necessary
- **Data fetching on server**: Use async Server Components for data loading
- **Minimize client JavaScript**: Ship less code to browser for better performance
- **Progressive enhancement**: Core functionality works without JavaScript

**When to use Client Components**:
- Interactive elements (onClick, onChange, etc.)
- Browser APIs (localStorage, geolocation, etc.)
- React hooks (useState, useEffect, useContext)
- Third-party libraries requiring client-side execution

**Rationale**: Server Components reduce bundle size, improve initial load
performance, enable better SEO, and simplify data fetching patterns.

### IV. Testing Strategy

Testing is REQUIRED but pragmatic. Follow this hierarchy:

1. **Integration tests for user flows** (highest priority)
   - Test critical user journeys end-to-end
   - Use Testing Library for component integration tests
   - Focus on user behavior, not implementation details

2. **Unit tests for business logic**
   - Pure functions, utilities, data transformations
   - Edge cases and error handling
   - Skip trivial code (simple getters, constants)

3. **Type checking as first-line defense**
   - TypeScript catches many bugs before tests needed
   - Prefer types over runtime assertions where possible

**NOT required**:
- 100% code coverage (aim for critical paths only)
- Testing trivial components (simple layout wrappers)
- Snapshot tests (brittle and low value)

**Rationale**: Testing time should focus on high-value areas. Integration
tests catch real bugs; excessive unit tests create maintenance burden.

### V. Performance & Accessibility

All features MUST meet these baseline standards:

**Performance**:
- Lighthouse score ≥90 for Performance
- First Contentful Paint (FCP) <1.5s
- Largest Contentful Paint (LCP) <2.5s
- Use Next.js Image component for all images
- Implement loading states for async operations

**Accessibility**:
- Semantic HTML elements (not div-soup)
- ARIA labels for interactive elements
- Keyboard navigation support
- Color contrast ratio ≥4.5:1
- Screen reader compatibility

**Rationale**: Performance and accessibility are not optional. Poor performance
drives users away; inaccessible apps exclude users. Next.js provides tools
(Image, Font optimization) to achieve good performance by default.

## Technical Standards

### Next.js & React

- **Next.js Version**: 16.0.3 (latest stable)
- **React Version**: 19.2.0
- **App Router**: MUST use app directory, not pages directory
- **Styling**: Tailwind CSS 4.x with utility-first approach
- **Fonts**: Next.js Font optimization with Geist Sans and Geist Mono

### Code Quality

- **Linting**: ESLint with Next.js config, must pass before commits
- **Formatting**: Use consistent style (managed by ESLint)
- **Path Aliases**: Use `@/*` imports for cleaner relative paths
- **File Naming**: kebab-case for files, PascalCase for components

### Project Structure

```
app/                    # Next.js App Router
├── layout.tsx         # Root layout with metadata
├── page.tsx           # Homepage
├── [route]/           # Feature routes
│   ├── layout.tsx    # Nested layouts
│   └── page.tsx      # Route pages
└── globals.css        # Global styles

components/            # Shared React components
├── ui/               # Reusable UI primitives
└── features/         # Feature-specific components

lib/                   # Utilities and helpers
├── utils/            # Pure functions
└── types/            # TypeScript type definitions

public/               # Static assets (images, fonts)

tests/                # Test files (mirrors src structure)
```

### Data Fetching

- **Server Components**: Use async/await directly in components
- **Client Components**: Use React hooks (useEffect, SWR, TanStack Query)
- **API Routes**: Use Route Handlers in `app/api/` directory
- **Environment Variables**: Prefix public vars with `NEXT_PUBLIC_`

## Development Workflow

### Feature Development Process

1. **Specification**: Use `/speckit.specify` to create feature spec
   - Focus on WHAT users need, not HOW to implement
   - Validate with requirements checklist

2. **Planning**: Use `/speckit.plan` to generate technical plan
   - Define component structure and data flow
   - Choose Server vs Client Components
   - Design API contracts if needed

3. **Implementation**: Use `/speckit.implement` to execute tasks
   - Verify checklists complete before starting
   - Follow TDD for critical business logic
   - Test each user story independently

4. **Validation**: Use `/speckit.analyze` for quality check
   - Ensure type safety (no `any` types)
   - Verify performance benchmarks
   - Check accessibility standards

### Quality Gates

Before merging any feature:

- [ ] TypeScript compiles with zero errors (`npm run build`)
- [ ] ESLint passes with no warnings (`npm run lint`)
- [ ] All tests pass
- [ ] Manual testing of user flows completed
- [ ] Lighthouse Performance score ≥90
- [ ] No console errors in browser

### Breaking Changes

Use semantic versioning for application releases:

- **MAJOR**: Breaking changes to public APIs or user-facing features
- **MINOR**: New features, backwards-compatible
- **PATCH**: Bug fixes, performance improvements

Document breaking changes in changelogs and migration guides.

## Governance

### Constitution Authority

This constitution supersedes informal practices. All pull requests and code
reviews MUST verify compliance with these principles.

**When principles conflict**: Document the tradeoff and choose the path that
best serves users. Update constitution if pattern emerges.

### Amendments

Constitution changes require:

1. Document the proposed change and rationale
2. Identify which templates/docs need updates
3. Version bump following semantic versioning
4. Update dependent files (templates, CLAUDE.md)
5. Communicate changes to team

### Complexity Justification

Simple solutions are preferred. If violating "keep it simple" instinct:

- Document WHY complexity is necessary in plan.md
- Explain what simpler alternatives were rejected
- Revisit decision if requirements change

Use the Complexity Tracking table in plan-template.md when constitution
principles are violated.

**Version**: 1.0.0 | **Ratified**: 2025-11-19 | **Last Amended**: 2025-11-19
