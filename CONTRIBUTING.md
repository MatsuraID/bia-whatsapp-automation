# Contributing to BIA

Thank you for your interest in contributing to BIA! This document provides guidelines for contributing to this project.

## How to Contribute

### Reporting Issues

1. **Check existing issues** - Before creating a new issue, search existing issues to avoid duplicates.
2. **Use the issue template** - Provide as much detail as possible:
   - Description of the issue
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Screenshots if applicable
   - Environment details (n8n version, etc.)

### Submitting Changes

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Test your changes** - Ensure workflows work correctly in n8n
5. **Commit with clear messages**
   ```bash
   git commit -m "feat: add new scheduling feature"
   ```
6. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Open a Pull Request**

### Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

### Workflow Guidelines

When modifying n8n workflows:

1. **Export as JSON** - Always export workflows in JSON format
2. **Remove sensitive data** - Ensure no API keys or credentials are included
3. **Update documentation** - Update README if workflow functionality changes
4. **Test thoroughly** - Test all workflow paths before submitting

### Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and grow
- Focus on the issue, not the person

## Questions?

Feel free to open an issue for any questions about contributing.
