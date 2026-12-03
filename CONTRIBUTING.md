# Contributing to swarmfile-agent-action

This repository is a source snapshot of the GitHub Action that runs an agent in
a Swarmfile workspace as it lives in the Swarmfile monorepo — the monorepo is
the single source of truth, and this public repository is re-published from it
on every release (the release tag names the revision). Pull requests here are
welcome as reports and patches, but a change lands by going into the monorepo;
an accepted patch is carried into the next snapshot.

## Before you send a patch

- Keep the action's inputs and outputs backward compatible unless the change is
  deliberately breaking; the version moves with the Swarmfile release, not per
  patch.
- Test through a real caller workflow; include the action inputs and whether
  the run was hosted or self-hosted in your patch notes.
- No secrets, credentials, tokens or private endpoints in code, tests, or
  issues.

## Reporting bugs and security issues

Open an issue for ordinary bugs. For anything security-sensitive, do NOT open
a public issue — see [SECURITY.md](SECURITY.md).
