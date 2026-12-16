# MasterBet

Free volleyball prediction game, fantasy-league style: users create private leagues with friends and compete in a global ranking, scored on official FIPAV results.

## Docs

- [IDEA.md](docs/ideation/IDEA.md): read when you need the problem, the vision or what is out of scope.

## Rules

- For every visual choice, follow [docs/design/README.md](docs/design/README.md). Mockups are phone only: adapt them to desktop with the same style. Derive the pressed, disabled and loading states of a control from its normal version. If a phone screen, or another state of it, has no approved mockup, stop and ask.
- When a task touches user input, authentication, uploads or personal data, use the `security-and-hardening` skill in both Plan and Act.
- Before `/self-review`, check the changed screens against the mockups and for contrast, touch target size, small screens and keyboard use.
- Before `/self-review`, remind the user to run `/security-review` on the milestone branch.
