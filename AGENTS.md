# AGENTS

## Product

Mobile-first companion app for an art teacher, used on a phone in the classroom.

## Process

- Design and plan with BMAD (`bmad help`) before writing application code.
- Prototype phase, single developer: commit small changes often and push directly to
  `main`. No pull requests or reviews until the project is declared stable.
- After pushing, check that CI is green, and fix it first if it is not.

## Rules

- Stack (to be confirmed in architecture): Vue 3 + Quasar, AWS Amplify, Lambda.
- Every user-facing behaviour is covered by a Playwright test, on a mobile viewport.
- The repository is public: no secrets and no real student data, ever.
