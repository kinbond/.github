# Contributing to Kinbond

Thanks for helping. Kinbond moves (testnet) money under compliance rules,
so we care more about a change being *right* than being big.

## Before you start

- Pick an open issue, or open one describing what you want to change and why.
  For anything bigger than a small fix, agree on the approach in the issue
  before writing code.
- Comment on the issue to say you're taking it, so two people don't do the
  same work.
- Issues are labelled `complexity: trivial`, `complexity: medium` or
  `complexity: high`. `good first issue` ones list the files to read first.

## Making the change

- Keep one change per pull request. Small PRs get reviewed quickly.
- Add or update tests with the change:
  - **kinbond-contracts:** `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `stellar contract build`
  - **kinbond-backend:** `npm run typecheck`, `npm test`
- If you change how a coupon leaf or tree node is encoded, change it in both
  repos. The shared test vector will fail until they agree.
- If you change what the approval server will sign, add a test showing what
  it must still refuse.
- Write commit messages that say why, not just what.

## Stellar Wave

Some issues are part of the [Stellar Wave](https://www.drips.network/wave)
program on Drips. Wave issues follow the same rules as any other: claim
the issue on the issue before starting, and link it from your PR.

## Conduct

Everyone taking part agrees to the [Code of Conduct](CODE_OF_CONDUCT.md).
