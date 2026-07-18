# Contributing to Kansoku

Thanks for taking the time to contribute! These notes apply to all Kansoku
repositories.

## Before you start

- **Bug or feature idea?** Open an issue first so we can align on the approach before
  you invest time in a pull request.
- **Security issue?** Do **not** open a public issue — see [SECURITY.md](./SECURITY.md).

## Development

Kansoku is a pnpm workspace.

```bash
pnpm install
pnpm dev        # run the app locally
pnpm test       # run the test suite
```

- Match the existing code style; lint and typecheck the files you changed before
  opening a PR.
- Keep pull requests focused — one concern per PR is easier to review.
- Write clear commit messages. Conventional-commit prefixes (`feat:`, `fix:`,
  `chore:`, `docs:`) are appreciated.

## Pull requests

- Describe **what** changed and **why**.
- Link the issue it addresses.
- Make sure tests pass and the build is green.

By contributing, you agree that your contributions are licensed under the same license
as the repository you're contributing to.
