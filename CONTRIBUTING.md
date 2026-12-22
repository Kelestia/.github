# Contributing

Thank you for helping with Kelestia. These notes apply to the public repositories in this organization.

## Report a problem

Open an issue in the repository where the problem appears. Use the bug report form if it is offered.

Include:

- What you expected
- What happened
- Steps to reproduce it
- The page, file, or command involved

Do not report security issues in a public issue. See [SECURITY.md](SECURITY.md).

## Suggest something

Open an issue in the relevant repository and use the suggestion form if it is offered. Describe the idea, why it would help, and any alternatives you considered.

## Open a pull request

1. Fork the repository and create a branch for your change.
2. Read that repository's README if it has one.
3. Keep the change focused on one problem or suggestion.
4. Open a pull request and fill in the template.

### Kelestia/kelestia

This repository is a Next.js project. The commands below are defined in `package.json`.

```bash
npm install
npm run dev
```

The local site is served at [http://localhost:3000](http://localhost:3000).

Before you open a pull request, run:

```bash
npm run lint
npm run typecheck
npm run build
```

### Kelestia/kelestia-docs

Documentation pages are MDX files. Site settings and navigation live in `docs.json`. This repository does not currently include a `package.json`. Edit the relevant files, then open a pull request.

## Conduct

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
