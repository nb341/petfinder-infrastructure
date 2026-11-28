# petfinder-infrastructure

AWS infrastructure for [petfinder](https://github.com/nb341/petfinder): cdktn + `@cdktn/provider-aws`, deployed with OpenTofu. See README.md for layout, conventions and commands.

- No tests for infrastructure. Verify with typecheck, synth and diff (see the `infrastructure-changes` skill).
- Comments: concise, only for non-obvious *why*. No numbered filenames.
- Branches: prefix with `infrastructure/` (or `chore/`, `docs/`). Don't commit or push unless asked.
- The app images are built and pushed from the petfinder repo. This repo only pins their tag (`INFRA_IMAGE_TAG`).
