# Employee Web App

A Next.js 16 + React 19 + TypeScript project with Tailwind CSS v4 and
shadcn/ui (Radix Nova style).

This repository is configured for fast local development with Turbopack,
strict type-checking, ESLint, and Prettier + Tailwind class sorting.

## Tech Stack

- Next.js 16 (App Router)
- React 19
- TypeScript 5 (strict mode)
- Tailwind CSS v4 + PostCSS
- shadcn/ui + Lucide icons
- next-themes (theme switching)
- Utility/auth-ready libraries: zod, react-hot-toast, cookies-next,
	bcryptjs, jsonwebtoken

## Prerequisites

- Node.js 20+
- npm 10+

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Run the development server:

```bash
npm run dev
```

3. Open the app:

```text
http://localhost:3000
```

## Available Scripts

- `npm run dev` - Starts Next.js in development mode with Turbopack.
- `npm run build` - Builds the app for production.
- `npm run start` - Starts the production server (after `build`).
- `npm run lint` - Runs ESLint checks.
- `npm run format` - Formats all `*.ts` and `*.tsx` files with Prettier.
- `npm run typecheck` - Runs TypeScript checks without emitting files.

## Project Structure

```text
app/
	globals.css         Global styles, Tailwind imports, and design tokens
	layout.tsx          Root app layout
	page.tsx            Home page
components/
	theme-provider.tsx  Theme provider + keyboard theme toggle
	ui/                 shadcn/ui components
hooks/                Custom React hooks
lib/
	utils.ts            Shared utilities (including cn helper)
public/               Static assets
```

## Styling and Theming

This project uses Tailwind CSS v4 with CSS variables and theme tokens defined
in `app/globals.css`.

- Tailwind and animation styles are imported directly in `app/globals.css`.
- Design tokens are defined via CSS variables for light and dark themes.
- `next-themes` is wired through `components/theme-provider.tsx` with:
	- `defaultTheme="system"`
	- system theme support enabled
	- transition suppression during theme changes
- Keyboard shortcut: press `d` to toggle light/dark theme when not typing in
	an input.

## UI Components (shadcn/ui)

Add new UI components with shadcn:

```bash
npx shadcn@latest add button
```

Generated UI components are placed under `components/ui` and can be imported
using the configured aliases:

```tsx
import { Button } from "@/components/ui/button"
```

## Import Aliases

The repository uses `@/*` -> `./*` from TypeScript config.

Common aliases from shadcn config:

- `@/components`
- `@/components/ui`
- `@/lib`
- `@/lib/utils`
- `@/hooks`

## Code Quality Conventions

- ESLint uses Next.js core web vitals + TypeScript rules.
- Prettier configuration:
	- no semicolons
	- 2-space indentation
	- 80-character print width
	- `prettier-plugin-tailwindcss` for sorting Tailwind classes
- TypeScript `strict` mode is enabled.

## Build and Run (Production)

```bash
npm run build
npm run start
```

## Notes

- The dependency set already includes libraries commonly used for auth and
	validation flows (`cookies-next`, `bcryptjs`, `jsonwebtoken`, `zod`).
- If you introduce environment-dependent features, document required variables
	in this README.
