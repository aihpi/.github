# Contributing

1. Every change starts as an issue from an issue form. Its title is a [Conventional Commits](https://www.conventionalcommits.org/) message, for example `fix: keep the order of the results`.
2. Create the branch from the issue (Development, Create a branch).
3. Open a pull request that closes the issue, with the issue title as its title.
4. CI must pass. A bug fix comes with a test.
5. Squash merge; the branch is deleted. Nobody pushes to `main` directly.

Rules:

- Partner data, `.env`, keys, tokens and logs are never committed. `.env.example` lists the setting names; data paths go into `.env`.
- Versions follow [Semantic Versioning](https://semver.org/) with tags `v<version>`; each release has an entry in `CHANGELOG.md`.
- Decisions go to `docs/decisions/`, one file each.
- Documentation is the README and Markdown in `docs/`. A documentation site uses [Zensical](https://zensical.org/).
