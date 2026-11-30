---
title: Regression Tests
parent: Community & Contributing
nav_order: 4
---

# Regression Tests

[`labs64.io-tests`](https://github.com/Labs64/labs64.io-tests) is a black-box regression suite for the platform, built with [Robot Framework](https://robotframework.org/). A change in one module can break another, and the break shows up at the edge: a wrong scope, a missing route, a payment that never reaches the audit log. The suite checks the platform the way a real client sees it.

- **Edge only.** Every test goes through Traefik and the Auth Gateway, never a backend port, so authentication and authorization are always part of what is tested.
- **Real tokens.** Tokens are minted with exact scopes from the mock identity provider or Keycloak.
- **Tagged and filterable.** `smoke`, `regression`, `auth`, `flaky`, `not-ga`, `local-k8s-only` and module tags let you run exactly the slice you need.

**A good fit if**

- You change a Labs64.IO module and want to know whether the platform as a whole still behaves.
- You deploy the platform and want a regression gate (smoke on every pull request, deeper runs nightly).
- You want proof that authorization is enforced for every route and scope.

**Probably not what you need if**

- You need unit tests for a module: those live in each module's repository.
- You have no running stack: the suite exercises a live gateway, so it needs one.

This suite needs a running stack, reachable through its gateway edge. Get one with the [Quickstart](../getting-started/quickstart.md) (gateway, authentication, AuditFlow and Payment Gateway) or with the [full local ecosystem](../getting-started/run-the-full-ecosystem-locally.md).

## What it covers

| Area | What is checked |
|---|---|
| AuditFlow | Publishing (single and batch), validation errors, the authorization and tenant-isolation matrix, pipeline routing and condition operators, DLQ inspect and replay, quota, redaction and secretRef resolution. The suites live in `labs64.io-auditflow/tests/e2e/` and use this repository's shared keywords. |
| Payment Gateway | Provider lifecycle and the payment flow with the NoOp provider, the authorization matrix, and the Stripe and PayPal flows against the PSP stub |
| Auth enforcement | A generated suite that checks every protected operation of every module refuses a call without credentials |
| Across modules | A payment appearing in AuditFlow (local cluster only, via correlation-scoped logs) |
| Gateway contract | What a module receives: the trusted `X-Auth-*` headers, replaced when spoofed, and never the caller's bearer token (local cluster only, via a header-echo backend behind a copy of AuditFlow's route) |

Runs are tagged `smoke`, `regression`, `auth`, `flaky`, `not-ga` and `local-k8s-only`, so you can pick exactly the slice you need.

## Architecture

```
  ┌────────────────────────────────────────────┐
  │ Robot Framework suite   tests/ + resources/│
  └──────────────┬──────────────┬──────────────┘
                 │ mint token   │ HTTP
        ┌────────▼─────┐   ┌────▼───────────────────────────────┐
        │ mock OIDC or │   │ Edge: Traefik + Auth Gateway       │
        │ Keycloak     │   └────┬───────────────────────┬───────┘
        └──────────────┘        │                       │
                       ┌────────▼───────┐      ┌────────▼────────┐
                       │ AuditFlow      │      │ Payment Gateway │
                       └────────────────┘      └─────────────────┘
  results: output.xml · log.html · report.html · CI job summary
```

## Run the suite

Needs Python 3.14:

```bash
git clone https://github.com/Labs64/labs64.io-tests.git && cd labs64.io-tests
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt

robot --include smoke --exclude not-ga tests/         # the fast gate
robot tests/auditflow/                                # one service
```

By default the suite expects the local k3d addresses (`http://gateway.localhost`). Robot writes `output.xml`, `log.html` and `report.html` to the current directory: open `log.html` first when a test fails, because it carries the full request and response for every failing keyword. `just smoke`, `just regression` and `just test-module <name>` wrap the same commands; from the workspace they are `just tests <recipe>`.

### Target another environment

