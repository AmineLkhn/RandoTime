# RondoTime v0.2

### A complete rebuild with a modern, scalable architecture

**RondoTime v0.2** is a complete redevelopment of the original RondoTime project. The goal is to rebuild the application from the ground up with a modern technology stack, improved architecture, better performance, a redesigned user interface, and a foundation for future features.

This is not just an update to the previous version. The frontend, backend, database structure, application logic, and user experience will be redesigned.

---

## 1. Project Vision

RondoTime v0.2 aims to provide:

- A completely redesigned and modern user interface.
- Better performance and faster loading.
- Clean, organized, and maintainable code.
- A secure and reliable backend.
- A well-structured relational database.
- Responsive pages for desktop, tablet, and mobile.
- Smooth animations and interactive experiences.
- A flexible architecture that makes adding new features easier.

**Original project purpose:**  
[Describe what RondoTime does and the problem it solves.]

---

## 2. Technology Stack

The project will use TypeScript across the frontend and backend, with React for the user interface and NestJS for the server.

### Frontend

| Technology | Purpose |
|---|---|
| React | Builds the application's pages and interactive user interface. |
| TypeScript | Adds static types to JavaScript, helping prevent errors and improve code quality. |
| Vite | Runs the development environment and builds the frontend for production. |
| Tailwind CSS | Provides a utility-based system for styling pages and components. |
| shadcn/ui | Provides reusable, customizable interface components. |
| Motion | Creates smooth animations and transitions. |

**How the frontend will work:**

React will display everything users see and interact with: pages, navigation, forms, dashboards, menus, dialogs, and other interface elements.

TypeScript will make the frontend code more predictable by defining the types of data and properties used by components.

Vite will make development faster and generate optimized production files.

Tailwind CSS and shadcn/ui will help create a consistent and reusable design system.

Motion will add carefully designed animations to improve the user experience.

### Backend

| Technology | Purpose |
|---|---|
| NestJS | Provides the backend application architecture and REST API. |
| TypeScript | Keeps backend code strongly typed and consistent with the frontend. |
| Node.js | Runs the NestJS application. |
| Prisma ORM | Connects backend logic to MySQL and provides type-safe database queries. |
| Swagger / OpenAPI | Documents API endpoints and makes API testing easier. |

**How the backend will work:**

NestJS will receive requests from the React application, validate the submitted data, execute the required business logic, communicate with the database, and return responses.

The backend will be organized into independent modules so that each part of the application has a clear responsibility.

For example:

- Controllers receive HTTP requests.
- Services contain application logic.
- Modules organize related functionality.
- DTOs define and validate incoming data.
- Prisma Service handles database operations.

### Database

| Technology | Purpose |
|---|---|
| MySQL | Stores application data in relational tables. |
| Prisma ORM | Defines database models and performs typed queries. |
| Prisma Migrations | Tracks and applies database structure changes. |

**How the database will work:**

MySQL will store the application's permanent data, including users and other entities required by RondoTime.

Prisma will act as the connection between NestJS and MySQL. It will allow developers to query, create, update, and delete records using TypeScript.

Prisma migrations will help keep the database structure synchronized with the application's models as the project evolves.

---

## 3. Architecture

The project will use a **modular monolithic architecture**.

This means the backend will be one application organized into separate functional modules, rather than several independent microservices.

Each module will manage a specific area of the application.

Example structure:

```text
rondotime/
│
├── apps/
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── layouts/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── routes/
│   │   │   ├── types/
│   │   │   └── assets/
│   │   └── package.json
│   │
│   └── backend/
│       ├── src/
│       │   ├── modules/
│       │   ├── common/
│       │   ├── config/
│       │   ├── prisma/
│       │   └── main.ts
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── migrations/
│       └── package.json
│
├── packages/
│   └── shared/
│       └── src/
│
├── docs/
│
├── docker-compose.yml
├── package.json
└── README.md
```

The actual modules, pages, and routes will be defined after reviewing the original RondoTime project.

---

## 4. How the Application Works

The general communication flow will be:

```text
USER
  |
  v
REACT + TYPESCRIPT
  |
  | HTTP Request (REST API)
  v
NESTJS BACKEND
  |
  | Validation and Business Logic
  v
PRISMA ORM
  |
  | Database Queries
  v
MYSQL DATABASE
  |
  | Query Results
  v
NESTJS BACKEND
  |
  | JSON Response
  v
REACT INTERFACE
  |
  v
USER SEES THE RESULT
```

Each technology has a specific responsibility. This separation makes the application easier to maintain, test, and expand.

---

## 5. Design System and User Experience

The new interface will follow a modern, colorful, and premium design direction.

### Design goals

- Clean and attractive layouts.
- Strong typography and visual hierarchy.
- Modern navigation and page layouts.
- Consistent spacing and reusable components.
- Responsive design across screen sizes.
- Smooth transitions and animations.
- Accessible forms and interactive elements.
- Light and dark themes where appropriate.

### Suggested visual direction

