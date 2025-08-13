# Overview

Blockstage.in is a premium Web3 event platform that bridges the gap between innovative blockchain projects and corporate sponsors. Our core business model involves showcasing high-quality Web3 projects to potential sponsors who fund showcase events, competitions, and networking opportunities. The platform serves both Web3 entrepreneurs seeking exposure and companies looking to sponsor meaningful events in the Indian blockchain ecosystem. The website is designed to attract sponsors by demonstrating our curation quality, professional event production capabilities, and measurable ROI potential.

# User Preferences

Preferred communication style: Simple, everyday language.

# Recent Changes (August 2025)

- **Business Model Clarification**: Updated website content to reflect sponsor-focused business model where we present projects to sponsors for event funding
- **Enhanced Value Proposition**: Added dedicated sponsor benefits section showcasing ROI, targeted exposure, and networking opportunities  
- **Professional Positioning**: Repositioned from simple "launchpad" to premium "event platform" that delivers measurable value to sponsors
- **Dual Audience Approach**: Website now addresses both Web3 projects seeking exposure AND companies seeking sponsorship opportunities
- **Content Optimization**: Updated all section headings, descriptions, and CTAs to emphasize sponsor partnerships and premium event production
- **Background Animation Overhaul**: Implemented modern colorful particle system with high visibility featuring animated gradients, floating bubbles, interactive elements, and geometric shapes
- **Navigation Z-Index Fix**: Fixed navigation bar layering issue where social icons were merging with topbar during scroll by setting navigation z-index to 9999 and background to -10

# System Architecture

## Frontend Architecture
The frontend is built using React with TypeScript, leveraging modern development practices and a component-based architecture. The application uses Vite as the build tool for fast development and optimized production builds. The UI framework is based on shadcn/ui components with Radix UI primitives, providing a consistent and accessible design system.

Key architectural decisions:
- **React with TypeScript**: Chosen for type safety and better developer experience
- **Vite**: Selected for fast hot module replacement and optimized builds
- **shadcn/ui + Radix UI**: Provides accessible, customizable components with consistent styling
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development with custom color schemes for Web3 branding
- **Wouter**: Lightweight routing solution instead of React Router for minimal bundle size
- **TanStack Query**: Handles server state management, caching, and API interactions

## Backend Architecture
The backend follows a RESTful API design using Express.js with TypeScript. The server implements a clean separation of concerns with dedicated modules for routing, storage, and middleware.

Key architectural decisions:
- **Express.js**: Chosen for its simplicity and extensive ecosystem
- **TypeScript**: Ensures type safety across the entire application
- **Modular structure**: Separate files for routes, storage, and server configuration
- **Memory storage**: Currently uses in-memory storage for simplicity, designed to be easily replaceable with database storage
- **Middleware logging**: Custom request/response logging for API monitoring

## Data Storage Solutions
The application currently uses an in-memory storage implementation but is architected to support database integration. The schema is defined using Drizzle ORM with PostgreSQL as the target database.

Key architectural decisions:
- **Drizzle ORM**: Type-safe ORM that generates TypeScript types from database schema
- **PostgreSQL**: Chosen as the production database for reliability and feature set
- **Shared schema**: Common schema definitions between frontend and backend prevent type mismatches
- **Zod validation**: Runtime type validation using schema-derived validators

## Authentication and Authorization
Currently, the application does not implement authentication, suggesting it's in an early development phase. The architecture is prepared for future authentication implementation through the session middleware setup.

## Component Organization
The frontend components are organized into logical sections:
- **UI Components**: Reusable shadcn/ui components in `components/ui/`
- **Feature Components**: Page-specific components like navigation, hero section, and forms
- **Pages**: Route-level components that compose multiple features
- **Hooks**: Custom React hooks for shared logic
- **Utilities**: Helper functions and configurations

## API Design
The REST API follows RESTful conventions with clear endpoint naming:
- `POST /api/projects/submit`: Project submission endpoint
- `GET /api/projects/submissions`: Admin endpoint for viewing all submissions

The API implements proper error handling with structured error responses and validation using Zod schemas.

# External Dependencies

## Database Services
- **Neon Database**: PostgreSQL hosting service (configured via `@neondatabase/serverless`)
- **Drizzle Kit**: Database migration and schema management tool

## UI and Styling Dependencies
- **Radix UI**: Comprehensive set of accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Modern icon library
- **React Icons**: Additional icon sets for social media icons

## Development and Build Tools
- **Vite**: Frontend build tool and development server
- **esbuild**: Fast JavaScript bundler for server-side code
- **PostCSS**: CSS processing tool for Tailwind
- **TypeScript**: Type checking and compilation

## State Management and Data Fetching
- **TanStack React Query**: Server state management and caching
- **React Hook Form**: Form state management and validation
- **Hookform Resolvers**: Integration between React Hook Form and Zod validation

## Development Environment
- **Replit Integration**: Custom plugins for Replit development environment
- **Runtime Error Overlay**: Development-time error display
- **Cartographer**: Replit-specific development tooling

The application is designed with modularity and scalability in mind, using modern web development practices and tools that support rapid iteration while maintaining code quality and type safety.