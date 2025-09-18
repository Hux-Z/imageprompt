# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Saasfly is an enterprise-grade Next.js SaaS boilerplate built as a monorepo using Turbo. It provides a complete solution for building SaaS applications with authentication, payments, database, and email functionality.

## Development Commands

### Package Management
- **Package Manager**: Bun (required - `bun@v1.1.10`)
- **Node Version**: >=18

### Core Development Commands
```bash
# Install dependencies
bun install

# Run development server (all apps)
bun run dev

# Run development server (web only, excludes stripe)
bun run dev:web

# Build all applications
bun run build

# Database operations
bun db:push  # Push schema changes to database

# Code quality
bun run lint        # Run ESLint
bun run lint:fix    # Fix ESLint issues
bun run format      # Check Prettier formatting
bun run format:fix  # Fix Prettier formatting
bun run typecheck   # Run TypeScript type checking
```

### Environment Setup
```bash
# Copy environment variables
cp .env.example .env.local

# Database must be configured before running
# Set POSTGRES_URL in .env.local
```

## Architecture Overview

### Monorepo Structure
- **Turbo**: Orchestrates builds and caching across packages
- **Workspaces**: Organized in `apps/`, `packages/`, and `tooling/`

### Key Applications (`apps/`)
- **nextjs**: Main Next.js application (App Router)
- **auth-proxy**: Authentication proxy service

### Shared Packages (`packages/`)
- **api**: tRPC API layer with type-safe endpoints
- **auth**: Clerk authentication utilities
- **db**: Database schema (Prisma) and Kysely query builder
- **ui**: Shared UI components (Shadcn/ui based)
- **stripe**: Stripe payment integration
- **common**: Shared utilities and types

### Tooling (`tooling/`)
- **eslint-config**: Shared ESLint configurations
- **prettier-config**: Shared Prettier configuration
- **tailwind-config**: Shared Tailwind CSS configuration
- **typescript-config**: Shared TypeScript configurations

## Technology Stack

### Core Framework
- **Next.js 14.2.5**: App Router architecture
- **React 18.3.1**: Modern React with server components
- **TypeScript 5.4.5**: Full type safety

### Data Layer
- **Database**: PostgreSQL with Vercel Postgres
- **ORM**: Prisma for schema management
- **Query Builder**: Kysely for type-safe queries
- **API**: tRPC for end-to-end type safety

### Authentication
- **Clerk**: Primary authentication provider (migrated from NextAuth)
- **Middleware**: Clerk middleware in `apps/nextjs/src/middleware.ts`

### State Management
- **Zustand**: Global state management
- **TanStack Query**: Server state and caching

### UI/UX
- **Tailwind CSS**: Utility-first styling
- **Shadcn/ui**: Component library
- **Framer Motion**: Animations
- **Lucide**: Icons

### Payments
- **Stripe**: Payment processing
- **Dinero.js**: Currency handling

### Email
- **Resend**: Email delivery
- **React Email**: Email templates

## Key Configuration Files

- **turbo.json**: Build pipeline configuration
- **.env.local**: Environment variables (create from .env.example)
- **apps/nextjs/next.config.mjs**: Next.js configuration
- **packages/db/schema.prisma**: Database schema

## Important Notes

- Authentication middleware handles all protected routes
- Database schema uses Prisma but queries use Kysely for type safety
- All packages use workspace dependencies (`workspace:*`)
- Contentlayer is used for MDX processing in the main app
- The project supports i18n with multiple language configurations