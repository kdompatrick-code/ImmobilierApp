# CLAUDE.md — ImmobilierApp

This file provides guidance for AI assistants (Claude and others) working on the **ImmobilierApp** codebase. It covers project context, development conventions, and workflow expectations.

---

## Project Overview

**ImmobilierApp** is a French real estate application. The name derives from the French word *immobilier* (real estate / property). The project is currently in its initial state and this document will grow as the codebase evolves.

> Update this section with a concrete description once the application's purpose, target users, and core features are defined.

---

## Repository Status

This repository was initialized empty. When source code is added, update the sections below to reflect the actual stack, structure, and conventions in use.

---

## Technology Stack

> Fill in once the stack is chosen. Common choices for a real estate app include:

| Layer | Candidates |
|---|---|
| Frontend | React / Next.js / Vue / Nuxt |
| Backend | Node.js (Express/Fastify) / Python (FastAPI/Django) / Ruby on Rails |
| Database | PostgreSQL / MySQL / MongoDB |
| ORM | Prisma / SQLAlchemy / ActiveRecord |
| Auth | NextAuth / Clerk / Auth0 |
| Maps | Google Maps / Mapbox / Leaflet |
| Storage | AWS S3 / Cloudinary (for property images) |
| Deployment | Docker / Vercel / Railway / Fly.io |

---

## Directory Structure

> Update this section when the project structure is established. A typical layout might be:

```
ImmobilierApp/
├── CLAUDE.md              # This file
├── README.md              # User-facing documentation
├── .env.example           # Required environment variables (never commit .env)
├── frontend/              # Client-side application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Route-level pages
│   │   ├── hooks/         # Custom React hooks
│   │   ├── services/      # API client calls
│   │   └── utils/         # Pure utility functions
│   └── ...
├── backend/               # Server-side application
│   ├── src/
│   │   ├── routes/        # HTTP route handlers
│   │   ├── controllers/   # Business logic
│   │   ├── models/        # Data models / DB schemas
│   │   ├── services/      # Domain services
│   │   └── middleware/    # Auth, logging, validation
│   └── ...
└── docs/                  # Architecture decisions, API specs
```

---

## Development Setup

> Replace these placeholders with actual commands once the project is initialized.

### Prerequisites

- Node.js >= 20 (or the runtime version chosen)
- A running PostgreSQL instance (or the database chosen)
- API keys listed in `.env.example`

### Install Dependencies

```bash
# From the project root
npm install

# Or with a monorepo tool (pnpm, yarn workspaces, etc.)
pnpm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in all required values:

```bash
cp .env.example .env
```

**Never commit `.env` to version control.** The `.gitignore` must always exclude it.

### Run Locally

```bash
# Start the development server (adjust command to match actual setup)
npm run dev
```

---

## Common Commands

> Replace with actual scripts from `package.json` (or equivalent) once defined.

| Command | Purpose |
|---|---|
| `npm run dev` | Start local development server |
| `npm run build` | Production build |
| `npm test` | Run all tests |
| `npm run lint` | Lint source files |
| `npm run format` | Auto-format with Prettier (or equivalent) |
| `npm run db:migrate` | Run pending database migrations |
| `npm run db:seed` | Seed the database with test data |
| `npm run typecheck` | Run TypeScript type checking |

---

## Testing

> Describe the testing framework and strategy once chosen.

- Prefer unit tests for pure business logic and utilities.
- Use integration tests for API routes and database interactions.
- Use end-to-end tests (Playwright / Cypress) for critical user flows (search, contact form, booking).
- Aim for tests to be co-located with the code they test (`foo.test.ts` next to `foo.ts`) unless the project adopts a separate `__tests__/` directory convention.

Run tests before every commit and ensure CI passes before merging.

---

## Code Conventions

### Language

- **UI strings and user-facing copy**: French (the application targets French-speaking users).
- **Code, variable names, comments, commit messages, PR descriptions**: English.
- Do not mix languages within code identifiers (e.g., avoid `fetchAnnonces()` — prefer `fetchListings()`).

### Naming

| Item | Convention | Example |
|---|---|---|
| Files (TS/JS) | `kebab-case` | `property-card.tsx` |
| Components (React) | `PascalCase` | `PropertyCard` |
| Variables / functions | `camelCase` | `fetchListings` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_IMAGES_PER_LISTING` |
| DB columns | `snake_case` | `listing_price` |
| CSS classes | `kebab-case` | `property-card__title` |

### Git

- Branch naming: `<type>/<short-description>` — e.g., `feat/property-search`, `fix/map-pin-overlap`
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `style:`
  - Example: `feat: add geolocation filter to property search`
- Keep commits focused. One logical change per commit.
- Open a Pull Request for every change, even small ones. Never push directly to `main`.

### Code Style

- Prefer explicit over implicit: name things clearly even if it is verbose.
- No commented-out code left in PRs. Delete it or move it to a ticket.
- Avoid magic numbers — use named constants.
- Validate all external input at system boundaries (API request bodies, URL params, environment variables).
- Do not add error handling for conditions that cannot occur.

---

## Domain Glossary

These French real estate terms appear in the domain; use the English equivalents in code:

| French | English (use in code) |
|---|---|
| annonce | listing |
| bien / propriété | property |
| agent immobilier | agent |
| acheteur / acquéreur | buyer |
| vendeur | seller |
| locataire | tenant |
| bailleur / propriétaire | landlord |
| loyer | rent |
| surface (m²) | area / surface_area |
| vente | sale |
| location | rental |
| compromis de vente | sale agreement |
| mandat | mandate / listing mandate |
| DPE (Diagnostic de Performance Énergétique) | energy_rating |

---

## AI Assistant Guidelines

When working on this codebase:

1. **Read before writing.** Always read existing files before modifying them.
2. **Match existing style.** Follow the conventions in the file you are editing, not your own defaults.
3. **Small, focused changes.** Implement only what is asked. Do not refactor surrounding code unless explicitly requested.
4. **No speculative features.** Do not add parameters, options, or abstractions for hypothetical future needs.
5. **Security first.** Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities. Validate at boundaries.
6. **Environment secrets.** Never hard-code API keys, passwords, or secrets. Always use environment variables.
7. **Test coverage.** Add or update tests for every functional change.
8. **French domain awareness.** The application serves French real estate users. Dates use DD/MM/YYYY, currency is EUR, area is m², and addresses follow French postal conventions.
9. **Update this file.** When the tech stack, commands, or conventions change, update CLAUDE.md to reflect the current state.

---

## Contributing

> Add a CONTRIBUTING.md if the project becomes open-source or multi-team. For now, align with the conventions above and discuss architectural decisions in GitHub Issues before implementing large changes.

---

*Last updated: 2026-02-22. Update this date whenever the file is significantly revised.*
