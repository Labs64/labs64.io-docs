---
title: Stripe
parent: Payment Gateway
grand_parent: Commerce & Billing
nav_order: 2
---

# Stripe payment provider

This module implements Stripe Checkout and Stripe webhook handling behind the
Payment Gateway provider SPI. Stripe-specific API calls, payload parsing,
signature verification, and status mapping stay inside this module.

## Provider configuration

Every Stripe `PaymentProvider` must contain these configuration fields:

| Field | Required | Purpose |
| --- | --- | --- |
| `secretKey` | yes | Stripe secret or restricted API key used to create and retrieve Checkout Sessions. Test keys normally start with `sk_test_`. |
| `webhookSecret` | yes | Signing secret of the configured Stripe webhook endpoint. It starts with `whsec_`. |

Example configuration:

```json
{
  "provider": "stripe",
  "config": {
    "secretKey": "sk_test_...",
    "webhookSecret": "whsec_..."
  }
}
```

Never commit real keys. The Stripe CLI signing secret and the Dashboard
endpoint signing secret are different values. Store the secret belonging to
the endpoint that sends events to the current environment.

## API endpoint override

By default, the provider lets the Stripe SDK use Stripe's official API endpoint. Isolated
integration environments may set the provider-owned Spring property:

```yaml
payment-provider:
  stripe:
    api-base-url: http://localhost:8090
```

Spring's environment-variable equivalent is:

```bash
PAYMENT_PROVIDER_STRIPE_API_BASE_URL=http://localhost:8090
```

This is process-level test infrastructure configuration, not tenant `PaymentProvider` config.
The Stripe provider's auto-configuration owns the property and applies it only while constructing
the Stripe SDK client. If it is absent, the SDK default is unchanged. Payment Gateway does not
contain Stripe-specific configuration binding.

## Webhook endpoint

The backend route is:

```text
POST /providers/stripe/webhooks
```

Typical URLs are:

```text
# Backend accessed directly
http://localhost:8080/providers/stripe/webhooks

# Default Labs64 gateway route
https://gateway.example.com/payment-gateway/api/v1/providers/stripe/webhooks
```

The external gateway prefix depends on your deployment. Confirm it before you
register the endpoint. Stripe must reach the URL over the internet, so it
cannot call `localhost`.

## Gateway callback URLs

Payment Gateway builds the browser return and cancel URLs that it hands to Stripe from
`PAYMENT_GATEWAY_PUBLIC_BASE_URL`, followed by
`/providers/stripe/checkout-sessions/<sessionId>/return` or `/cancel`. Set this variable to the
public URL of the gateway API, including the gateway prefix, for example
`https://gateway.example.com/payment-gateway/api/v1`. The default is `http://localhost:8080`,
which only works when the browser runs on the same machine as the backend.

After the callback, the gateway redirects the browser to your `checkout.returnUrl` or
`checkout.cancelUrl` and adds the `sessionId` query parameter. Your page can pass it to the public
`GET /checkout-sessions/{sessionId}/confirmation` operation to show the outcome. When the provider
rejects the callback or cannot get a result from Stripe, the gateway redirects to
`PAYMENT_GATEWAY_CHECKOUT_FALLBACK_REDIRECT_URL` instead, which defaults to `/`.

## Required webhook events

Configure the Stripe endpoint for these events:

| Stripe event | Gateway result |
| --- | --- |
| `checkout.session.completed` | `SUCCESS` when `payment_status` is `paid` or `no_payment_required`; otherwise `PENDING` |
| `checkout.session.async_payment_succeeded` | `SUCCESS` |
| `checkout.session.async_payment_failed` | `FAILED` |
| `checkout.session.expired` | `FAILED` |

The provider stores `paymentTransactionId` in Checkout Session and Payment
Intent metadata. The webhook uses this metadata to restore the correct
transaction and provider configuration before signature verification.

## Dashboard setup

1. Open Stripe Dashboard and select the correct Test or Live mode.
2. Go to **Developers → Webhooks** and add the public Payment Gateway webhook URL.
3. Select the events listed above.
4. Reveal the endpoint signing secret.
5. Save that value as `webhookSecret` in the corresponding Payment Gateway
   Stripe provider configuration.

Stripe documentation:

