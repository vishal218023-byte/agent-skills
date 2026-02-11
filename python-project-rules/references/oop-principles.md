# Object-Oriented Programming Principles

All Python code in this project must adhere to strict Object-Oriented Programming (OOP) principles. Functional or procedural code is discouraged unless absolutely necessary for external interface compatibility.

## 1. Class-Based Implementation
- **Everything is a Class**: Logic should be encapsulated within classes. Avoid standalone functions.
- **Single Responsibility Principle (SRP)**: Each class should have one, and only one, reason to change.
- **Composition over Inheritance**: Prefer building complex objects by combining simpler ones rather than relying heavily on deep inheritance hierarchies.

## 2. Encapsulation
- **Attribute Access**: Use double underscores `__` for private attributes and single underscore `_` for protected attributes.
- **Property Decorators**: Use `@property` for getters and `.setter` for setters instead of public attributes when validation or logic is needed.
- **Interface Segregation**: Clients should not be forced to depend on methods they do not use. Keep interfaces small and focused.

## 3. Reusability
- **Abstraction**: Use Abstract Base Classes (ABCs) from the `abc` module to define interfaces and enforce implementation in subclasses.
- **Generics**: Use `typing.Generic` and TypeVars when designing classes that should work with multiple types while maintaining type safety.
- **Mixins**: Use mixin classes to provide discrete, reusable units of functionality across unrelated class hierarchies.

## 4. Maintainability
- **Type Hinting**: All methods must have type hints for parameters and return values.
- **Documentation**: Every class and public method must have a docstring explaining its purpose, parameters, and return value.
- **Explicit over Implicit**: Avoid "magic" behavior (e.g., heavy use of `__getattr__` or `__setattr__`) that makes code harder to trace.

## 5. Formatting and Naming Conventions
- **Line Length**: Adhere to a maximum line length of 88 characters to ensure readability across different screen sizes and side-by-side diffs.
- **Import Sorting**: 
    1. Standard library imports.
    2. Related third party imports.
    3. Local application/library specific imports.
    *Each group should be separated by a blank line and sorted alphabetically.*
- **Naming Styles**:
    - `ClassName`: PascalCase.
    - `method_name`: snake_case.
    - `variable_name`: snake_case.
    - `CONSTANT_NAME`: UPPER_SNAKE_CASE.
    - `_protected_member`: single leading underscore.
    - `__private_member`: double leading underscore.
