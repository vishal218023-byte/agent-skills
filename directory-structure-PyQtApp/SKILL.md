---
name: directory-structure-PyQtApp
description: Provides guidelines and structures for organizing PyQt application projects, enforcing a modular and scalable directory structure. Use this when initializing a new PyQt project or refactoring an existing one.
---

# PyQt Application Directory Structure Guidelines

This skill provides a recommended directory structure for PyQt applications, focusing on modularity, scalability, and maintainability.

## Core Mandates

### 1. Project Root Layout

A consistent top-level structure promotes quick understanding of the project's purpose.

-   **`/src`**: Contains all primary application source code.
-   **`/res`**: (Resources) Stores UI files (`.ui`), images, icons, and other static assets used by the application.
-   **`/docs`**: Project documentation, design documents, and user manuals.
-   **`/tests`**: All unit, integration, and end-to-end tests.
-   **`/config`**: Configuration files for different environments (e.g., development, production).
-   **`/dist` or `/build`**: Compiled executables, installers, or deployment-ready packages.
-   **`/venv`**: Python virtual environment (if not managed globally).

### 2. Application Source Code (`/src`)

The `/src` directory is the heart of the application, organized for modularity.

-   **`/src/main.py`**: The main entry point of the application.
-   **`/src/core`**: Core application logic, non-UI related functionalities.
    -   `/src/core/settings.py`: Application settings and configurations.
    -   `/src/core/logger.py`: Logging setup.
-   **`/src/gui`**: All GUI-related code.
    -   **`/src/gui/windows`**: Main application windows or dialogs.
        -   `/src/gui/windows/main_window.py`
        -   `/src/gui/windows/about_dialog.py`
    -   **`/src/gui/widgets`**: Reusable custom widgets.
        -   `/src/gui/widgets/custom_button.py`
        -   `/src/gui/widgets/data_table.py`
    -   **`/src/gui/views`**: Complex views that combine multiple widgets.
        -   `/src/gui/views/dashboard_view.py`
    -   **`/src/gui/controllers`**: (If using MVC/MVP/MVVM) Logic for interacting with GUI components.
-   **`/src/modules`**: Independent, self-contained application modules or features.
    -   `/src/modules/user_management`
        -   `/src/modules/user_management/models.py`
        -   `/src/modules/user_management/views.py`
        -   `/src/modules/user_management/controllers.py`
    -   `/src/modules/data_processing`
-   **`/src/utils`**: General utility functions, helpers, and common classes.

### 3. Resources (`/res`)

Organized storage for all application resources.

-   **`/res/ui`**: Qt Designer `.ui` files.
-   **`/res/images`**: Application icons, splash screens, and other images.
-   **`/res/styles`**: QSS (Qt Style Sheets) files.
-   **`/res/translations`**: `.ts` (translation source) and `.qm` (compiled translation) files for internationalization.

### 4. Naming Conventions

Consistency in naming is crucial for clarity.

-   **Directories**: `snake_case` (e.g., `user_management`, `data_processing`).
-   **Python Modules/Files**: `snake_case` (e.g., `main_window.py`, `user_service.py`).
-   **Classes**: `PascalCase` (e.g., `MainWindow`, `UserService`).
-   **Functions/Methods/Variables**: `snake_case`.
-   **Constants**: `UPPER_SNAKE_CASE`.

## Usage Recommendations

-   **Start Simple**: For small projects, a flatter structure might suffice initially, but keep scalability in mind.
-   **Consistency is Key**: Once a pattern is established, stick to it across the entire project.
-   **Separate Concerns**: Ensure each directory and module has a clear, single responsibility.
-   **Use Qt Designer**: For UI files, design in Qt Designer and then compile `.ui` files to Python using `pyuic5` or `pyside2-uic` into a dedicated build directory or integrate into the build process.
