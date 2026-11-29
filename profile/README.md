<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="kinbond-wordmark-dark.png">
    <img alt="Kinbond" src="kinbond-wordmark-light.png" width="300">
  </picture>
</p>

<p align="center"><b>Open-source rails for diaspora bonds on Stellar.</b></p>

<p align="center"><a href="https://kinbond-frontend.vercel.app">Live investor portal (testnet)</a></p>

Countries, cities and cooperatives raise money from their emigrants by
selling them bonds. Israel has done it since 1951, India in 1998 and 2000,
and Nigeria in 2017. The hard parts are knowing that every holder is
eligible on every transfer, and paying coupons to whoever held the bond on
the record date. Kinbond builds both from Stellar's own regulated-asset
tools: a classic asset with `AUTH_REQUIRED`, a SEP-8 approval server that
co-signs each transfer, and a Soroban contract that pays coupons over a
closed register.

| Repository | Role |
|---|---|
| [kinbond-contracts](https://github.com/kinbond/kinbond-contracts) | Soroban coupon distributor: one Merkle root per coupon period, claims, compliance holds, sweep |
| [kinbond-backend](https://github.com/kinbond/kinbond-backend) | SEP-8 approval server, investor register, and the closed-register coupon snapshot |
| [kinbond-frontend](https://github.com/kinbond/kinbond-frontend) | Investor portal: live register, transfers checked before signing, coupon claims with Freighter |

Everything runs end to end on Stellar testnet. That includes the two ways
of skipping the approval server, a plain payment and a direct Soroban
`transfer`, both of which fail on-chain. The full record, with transaction
hashes, is in
[kinbond-backend/docs/testnet-run.json](https://github.com/kinbond/kinbond-backend/blob/main/docs/testnet-run.json).

**Contributing.** Issues are labelled by complexity, and the ones marked
`good first issue` come with the files to read first. See
[CONTRIBUTING.md](https://github.com/kinbond/.github/blob/main/CONTRIBUTING.md).

<sub>Testnet reference implementation. Not an offer of securities, not audited, no real funds.</sub>
