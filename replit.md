# Replit.md

## Overview

This is a full-stack To-Do application built with React, TypeScript, and Express. The project demonstrates modern web development practices with a clean, component-based frontend and a REST API backend. The application features complete CRUD operations for task management, including adding, editing, deleting, and toggling task completion status. It uses simulated network delays and error handling to replicate real-world API interactions.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern component patterns
- **UI Library**: Shadcn/ui components built on Radix UI primitives for accessibility and consistency
- **Styling**: Tailwind CSS with CSS variables for theming support
- **State Management**: TanStack React Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation for type-safe form management

### Backend Architecture
- **Server**: Express.js with TypeScript for REST API endpoints
- **Data Storage**: In-memory storage implementation with interface for future database integration
- **API Design**: RESTful endpoints following standard HTTP methods (GET, POST, PUT, DELETE)
- **Error Handling**: Centralized error handling with proper HTTP status codes
- **Development**: Vite integration for hot module replacement and development server

### Database Schema
- **Tasks Table**: Contains id, title, description, priority, completed status, and timestamps
- **Schema Validation**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Migrations**: Configured for PostgreSQL with schema changes tracked in migrations folder

### Design Patterns
- **Component Architecture**: Modular, reusable components with clear separation of concerns
- **Custom Hooks**: Encapsulated logic for mobile detection and toast notifications
- **Loading States**: Skeleton loaders and proper loading indicators for better UX
- **Error Boundaries**: Graceful error handling with user-friendly error messages
- **Responsive Design**: Mobile-first approach with responsive breakpoints

## External Dependencies

### Core Dependencies
- **@tanstack/react-query**: Server state management and caching
- **@radix-ui/react-***: Accessible UI primitives for components
- **react-hook-form**: Form state management and validation
- **@hookform/resolvers**: Zod integration for form validation
- **wouter**: Lightweight routing library
- **date-fns**: Date formatting and manipulation

### Database & ORM
- **drizzle-orm**: Type-safe ORM for database operations
- **drizzle-zod**: Schema validation integration
- **@neondatabase/serverless**: PostgreSQL serverless driver
- **connect-pg-simple**: PostgreSQL session store for Express

### Development Tools
- **vite**: Build tool and development server
- **typescript**: Static type checking
- **tailwindcss**: Utility-first CSS framework
- **@replit/vite-plugin-***: Replit-specific development plugins

### UI & Styling
- **class-variance-authority**: Component variant management
- **clsx**: Conditional className utility
- **tailwind-merge**: Tailwind class merging utility
- **cmdk**: Command palette component
- **embla-carousel-react**: Carousel component library