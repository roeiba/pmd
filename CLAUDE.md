# provisioner-GONNJn

Node.js project for Claude Code configuration provisioning.

## Tech Stack
- Runtime: Node.js
- Language: JavaScript
- Type: Node.js project

## Project Structure
```
agent_data/
├── settings.json          # Claude Code configuration
├── agents/                # Specialized sub-agents
│   ├── code-reviewer.md
│   ├── debugger.md
│   └── test-writer.md
└── skills/                # Reusable capabilities
    └── project-conventions/
```

## Available Agents

- **code-reviewer**: Reviews code quality, security, and best practices
- **debugger**: Diagnoses and fixes errors and unexpected behavior
- **test-writer**: Creates comprehensive test suites

## Available Skills

- **project-conventions**: Enforces coding standards and conventions

## Development Commands

```bash
# Run tests
npm test

# Lint code
npm run lint

# Start development
npm start
```

## Coding Conventions

- Use modern ES6+ syntax (const/let, async/await)
- Use 2-space indentation
- Single quotes for strings
- camelCase for variables/functions
- Write tests for new features
- Handle errors gracefully with try-catch

## Security

- Never commit secrets or API keys
- Use environment variables for sensitive data
- Validate all user inputs
- Keep dependencies updated

## Important Notes

- Run tests before committing code
- Follow semantic commit message format
- Keep functions small and focused
- Document complex logic
