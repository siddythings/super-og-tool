# Super OG Tool

Super OG Tool (OGTool) is an early-stage tool for AI-assisted social engagement. The intended product, described in [`product-overview.txt`](./product-overview.txt), helps users find relevant Reddit and LinkedIn conversations and draft on-brand replies.

This repository currently contains the web front end: a Next.js dashboard shell built with shadcn/ui. The layout, navigation, and KPI cards are in place. Platform connections, keyword tracking, AI reply generation, authentication, and notifications are not implemented yet.

## Features

- **Next.js App Router** with React 19 and TypeScript.
- **Dashboard shell** with a responsive, collapsible sidebar for main, project, secondary, and user navigation.
- **Mobile layout** that turns the sidebar into a sheet below 768px (`hooks/use-mobile.ts`).
- **KPI cards** for dashboard summaries (`components/section-cards.tsx`).
- **shadcn/ui components** in the New York style, built on Radix UI primitives (`components/ui/`).
- **Tailwind CSS v4** with CSS variables and light/dark theme tokens (`app/globals.css`).
- **Icons** from `lucide-react` and `@tabler/icons-react`.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 15.3 (App Router, Turbopack dev server) |
| Language | TypeScript 5, React 19 |
| Styling | Tailwind CSS v4, `tw-animate-css` |
| UI | shadcn/ui (New York), Radix UI |
| Package manager | Yarn 1.22 (declared in `package.json`); npm also works |

## Requirements

- Node.js 20 or newer (Next.js 15 requires at least 18.18).
- Yarn 1.22+ or npm.
- No environment variables or external services are required at this stage.

## Installation

```bash
git clone https://github.com/siddythings/super-og-tool.git
cd super-og-tool
yarn install
```

With npm, run `npm install` instead. Both `yarn.lock` and `package-lock.json` are committed, so pick one package manager and stay with it.

Start the development server:

```bash
yarn dev
```

Open [http://localhost:3000](http://localhost:3000). The root route redirects to `/dashboard`.

## Available scripts

| Command | Description |
| --- | --- |
| `yarn dev` | Start the development server with Turbopack |
| `yarn build` | Create a production build |
| `yarn start` | Serve the production build |
| `yarn lint` | Run ESLint with `next/core-web-vitals` and `next/typescript` |

## Usage

- `/` redirects to `/dashboard`.
- `/dashboard` renders the sidebar shell and four placeholder KPI cards: total revenue, new customers, active accounts, and growth rate.
- Navigation entries, projects, and the user profile are hard-coded placeholders in `components/app-sidebar.tsx`; their links currently point to `#`.

### Adding UI components

The project is configured for shadcn/ui in `components.json`. Add a component with:

```bash
npx shadcn@latest add button
```

Components are generated into `components/ui/`. Use the `cn` helper from `lib/utils.ts` to merge class names.

## Project structure

```
app/
  layout.tsx           Root layout and fonts
  page.tsx             Redirects to /dashboard
  globals.css          Tailwind v4 import and theme tokens
  dashboard/
    layout.tsx         Sidebar shell, header, and breadcrumbs
    page.tsx           Dashboard content
components/
  app-sidebar.tsx      Sidebar composition and navigation data
  nav-main.tsx         Collapsible main navigation
  nav-projects.tsx     Project navigation
  nav-secondary.tsx    Secondary navigation
  nav-user.tsx         User menu
  section-cards.tsx    KPI cards
  ui/                  shadcn/ui primitives
hooks/use-mobile.ts    Viewport breakpoint hook
lib/utils.ts           `cn` class-name helper
product-overview.txt   Planned product and onboarding flow
```

## Deployment

The project uses the default Next.js configuration (`next.config.ts` has no custom options), so it can be deployed to any platform that supports Next.js, such as Vercel, using the default build command `next build`.

## Status

The repository is an early scaffold. Most of the functionality described in [`product-overview.txt`](./product-overview.txt) still needs to be built.
