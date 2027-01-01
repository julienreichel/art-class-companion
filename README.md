# Art Class Companion

A mobile-first app to help an art teacher while working with students in the classroom.

It is also an experiment in state-of-the-art AI-assisted development, using the
[BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) from discovery to delivery.

## Status

Bootstrap. No application code yet: the product is being designed first.

A clickable mock-up, with made-up names, is at
<https://julienreichel.github.io/art-class-companion/>.

## Intended stack

To be confirmed during BMAD architecture work.

- Front end: Vue 3 with [Quasar](https://quasar.dev), mobile first
- Back end: AWS Amplify with Lambda functions
- Tests: Playwright
- CI/CD: GitHub Actions

## Getting started

Requires Node 24 (`nvm use`) and [uv](https://docs.astral.sh/uv/).

Open the repository in Claude Code and say `bmad setup`, then `bmad help`.

## Student privacy

This is a public repository. Never commit real student names, photos, artwork or
any other personal data. Use made-up data in tests and examples.

## Licence

[MIT](LICENSE). The BMAD skills under `.claude/skills/` are third-party work by
BMad Code, under their own MIT licence.
