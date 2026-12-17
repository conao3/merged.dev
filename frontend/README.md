# Frontend - Next.js Application

This is a [Next.js](https://nextjs.org/) project built with Next.js 16 using the App Router architecture.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Runtime**: Node.js 26+
- **Package Manager**: pnpm

## Getting Started

### Prerequisites

- Node.js 26 or higher
- pnpm (or npm/yarn)

### Installation

First, install the dependencies:

```bash
pnpm install
# or
npm install
```

### Development Server

Run the development server:

```bash
pnpm dev
# or
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) with your browser to see the result.

The application uses Next.js App Router with:

- `app/layout.tsx` - Root layout component
- `app/page.tsx` - Homepage component

### Build

Create a production build:

```bash
pnpm build
# or
npm run build
```

### Production Server

Start the production server:

```bash
pnpm start
# or
npm run start
```

### Linting

Run ESLint to check code quality:

```bash
pnpm lint
# or
npm run lint
```

## Project Structure

```
frontend/
├── app/                # App Router directory
│   ├── layout.tsx     # Root layout (required)
│   ├── page.tsx       # Homepage
│   └── globals.css    # Global styles
├── lib/               # Shared frontend code and mock data
├── public/            # Static assets
├── .gitignore         # Git ignore rules
├── eslint.config.mjs  # ESLint flat configuration
├── next.config.js     # Next.js configuration
├── package.json       # Dependencies and scripts
├── pnpm-workspace.yaml # pnpm build and dependency settings
├── tsconfig.json      # TypeScript configuration
└── README.md          # This file
```

## App Router

This project uses the Next.js App Router (not the legacy Pages Router). Key concepts:

- **Server Components**: Components are Server Components by default
- **Client Components**: Add `"use client"` directive for client-side interactivity
- **File Conventions**: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`
- **Nested Routing**: Create folders with `page.tsx` for nested routes

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial
- [Next.js App Router](https://nextjs.org/docs/app) - App Router documentation

## Port Information

- **Development**: http://localhost:3001
- **Production**: http://localhost:3001

Both scripts in `package.json` set the port with `-p 3001`.
