---
name: python-project-rules
description: Mandatory OOP and class-based rules for Python projects. Use this when creating or refactoring Python code to ensure strict encapsulation, reusability, and maintainability through Object-Oriented principles.
---

# Python Project Rules

This skill enforces a strict Object-Oriented approach to Python development, ensuring code is modular, encapsulated, and maintainable.

## Core Mandates

### 1. Class-Based Architecture
- **Mandatory Classes**: All logic must be implemented within classes. Standalone functions are prohibited unless they are factory functions or required by a framework entry point.
- **Strict OOP**: Follow encapsulation, inheritance, and polymorphism patterns as defined in [oop-principles.md](references/oop-principles.md).

### 2. Encapsulation & Access Control
- **Private State**: Use `__` prefix for internal state that should not be accessed outside the class.
- **Properties**: Use `@property` for state access to allow for future logic/validation without breaking the API.

### 3. Formatting & Linting Rules
- **Line Length**: Max 88 characters (Black/Ruff default).
- **Imports**: Grouped by (1. Standard library, 2. Third-party, 3. Local) and sorted alphabetically.
- **Naming**: Classes in `PascalCase`, methods/functions/variables in `snake_case`, constants in `UPPER_SNAKE_CASE`.

### 4. Standards & Tooling
- **Formatting**: Adhere to PEP 8 using `ruff format`.
- **Linting**: Use `ruff check` for static analysis.
- **Typing**: Mandatory type hints for all class members and methods. Verify with `mypy`.
- **Testing**: Use `pytest` for class-level unit testing.

### 5. Virtual Environment Usage
- **Mandatory `.venv`**: All Python projects must utilize a dedicated virtual environment named `.venv` to manage dependencies. Activation of this virtual environment is required before running any project scripts or commands.

## References

- **[oop-principles.md](references/oop-principles.md)**: Detailed guidelines on encapsulation, reusability, formatting, and design patterns.
