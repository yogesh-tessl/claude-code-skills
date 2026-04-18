---
name: test-case-generator
description: "Analyze project code to generate test cases with assertions, mocks, and edge-case coverage using pytest, Jest, JUnit, or the project's framework. Use when the user asks to write tests, generate a test suite, improve test coverage, add unit or integration tests, or identify untested code paths."
---

# Test Case Generator

## Core Workflow

1. **Scan project structure**: Identify source files, existing test directories, and the testing framework in use (detect from `package.json`, `pyproject.toml`, `pom.xml`, or existing test files).
2. **Select testable units**: Prioritize functions with complex logic, multiple branches, or no existing tests.
3. **Generate tests**:
   - **Unit tests**: One test function per behavior, with descriptive names (`test_<function>_<scenario>`).
   - **Edge cases**: Boundary values, empty inputs, null/None, type mismatches, large inputs.
   - **Integration tests**: Test component interactions through public APIs.
4. **Run and validate**:
   ```bash
   # Python
   pytest tests/ -v --tb=short

   # JavaScript
   npx jest --verbose

   # Java
   mvn test -pl module-name
   ```
5. **Fix failures**: If generated tests fail, check whether the test or the source code is wrong. Fix test logic; flag potential source bugs.

## Example Output (pytest)

Given a function:
```python
def calculate_discount(price, percentage):
    if not 0 <= percentage <= 100:
        raise ValueError("Percentage must be between 0 and 100")
    return price * (1 - percentage / 100)
```

Generated tests:
```python
import pytest
from app.pricing import calculate_discount

def test_calculate_discount_standard():
    assert calculate_discount(100, 10) == 90.0

def test_calculate_discount_zero_percent():
    assert calculate_discount(50, 0) == 50.0

def test_calculate_discount_full():
    assert calculate_discount(200, 100) == 0.0

def test_calculate_discount_invalid_percentage():
    with pytest.raises(ValueError):
        calculate_discount(100, -5)
```

## Bundled Resources

- `scripts/generate_tests.py`: Template script for code analysis and test generation.
- `references/testing_patterns.md`: Testing patterns, frameworks, and best practices.
