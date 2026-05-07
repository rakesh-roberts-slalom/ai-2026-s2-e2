# Testing Guidelines

This document outlines the testing principles and requirements for the AI 2026 S2 E2 project.

## Testing Requirements

All code contributions must include appropriate test coverage. Testing is a core part of our development process and ensures code quality, reliability, and maintainability.

### Test Types

The project requires three levels of testing:

#### 1. Unit Tests
- **Purpose**: Test individual functions, methods, and components in isolation
- **Scope**: Test a single unit of functionality with mocked dependencies
- **Framework**: Jest
- **Example**: Testing a utility function or component prop validation
- **Location**: Place unit tests in `__tests__/` directories alongside the code being tested
- **Naming**: Use `.test.js` or `.spec.js` file extensions

#### 2. Integration Tests
- **Purpose**: Test how multiple units work together
- **Scope**: Test the interaction between components, services, and modules
- **Framework**: Jest
- **Example**: Testing a feature that uses multiple functions or services together
- **Location**: Place integration tests in `__tests__/` directories
- **Naming**: Label clearly as integration tests (e.g., `feature.integration.test.js`)

#### 3. End-to-End (E2E) Tests
- **Purpose**: Test complete user workflows from the frontend through the backend
- **Scope**: Test real user interactions with the full application stack
- **Tools**: Tools like Cypress or Playwright (to be implemented as project scales)
- **Example**: Testing a user login flow, form submission, or full feature workflow
- **Location**: Dedicated `e2e/` directory
- **Naming**: Use `.e2e.test.js` file extensions

## New Feature Requirements

All new features must include:

1. **Unit Tests**: Minimum 80% code coverage for new functions and components
2. **Integration Tests**: Tests verifying the feature works with dependent modules
3. **E2E Tests** (when applicable): Tests for user-facing features that verify the complete workflow
4. **Test Documentation**: Comments explaining what is being tested and why

## Test Maintainability Principles

Tests should be written with maintainability as a priority:

### 1. Clear and Descriptive Names
- Test names should clearly describe what is being tested and the expected outcome
- Use format: `describe('component/function', () => it('should [expected behavior]', ...))`
- Example: `it('should display error message when email is invalid')`

### 2. Arrange-Act-Assert Pattern
- Organize tests into three clear sections:
  - **Arrange**: Set up test data and preconditions
  - **Act**: Execute the code being tested
  - **Assert**: Verify the results
- Makes tests easier to read and understand

### 3. DRY (Don't Repeat Yourself)
- Use `beforeEach()` and `afterEach()` hooks to avoid duplicating setup and teardown code
- Create helper functions for common test operations
- Share test fixtures and mock data

### 4. Avoid Flaky Tests
- Use deterministic test data
- Avoid relying on timing, random values, or external state
- Mock external dependencies consistently
- Clean up state between tests

### 5. Test Readability
- Keep tests concise and focused on a single behavior
- Use descriptive variable names
- Avoid complex logic in tests; tests should be simple to understand

### 6. Minimal Mocking
- Mock only external dependencies (APIs, databases, third-party services)
- Test real implementations when feasible to catch integration issues
- Document why a particular dependency was mocked

## Test Coverage Goals

- **Minimum**: 70% code coverage across the project
- **Target**: 80%+ code coverage for critical business logic
- **Exclude**: Configuration files, entry points, and third-party integrations (unless critical)

Use `npm test -- --coverage` to generate a coverage report.

## Running Tests

### Run All Tests
```bash
npm test
```

### Run Tests in Watch Mode
```bash
npm test -- --watch
```

### Generate Coverage Report
```bash
npm test -- --coverage
```

### Run Specific Test File
```bash
npm test -- <filename>
```

## Code Review Checklist

Before submitting a pull request, verify:

- [ ] All new features include unit tests
- [ ] Integration tests verify cross-module functionality
- [ ] E2E tests cover critical user workflows
- [ ] Test names clearly describe what is being tested
- [ ] Tests follow Arrange-Act-Assert pattern
- [ ] Mocked dependencies are documented
- [ ] Code coverage meets the minimum threshold
- [ ] All tests pass locally before pushing
- [ ] Tests are deterministic and not flaky

## Continuous Integration

Tests are automatically run on all pull requests. A PR cannot be merged until:
1. All tests pass
2. Code coverage meets the minimum threshold
3. No linting errors are present

## Questions or Issues?

If you have questions about testing guidelines or encounter issues with tests, reach out to the development team or create an issue in the repository.
