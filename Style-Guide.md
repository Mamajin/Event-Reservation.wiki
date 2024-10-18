## Coding Style Guide

This document outlines the coding conventions and best practices for our projects using Django for the backend and React for the frontend. Adherence to this guide will ensure that the code is readable, maintainable, and consistent across both technologies.

---
## 1. Backend (Django)
### 1.1 Code Structure

- Organize the code into modules and packages.
- Keep each file focused on a single module or logical unit.
- Avoid long files. Split them into multiple smaller files if needed.

```python
# Good: Split related logic into modules.
from .models import User, Poll
from .views import poll_results
```

### 1.2 Naming Conventions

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

### 1.3 Imports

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

### 1.4 Code Layout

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

### 1.5 Docstrings and Comments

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

### 1.6 Type Hinting

- Use type hints for function signatures and variables to make code easier to understand and maintain.

```python
def add(x: int, y: int) -> int:
    return x + y
```

### 1.7 Error Handling

- Use exceptions judiciously. Catch only specific exceptions (not `Exception` or `BaseException`).
- Avoid using exceptions for control flow.
- Provide informative error messages when raising exceptions.

```python
try:
    value = int(user_input)
except ValueError:
    print("Invalid input: Please enter a number.")
```

### 1.8 Logging

- Use the `logging` module for logging. Do not use `print()` for debugging.
- Set up loggers at the module level. Make sure to log at appropriate levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`).

```python
import logging

logger = logging.getLogger(__name__)

def process_data(data):
    logger.info("Processing data")
    ...
```

### 1.9 Testing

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

### 1.10 Linting

- Use `flake8` to check for PEP8 compliance and ensure code quality.
- Run the linter before committing code.

```bash
$ flake8 .
```

### 1.11 Version Control

- Commit code frequently with descriptive messages.
- Follow branch naming conventions (e.g., `feature/feature-name`, `bugfix/bug-name`).
- Perform code reviews before merging into the `main` branch.

```bash
# Good commit message
$ git commit -m "Implement authentication and user login system"
```

---
## 2. Frontend (React)

### 2.1 File Structure

- Organize components, pages, and styles logically.
```bash
src/
├── assets/
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   ├── Button.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
├── styles/
│   ├── global.css
├── App.jsx
└── index.js
```

### 2.2 Component Naming

- Use PascalCase for component filenames and their respective component names.
  - Example: EventCard.jsx for a component named EventCard.

### 2.3 Component Structure

- Organize components in a clear structure:
```bash
import React from 'react';

const MyComponent = () => {
    // State and hooks here

    return (
        <div className="my-class">
            {/* JSX goes here */}
        </div>
    );
};

export default MyComponent;
```

### 2.4 Tailwind CSS
- Use Tailwind classes for styling. Avoid adding custom CSS unless necessary.
- Use utility-first approach: apply multiple utility classes directly in JSX.
- Group Tailwind classes logically, e.g., layout, typography, colors:
```bash
<div className="flex items-center justify-between p-4 bg-gray-100 text-gray-800">
    <h1 className="text-lg font-bold">Title</h1>
    <button className="px-4 py-2 bg-blue-500 text-white rounded">Click Me</button>
</div>
```

### 2.5 Prop Types and Default Props
- Use PropTypes for type-checking (optional, but recommended for clarity).
```bash
import PropTypes from 'prop-types';

const MyComponent = ({ title, onClick }) => {
    return (
        <button onClick={onClick} className="bg-blue-500 text-white">
            {title}
        </button>
    );
};

MyComponent.propTypes = {
    title: PropTypes.string.isRequired,
    onClick: PropTypes.func.isRequired,
};
```

### 2.6 Hooks and State Management

- Use hooks (useState, useEffect, etc.) at the top of your functional components.
- Organize state management and effects clearly.
```bash
const MyComponent = () => {
    const [count, setCount] = useState(0);

    useEffect(() => {
        // Side effects here
    }, [count]);

    return <div>{count}</div>;
};
```

### 2.7 Event Handlers
- Name event handlers with the handle prefix.
```bash
const handleClick = () => {
    // Handle click event
};
```

### 2.8 Comments and Documentation

- Use comments to explain complex logic but avoid over-commenting.

### 2.9 Version Control

- Use meaningful commit messages.
- Follow a branching strategy (e.g., feature branches, main branch for production).

---

## Final Reminders

- Review and Update: Regularly review and update this guide to reflect new best practices or tools that may emerge as we continue to grow and evolve in our development practices.
- Ask Questions: If you have questions or need clarification on any of the guidelines, don’t hesitate to ask fellow team members or refer to official documentation for Django and React.
- Continuous Improvement: Strive for continuous improvement in your coding practices. Share feedback and suggestions to enhance this guide for the benefit of the entire team.

Thank you for your commitment to writing high-quality code!