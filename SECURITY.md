# Security policy

## Reporting a vulnerability

Please report security issues privately through GitHub Security Advisories for
this repository. Do not include API keys, cookies, personal data, or exploitable
details in a public issue.

## Data and credential boundaries

- Provider API keys remain server-side and are never intentionally returned to
  the browser.
- Account-level source credentials are encrypted before persistence and are
  excluded from logs, API responses, and exports.
- Sessions use signed HttpOnly cookies; production deployments should enable
  secure cookies and an explicit origin allowlist.
- OpportunityOS uses public-source evidence and user-authorized credentials.
  Operators remain responsible for source terms, rate limits, and local law.

OpportunityOS provides product-research assistance. Its patent and commercial
signals are not legal, investment, or financial advice.
