# Contributing to OpportunityOS

OpportunityOS welcomes fixes, new evidence collectors, model-provider adapters,
report templates, and product-research workflows.

## Development setup

1. Install Node.js 20+ and Python 3.11+.
2. Run `npm install` and `npm run install:api`.
3. Copy `.env.example` to `.env` and configure only the services you need.
4. Start the API with `npm run dev:api` and the web app with `npm run dev:web`.

## Pull requests

- Keep credentials, private cookies, customer data, and generated databases out
  of commits.
- Add or update documentation for new data sources and external dependencies.
- Preserve evidence URLs and explicit source-gap reporting. Do not replace a
  missing source with synthetic market facts.
- Run `npm run build:web` and `python3 -m compileall -q apps/api` before opening
  a pull request.
- Describe data authorization, rate limits, and failure behavior for collectors.

By contributing, you agree that your contribution is licensed under Apache-2.0.
