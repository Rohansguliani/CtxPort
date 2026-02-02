# 🤝 Contributing to CtxPort

Thank you for your interest in contributing to CtxPort! This guide will help you get started with contributing to our AI-native context portability tool.

## 🎯 Our Vision

CtxPort is building the **universal context layer for AI** — starting with a CLI tool and expanding to cloud sync and mobile apps. We welcome contributors who share our passion for seamless AI conversation portability across ChatGPT, Claude, Gemini, and beyond.

## 🚀 Quick Start

### Prerequisites

- **Node.js** v18+ or **Bun** v1.0+
- **Git**
- A passion for AI tooling! 🤖

### Development Setup

```bash
# 1. Fork and clone
git clone https://github.com/YOUR_USERNAME/CtxPort.git
cd CtxPort

# 2. Install dependencies
npm install
# or
bun install

# 3. Build the project
npm run build

# 4. Run tests
npm test
```

## 📝 How to Contribute

### 🐛 Reporting Bugs

Found a bug? Please help us fix it:

1. **Check existing issues** first
2. **Create a new issue** with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs. actual behavior
   - Your environment (OS, Node/Bun version)
   - Screenshots or logs if helpful

### 💡 Suggesting Features

Have an idea? We'd love to hear it!

1. Check our [roadmap](docs/vision.md) to see if it's already planned
2. Open a discussion or issue with the "Feature Request" label
3. Describe the use case and why it matters

### 🔧 Making Changes

#### Branch Naming

```
feature/add-gemini-support
fix/encoding-issue-windows
docs/update-readme-examples
```

#### Commit Messages

We follow conventional commits:

```
feat(cli): add export to Notion format
fix(parser): handle Unicode in code blocks
docs: update browser extension plans
test: add coverage for Markdown exporter
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

## 🎨 Code Standards

### Style Guide

- Follow existing code patterns
- Run linter before committing: `npm run lint`
- Use meaningful variable names
- Add JSDoc for public APIs

### Testing

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Watch mode for development
npm run test:watch
```

### Documentation

- Update README.md for user-facing changes
- Update `/docs` for architectural decisions
- Comment complex logic inline
- Add examples for new features

## 📦 Project Structure

```
CtxPort/
├── src/           # Core source code
├── docs/          # Documentation
│   ├── vision.md
│   ├── technical-plan.md
│   └── browser-extension.md
├── tests/         # Test files
└── README.md      # Main documentation
```

## 🔄 Pull Request Process

1. **Keep PRs focused** — one feature or fix per PR
2. **Update your branch** with latest `main` before submitting
3. **Fill out the PR template** completely
4. **Link related issues** ("Fixes #123")
5. **Ensure CI passes** (tests, linting)
6. **Request review** from maintainers
7. **Respond to feedback** promptly and professionally

## 🌟 Recognition

Contributors are:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Eligible for core team invite after sustained contributions

## 💬 Getting Help

- **Discussions**: General questions and ideas
- **Issues**: Bugs and feature requests
- **Discord**: [Join our community](#) (coming soon!)

## 🛡️ Security

Found a security vulnerability? Please email security@ctxport.dev instead of opening a public issue.

## 📜 License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

**Thank you for helping build the future of AI context portability!** 🚀✨

*Happy coding!* 👨‍💻👩‍💻
