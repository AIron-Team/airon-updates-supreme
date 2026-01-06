# airon-updates-supreme

A modern full-stack TypeScript monorepo for managing content updates and requests. Built with [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack).

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Endpoints](#api-endpoints)
- [Authentication](#authentication)
- [Development Workflow](#development-workflow)

## Features

- **Full TypeScript** - End-to-end type safety across frontend, backend, and database
- **Monorepo Architecture** - Turborepo-powered build system with shared packages
- **Modern React Frontend** - React 19 with TanStack Router for file-based routing
- **Fast API Backend** - Fastify with low-overhead request handling
- **Type-Safe Database** - Drizzle ORM with PostgreSQL
- **Built-in Authentication** - Better-Auth with email/password support
- **Beautiful UI** - TailwindCSS v4 with shadcn/ui components
- **Dark Mode** - Theme switching with next-themes
- **Form Management** - TanStack React Form with Zod validation

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client (Browser)                         │
│                     http://localhost:3001                        │
└─────────────────────────────────┬───────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Frontend (apps/web)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   React 19  │  │  TanStack   │  │      shadcn/ui          │  │
│  │             │  │   Router    │  │    + TailwindCSS        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │              TanStack Query + Better-Auth Client            ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────┬───────────────────────────────┘
                                  │ HTTP/REST
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Backend (apps/server)                         │
│                     http://localhost:3000                        │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                      Fastify Server                         ││
│  │  ┌─────────────────┐  ┌─────────────────────────────────┐   ││
│  │  │  CORS Middleware │  │    /api/auth/* → Better-Auth   │   ││
│  │  └─────────────────┘  └─────────────────────────────────┘   ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────┬───────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Shared Packages                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │  packages/auth  │  │   packages/db   │  │ packages/config │  │
│  │  (Better-Auth)  │  │  (Drizzle ORM)  │  │   (TSConfig)    │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────┬───────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                        PostgreSQL                                │
│                    (via DATABASE_URL)                            │
└─────────────────────────────────────────────────────────────────┘
```

## Tech Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.1.2 | UI framework |
| TanStack Router | 1.114.25 | File-based routing with type safety |
| TanStack Query | 5.85.5 | Data fetching and caching |
| TanStack React Form | 1.12.3 | Form state management |
| TailwindCSS | 4.0.15 | Utility-first CSS |
| shadcn/ui | - | Component library |
| Vite | 6.2.2 | Build tool |
| Zod | 4.1.13 | Schema validation |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Fastify | 5.3.3 | Web framework |
| Better-Auth | 1.4.6 | Authentication |
| Drizzle ORM | 0.45.0 | Database ORM |
| PostgreSQL | - | Database |
| tsx | - | TypeScript execution |

### Build Tools
| Technology | Version | Purpose |
|------------|---------|---------|
| Turborepo | 2.5.4 | Monorepo orchestration |
| pnpm | 10.20.0 | Package manager |
| TypeScript | 5.8.3 | Type safety |
| tsdown | - | Server bundler |

## Project Structure

```
airon-updates-supreme/
├── apps/
│   ├── web/                          # React frontend application
│   │   ├── src/
│   │   │   ├── components/           # React components
│   │   │   │   ├── ui/               # shadcn/ui primitives
│   │   │   │   ├── header.tsx        # Navigation header
│   │   │   │   ├── user-menu.tsx     # User dropdown menu
│   │   │   │   ├── mode-toggle.tsx   # Theme switcher
│   │   │   │   ├── sign-in-form.tsx  # Login form
│   │   │   │   ├── sign-up-form.tsx  # Registration form
│   │   │   │   └── loader.tsx        # Loading indicator
│   │   │   ├── routes/               # TanStack Router pages
│   │   │   │   ├── __root.tsx        # Root layout
│   │   │   │   ├── index.tsx         # Home page (/)
│   │   │   │   ├── login.tsx         # Auth page (/login)
│   │   │   │   └── dashboard.tsx     # Protected dashboard (/dashboard)
│   │   │   ├── lib/
│   │   │   │   ├── auth-client.ts    # Better-Auth client
│   │   │   │   └── utils.ts          # Utility functions
│   │   │   └── main.tsx              # Application entry
│   │   ├── index.html                # HTML template
│   │   ├── index.css                 # Tailwind styles & theme
│   │   ├── vite.config.ts            # Vite configuration
│   │   └── components.json           # shadcn/ui config
│   │
│   └── server/                       # Fastify backend API
│       ├── src/
│       │   └── index.ts              # Server entry point
│       ├── tsdown.config.ts          # Build configuration
│       └── .env.example              # Environment template
│
├── packages/
│   ├── auth/                         # Authentication package
│   │   └── src/
│   │       └── index.ts              # Better-Auth configuration
│   │
│   ├── db/                           # Database package
│   │   ├── src/
│   │   │   ├── index.ts              # Drizzle client & exports
│   │   │   └── schemas/              # Database schemas
│   │   │       ├── auth.ts           # User, session, account tables
│   │   │       ├── content.ts        # Content items table
│   │   │       ├── content-source.ts # Content sources table
│   │   │       ├── update-request.ts # Update requests table
│   │   │       └── update-request-content-processed.ts
│   │   ├── drizzle/                  # Migrations directory
│   │   └── drizzle.config.ts         # Drizzle configuration
│   │
│   └── config/                       # Shared configuration
│       └── tsconfig.base.json        # Base TypeScript config
│
├── turbo.json                        # Turborepo configuration
├── pnpm-workspace.yaml               # Workspace definition
├── package.json                      # Root package manifest
└── README.md                         # This file
```

## Database Schema

### Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│      user       │       │    session      │       │    account      │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ id (PK)         │◄──────│ userId (FK)     │       │ id (PK)         │
│ name            │       │ id (PK)         │       │ userId (FK)     │──┐
│ email (unique)  │       │ token (unique)  │       │ accountId       │  │
│ emailVerified   │       │ expiresAt       │       │ providerId      │  │
│ image           │       │ ipAddress       │       │ accessToken     │  │
│ createdAt       │       │ userAgent       │       │ refreshToken    │  │
│ updatedAt       │◄──────│ createdAt       │       │ ...             │  │
└────────┬────────┘       │ updatedAt       │       └─────────────────┘  │
         │                └─────────────────┘                            │
         │                                                               │
         │                ┌─────────────────┐                            │
         │                │  verification   │                            │
         │                ├─────────────────┤                            │
         │                │ id (PK)         │                            │
         │                │ identifier      │                            │
         │                │ value           │                            │
         │                │ expiresAt       │                            │
         │                │ createdAt       │                            │
         │                │ updatedAt       │                            │
         │                └─────────────────┘                            │
         │                                                               │
         ▼                                                               │
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐  │
│ contentSource   │       │    content      │       │ updateRequest   │  │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤  │
│ id (PK)         │◄──────│ contentSourceId │       │ id (PK)         │  │
│ title           │       │ id (PK)         │       │ contentSourceId │──┘
│ category        │       │ title           │       │ userId (FK)     │
│ url             │       │ text            │       │ category        │
│ createdAt       │       │ url             │       │ type            │
│ modifiedAt      │       │ createdAt       │       │ status          │
│ createdBy (FK)  │       │ modifiedAt      │       │ createdAt       │
│ modifiedBy (FK) │       │ createdBy (FK)  │       │ modifiedAt      │
└─────────────────┘       │ modifiedBy (FK) │       └────────┬────────┘
                          └─────────────────┘                │
                                    │                        │
                                    ▼                        ▼
                          ┌─────────────────────────────────────────┐
                          │    updateRequestContentProcessed        │
                          ├─────────────────────────────────────────┤
                          │ id (PK)                                 │
                          │ updateRequestId (FK)                    │
                          │ contentId (FK)                          │
                          │ processedText                           │
                          │ createdAt                               │
                          └─────────────────────────────────────────┘
```

### Update Request Status Values

| Status | Description |
|--------|-------------|
| `PENDING` | Request created, awaiting processing |
| `PROCESSING` | Currently being processed |
| `PROCESSED` | Successfully completed |
| `FAILED` | Processing failed |

## Getting Started

### Prerequisites

- Node.js 22+
- pnpm 10.20.0+
- PostgreSQL database

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd airon-updates-supreme
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   # Copy environment templates
   cp apps/server/.env.example apps/server/.env
   cp apps/web/.env.example apps/web/.env
   ```

4. **Configure your database**

   Edit `apps/server/.env` with your PostgreSQL connection string:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/airon_updates
   ```

5. **Push schema to database**
   ```bash
   pnpm run db:push
   ```

6. **Start development servers**
   ```bash
   pnpm run dev
   ```

7. **Open the application**
   - Frontend: [http://localhost:3001](http://localhost:3001)
   - Backend API: [http://localhost:3000](http://localhost:3000)

## Environment Variables

### Server (`apps/server/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@localhost:5432/db` |
| `BETTER_AUTH_SECRET` | Secret key for Better-Auth | `your-secret-key` |
| `CORS_ORIGIN` | Allowed CORS origins | `http://localhost:3001` |

### Web (`apps/web/.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_SERVER_URL` | Backend API URL | `http://localhost:3000` |

## Available Scripts

### Root Scripts

| Script | Description |
|--------|-------------|
| `pnpm run dev` | Start all apps in development mode |
| `pnpm run build` | Build all applications |
| `pnpm run dev:web` | Start only the web frontend |
| `pnpm run dev:server` | Start only the backend server |
| `pnpm run check-types` | Type-check all packages |

### Database Scripts

| Script | Description |
|--------|-------------|
| `pnpm run db:push` | Push schema changes to database |
| `pnpm run db:studio` | Open Drizzle Studio UI |
| `pnpm run db:generate` | Generate migration files |
| `pnpm run db:migrate` | Run pending migrations |

## API Endpoints

### Authentication (`/api/auth/*`)

All authentication endpoints are handled by Better-Auth:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/sign-up/email` | Register new user |
| POST | `/api/auth/sign-in/email` | Sign in with email/password |
| POST | `/api/auth/sign-out` | Sign out current session |
| GET | `/api/auth/session` | Get current session |

### Health Check

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Returns "OK" if server is running |

## Authentication

This project uses [Better-Auth](https://www.better-auth.com/) for authentication with the following configuration:

- **Email/Password** authentication enabled
- **Cookie-based sessions** with secure, httpOnly cookies
- **Drizzle adapter** for PostgreSQL persistence
- **Protected routes** using TanStack Router's `beforeLoad` guard

### Authentication Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  User    │     │ Frontend │     │ Backend  │     │ Database │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │
     │ Submit Login   │                │                │
     │───────────────►│                │                │
     │                │ POST /api/auth │                │
     │                │───────────────►│                │
     │                │                │ Verify User    │
     │                │                │───────────────►│
     │                │                │◄───────────────│
     │                │                │                │
     │                │                │ Create Session │
     │                │                │───────────────►│
     │                │◄───────────────│                │
     │                │ Set Cookie     │                │
     │◄───────────────│                │                │
     │ Redirect to    │                │                │
     │ Dashboard      │                │                │
     │                │                │                │
```

## Development Workflow

### Adding a New Route

1. Create a new file in `apps/web/src/routes/`:
   ```tsx
   // apps/web/src/routes/my-page.tsx
   import { createFileRoute } from '@tanstack/react-router'

   export const Route = createFileRoute('/my-page')({
     component: MyPage,
   })

   function MyPage() {
     return <div>My New Page</div>
   }
   ```

2. The route is automatically registered by TanStack Router.

### Adding Protected Routes

```tsx
import { createFileRoute, redirect } from '@tanstack/react-router'

export const Route = createFileRoute('/protected')({
  beforeLoad: async ({ context }) => {
    const session = await authClient.getSession()
    if (!session.data) {
      throw redirect({ to: '/login' })
    }
  },
  component: ProtectedPage,
})
```

### Adding Database Schemas

1. Create a new schema file in `packages/db/src/schemas/`:
   ```typescript
   // packages/db/src/schemas/my-table.ts
   import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core'

   export const myTable = pgTable('my_table', {
     id: uuid('id').primaryKey().defaultRandom(),
     name: text('name').notNull(),
     createdAt: timestamp('created_at').defaultNow(),
   })
   ```

2. Export from `packages/db/src/index.ts`:
   ```typescript
   export * from './schemas/my-table'
   ```

3. Push changes to database:
   ```bash
   pnpm run db:push
   ```

### Adding UI Components

Use shadcn/ui CLI to add components:

```bash
cd apps/web
pnpm dlx shadcn@latest add button
```

## License

This project is private and proprietary.

---

Built with [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack)
