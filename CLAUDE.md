# CLAUDE.md - AI Assistant Guide

**Repository**: ClaudeLearning
**Owner**: ganeshbaliga
**Last Updated**: 2026-01-18
**Purpose**: A learning repository for demonstrating best practices in AI-assisted development

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Technology Stack](#technology-stack)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Repository Overview

### Purpose
This repository serves as a learning environment for exploring AI-assisted development patterns, best practices, and codebase organization. It demonstrates how to structure projects for effective collaboration between human developers and AI assistants.

### Current State
- **Status**: Empty/Initialization Phase
- **Branch Strategy**: Feature branches with `claude/` prefix
- **Primary Branch**: (To be determined based on first commits)

### Key Objectives
- Demonstrate clear codebase documentation practices
- Establish patterns for AI-human collaboration
- Provide examples of well-structured project organization
- Document development workflows and conventions

---

## 📁 Codebase Structure

### Current Structure
```
ClaudeLearning/
├── .git/                   # Git repository metadata
└── CLAUDE.md              # This file - AI assistant guide
```

### Recommended Future Structure
As this repository grows, consider organizing it as follows:

```
ClaudeLearning/
├── .git/                   # Git repository metadata
├── .github/               # GitHub workflows and templates
│   ├── workflows/         # CI/CD pipelines
│   └── ISSUE_TEMPLATE/    # Issue templates
├── docs/                  # Documentation
│   ├── architecture/      # Architecture decision records
│   ├── api/              # API documentation
│   └── guides/           # How-to guides
├── src/                   # Source code
│   ├── components/        # Reusable components
│   ├── services/         # Business logic
│   ├── utils/            # Utility functions
│   └── tests/            # Test files
├── config/               # Configuration files
├── scripts/              # Build and deployment scripts
├── CLAUDE.md             # This file - AI assistant guide
├── README.md             # User-facing documentation
├── LICENSE               # License information
└── .gitignore           # Git ignore patterns
```

### Directory Naming Conventions
- **lowercase-with-hyphens**: For multi-word directory names
- **camelCase**: For JavaScript/TypeScript source files
- **PascalCase**: For React components and classes
- **snake_case**: For Python modules

---

## 🔄 Development Workflows

### Branch Strategy

#### Branch Naming Convention
- **Feature branches**: `claude/<description>-<session-id>`
- **Bug fixes**: `fix/<issue-number>-<description>`
- **Experiments**: `experiment/<description>`
- **Documentation**: `docs/<description>`

#### Current Working Branch
```
claude/claude-md-mkjngh84q43xa5u0-AZ4JY
```

### Git Workflow

#### 1. Starting New Work
```bash
# Create and checkout new branch
git checkout -b claude/<feature-name>-<session-id>

# Ensure branch is tracked
git push -u origin claude/<feature-name>-<session-id>
```

#### 2. Making Changes
```bash
# Stage changes
git add <files>

# Commit with descriptive message
git commit -m "feat: add feature description

- Detail 1
- Detail 2
- Detail 3"

# Push to remote
git push -u origin <branch-name>
```

#### 3. Commit Message Convention
Follow conventional commits:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `refactor:` Code refactoring
- `test:` Test additions or modifications
- `chore:` Maintenance tasks
- `style:` Code style changes (formatting, etc.)

#### 4. Network Retry Policy
- For `git push`: Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- For `git fetch/pull`: Same retry policy
- Critical: Branch names must start with `claude/` and end with session ID

### Pull Request Workflow

#### Creating a PR
1. Ensure all changes are committed and pushed
2. Use `gh pr create` with clear title and body
3. Include:
   - Summary of changes (1-3 bullet points)
   - Test plan (checklist of verification steps)
   - Related issues or context

#### PR Template
```markdown
## Summary
- Change 1
- Change 2
- Change 3

## Test Plan
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Documentation updated

## Additional Context
[Any relevant information, screenshots, or links]
```

---

## 📏 Key Conventions

### Code Style

#### General Principles
1. **Consistency**: Follow existing patterns in the codebase
2. **Simplicity**: Avoid over-engineering; keep solutions minimal
3. **Readability**: Write self-documenting code; add comments only when logic isn't obvious
4. **Security**: Always validate at system boundaries (user input, external APIs)

#### Best Practices
- **No premature optimization**: Optimize only when necessary
- **No premature abstraction**: Don't create utilities for one-time operations
- **Delete unused code**: Remove, don't comment out or rename with underscore
- **Avoid backwards-compatibility hacks**: If unused, delete completely
- **Error handling**: Only add for scenarios that can actually occur
- **Feature flags**: Use only when truly necessary

### Documentation Standards

#### Code Comments
- Use comments to explain **why**, not **what**
- Only add comments where logic isn't self-evident
- Keep comments up-to-date with code changes

#### Function/Method Documentation
```javascript
/**
 * Calculates the total price including tax and shipping
 *
 * @param {number} subtotal - The pre-tax subtotal
 * @param {number} taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @param {number} shippingCost - Fixed shipping cost
 * @returns {number} Final total price
 */
function calculateTotal(subtotal, taxRate, shippingCost) {
  return subtotal * (1 + taxRate) + shippingCost;
}
```

#### File Headers
Include file purpose at the top of significant files:
```javascript
/**
 * User authentication service
 * Handles login, logout, and session management
 */
```

### Testing Conventions

#### Test File Naming
- **JavaScript/TypeScript**: `filename.test.js` or `filename.spec.js`
- **Python**: `test_filename.py`
- **Go**: `filename_test.go`

#### Test Organization
```javascript
describe('ComponentName', () => {
  describe('methodName', () => {
    it('should handle normal case', () => {
      // Test implementation
    });

    it('should handle edge case', () => {
      // Test implementation
    });

    it('should throw error on invalid input', () => {
      // Test implementation
    });
  });
});
```

---

## 🤖 AI Assistant Guidelines

### General Principles

#### 1. Read Before Writing
- **NEVER** propose changes to code you haven't read
- Always read files before suggesting modifications
- Understand existing patterns and conventions

#### 2. Task Management
- Use TodoWrite tool for complex multi-step tasks (3+ steps)
- Mark tasks as `in_progress` before starting
- Mark tasks as `completed` immediately after finishing
- Only ONE task should be `in_progress` at a time

#### 3. Ask When Uncertain
- Use AskUserQuestion tool for clarifications
- Validate assumptions before making significant changes
- Present options when multiple approaches are viable

#### 4. Tool Usage Priority
1. **Specialized tools first**: Use Read, Edit, Write instead of bash commands
2. **Parallel execution**: Call independent tools in parallel for efficiency
3. **Task tool for exploration**: Use Task with subagent_type=Explore for codebase exploration
4. **Grep for search**: Use Grep tool instead of bash grep/rg commands

### Security Considerations

#### Always Check For
- Command injection vulnerabilities
- XSS (Cross-Site Scripting)
- SQL injection
- Path traversal attacks
- Insecure deserialization
- Authentication/authorization bypasses
- Sensitive data exposure

#### Validation Rules
- Validate all user input at system boundaries
- Trust internal code and framework guarantees
- Don't add error handling for impossible scenarios
- Use parameterized queries for database operations
- Sanitize output in web contexts

### Code Modification Guidelines

#### DO
✅ Make focused, minimal changes
✅ Follow existing code patterns
✅ Delete unused code completely
✅ Fix security issues immediately
✅ Test changes after implementation
✅ Update documentation when needed

#### DON'T
❌ Add features beyond what's requested
❌ Refactor unrelated code
❌ Add unnecessary error handling
❌ Create premature abstractions
❌ Add docstrings to unchanged code
❌ Use backwards-compatibility hacks

### Communication Style

#### Code References
When referencing code, use the pattern:
```
file_path:line_number
```

Example:
> The authentication logic is in `src/auth/login.js:45`

#### Commit Messages
Write clear, descriptive commit messages:
```
feat: add user authentication

- Implement JWT token generation
- Add login and logout endpoints
- Create session middleware
```

#### Progress Updates
Keep user informed during long tasks:
```
Working on implementing authentication...
✓ Created user model
✓ Added password hashing
→ Currently implementing JWT middleware
□ TODO: Add rate limiting
```

---

## 🛠 Technology Stack

### Current Stack
This section will be updated as technologies are added to the project.

**Status**: Not yet determined

### Placeholder for Future Technologies

#### Backend
- Language: [To be determined]
- Framework: [To be determined]
- Database: [To be determined]
- API Style: [REST/GraphQL/gRPC]

#### Frontend
- Framework: [React/Vue/Angular/etc.]
- State Management: [Redux/MobX/Zustand/etc.]
- Styling: [CSS/SASS/Tailwind/etc.]
- Build Tool: [Webpack/Vite/etc.]

#### DevOps
- CI/CD: [GitHub Actions/Jenkins/etc.]
- Containerization: [Docker/Podman/etc.]
- Cloud Provider: [AWS/GCP/Azure/etc.]

#### Testing
- Unit Testing: [Jest/Mocha/pytest/etc.]
- Integration Testing: [To be determined]
- E2E Testing: [Playwright/Cypress/etc.]

---

## 📝 Common Tasks

### Repository Setup

#### Initial Setup
```bash
# Clone repository
git clone <repository-url>
cd ClaudeLearning

# Install dependencies (once added)
# npm install
# or
# pip install -r requirements.txt
```

#### Environment Configuration
```bash
# Copy environment template
cp .env.example .env

# Edit with your local settings
vim .env
```

### Development

#### Running Locally
```bash
# To be defined based on project type
# Example for Node.js:
# npm run dev

# Example for Python:
# python main.py
```

#### Running Tests
```bash
# To be defined based on project type
# Example:
# npm test
# or
# pytest
```

#### Building for Production
```bash
# To be defined based on project type
# Example:
# npm run build
```

### Git Operations

#### Create Feature Branch
```bash
git checkout -b claude/<feature-name>-<session-id>
git push -u origin claude/<feature-name>-<session-id>
```

#### Commit Changes
```bash
git add .
git commit -m "feat: descriptive message"
git push
```

#### Create Pull Request
```bash
gh pr create --title "Feature: Description" --body "$(cat <<'EOF'
## Summary
- Change 1
- Change 2

## Test Plan
- [ ] Tests pass
- [ ] Manually verified
EOF
)"
```

---

## 🔧 Troubleshooting

### Common Issues

#### Git Push Fails with 403
**Problem**: Branch name doesn't follow required pattern

**Solution**: Ensure branch starts with `claude/` and ends with session ID
```bash
git checkout -b claude/<description>-<session-id>
```

#### Network Errors on Git Operations
**Problem**: Intermittent network failures

**Solution**: Retry with exponential backoff (automated in tools)
- 1st retry: 2 seconds
- 2nd retry: 4 seconds
- 3rd retry: 8 seconds
- 4th retry: 16 seconds

#### Merge Conflicts
**Problem**: Conflicts when pulling/merging

**Solution**:
```bash
# Fetch latest changes
git fetch origin

# View conflicts
git status

# Resolve conflicts in editor
vim <conflicted-file>

# Mark as resolved
git add <resolved-file>

# Complete merge
git commit
```

#### Test Failures
**Problem**: Tests fail after changes

**Solution**:
1. Read test output carefully
2. Identify failing test cases
3. Fix code or update tests as appropriate
4. Run tests again to verify
5. Never mark task as complete with failing tests

---

## 📚 Additional Resources

### Documentation
- [Git Documentation](https://git-scm.com/doc)
- [GitHub CLI](https://cli.github.com/manual/)
- [Conventional Commits](https://www.conventionalcommits.org/)

### Best Practices
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Clean Code Principles](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [The Twelve-Factor App](https://12factor.net/)

---

## 🔄 Maintaining This Document

### When to Update CLAUDE.md

This document should be updated whenever:
- New technologies are added to the stack
- Project structure changes significantly
- New conventions or patterns are established
- Development workflows are modified
- Common issues and solutions are discovered

### Update Process

1. Make changes to CLAUDE.md
2. Commit with message: `docs: update CLAUDE.md - <brief description>`
3. Update the "Last Updated" date at the top
4. Keep changes clear and concise
5. Ensure examples remain relevant

### Version History

- **2026-01-18**: Initial creation - Empty repository setup

---

## 📞 Contact & Support

### Getting Help
- Create an issue in the repository
- Tag relevant team members
- Include context and error messages

### Contributing
- Follow the conventions in this document
- Read existing code before making changes
- Ask questions when uncertain
- Keep changes focused and minimal

---

**Note**: This CLAUDE.md file is a living document. As the ClaudeLearning repository evolves, this file should be updated to reflect the current state, patterns, and conventions of the codebase. AI assistants should reference this file as the authoritative source for development practices in this repository.
