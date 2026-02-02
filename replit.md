# Planetcast Loyalty Platform

## Overview

This is an enterprise loyalty management system built for Planetcast Media Services. It's a full-stack web application that enables organizations to manage member rewards, track engagement through events, run campaigns, and analyze program performance through a comprehensive dashboard.

The platform follows a monorepo structure with a React frontend, Express backend, and PostgreSQL database using Drizzle ORM. Authentication is handled through Replit's OpenID Connect integration.

## Recent Changes (January 2026)

- Added detailed **Events Tracking** with unique Event IDs for each system event
- Created comprehensive **Analytics Page** with multiple charts (pie charts, bar charts, area charts, line charts)
- Enhanced **Dashboard** with colorful gradient stat cards and improved visual design
- Added events table tracking: type, category, action, source, status, duration, metadata
- Implemented event filtering and search with pagination
- Added detailed analytics including: events by category/type, daily activity, points flow, top members

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state caching and synchronization
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style)
- **Charts**: Recharts for analytics visualizations
- **Animations**: Framer Motion for page transitions and UI animations
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ES modules
- **API Design**: RESTful endpoints defined in `shared/routes.ts` with Zod schemas for type-safe request/response validation
- **Build Tool**: Vite for frontend bundling, esbuild for server bundling

### Database Layer
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts` for application tables, `shared/models/auth.ts` for authentication tables
- **Migrations**: Drizzle Kit with `db:push` command for schema synchronization

### Authentication System
- **Provider**: Replit OpenID Connect (OIDC)
- **Session Storage**: PostgreSQL-backed sessions using `connect-pg-simple`
- **Implementation**: Passport.js with OpenID Client strategy
- **Tables**: `users` for authenticated users, `sessions` for session management, `members` for loyalty program participants (linked via `authUserId`)

### Project Structure
```
├── client/src/          # React frontend
│   ├── components/ui/   # shadcn/ui components
│   ├── hooks/           # Custom React hooks for API calls
│   ├── pages/           # Route page components
│   └── lib/             # Utilities and query client
├── server/              # Express backend
│   ├── routes.ts        # API route handlers
│   ├── storage.ts       # Database operations
│   └── replit_integrations/auth/  # Auth implementation
├── shared/              # Shared types and schemas
│   ├── schema.ts        # Drizzle table definitions
│   ├── routes.ts        # API contract definitions
│   └── models/auth.ts   # Auth-specific tables
```

### Key Design Patterns
- **API Contract Pattern**: All API endpoints are defined in `shared/routes.ts` with Zod schemas, ensuring type safety between frontend and backend
- **Storage Interface**: Database operations are abstracted through `IStorage` interface in `server/storage.ts`
- **Custom Hooks**: Each data domain (users, rewards, campaigns, events) has dedicated React Query hooks for CRUD operations

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable
- **Drizzle ORM**: Schema management and query building

### Authentication
- **Replit OIDC**: OpenID Connect provider for user authentication
- **Required Environment Variables**:
  - `DATABASE_URL` - PostgreSQL connection string
  - `SESSION_SECRET` - Session encryption key
  - `ISSUER_URL` - OIDC issuer (defaults to Replit)
  - `REPL_ID` - Replit application identifier

### UI Component Library
- **shadcn/ui**: Pre-built accessible components based on Radix UI primitives
- **Configuration**: `components.json` defines component paths and styling preferences

### Build & Development
- **Vite**: Frontend development server with HMR
- **Replit Plugins**: Development banner and cartographer for Replit environment integration