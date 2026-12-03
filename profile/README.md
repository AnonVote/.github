<div align="center">

# AnonVote

**Private decision infrastructure for organizations on Stellar.**
Anonymous ballots. Verifiable results. Open source.

[Live demo](https://anonvote-app.vercel.app) · [Repository](https://github.com/AnonVote/anonvote) · [Issues](https://github.com/AnonVote/anonvote/issues) · [Security](https://github.com/AnonVote/anonvote/blob/develop/SECURITY.md)

</div>

---

## What it does

- **Anonymous:** no database link between voter identity and ballot
- **One person, one vote:** single-use CSPRNG tokens
- **Encrypted:** AES-256-GCM votes with per-organization keys
- **Verifiable:** results anchored on Stellar, checkable by anyone
- **Flexible:** standard, weighted, ranked-choice, and delegated voting

## Status

In active development. The full voting flow works on Stellar Testnet. Soroban contracts are not yet wired into the live flow, and mainnet is planned after hardening and a security review.

## Repository

One monorepo: **[AnonVote/anonvote](https://github.com/AnonVote/anonvote)**
`apps/backend` · `apps/frontend` · `packages/crypto` · `packages/contracts` · `docs`

## Contribute

Issues are written as small specs with Problem, Scope, Relevant files, and Acceptance criteria. Start with [CONTRIBUTING.md](https://github.com/AnonVote/anonvote/blob/develop/CONTRIBUTING.md), then pick an [open issue](https://github.com/AnonVote/anonvote/issues).

## Security

Report vulnerabilities privately: **security@anonvote.app** or the [security policy](https://github.com/AnonVote/anonvote/blob/develop/SECURITY.md).

<div align="center">

MIT licensed · Built on [Stellar](https://stellar.org)

</div>
