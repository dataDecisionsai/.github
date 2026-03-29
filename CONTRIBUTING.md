# Contributing to dataDecisions.ai Projects

Thank you for your interest in contributing. This guide covers how to contribute to our open-source repositories, primarily [sentient-grid-core](https://github.com/dataDecisionsai/sentient-grid-core).

## Getting Started

1. Fork the repository
2. Create a feature branch from `main` (`git checkout -b feat/your-feature`)
3. Make your changes
4. Run tests locally
5. Submit a pull request

## Pull Request Process

1. Update documentation if your change affects public APIs or behaviour
2. Add or update tests for your changes
3. Ensure all CI checks pass
4. Fill out the PR template completely
5. Request review from a maintainer

PRs require at least one approving review before merge.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add H3 resolution-10 cell support
fix: correct ActorState timestamp overflow on 32-bit
docs: update DaaS output schema examples
refactor: simplify validation pipeline hot path
```

## Code Style

- Rust: follow `rustfmt` defaults
- TypeScript/JavaScript: follow project ESLint config
- Terraform: follow `terraform fmt` defaults

## Reporting Issues

- **Bugs:** Use the bug report issue template
- **Features:** Use the feature request issue template
- **Security:** See [SECURITY.md](SECURITY.md) — do not open public issues for vulnerabilities

## Licence

By contributing to `sentient-grid-core`, you agree that your contributions will be licensed under the AGPL-3.0 licence. Private repositories are not open for external contributions.
