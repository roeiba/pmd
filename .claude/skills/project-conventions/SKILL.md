---
name: project-conventions
description: Enforces project-specific coding conventions and standards. Use when writing or reviewing code to ensure consistency across the codebase.
---

# Project Conventions

This skill helps maintain consistent code quality and style across the project.

## Code Style

### JavaScript/Node.js Standards
- Use modern ES6+ syntax (const/let, arrow functions, async/await)
- Use 2-space indentation
- Use single quotes for strings
- Add semicolons at end of statements
- Use camelCase for variables and functions
- Use PascalCase for classes
- Use UPPER_SNAKE_CASE for constants

### Example
```javascript
// ✅ Good
const userName = 'John';
const API_KEY = process.env.API_KEY;

async function fetchUserData(userId) {
  const response = await fetch(`/api/users/${userId}`);
  return response.json();
}

// ❌ Avoid
var user_name = "John"
function fetchUserData(userId, callback) {
  // callback-based code
}
```

## File Organization

### Directory Structure
```
project/
├── src/           # Source code
├── tests/         # Test files
├── config/        # Configuration files
├── scripts/       # Utility scripts
└── docs/          # Documentation
```

### Naming Conventions
- Use kebab-case for file names: `user-service.js`
- Test files: `user-service.test.js` or `user-service.spec.js`
- Keep file names descriptive and concise
- Group related files in directories

## Error Handling

### Always Handle Errors Gracefully
```javascript
// ✅ Good - Async/await with try-catch
async function processData() {
  try {
    const data = await fetchData();
    return processResult(data);
  } catch (error) {
    console.error('Failed to process data:', error);
    throw new Error('Data processing failed');
  }
}

// ✅ Good - Promise with catch
fetchData()
  .then(processResult)
  .catch(error => console.error('Error:', error));

// ❌ Avoid - Unhandled promises
async function processData() {
  const data = await fetchData(); // No error handling
  return data;
}
```

## Documentation

### Function Documentation
```javascript
/**
 * Fetches user data from the API
 * @param {string} userId - The user's unique identifier
 * @returns {Promise<Object>} User data object
 * @throws {Error} If user not found or API fails
 */
async function getUserData(userId) {
  // implementation
}
```

### Inline Comments
- Explain WHY, not WHAT
- Comment complex logic
- Keep comments up to date
- Avoid obvious comments

```javascript
// ✅ Good - Explains reasoning
// Use exponential backoff to avoid overwhelming the API
await retryWithBackoff(apiCall, 3);

// ❌ Avoid - States the obvious
// Increment counter by 1
counter++;
```

## Testing Requirements

### Test Coverage
- Write tests for all new features
- Aim for 80%+ code coverage
- Test happy paths and edge cases
- Test error conditions

### Test Naming
```javascript
describe('UserService', () => {
  describe('getUserData', () => {
    it('should return user data when valid ID provided', () => {
      // test implementation
    });

    it('should throw error when user not found', () => {
      // test implementation
    });
  });
});
```

## Security Best Practices

### Never Commit Secrets
- Use environment variables for sensitive data
- Add `.env` to `.gitignore`
- Use `.env.example` for documentation

```javascript
// ✅ Good
const apiKey = process.env.API_KEY;

// ❌ Never do this
const apiKey = 'sk-1234567890abcdef';
```

### Input Validation
- Validate all user inputs
- Sanitize data before use
- Use parameterized queries for databases
- Validate types and ranges

## Dependencies

### Package Management
- Keep dependencies up to date
- Review package.json regularly
- Use exact versions for critical dependencies
- Audit for security vulnerabilities with `npm audit`

### Import Style
```javascript
// ✅ Good - Organized imports
const fs = require('fs');
const path = require('path');

const express = require('express');
const morgan = require('morgan');

const { getUserData } = require('./services/user-service');
const config = require('./config');

// ❌ Avoid - Messy imports
const express = require('express');
const { getUserData } = require('./services/user-service');
const fs = require('fs');
```

## Git Conventions

### Commit Messages
- Use present tense: "Add feature" not "Added feature"
- First line under 50 characters
- Provide context in description
- Reference issue numbers when applicable

```
Add user authentication endpoint

- Implement JWT token generation
- Add login validation middleware
- Include password hashing with bcrypt

Fixes #123
```

### Branch Naming
- `feature/feature-name` - New features
- `bugfix/bug-description` - Bug fixes
- `hotfix/critical-fix` - Critical production fixes
- `refactor/component-name` - Code refactoring

## Instructions for Using This Skill

When writing or reviewing code:
1. Check that code follows the style guide
2. Verify proper error handling is in place
3. Ensure functions are documented
4. Confirm tests are written
5. Validate security best practices
6. Review git conventions before committing

This skill helps maintain a clean, consistent, and professional codebase.
