# GEMINI.md - Project Context

## Directory Overview
This directory serves as a workspace for developing and managing **Gemini CLI Skills**. It currently contains the definitions and packaged versions of two skills: `python-project-rules` and `directory-structure-webapp`.

## Project Structure
- **`python-project-rules/`**: The source directory for the Python OOP rules skill.
    - **`SKILL.md`**: The main entry point and metadata for the skill, defining core mandates for class-based architecture, encapsulation, and tooling.
    - **`references/oop-principles.md`**: Detailed procedural guidance on OOP design patterns, reusability, and formatting conventions.
- **`python-project-rules.skill`**: The packaged, distributable version of the `python-project-rules` skill ready for installation.
- **`directory-structure-webapp/`**: The source directory for the Web Application directory structure skill.
    - **`SKILL.md`**: The main entry point and metadata for the skill, providing guidelines for organizing web application projects.
- **`directory-structure-webapp.skill`**: The packaged, distributable version of the `directory-structure-webapp` skill ready for installation.

## Key Development Conventions

### Python OOP Standards (`python-project-rules`)
When working with Python code under these rules:
- **Mandatory Class-Based Design**: No standalone functions; encapsulate all logic within classes.
- **Encapsulation**: Use `__` for private state and `@property` for attribute access.
- **Formatting**: Max line length of 88 characters, sorted imports, and strict naming conventions (PascalCase for classes, snake_case for methods/variables).
- **Tooling**: Use `ruff` for formatting and linting, `mypy` for type checking, and `pytest` for testing.

### Web Application Directory Structure (`directory-structure-webapp`)
When structuring web application projects:
- **Project Root Layout**: Consistent top-level structure including `/src`, `/public`, `/tests`, `/docs`.
- **Frontend Organization**: Detailed guidelines for organizing components, pages, services, state management, and utilities within the `/src` directory.
- **Backend Organization**: Guidelines for controllers, services, models, routes, and middleware for backend `/src` directories.
- **Naming Conventions**: Strict adherence to `kebab-case` for directories, `PascalCase` for components/classes, and `camelCase` or `snake_case` for utility files.

### Skill Management
- **Packaging**: Skills are packaged using the `package_skill.cjs` script from the Skill Creator.
- **Installation**: Use `gemini skills install <path> --scope user` to deploy skills.
- **Updates**: After modifying a skill, repackage it and run `/skills reload` in the interactive session.

## Usage
The contents of this directory are intended to be used as a reference for Python project standards and web application directory structures, and as a source for deploying the `python-project-rules` and `directory-structure-webapp` skills to Gemini CLI.
