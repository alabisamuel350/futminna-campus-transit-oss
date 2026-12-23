# Contributing to FUTMinna Campus Transit OSS

Thank you for helping improve the campus shuttle tracking API and mobile client! Please follow these guidelines so that contributions are easy to review.

## Getting Started

1. Fork the repository and clone your fork.
2. Create a new branch from `main` for your work.
3. Make your changes, then open a Pull Request (PR) back to `main`.

## Branch Naming

Use the format `type/short-description` in lowercase with hyphens:

- `feature/live-bus-map`
- `fix/gps-timeout-error`
- `docs/update-readme`
- `chore/update-dependencies`

## Conventional Commits

Write commit messages in the Conventional Commits format:

`type(scope): short description`

Allowed types:

- `feat`: a new feature
- `fix`: a bug fix
- `docs`: documentation changes only
- `style`: formatting changes with no code change
- `refactor`: code change that neither fixes a bug nor adds a feature
- `test`: adding or fixing tests
- `chore`: maintenance tasks

Examples:

- `feat(api): add endpoint for shuttle arrival times`
- `fix(mobile): correct map marker position`
- `docs: add setup instructions to README`

## Pull Request Criteria

Before submitting a PR, make sure that:

- The PR has a clear title that follows Conventional Commits.
- The PR description explains what changed and why, and links the related issue (for example, `Closes #12`).
- The code builds and all tests pass.
- New features or bug fixes include tests where possible.
- The PR is small and focused on one change.
- Documentation is updated if behavior changes.
- At least one maintainer has reviewed and approved the PR.

## Reporting Bugs and Requesting Features

Please use the issue templates provided in this repository so that maintainers have the information they need.

## Code of Conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).