# Python Coding Style Guide

This document outlines the coding conventions and best practices for this Python project. Adherence to this guide will ensure the code is readable, maintainable, and consistent.

---

## 1. Code Structure

- Organize the code into modules and packages.
- Keep each file focused on a single module or logical unit.
- Avoid long files. Split them into multiple smaller files if needed.

```python
# Good: Split related logic into modules.
from .models import User, Poll
from .views import poll_results
```

## 2. Naming Conventions

- **Variables**: Use descriptive names and snake_case.
- **Functions**: Use snake_case for function names.
- **Classes**: Use PascalCase for class names.
- **Constants**: Use UPPERCASE_WITH_UNDERSCORES for constants.

```python
MAX_RETRIES = 5
user_name = "JohnDoe"
class PollManager:
    ...
```

## 3. Imports

- Use absolute imports, unless working within the same module where relative imports are more concise.
- Group imports into three sections: standard library, third-party packages, and local modules. Each section should be separated by a blank line.

```python
# Correct import structure
import os
import sys

import django
from decouple import config

from .models import User, Poll
```

- Avoid wildcard (`*`) imports.

## 4. Code Layout

- **Indentation**: Use 4 spaces per indentation level. Do not use tabs.
- **Line length**: Limit all lines to a maximum of 79 characters.
- **Blank lines**: 
  - Two blank lines between top-level definitions (e.g., functions, classes).
  - One blank line between methods in a class.
- **Spaces**:
  - Around operators (`x = 10`, `y += 1`, `result = x + y`).
  - After commas in lists or function arguments.
  
```python
def my_function(param1, param2):
    result = param1 + param2
    return result
```

## 5. Docstrings and Comments

- Use **docstrings** to document all public modules, functions, classes, and methods. Use triple double-quotes (`"""`).
- **Comments**: Use inline comments to explain the purpose of non-obvious code.
- Follow the PEP-257 convention for docstrings. The first line should be a short summary, followed by a blank line and any additional details.

```python
def calculate_area(radius):
    """
    Calculate the area of a circle.

    Args:
        radius (float): The radius of the circle.

    Returns:
        float: The area of the circle.
    """
    return 3.14 * radius ** 2
```

## 6. Type Hinting

- Use type hints for function signatures and variables to make code easier to understand and maintain.

```python
def add(x: int, y: int) -> int:
    return x + y
```

## 7. Error Handling

- Use exceptions judiciously. Catch only specific exceptions (not `Exception` or `BaseException`).
- Avoid using exceptions for control flow.
- Provide informative error messages when raising exceptions.

```python
try:
    value = int(user_input)
except ValueError:
    print("Invalid input: Please enter a number.")
```

## 8. Logging

- Use the `logging` module for logging. Do not use `print()` for debugging.
- Set up loggers at the module level. Make sure to log at appropriate levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`).

```python
import logging

logger = logging.getLogger(__name__)

def process_data(data):
    logger.info("Processing data")
    ...
```

## 9. Testing

- Write unit tests for all major functionality.
- Use descriptive names for test functions.
- Mock external dependencies in tests.
- Keep test cases isolated from one another.

```python
import unittest

class TestMathOperations(unittest.TestCase):
    
    def test_addition(self):
        self.assertEqual(add(1, 2), 3)
```

## 10. Linting

- Use `flake8` to check for PEP8 compliance and ensure code quality.
- Run the linter before committing code.

```bash
$ flake8 .
```

## 11. Version Control

- Commit code frequently with descriptive messages.
- Follow branch naming conventions (e.g., `feature/feature-name`, `bugfix/bug-name`).
- Perform code reviews before merging into the `main` branch.

```bash
# Good commit message
$ git commit -m "Implement authentication and user login system"
```

---

Adhering to these guidelines will help us maintain high-quality, consistent, and maintainable code across the project. Happy coding!
```

This Markdown guide covers Python coding best practices, including naming conventions, layout, imports, error handling, and more. You can adjust it to suit any specific project needs!