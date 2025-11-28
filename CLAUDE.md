# CLAUDE.md - AI Assistant Guide for Catball

This document provides comprehensive guidance for AI assistants working on the Catball codebase.

## Repository Overview

**Repository:** Catball
**Status:** New/Empty Repository
**Last Updated:** 2025-11-27

This is a newly initialized repository. As the codebase develops, this document should be updated to reflect the actual structure, conventions, and workflows.

## Purpose of This Document

This CLAUDE.md file serves as a living guide for AI assistants to:
- Understand the codebase structure and organization
- Follow established development workflows and conventions
- Make informed decisions aligned with project goals
- Maintain consistency across contributions

## Project Structure

```
Catball/
├── .git/                 # Git repository data
└── CLAUDE.md            # This file
```

**Note:** As the project grows, update this section with the actual directory structure, explaining the purpose of each major directory and file.

### Recommended Structure (To Be Implemented)

```
Catball/
├── src/                 # Source code
├── tests/               # Test files
├── docs/                # Documentation
├── scripts/             # Build and utility scripts
├── config/              # Configuration files
├── .github/             # GitHub workflows and templates
├── README.md            # Project overview and setup
├── CONTRIBUTING.md      # Contribution guidelines
├── LICENSE              # Project license
└── CLAUDE.md           # This file
```

## Technology Stack

**To Be Determined** - Update this section once technologies are chosen.

Typical considerations:
- **Language(s):** (e.g., TypeScript, Python, Rust, Go)
- **Framework(s):** (e.g., React, Vue, Express, Django, FastAPI)
- **Build Tools:** (e.g., Webpack, Vite, Cargo, Make)
- **Testing:** (e.g., Jest, pytest, Go test)
- **Package Manager:** (e.g., npm, yarn, pnpm, pip, cargo)

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd Catball

# Install dependencies (update once package manager is chosen)
# npm install
# or
# pip install -r requirements.txt
# or
# cargo build
```

### Development Branches

- **Main Branch:** `main` (or `master`) - Production-ready code
- **Feature Branches:** `claude/claude-md-*` - AI assistant development branches
- **Naming Convention:** `feature/<feature-name>`, `fix/<bug-name>`, `claude/<session-id>`

### Git Workflow

1. **Create Branch:** Always work on a feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Commit Often:** Make small, focused commits
   ```bash
   git add <files>
   git commit -m "Clear, descriptive commit message"
   ```

3. **Push Changes:** Push to remote when ready
   ```bash
   git push -u origin <branch-name>
   ```

4. **Pull Requests:** Create PRs for code review before merging

### Commit Message Conventions

Follow conventional commit format:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks
- `style:` Code style changes (formatting, etc.)

Example:
```
feat: add user authentication module

- Implement JWT-based authentication
- Add login and registration endpoints
- Include password hashing with bcrypt
```

## Code Conventions

### General Principles

1. **Simplicity First:** Avoid over-engineering; implement only what's needed
2. **Readability:** Write self-documenting code; use comments for complex logic only
3. **Consistency:** Follow existing patterns in the codebase
4. **Testing:** Write tests for new features and bug fixes
5. **Security:** Never commit secrets, credentials, or sensitive data

### Code Style

**To Be Established** - Update once code style is determined.

Common considerations:
- Indentation (spaces vs tabs, how many)
- Naming conventions (camelCase, snake_case, PascalCase)
- Line length limits
- File organization patterns
- Import/export conventions

### Error Handling

- Validate at system boundaries (user input, external APIs)
- Trust internal code and framework guarantees
- Avoid unnecessary error handling for impossible scenarios
- Log errors appropriately with context

### Documentation

- Add docstrings/comments for public APIs
- Document complex algorithms and business logic
- Keep README.md up to date with setup instructions
- Update CLAUDE.md when conventions change

## Testing Strategy

**To Be Established** - Define testing approach once framework is chosen.

Typical structure:
- **Unit Tests:** Test individual functions/components
- **Integration Tests:** Test component interactions
- **E2E Tests:** Test complete user workflows
- **Coverage Goals:** Aim for >80% coverage on critical paths

### Running Tests

```bash
# Update once testing framework is chosen
# npm test
# or
# pytest
# or
# cargo test
```

## Build and Deployment

**To Be Established** - Document build process once tooling is chosen.

Typical commands:
```bash
# Development build
# npm run dev

# Production build
# npm run build

# Lint code
# npm run lint

# Format code
# npm run format
```

## Dependencies and Package Management

**To Be Established** - List major dependencies as they're added.

Guidelines:
- Keep dependencies minimal and up to date
- Document why each major dependency is needed
- Pin versions for reproducible builds
- Regularly audit for security vulnerabilities

## Security Considerations

- **Never commit:** API keys, passwords, tokens, or credentials
- **Use environment variables:** For configuration and secrets
- **Input validation:** Sanitize all user inputs
- **OWASP Top 10:** Be aware of common vulnerabilities
- **Dependency scanning:** Regularly check for vulnerable packages
- **Code review:** Security-sensitive changes require thorough review

## Common Tasks for AI Assistants

### Adding a New Feature

1. Read and understand related existing code
2. Create a feature branch
3. Plan the implementation (use TodoWrite tool)
4. Implement with tests
5. Update documentation
6. Commit and push
7. Create pull request

### Fixing a Bug

1. Reproduce and understand the bug
2. Read relevant code sections
3. Create a fix branch
4. Implement minimal fix
5. Add regression test
6. Commit with clear description
7. Push and create PR

### Refactoring Code

1. Understand the current implementation thoroughly
2. Ensure tests exist for the code being refactored
3. Make incremental changes
4. Run tests after each change
5. Commit frequently
6. Document rationale for changes

### Answering Questions

1. Search codebase for relevant files
2. Read implementation details
3. Trace code flow if needed
4. Provide accurate, sourced answers with file references
5. Admit uncertainty if code is unclear

## Project-Specific Guidelines

**To Be Added** - As the project develops, add specific guidelines here:

- Architecture patterns (MVC, microservices, etc.)
- State management approach
- API design conventions
- Database schema conventions
- Naming conventions for specific components
- Performance considerations
- Accessibility requirements
- Internationalization approach

## Resources and Links

- **Repository:** https://github.com/achso76/Catball
- **Issue Tracker:** (Add link once established)
- **Documentation:** (Add link once established)
- **Wiki:** (Add link if applicable)

## Updating This Document

This document should evolve with the project. Update it when:

- Project structure changes significantly
- New technologies or frameworks are adopted
- Development workflows are modified
- New conventions are established
- Important patterns emerge

**Last Updated:** 2025-11-27
**Updated By:** AI Assistant (Initial Creation)

---

## Quick Reference for AI Assistants

### Before Making Changes
- ✅ Read relevant code first
- ✅ Understand existing patterns
- ✅ Check for similar implementations
- ✅ Plan with TodoWrite for complex tasks

### While Coding
- ✅ Follow existing conventions
- ✅ Keep changes focused and minimal
- ✅ Write self-documenting code
- ✅ Add tests for new functionality
- ✅ Avoid over-engineering

### Before Committing
- ✅ Run tests
- ✅ Check for security issues
- ✅ Verify no secrets committed
- ✅ Write clear commit message
- ✅ Update relevant documentation

### Never Do
- ❌ Commit secrets or credentials
- ❌ Push directly to main branch
- ❌ Make changes without reading code
- ❌ Add unnecessary abstractions
- ❌ Skip testing
- ❌ Use force push without permission
