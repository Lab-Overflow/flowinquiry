# FlowInquiry

FlowInquiry is an open-source project, ticket, and request management platform. It combines configurable workflows, project boards, SLA tracking, comments, watchers, role-based access, live updates, documentation, and deployment tooling in one monorepo.

## Features

- Project and request tracking with Kanban-style workflows.
- Custom request states and workflow transitions.
- SLA tracking and due-date handling.
- Comments, watchers, and request timelines.
- Change logs for request history.
- Role-based access control.
- Multi-language support.
- Email integration, with Slack and GitHub integrations planned in the codebase roadmap.
- Docker-based deployment assets.
- Separate documentation app.

## Monorepo layout

```text
apps/backend/    Spring Boot backend and API service
apps/frontend/   Next.js frontend application
apps/docs/       Nextra documentation site
apps/ops/        Deployment and operations assets
docker/          Local service definitions
tools/           Environment setup, hooks, and image build scripts
gradle/          Gradle profiles, wrapper, and shared build config
assets/          Logos, stack icons, and README images
```

## Stack

| Area | Technology |
| --- | --- |
| Backend | Java 21, Spring Boot, Hibernate/JPA |
| Database | PostgreSQL, Liquibase |
| Frontend | Next.js, React, Tailwind CSS, shadcn/ui |
| Docs | Nextra |
| Monorepo | pnpm workspaces, Turborepo, Gradle |
| Containers | Docker, Jib |
| CI | GitHub Actions |

## Prerequisites

- Java 21
- pnpm 10.x
- Node.js compatible with the app `.node-version` files
- Docker and Docker Compose for local services

## Quick start for development

Install workspace dependencies:

```bash
pnpm install
```

Prepare backend and frontend environment files:

```bash
pnpm backend:setup
pnpm frontend:setup
```

Start supporting Docker services:

```bash
pnpm docker:up
```

Run the backend:

```bash
pnpm backend:dev
```

Run the frontend:

```bash
pnpm frontend:dev
```

Run the documentation app:

```bash
pnpm docs:dev
```

## Common commands

```bash
pnpm dev             # run all dev tasks through Turbo
pnpm build           # build workspaces
pnpm lint            # lint workspaces
pnpm test            # run workspace tests
pnpm check-env       # validate local environment
pnpm docker:up       # start local Docker services
pnpm docker:down     # stop local Docker services
pnpm generate-docs   # build API docs from a running backend OpenAPI endpoint
```

## Docker deployment

The repository includes Docker and image build helpers:

- `docker/services.yml` for local service orchestration.
- `tools/build-frontend-image.sh` for frontend image builds.
- Gradle Jib configuration for backend container images.

Deployment-oriented files also live under `apps/ops/`.

## Documentation

Project-specific README files are included in:

- `apps/backend/README.md`
- `apps/frontend/README.md`
- `apps/docs/README.md`
- `apps/ops/README.md`

The root README focuses on the monorepo and common development workflow.

## License

FlowInquiry is licensed under the GNU Affero General Public License v3.0. See `LICENSE` for the full terms.
