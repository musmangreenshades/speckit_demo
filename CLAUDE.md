# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 application with TypeScript and Tailwind CSS 4.0, integrated with SpecKit - a feature specification and implementation workflow system. The project combines modern web development with structured software engineering processes.

## Development Commands

### Running the Application
```bash
npm run dev      # Start development server at http://localhost:3000
npm run build    # Create production build
npm start        # Run production server
npm run lint     # Run ESLint
```

### SpecKit Workflow Commands

The project uses custom slash commands for feature development workflow:

- `/speckit.specify [description]` - Create feature specification from natural language
- `/speckit.clarify` - Identify underspecified areas and ask clarification questions
- `/speckit.plan` - Generate implementation plan with technical design
- `/speckit.tasks` - Generate actionable, dependency-ordered task list
- `/speckit.checklist [domain]` - Generate custom validation checklist
- `/speckit.implement` - Execute implementation plan by processing tasks.md
- `/speckit.analyze` - Cross-artifact consistency and quality analysis
- `/speckit.taskstoissues` - Convert tasks to GitHub issues
- `/speckit.constitution` - Create/update project constitution

## Architecture

### Frontend Structure
- **Next.js App Router**: Modern routing with `app/` directory
- **Layout**: Root layout with Geist font family (Sans and Mono variants)
- **Styling**: Tailwind CSS 4.0 with dark mode support
- **TypeScript**: Strict mode enabled with path aliases (`@/*` maps to root)

### SpecKit Integration

The project uses SpecKit for structured feature development:

**Directory Structure:**
- `.specify/` - SpecKit configuration and templates
  - `memory/constitution.md` - Project constitution (v1.0.0) with Next.js principles
  - `templates/` - Reusable templates for specs, plans, tasks, checklists
  - `scripts/bash/` - Automation scripts for workflow stages
- `specs/[N-feature-name]/` - Feature-specific directories (created per feature)
  - `spec.md` - Feature specification (WHAT and WHY, not HOW)
  - `plan.md` - Implementation plan with technical details
  - `tasks.md` - Actionable task breakdown with dependencies
  - `checklists/` - Quality validation checklists
  - `research.md` - Technical research and decisions
  - `data-model.md` - Entity definitions and relationships
  - `contracts/` - API specifications (OpenAPI/GraphQL)

### SpecKit Workflow

1. **Specification Phase** (`/speckit.specify`)
   - Creates numbered feature branch (e.g., `1-user-auth`)
   - Generates business-focused spec (no implementation details)
   - Validates quality with requirements checklist
   - Limits clarifications to 3 critical questions maximum

2. **Planning Phase** (`/speckit.plan`)
   - Phase 0: Research unknowns, resolve clarifications
   - Phase 1: Design data models, API contracts, update agent context
   - Validates against constitution principles

3. **Implementation Phase** (`/speckit.implement`)
   - Verifies checklist completion before proceeding
   - Executes tasks.md in dependency order
   - Follows TDD approach (tests before implementation)
   - Tracks progress by marking completed tasks

### Key SpecKit Principles

- **Separation of Concerns**: Specs describe WHAT (user needs), plans describe HOW (technical approach)
- **Quality Gates**: Checklists validate completeness before advancing phases
- **Constitution-Driven**: All features must align with project principles in `.specify/memory/constitution.md`
- **Traceability**: Numbered branches and structured directories link requirements to code

### Project Constitution (v1.0.0)

All development must follow these core principles from `.specify/memory/constitution.md`:

1. **Component-First Architecture**: Build composable React components (Server Components by default)
2. **Type Safety (NON-NEGOTIABLE)**: TypeScript strict mode, zero type errors before commits
3. **Server-First Rendering**: Use Server Components by default, Client Components only when needed
4. **Testing Strategy**: Integration tests for user flows, unit tests for business logic
5. **Performance & Accessibility**: Lighthouse ≥90, FCP <1.5s, LCP <2.5s, WCAG compliance

**Quality Gates Before Merge**:
- TypeScript builds with zero errors
- ESLint passes with no warnings
- All tests pass
- Lighthouse Performance score ≥90

## TypeScript Configuration

- **Target**: ES2017
- **Module Resolution**: bundler (Next.js optimized)
- **Strict Mode**: Enabled
- **Path Aliases**: `@/*` resolves to project root
- **JSX**: react-jsx (React 19)

## Important Notes

### SpecKit Workflow Rules

1. **Always use absolute paths** when referencing SpecKit files
2. **Feature numbering**: Check remote branches, local branches, AND specs/ directories to find highest number before creating new feature
3. **Script execution**: Run SpecKit bash scripts from repository root with `--json` flag for structured output
4. **Single script run**: Only run `create-new-feature.sh` once per feature
5. **Agent context**: Update `.claude/` files with `update-agent-context.sh` after generating technical plans
6. **Clarification limits**: Maximum 3 `[NEEDS CLARIFICATION]` markers per spec - make informed guesses for other uncertainties

### Specification Writing

- **No implementation details**: Specs should be readable by non-technical stakeholders
- **Testable requirements**: Every requirement must be verifiable
- **Technology-agnostic success criteria**: Describe outcomes, not system internals
- **Assume reasonable defaults**: Use industry standards unless explicitly specified
- **Document assumptions**: Record defaults in spec's Assumptions section

### Implementation Execution

- **Prerequisites check**: Verify all checklists are complete (or get user approval to proceed anyway)
- **Phase-based execution**: Complete Setup → Tests → Core → Integration → Polish
- **Respect dependencies**: Sequential tasks must run in order; parallel tasks [P] can run concurrently
- **TDD approach**: Write tests before implementation
- **Mark progress**: Update tasks.md with [X] for completed tasks

## File Patterns to Ignore

When creating `.gitignore` or other ignore files:
- Node.js: `node_modules/`, `dist/`, `build/`, `.next/`, `*.log`, `.env*`
- TypeScript: `*.tsbuildinfo`
- IDE: `.DS_Store`, `.vscode/`, `.idea/`
- SpecKit: `.specify/scripts/bash/*.sh` should be version controlled (do NOT ignore)
