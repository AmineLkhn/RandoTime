# RondoTime v0.2

## Project Overview

RondoTime v0.2 is a complete rebuild of the original project from the ground up.

The goal is to improve performance, rebuild existing pages and functionality, redesign the entire user interface, and create a modern, attractive, and maintainable application.

## Technology Stack

- **TypeScript:** Main programming language for frontend and backend.
- **React:** Builds the frontend, pages, components, and user interface.
- **NestJS:** Handles the backend, application logic, and REST API.
- **Prisma ORM:** Handles database queries and relationships.
- **MySQL:** Stores and manages application data.

## How It Works

- React + TypeScript handle the frontend.
- NestJS + TypeScript handle the backend and REST API.
- Prisma ORM connects the backend to MySQL.
- MySQL stores the application data.

## Version Policy

Use the **latest stable versions** of all selected technologies.

- TypeScript — Latest stable.
- React — Latest stable.
- NestJS — Latest stable.
- Prisma ORM — Latest stable.
- MySQL — Latest stable.

Only use stable, production-ready releases. Avoid alpha, beta, experimental, and release-candidate versions. Ensure compatibility between dependencies.

## Main Goals

- Completely rebuild the original project.
- Improve performance and code quality.
- Rebuild pages and functionality.
- Create a modern, colorful, and attractive UI.
- Improve user experience and responsiveness.
- Keep the architecture clean and maintainable.
- Make future development easier.

## Project Information

| Property | Value |
|---|---|
| Project | RondoTime |
| Version | 0.2.0 |
| Frontend | React + TypeScript |
| Backend | NestJS + TypeScript |
| ORM | Prisma |
| Database | MySQL |
| Architecture | Modular Monolith |

```
## Structure [ Planing | On ]

rondotime/
│
├── frontend/
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Application pages
│   │   ├── layouts/       # Shared page layouts
│   │   ├── services/      # Backend API communication
│   │   ├── hooks/         # Reusable React logic
│   │   ├── types/         # TypeScript types
│   │   ├── assets/        # Images and other static assets
│   │   └── main.tsx       # Frontend entry point
│   │
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── modules/       # Application features
│   │   ├── common/        # Shared backend code
│   │   ├── prisma/        # Prisma service
│   │   └── main.ts        # Backend entry point
│   │
│   ├── prisma/
│   │   ├── schema.prisma  # Database structure
│   │   └── migrations/    # Database migration history
│   │
│   └── package.json
│
├── README.md
└── .gitignore
```
| API | REST API |
| Versions | Latest Stable Releases |
