# AI Coding Agent Instructions for Meal Planner

Welcome to the Meal Planner codebase! This document provides essential guidance for AI coding agents to be productive in this project. Please follow the outlined conventions, workflows, and architectural patterns.

## Project Overview

This is a **Next.js** application bootstrapped with `create-next-app`. It is designed to manage meal planning workflows. The project uses:

- **Prisma** for database management and schema definitions.
- **TypeScript** for type-safe development.
- **PostCSS** for styling.

### Key Directories

- `src/app/`: Contains the main application logic, including the layout and pages.
- `prisma/`: Contains the Prisma schema (`schema.prisma`) and migrations.
- `generated/prisma/`: Auto-generated Prisma client files.

## Developer Workflows

### Running the Development Server

To start the development server:

```bash
npm run dev
```

Access the app at [http://localhost:3000](http://localhost:3000).

### Database Management

- **Prisma Schema**: Defined in `prisma/schema.prisma`.
- **Migrations**: Located in `prisma/migrations/`.
- To apply migrations:

  ```bash
  npx prisma migrate dev
  ```

- To open Prisma Studio for database inspection:

  ```bash
  npx prisma studio
  ```

### Code Generation

Prisma client files are auto-generated in `generated/prisma/`. After modifying the schema, regenerate the client:

```bash
npx prisma generate
```

## Project-Specific Conventions

- **TypeScript**: All code should use TypeScript for type safety.
- **Styling**: Use PostCSS for styling. Global styles are defined in `src/app/globals.css`.
- **Page Updates**: Modify `src/app/page.tsx` for the main page.

## Integration Points

- **Database**: Prisma connects to the SQLite database (`prisma/dev.db`).
- **Fonts**: Uses `next/font` for optimized font loading.

## External Dependencies

- **Next.js**: Framework for building the application.
- **Prisma**: ORM for database management.
- **PostCSS**: For CSS transformations.

## Examples

### Adding a New Page

1. Create a new file in `src/app/` (e.g., `new-page.tsx`).
2. Define the page component and export it.
3. Access the page at `/new-page`.

### Updating the Database Schema

1. Modify `prisma/schema.prisma`.
2. Run `npx prisma migrate dev` to apply changes.
3. Regenerate the Prisma client with `npx prisma generate`.

---

For further questions or clarifications, refer to the [README.md](../README.md) or consult the project maintainers.