- Primary color: Purple `#6755E8`
- Secondary color: Teal `#14B8A6`
- Accent color: Pink `#F472B6`
- Highlight color: Amber `#F59E0B`
- Dark background: `#111827`
- Light background: `#F8FAFC`

The final design system will be adapted to RondoTime's identity and purpose.

---

## 6. Security

Security will be considered from the beginning of development.

Planned measures include:

- Password hashing using Argon2id.
- Secure authentication and session management.
- Role-based access control when required.
- Server-side validation.
- Protection against common web vulnerabilities.
- API rate limiting.
- Secure environment variable management.
- Proper database permissions.
- Audit logging for important operations where appropriate.

---

## 7. Performance and Code Quality

The rebuild will focus on:

- Optimized frontend bundles.
- Lazy loading and code splitting.
- Efficient database queries.
- Pagination for large datasets.
- Proper database indexing.
- Reusable components and services.
- Consistent TypeScript types.
- Error handling and logging.
- Clean separation of responsibilities.

Performance targets will be measured during testing, with goals such as:

- Largest Contentful Paint (LCP): under 2.5 seconds.
- Interaction to Next Paint (INP): under 200 milliseconds.
- Cumulative Layout Shift (CLS): under 0.1.

These are targets, not guaranteed results.

---

## 8. Testing

| Technology | Purpose |
|---|---|
| Jest | Tests backend services and application logic. |
| Playwright | Tests real user journeys through the application. |

Testing will cover important business logic, API behavior, authentication, database operations, and critical user interactions.

---

## 9. Deployment and Development Environment

| Technology | Purpose |
|---|---|
| Docker | Provides consistent development and deployment environments. |
| Docker Compose | Runs services such as the backend and MySQL together. |
| Environment Variables | Stores configuration and secrets outside source code. |

The project will support a consistent local development environment and a production deployment process.

---

## 10. Development Roadmap

### Phase 1 — Project Discovery
- Review the original RondoTime source code.
- Understand the original purpose and functionality.
- Identify existing pages, routes, and features.
- Review the old database structure.
- Identify what should be retained, improved, replaced, or removed.

### Phase 2 — Project Foundation
- Set up the project structure.
- Configure React, TypeScript, and Vite.
- Configure NestJS.
- Configure Prisma and MySQL.
- Set up environment variables and development tools.

### Phase 3 — Backend Development
- Design the new database schema.
- Create Prisma models and migrations.
- Build backend modules.
- Implement API endpoints.
- Add validation, security, and error handling.
- Document APIs with Swagger.

### Phase 4 — Frontend Development
- Create the design system.
- Build reusable components.
- Implement application layouts.
- Develop pages and navigation.
- Connect React to the REST API.
- Add responsive behavior and animations.

### Phase 5 — Testing and Optimization
- Test frontend and backend functionality.
- Check database integrity.
- Fix bugs.
- Optimize performance.
- Review security.
- Test on different devices and browsers.

### Phase 6 — Production
- Prepare production configuration.
- Configure deployment.
- Set up database backups.
- Deploy the application.
- Monitor errors and performance.

---

## 11. Project Documentation

The `docs/` directory will contain additional documentation:

| File | Description |
|---|---|
| `PROJECT.md` | Project purpose, objectives, and scope. |
| `TECH_STACK.md` | Explanation of the selected technologies. |
| `ARCHITECTURE.md` | Application architecture and communication flow. |
| `DATABASE.md` | Database tables, relationships, and constraints. |
| `API.md` | REST API documentation. |
| `ROUTES.md` | Frontend routes and page structure. |
| `DESIGN_SYSTEM.md` | Colors, typography, components, and UI rules. |
| `FEATURES.md` | Complete list of application features. |
| `SECURITY.md` | Security architecture and practices. |
| `ROADMAP.md` | Development phases and progress. |
| `CHANGELOG.md` | Version history and changes. |

---

## 12. Project Principles

RondoTime v0.2 will follow these principles:

1. Build the application from the ground up.
2. Keep the original project's identity and purpose.
3. Use TypeScript consistently across frontend and backend.
4. Keep the code organized and maintainable.
5. Use MySQL as the relational database.
6. Keep database operations centralized through Prisma.
7. Build reusable and consistent UI components.
8. Prioritize security and performance.
9. Test important functionality before release.
10. Design the architecture to support future development.

---

## 13. Version Information

**Project:** RondoTime  
**Version:** 0.2.0  
**Development status:** Planning / Rebuilding  
**Frontend:** React + TypeScript + Vite  
**Backend:** NestJS + TypeScript  
**ORM:** Prisma  
**Database:** MySQL  
**Architecture:** Modular Monolith  
**API:** REST + Swagger / OpenAPI  
**Testing:** Jest + Playwright  
**Deployment:** Docker

---

## 14. Final Note

RondoTime v0.2 represents a complete new foundation for the project.

The objective is not simply to make the old application look better. It is to rebuild the entire system with a modern architecture, better code organization, a redesigned interface, and a reliable database structure.

The original source code will be used as a reference to understand the existing functionality and project identity before defining the final features and implementation.
