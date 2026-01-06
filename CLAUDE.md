# CLAUDE.md - AI Assistant Guide for cap-cal

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**Repository:** cap-cal
**Owner:** cosmosjeon
**Status:** New project (initial setup)

This repository is in its initial setup phase. The project name "cap-cal" suggests a calendar or capacity-related application. Update this section as the project purpose becomes clearer.

## Repository Structure

```
cap-cal/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (project files to be added)
```

*Update this section as the codebase grows.*

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Documentation: `docs/<description>`
- Claude-assisted branches: `claude/<description>-<session-id>`

### Commit Message Guidelines

Use conventional commits format:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks

Example: `feat: add calendar event creation endpoint`

### Before Committing

1. Run any available linters/formatters
2. Run tests if available
3. Ensure no sensitive data (API keys, credentials) is committed

## AI Assistant Guidelines

### General Principles

1. **Read before writing** - Always examine existing code before making changes
2. **Minimal changes** - Make focused changes that address the specific task
3. **Preserve patterns** - Follow existing code conventions and patterns
4. **No over-engineering** - Keep solutions simple and direct

### Code Style

*Update these guidelines as project conventions are established:*

- Follow language-specific best practices
- Maintain consistent formatting with existing code
- Use meaningful variable and function names
- Add comments only where logic is non-obvious

### Testing

- Write tests for new functionality when a testing framework is in place
- Run existing tests before committing changes
- Update tests when modifying existing functionality

### Security Considerations

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate user input at system boundaries
- Be cautious with file system and network operations

## Common Tasks

### Setting Up the Project

```bash
# Clone the repository
git clone <repository-url>
cd cap-cal

# (Add setup commands as project develops)
```

### Running the Project

*Add run commands when the project structure is established.*

### Running Tests

*Add test commands when testing framework is configured.*

## Key Files and Directories

*Document important files and their purposes as the project grows:*

| Path | Description |
|------|-------------|
| `CLAUDE.md` | AI assistant guidelines |
| *(add more)* | *(descriptions)* |

## Architecture Notes

*Document architectural decisions and patterns as they emerge:*

- (Architecture notes to be added)

## Troubleshooting

*Add common issues and solutions as they are discovered:*

- (Troubleshooting notes to be added)

---

*Last updated: 2026-01-06*
*Update this file as the project evolves to keep AI assistants informed of current conventions and structure.*
