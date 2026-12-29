# Contributing

## Workflow

- `main` is protected. Open a pull request; do not push directly to `main`.
- Keep PRs small and use Conventional Commit-style PR titles, e.g. `feat: add kube-1 microvm`.
- Use squash merge; branches are deleted after merge.
- Required status checks must pass before merging.

## Conventions

- Nix repositories: `nix develop` installs local checks; run `just test`/`just lint`/`just format` where available.
- Never commit plaintext secrets. Use the repository's encrypted secret tooling.
- Keep CI on Linux runners; do not add macOS runners for homelab infrastructure.
- Deployment runs only from `main` on a trusted self-hosted runner; untrusted PRs must run on GitHub-hosted runners.