Point the suite at any cluster's gateway edge with environment variables:

```bash
export GATEWAY_BASE_URL=https://gateway.example.com
export KEYCLOAK_BASE_URL=https://keycloak.example.com   # when the stack uses Keycloak instead of mock OIDC
robot --include smoke tests/
```

Tests that need pod logs are tagged `local-k8s-only` and are skipped or excluded elsewhere. The [reference](https://github.com/Labs64/labs64.io-tests/blob/master/docs/reference.md#targeting-a-different-environment) lists every variable.

## In CI

| Job | When | Runs against |
|---|---|---|
| Static checks | Every pull request | No cluster. The job checks the generated suite and runs `robot --dryrun`. |
| Smoke | Every pull request | A new k3d cluster with the published ecosystem chart, installed by `install.sh` |
| Full regression | Nightly, on a release of the tests repository, and on demand | A k3d cluster from the Helmfile stack, running the modules' latest `:edge` images |

The nightly run mirrors the modules' `:edge` images into the cluster's registry and writes their digests to the job summary, so a failed run names the exact builds it tested. The summary groups failures by cause, so a broken environment shows up as one row instead of many failed tests.

- **CI-ready**: a nightly workflow and a readiness gate that fails fast on unrecoverable pods.

## Payment providers against a stub

The Stripe and PayPal flows run without the real providers. The opt-in suites `stripe_psp_flow.robot` and `paypal_psp_flow.robot` sit in `tests/e2e/` of the `labs64.io-payment-gateway` repository and run the built Payment Gateway through the public gateway edge, while the provider's real Java SDK talks to a WireMock process instead of the provider. What each suite covers is on the [Stripe](../modules/payment-gateway/stripe/index.md#automated-test-coverage) and [PayPal](../modules/payment-gateway/paypal/index.md#automated-test-coverage) pages.

The provider-specific WireMock mappings live next to the provider, in `tests/psp-stub/wiremock/mappings/` of that repository, so a change to an outbound SDK contract updates the implementation, the fixture and the scenario together. The WireMock lifecycle belongs to this repository. On a local k3d stack:

```bash
just enable-psp-stub     # starts a blank WireMock and points the Stripe and PayPal endpoints of the Payment Gateway release at it
just test-psp            # each suite registers its mappings through WireMock's Admin API
just disable-psp-stub    # restores the normal configuration
```

`enable-psp-stub` changes the existing Payment Gateway Helm release for the duration of the run; no WireMock container or Kubernetes resource is part of the Payment Gateway itself. The endpoints are switched with the [API endpoint override](../modules/payment-gateway/stripe/index.md#api-endpoint-override) of each provider.

These suites check our integration contract and the state transitions. They do not show that a provider's hosted UI, your credentials, the account configuration or the live network work. Check those with a separate smoke flow against the provider's test mode.

## Add a test

Tests follow one convention: shared keywords in `resources/`, one folder per module under `tests/`, and tags on every case.

```text
labs64.io-tests/
├── resources/              # common.resource (sessions, token minting) + per-module keywords
├── tests/
│   ├── auditflow/          # smoke.robot · authz.robot · …
│   ├── payment-gateway/    # smoke.robot · payment_providers.robot · authz.robot
│   └── common/             # cross-module probes
└── scripts/                # readiness gate, summaries, edge-image mirroring
```

New tests go through the gateway; the only exception is an explicitly tagged `local-k8s-only` probe. Pick the narrowest slice while you work and run `just ci` before you push. The repository's `AGENTS.md` explains how to add a module, and its [`docs/reference.md`](https://github.com/Labs64/labs64.io-tests/blob/master/docs/reference.md) holds every command, the tag taxonomy and the CI setup.

## Next steps

| You want to… | Go to |
|---|---|
| Open a pull request with a new scenario | [Contributing guide](./contributing.md) |
| Understand the authorization being tested | [Auth Gateway](../modules/auth-gateway/index.md) |
