# ProcureX — Procurement & Supplier Management

ProcureX is a web application for managing procurement workflows between industry buyers and suppliers. It provides separate workspaces for industry users and suppliers, with workflows for creating requests for quotation (RFQs), reviewing supplier responses, managing catalogues, and tracking orders.

## Core workflows

### Industry workspace
- View the industry dashboard.
- Create and manage requests for quotation.
- Review finalized RFQs.
- Compare supplier quotations.
- Manage reorder workflows.
- Track order progress.

### Supplier workspace
- View the supplier dashboard.
- Manage the supplier product catalogue.

> **Project scope:** This repository contains the frontend application. Backend services, database configuration, authentication providers, and production API integrations must be configured separately where required. Do not assume that a visible UI workflow is backed by a production service.

## Technology stack

- React 18
- TypeScript
- Vite
- React Router
- Tailwind CSS
- shadcn/ui and Radix UI
- TanStack Query
- Recharts
- Lucide React

## Requirements

- Node.js (LTS recommended)
- npm

## Run locally

```bash
git clone https://github.com/Manojkumar-programmer/procurex-project-procurement.git
cd procurex-project-procurement
npm install
npm run dev
```

Vite runs the development server on port **8080** as configured in `vite.config.ts`. The terminal displays the local URL.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create a production build. |
| `npm run build:dev` | Create a development-mode build. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint. |
| `npm test` | Run the test suite. |
| `npm run test:watch` | Run tests in watch mode. |

## Application routes

| Area | Route | Purpose |
| --- | --- | --- |
| General | `/` | Main landing page |
| General | `/login` | Login page |
| Industry | `/industry/dashboard` | Industry dashboard |
| Industry | `/industry/rfq/create` | Create an RFQ |
| Industry | `/industry/rfq/finalized` | View finalized RFQs |
| Industry | `/industry/rfq/compare` | Compare RFQs |
| Industry | `/industry/rfq/:id/compare` | Compare a specific RFQ |
| Industry | `/industry/reorder` | Reorder workflow |
| Industry | `/industry/orders/tracking` | Track orders |
| Supplier | `/supplier/dashboard` | Supplier dashboard |
| Supplier | `/supplier/catalog` | Supplier catalogue |

## Project structure

The application is organized around the standard Vite/React structure:

- `src/` — application source code, pages, components, and styles.
- `public/` — static assets served directly.
- `index.html` — Vite application entry HTML.
- `vite.config.ts` — Vite configuration.
- `package.json` — dependencies and npm scripts.

## Development notes

1. Install dependencies with `npm install`.
2. Start the local server with `npm run dev`.
3. Keep UI components reusable and maintain the existing TypeScript conventions.
4. Configure and document backend/API environment variables when backend integration is added.
5. Run the build and lint commands before submitting changes.

## Deployment

Build the frontend using:

```bash
npm run build
```

Deploy the generated `dist/` directory to a static hosting provider. Configure any required API base URLs and server-side services in the deployment environment.

## License

No license is specified in this repository. All rights are reserved by the respective copyright holder unless a license is added.
