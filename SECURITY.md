# Security policy

Kinbond is a testnet reference implementation and has not been audited.
Do not use it to hold real funds or to issue real securities.

## Reporting a vulnerability

Please report privately through the repository's **Security** tab →
**Report a vulnerability**. Do not open a public issue. Include the repo,
commit, what an attacker can do, and steps or a test that shows it.

We aim to acknowledge reports within 3 days.

## What we most want to hear about

- Any transaction the approval server (kinbond-backend) will sign that lets
  someone move the bond outside policy, or that carries an issuer-sourced
  operation it did not write.
- Any way to claim a coupon twice, claim someone else's, pay more than a
  period was funded with, or replay a proof across periods or deployments
  (kinbond-contracts).
- Ways to move the bond without the issuer's co-signature.
- Any way to reach the backend's `/admin` API without the admin token, to
  change the investor register without the matching on-chain change, or to
  edit or delete the register's audit log.

## Known limitations

- The onboarding action (`POST /onboard`) is not authenticated: anyone can
  submit onboarding data for any account. It can only create a `pending`
  record for an account that has none. It never approves an investor and
  never changes an existing record. Authenticating it with SEP-10 is on the
  backend roadmap.
