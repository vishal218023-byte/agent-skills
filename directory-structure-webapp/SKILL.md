---
name: directory-structure-webapp
description: Provides guidelines and structures for organizing web application projects, ensuring consistency and maintainability across frontend, backend, and full-stack environments. Use this when initializing a new web project or structuring an existing one.
---

# Web Application Directory Structure Guidelines

This skill provides a recommended directory structure for modern web applications, focusing on maintainability, scalability, and clarity. It covers common patterns for frontend-heavy, full-stack, or API-first projects.

## Core Mandates

### 1. Project Root Layout

A consistent top-level structure promotes quick understanding of the project's purpose.

-   **`/src`**: Contains all primary application source code.
-   **`/public`**: Static assets served directly by the web server (e.g., `index.html`, `favicon.ico`).
-   **`/dist` or `/build`**: Compiled and optimized output (managed by build tools).
-   **`/node_modules`**: Third-party dependencies (managed by `npm`, `yarn`, etc.).
-   **`/tests`**: All unit, integration, and end-to-end tests.
-   **`/docs`**: Project documentation, diagrams, and API specifications.
-   **`/config`**: Configuration files for various environments (e.g., `webpack.config.js`, `jest.config.js`).

### 2. Frontend Application (`/src` within a Frontend or Full-stack Project)

For typical component-based frontend frameworks (React, Vue, Angular):

-   **`/src/assets`**: Images, fonts, and global stylesheets.
    -   `/src/assets/images`
    -   `/src/assets/styles` (e.g., `_variables.scss`, `main.css`)
-   **`/src/components`**: Reusable UI components.
    -   `/src/components/common` (e.g., `Button.jsx`, `Modal.jsx`)
    -   `/src/components/layout` (e.g., `Header.jsx`, `Footer.jsx`)
-   **`/src/pages` or `/src/views`**: Top-level components representing application views/routes.
    -   `/src/pages/HomePage.jsx`
    -   `/src/pages/AboutPage.jsx`
-   **`/src/services`**: API calls, external service integrations.
    -   `/src/services/authService.js`
    -   `/src/services/userService.js`
-   **`/src/store` or `/src/redux`**: State management (e.g., Redux, Vuex, Zustand).
    -   `/src/store/index.js`
    -   `/src/store/modules/user.js`
-   **`/src/utils`**: Helper functions, constants, shared utilities.
    -   `/src/utils/helpers.js`
    -   `/src/utils/constants.js`
-   **`/src/hooks`**: Custom React Hooks or similar (if applicable).
-   **`/src/App.jsx`**: Main application component.
-   **`/src/index.js`**: Entry point of the application.

### 3. Backend/API Application (`/src` within a Backend or Full-stack Project)

For typical backend frameworks (Node.js/Express, Python/Flask/Django, Ruby on Rails):

-   **`/src/controllers`**: Handle incoming requests, interact with services.
-   **`/src/services`**: Business logic, data manipulation.
-   **`/src/models`**: Database schemas, ORM definitions.
-   **`/src/routes`**: API endpoints, route definitions.
-   **`/src/middleware`**: Express/Koa middleware, authentication/authorization logic.
-   **`/src/config`**: Environment-specific configurations.
-   **`/src/utils`**: General utility functions.
-   **`/src/app.js` or `app.py`**: Main application setup and entry point.

### 4. Naming Conventions

Consistency in naming across files and directories is crucial for navigation.

-   **Directories**: `kebab-case` (e.g., `my-component`, `user-management`).
-   **Components/Classes**: `PascalCase` (e.g., `MyComponent.jsx`, `UserService.js`).
-   **Utility/Helper Files**: `camelCase` or `snake_case` (e.g., `dataFormatter.js`, `user_utils.py`).
-   **Static Assets**: `kebab-case` (e.g., `logo-full.png`).

## Usage Recommendations

-   **Start Simple**: Don't over-engineer the structure for small projects. Add complexity as the project grows.
-   **Consistency is Key**: Once a pattern is established, stick to it across the entire project.
-   **Tools**: Utilize scaffolding tools (e.g., `create-react-app`, `Next.js CLI`, `Nest CLI`) where appropriate, and then adapt their output to these guidelines.