- [Stripe Checkout quickstart](https://docs.stripe.com/checkout/quickstart)
- [Stripe webhooks](https://docs.stripe.com/webhooks)

## Local development with Stripe CLI

Authenticate the CLI and forward only the supported events:

```bash
stripe login

stripe listen \
  --events checkout.session.completed,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,checkout.session.expired \
  --forward-to http://localhost:8080/providers/stripe/webhooks
```

`stripe listen` prints a temporary `whsec_...` signing secret. Use that value as
`webhookSecret` in the local Stripe provider configuration while the listener runs.

## Checkout flow

1. The client calls `/payments/{paymentId}/pay` and supplies absolute
   `checkout.returnUrl` and `checkout.cancelUrl` values. These are the final
   tenant/client destinations.
2. Payment Gateway validates the request before creating the payment attempt.
3. Payment Gateway creates the transaction and Checkout Session, then builds
   its own provider callback URLs.
4. The Stripe provider creates a Stripe Checkout Session using the gateway
   callback URLs and stores the gateway transaction ID in Stripe metadata.
5. The client follows the returned redirect action to Stripe Checkout.
6. Completion can reach Payment Gateway through the browser return, a Stripe
   webhook, or both.
7. The provider verifies the webhook using the exact raw body and
   `Stripe-Signature`, then returns a normalized provider result.
8. Payment Gateway applies the result under a database lock. A duplicate
   terminal result cannot overwrite the transaction.
9. For a successful one-time payment, the transaction becomes `SUCCESS`, the
   payment becomes `CLOSED`, and Payment Gateway publishes the `payment.finalized`
   and `payment.closed` events.

## Automated PSP integration coverage

The opt-in Robot suite `tests/e2e/stripe_psp_flow.robot` runs the built Payment Gateway through
the public gateway edge while the real Stripe Java SDK talks to an external WireMock process.
It covers:

- the outbound create-session HTTP contract, including amount, currency, metadata, callbacks,
  authorization, and the provider-side idempotency key;
- replay of the same `/pay` request without a second Stripe call;
- Stripe 5xx and incomplete-success responses recorded as non-terminal `PENDING`
  transactions with normalized `PROVIDER_*` status details;
- paid and unpaid browser returns, cancellation, tenant redirects, and persisted state;
- valid success/failure webhook signatures, invalid-signature rejection, and protection of a
  terminal successful transaction from a late failure event.

Run it through the shared test orchestrator. [Regression Tests](../../../development/regression-tests.md) describes the suite and its tags.

```bash
cd labs64.io-tests   # sibling checkout of the workspace
just enable-psp-stub
just test-psp
just disable-psp-stub
```

This deterministic suite verifies the gateway's integration contract and state transitions. It
does not prove that Stripe's hosted UI, credentials, account configuration, or live network are
healthy. Checking those needs a separate, scheduled smoke flow against Stripe test mode.

## Automated test coverage

The opt-in suite `tests/e2e/stripe_psp_flow.robot` runs the built Payment Gateway through the public gateway edge while the real Stripe Java SDK talks to an external WireMock process. It covers:

- the outbound create-session HTTP contract, including amount, currency, metadata, callbacks, authorization and the provider-side idempotency key;
- replay of the same `/pay` request without a second Stripe call;
- Stripe 5xx and incomplete-success responses, recorded as non-terminal `PENDING` transactions with normalized `PROVIDER_*` status details;
- paid and unpaid browser returns, cancellation, tenant redirects and persisted state;
- valid success and failure webhook signatures, rejection of an invalid signature, and protection of a terminal successful transaction from a late failure event.

How to run it is in [Regression tests](../../../development/regression-tests.md#payment-providers-against-a-stub). It does not prove that Stripe's hosted UI, your credentials, the account configuration or the live network are healthy.

## Troubleshooting

- **Controller breakpoint is not reached:** verify the route and external
  gateway prefix. Check that the endpoint is publicly reachable.
- **HTTP 400 / signature verification failed:** the configured
  `webhookSecret` does not belong to the sending endpoint, or the raw request
  body was modified before verification.
- **Webhook cannot restore the transaction:** confirm the event belongs to a
  Checkout Session created by this provider version and contains
  `paymentTransactionId` metadata.
- **Stripe CLI remains on `Getting ready`:** run it with `--log-level debug`
  and check proxy/firewall access to Stripe WebSocket endpoints.
- **Browser return and webhook arrive together:** this is expected. The
  transaction update lock and terminal-state guard make processing idempotent.
