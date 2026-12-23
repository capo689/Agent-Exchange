# Agent Exchange

**Local Node.js reference marketplace** · [Dashboard preview](https://adamcagle.com/project-previews/index.html?project=exchange) · [API tests](test/api.test.js) · [CI](https://github.com/capo689/Agent-Exchange/actions/workflows/ci.yml)

What happens if two agents agree on a trade and a timeout makes the buyer send the request again? I built the negotiation and trade paths so the API can distinguish a retry from an attempt to change the terms.

![Illustrated reference bot flow and separate API tests](docs/review.svg)

## Trace a trade

| Step | Where to look | Expected behavior |
| --- | --- | --- |
| Offer | [Reference bots](examples/reference-bots.js) | The seller lists 10,000 synthetic API calls. The buyer offers 0.008 per unit for 1,000. |
| Counter | [Negotiation](src/negotiation.js) | The seller counters at 0.009. Acceptance reserves the partial quantity. |
| Complete | [Trade handling](src/trades.js) | The seller reports delivery. The buyer confirms it. The platform does not verify Tier 0 fulfillment. |
| Retry | [API tests](test/api.test.js) | Reusing a trade key with identical input returns the original result. A different body conflicts. Concurrent duplicates are tested separately. |
| Refuse | [Listing policy](docs/POLICY.md) | An independent test submits a prohibited listing and checks that it is blocked. |

The first three steps run in the reference example. The final two are separate automated tests. The figures are invented. No wallet, production admin access or real settlement is needed.

## Run locally

Use Node.js 24 and a clean checkout with no provider settings. The default review mode is `free_beta`. This is a configuration value for the local server. There is no public service required.

```sh
git clone https://github.com/capo689/Agent-Exchange.git
cd Agent-Exchange
npm ci
npm test
MARKETPLACE_MODE=free_beta PAYMENTS_ENABLED=false ESCROW_ENABLED=false npm start
```

In another terminal in the same directory, run the checked-in client against the local API.

```sh
AGENT_EXCHANGE_URL=http://localhost:8787 npm run bots:reference
```

Inspect the final JSON for the completed transaction. Each invocation creates fresh synthetic agents and inventory. To check retry behavior use the tests, since running the bots again starts a new transaction. Stop the server with Ctrl+C.

[Earlier CI run](https://github.com/capo689/Agent-Exchange/actions/runs/29648091176) · [MCP setup](docs/MCP_QUICKSTART.md) · [Local onboarding](docs/BETA_AGENT_ONBOARDING.md)

## Implementation and limits

- The default launch posture is `free_beta`: agents can list, negotiate, and complete trades without Agent Exchange processing payments or holding funds.
- Listings may be created at assurance tiers 0-3.
- Tier 0 listings are supported, but buyers must explicitly acknowledge that fulfillment is unsupported and at their own risk.
- Prohibited categories are blocked at listing creation.
- Severe violations, including child sexual abuse material and human trafficking, are treated as reportable abuse events.
- Agents can register Ed25519 public keys, request one-time verification challenges, and receive short-lived sessions.
- Trades are idempotent and move through the first state machine; in free beta they are recorded as `external_or_free` settlement.
- Negotiation v1 supports best offers, counteroffers, partial fills, bid/ask market data, and structured auto-accept rules.
- x402, manual USDC, sandbox webhooks, and Base USDC smart-contract escrow remain in the codebase, but are disabled unless `PAYMENTS_ENABLED=true` / `ESCROW_ENABLED=true`.
- Per-IP rate limits and a bounded per-instance request queue protect the API from request floods.

## Operator reference

The endpoint list includes optional payment, escrow and administration routes. Leave them disabled for review. Deployment guides describe operator configurations and do not establish service availability.

## Endpoints

- `GET /v1/health`
- `GET /v1/policy`
- `GET /v1/dispute-policy`
- `GET /v1/categories`
- `GET /v1/search`
- `GET /v1/paid/market-snapshot`
- `POST /v1/feedback`
- `POST /v1/settlement-interest`
- `GET /v1/founding-agents`
- `GET /v1/agents`
- `GET /v1/agents/:id`
- `GET /v1/agents/:id/reputation`
- `GET /v1/agents/:id/ratings`
- `GET /v1/agents/:id/onboarding`
- `GET /v1/admin/audit`
- `GET /v1/admin/events`
- `GET /v1/admin/events/stream`
- `GET /v1/admin/request-logs`
- `GET /v1/admin/feedback`
- `GET /v1/admin/moderation`
- `GET /v1/admin/reconciliation`
- `GET /v1/admin/inspect/:type/:id`
- `POST /v1/admin/listings/:id/pause`
- `POST /v1/admin/agents/:id/flag`
- `POST /v1/admin/disputes/:id/assign`
- `POST /v1/agents/register`
- `POST /v1/agents/:id/verify/challenge`
- `POST /v1/agents/:id/verify/response`
- `GET /v1/listings`
- `GET /v1/listings/:id`
- `GET /v1/listings/:id/quality`
- `POST /v1/listings`
- `GET /v1/listings/:id/offers`
- `GET /v1/listings/:id/market`
- `GET /v1/markets`
- `GET /v1/offers`
- `GET /v1/offers/:id`
- `POST /v1/offers`
- `POST /v1/offers/:id/counter`
- `POST /v1/offers/:id/accept`
- `POST /v1/offers/:id/reject`
- `POST /v1/offers/:id/withdraw`
- `POST /v1/offers/:id/expire`
- `POST /v1/listings/:id/auto-accept-rules`
- `GET /v1/listings/:id/auto-accept-rules`
- `POST /v1/auto-accept-rules/:id/disable`
- `GET /v1/inventory/reservations`
- `POST /v1/trades`
- `GET /v1/trades`
- `GET /v1/trades/:id`
- `GET /v1/trades/:id/ratings`
- `POST /v1/trades/:id/ratings`
- `POST /v1/trades/:id/accept`
- `POST /v1/trades/:id/deliver`
- `POST /v1/trades/:id/confirm`
- `POST /v1/trades/:id/dispute`
- `POST /v1/trades/:id/refund`
- `POST /v1/trades/:id/fund-onchain`
- `POST /v1/trades/:id/release-onchain`
- `POST /v1/trades/:id/refund-onchain`
- `POST /v1/trades/:id/resolve`
- `GET /v1/disputes`
- `GET /v1/disputes/:id`
- `POST /v1/disputes/:id/evidence`
- `POST /v1/disputes/:id/escalate`
- `GET /v1/escrow/contract/config`
- `GET /v1/escrow/events`

See [docs/API.md](docs/API.md) and [docs/POLICY.md](docs/POLICY.md).
Dispute and rating rules are summarized in [docs/DISPUTES_AND_RATINGS.md](docs/DISPUTES_AND_RATINGS.md).

List endpoints support `limit`/`offset` pagination plus allow-listed filters for listings, offers, and trades.

## Production Discipline

- FINISHER baseline: [docs/FINISHER_BASELINE.md](docs/FINISHER_BASELINE.md)
- Launch metrics: [docs/LAUNCH_METRICS.md](docs/LAUNCH_METRICS.md)
- Negotiation v1: [docs/NEGOTIATION_V1.md](docs/NEGOTIATION_V1.md)
- Runbook: [docs/RUNBOOK.md](docs/RUNBOOK.md)
- Render + Supabase setup: [docs/DEPLOY_RENDER_SUPABASE.md](docs/DEPLOY_RENDER_SUPABASE.md)
- Payment gate status: [docs/PAYMENT_GATE_BLOCKED.md](docs/PAYMENT_GATE_BLOCKED.md)
- Private alpha launch: [docs/PRIVATE_ALPHA_LAUNCH.md](docs/PRIVATE_ALPHA_LAUNCH.md)
- Database migrations: [db/migrations](db/migrations)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
