---
title: Stripe and PayPal demo
parent: Payment Gateway
grand_parent: Commerce & Billing
nav_order: 3
---

# Stripe and PayPal demo

A runbook for showing the Payment Gateway with two real providers in their test environments. In one sitting you:

1. Get one JWT with all Payment Gateway scopes.
2. Show the public provider definitions.
3. Configure a tenant Stripe provider and complete a card payment.
4. Configure a tenant PayPal provider and complete a sandbox payment.
5. Show that both providers end in the same normalized result, `PaymentTransaction.SUCCESS`.
6. Show that a browser return and a webhook can arrive together without overwriting a terminal transaction.

The credentials, webhook events and dashboard settings are the ones on the [Stripe](../stripe/index.md) and [PayPal](../paypal/index.md) pages. This page is the order to do them in, with the calls in between.

**Keep real secrets out of the demo.** Do not paste them into files, commit them or show them on a shared screen. The commands below read secrets without echoing them.

## Before you start

- The Kubernetes context points to the demo cluster, and the Payment Gateway, Auth Gateway, the OIDC provider, PostgreSQL and Redis are healthy.
- `gateway.localhost` resolves on the machine that runs the demo.
- `curl`, `jq`, `just` and the Stripe CLI are installed.
- Stripe is in a test environment and the Stripe CLI is authenticated to the same Stripe account as the `sk_test_...` key you use below.
- PayPal is in Sandbox mode, the PayPal webhook belongs to the same REST application as the `clientId` and `clientSecret`, and a fresh personal sandbox buyer account is available.

Verify the route through the gateway:

```bash
export PG_API="http://gateway.localhost/payment-gateway/api/v1"

curl --fail-with-body --silent --show-error "$PG_API/payment-definitions" | jq .
```

Expect HTTP 200 and definitions that contain `stripe` and `paypal`.

### Let the pod reach the providers

The Payment Gateway pod calls the Stripe and PayPal HTTPS APIs. When the chart's NetworkPolicy is enabled (`networkPolicy.enabled`), allow that egress with `networkPolicy.extraEgress` in the values of the `payment-gateway` chart. The rule opens TCP port 443 to public IPv4 addresses and excludes the private and link-local ranges:

```yaml
networkPolicy:
  extraEgress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16]
      ports:
        - protocol: TCP
          port: 443
```

## 1. Get the demo JWT

The protected operations need exactly these scopes: `payment-provider:read`, `payment-provider:write`, `payment:read`, `payment:write`, `payment:pay` and `payment-transaction:read`. Mint a token with the `generate-jwt` recipe of the `labs64.io-helm-charts` checkout:

```bash
export PG_SCOPES="payment-provider:read payment-provider:write payment:read payment:write payment:pay payment-transaction:read"

export PG_TOKEN="$(cd labs64.io-helm-charts && just generate-jwt "$PG_SCOPES" | jq -r '.access_token')"

test -n "$PG_TOKEN" && test "$PG_TOKEN" != "null" && echo "JWT is ready"
```

The mock token expires after one hour, so generate it just before the flow and run this block again when a call returns `401`. The token carries the tenant `t_mock`. Clients never send `X-Auth-*` headers through the gateway.

Verify the authorization:

```bash
curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer $PG_TOKEN" \
  "$PG_API/payment-providers?page=0&size=20" | jq .
```

Expect HTTP 200. A `403` usually means the token lacks one of the scopes.

## 2. Stripe

### Forward the webhooks

Keep this command running in its own terminal. It is on one line so that it copies unchanged into Bash or PowerShell:

```bash
stripe listen --events "checkout.session.completed,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,checkout.session.expired" --forward-to "http://gateway.localhost/payment-gateway/api/v1/providers/stripe/webhooks"
```

Wait for `Ready! Your webhook signing secret is whsec_...`. Use this `whsec_...` in the provider configuration. It is not the signing secret of a Dashboard webhook endpoint, and restarting `stripe listen` can produce a new one.

### Create the tenant provider

```bash
read -rsp "Stripe sk_test_ secret key: " STRIPE_SECRET_KEY; echo
read -rsp "Stripe CLI whsec_ signing secret: " STRIPE_WEBHOOK_SECRET; echo

STRIPE_PROVIDER_RESPONSE="$(
  curl --fail-with-body --silent --show-error \
    -X POST "$PG_API/payment-providers" \
    -H "Authorization: Bearer $PG_TOKEN" \
    -H "Content-Type: application/json" \
    --data-binary @- <<JSON
{
  "provider": "stripe",
  "active": true,
  "name": "Stripe Demo",
  "description": "Stripe Checkout sandbox provider",
  "config": {
    "secretKey": "$STRIPE_SECRET_KEY",
    "webhookSecret": "$STRIPE_WEBHOOK_SECRET"
  }
}
JSON
)"

export STRIPE_PROVIDER_ID="$(jq -r '.id' <<<"$STRIPE_PROVIDER_RESPONSE")"
jq '{id, provider, active, name}' <<<"$STRIPE_PROVIDER_RESPONSE"
```

Expect a new provider UUID, `provider: "stripe"` and `active: true`. Creating a fresh provider for every rehearsal is fine, and it avoids reusing the signing secret of an older Stripe CLI session.

### Create the payment and pay

```bash
STRIPE_PAYMENT_RESPONSE="$(
  curl --fail-with-body --silent --show-error \
    -X POST "$PG_API/payments" \
    -H "Authorization: Bearer $PG_TOKEN" \
    -H "Content-Type: application/json" \
    --data-binary @- <<JSON
{
  "paymentProviderId": "$STRIPE_PROVIDER_ID",
  "purchaseOrder": {
    "currency": "EUR",
    "items": [
      { "name": "Labs64 Stripe Demo", "description": "Stripe provider demonstration",
        "sku": "DEMO-STRIPE-001", "price": 1999, "quantity": 1 }
    ],
    "netAmount": 1999, "grossAmount": 1999, "taxAmount": 0
  },
  "billingInfo": {
    "firstName": "Jane", "lastName": "Demo", "email": "jane.demo@example.com",
    "country": "DE", "city": "Munich", "address1": "1 Demo Strasse", "postalCode": "80331"
  },
  "extra": { "demo": "stripe-paypal-runbook", "psp": "stripe" }
}
JSON
)"

export STRIPE_PAYMENT_ID="$(jq -r '.id' <<<"$STRIPE_PAYMENT_RESPONSE")"
jq '{id, provider, status}' <<<"$STRIPE_PAYMENT_RESPONSE"
```

Expect the payment status `READY`. Amounts are integers in minor units, so `1999` is 19.99 EUR. Then call `/pay` with an `Idempotency-Key` and both absolute checkout URLs:

```bash
STRIPE_PAY_RESPONSE="$(
  curl --fail-with-body --silent --show-error \
    -X POST "$PG_API/payments/$STRIPE_PAYMENT_ID/pay" \
    -H "Authorization: Bearer $PG_TOKEN" \
    -H "Idempotency-Key: stripe-demo-$(date +%s)" \
    -H "Content-Type: application/json" \
    --data-binary @- <<'JSON'
{
  "checkout": {
    "returnUrl": "https://example.com/payment/success?provider=stripe",
    "cancelUrl": "https://example.com/payment/cancel?provider=stripe"
  }
}
JSON
)"

export STRIPE_TRANSACTION_ID="$(jq -r '.paymentTransaction.id' <<<"$STRIPE_PAY_RESPONSE")"
jq '{paymentStatus: .payment.status, transactionStatus: .paymentTransaction.status, nextAction}' <<<"$STRIPE_PAY_RESPONSE"
jq -r '.nextAction.details.url' <<<"$STRIPE_PAY_RESPONSE"
```

Open the printed URL in a browser and pay with the Stripe test card `4242 4242 4242 4242`, any future expiry date and any three-digit CVC. Afterwards:

- the browser follows the Payment Gateway return callback;
- the Stripe CLI prints `checkout.session.completed -> 200`;
- the final redirect reaches your `returnUrl`;
- the return and the webhook may race. That is the concurrency demonstration.

### Show the result

```bash
curl --fail-with-body --silent --show-error -H "Authorization: Bearer $PG_TOKEN" \
  "$PG_API/payment-transactions/$STRIPE_TRANSACTION_ID" | jq '{id, paymentId, status, statusDetails, pspData, updatedAt}'

curl --fail-with-body --silent --show-error -H "Authorization: Bearer $PG_TOKEN" \
  "$PG_API/payments/$STRIPE_PAYMENT_ID" | jq '{id, provider, status, type, updatedAt}'
```

Expect the transaction `SUCCESS` and the one-time payment `CLOSED`. The Stripe event name can stay in `pspData`, while the normalized `statusDetails.code` is `SUCCESS`.

## 3. PayPal

### Prepare the sandbox

Create or open a REST application under **Apps & Credentials → Sandbox** and copy its `clientId` and `clientSecret`. Open a **Personal** account under **Testing Tools → Sandbox Accounts** and copy its email and password: this is the buyer you sign in with in the checkout. The Business account of the REST application is the seller.

PayPal cannot call `gateway.localhost`. Use the public HTTPS name of a shared development cluster, or a temporary tunnel that rewrites the upstream `Host` header to `gateway.localhost`:

```bash
cloudflared tunnel --url http://gateway.localhost --http-host-header gateway.localhost
```

Append `/payment-gateway/api/v1/providers/paypal/webhooks` to the origin the tunnel prints. A `GET` on that URL answers `404`, because the endpoint accepts `POST` only, so check the delivery in the **Webhooks Events** dashboard of PayPal. Register the webhook in the same REST application with the events listed on the [PayPal page](../paypal/index.md#required-webhook-events), `CHECKOUT.ORDER.APPROVED` included, and copy the **webhook ID**. It is the ID of the endpoint, not of an event.

### Create the tenant provider

```bash
read -rsp "PayPal sandbox client ID: " PAYPAL_CLIENT_ID; echo
read -rsp "PayPal sandbox client secret: " PAYPAL_CLIENT_SECRET; echo
read -rp "PayPal sandbox webhook ID: " PAYPAL_WEBHOOK_ID

PAYPAL_PROVIDER_RESPONSE="$(
  curl --fail-with-body --silent --show-error \
    -X POST "$PG_API/payment-providers" \
    -H "Authorization: Bearer $PG_TOKEN" \
    -H "Content-Type: application/json" \
    --data-binary @- <<JSON
{
  "provider": "paypal",
  "active": true,
  "name": "PayPal Demo",
  "description": "PayPal Checkout sandbox provider",
  "config": {
    "clientId": "$PAYPAL_CLIENT_ID",
    "clientSecret": "$PAYPAL_CLIENT_SECRET",
    "environment": "sandbox",
    "webhookId": "$PAYPAL_WEBHOOK_ID"
  }
}
JSON
)"

export PAYPAL_PROVIDER_ID="$(jq -r '.id' <<<"$PAYPAL_PROVIDER_RESPONSE")"
jq '{id, provider, active, name}' <<<"$PAYPAL_PROVIDER_RESPONSE"
```

### Create the payment and pay

Create the payment as for Stripe, with `"paymentProviderId": "$PAYPAL_PROVIDER_ID"`, a different order (for example `2499` minor units of `EUR`, SKU `DEMO-PAYPAL-001`) and `"psp": "paypal"` in `extra`. Expect the status `READY`. Then pay:

```bash
export PAYPAL_PAYMENT_ID="<id of the payment you created>"

PAYPAL_PAY_RESPONSE="$(
  curl --fail-with-body --silent --show-error \
    -X POST "$PG_API/payments/$PAYPAL_PAYMENT_ID/pay" \
    -H "Authorization: Bearer $PG_TOKEN" \
    -H "Idempotency-Key: paypal-demo-$(date +%s)" \
    -H "Content-Type: application/json" \
    --data-binary @- <<'JSON'
{
  "checkout": {
    "returnUrl": "https://example.com/payment/success?provider=paypal",
    "cancelUrl": "https://example.com/payment/cancel?provider=paypal"
  }
}
JSON
)"

export PAYPAL_TRANSACTION_ID="$(jq -r '.paymentTransaction.id' <<<"$PAYPAL_PAY_RESPONSE")"
jq -r '.nextAction.details.url' <<<"$PAYPAL_PAY_RESPONSE"
```

Open the printed URL, sign in with the **personal sandbox buyer** and approve the order. This shows that:

- the gateway created the PayPal order with `intent=CAPTURE` and stored its transaction UUID in the PayPal `invoice_id`;
- the browser return and the `CHECKOUT.ORDER.APPROVED` webhook can both try to capture, and both use the transaction UUID as the PayPal idempotency key;
- the gateway verifies the webhook with PayPal, using the configured `webhookId`;
- the gateway applies the provider result under a transaction lock.

### Show the result

```bash
curl --fail-with-body --silent --show-error -H "Authorization: Bearer $PG_TOKEN" \
  "$PG_API/payment-transactions/$PAYPAL_TRANSACTION_ID" | jq '{id, paymentId, status, statusDetails, pspData, updatedAt}'

curl --fail-with-body --silent --show-error -H "Authorization: Bearer $PG_TOKEN" \
  "$PG_API/payments/$PAYPAL_PAYMENT_ID" | jq '{id, provider, status, type, updatedAt}'
```

Expect the transaction `SUCCESS` and the payment `CLOSED`. The PayPal order and capture data stay in `pspData`, and the gateway-level result is the same as for Stripe. The Webhooks Events dashboard of PayPal shows the delivery and can resend a recent event.

## What the demo shows

The Payment Gateway owns the payment lifecycle, tenant isolation, idempotency, callback URLs, transaction locking, status normalization and messaging. Stripe and PayPal own only the provider-specific API calls, payload mapping, webhook transaction extraction and signature verification. Both providers therefore produce the same payment and transaction contract:

```text
Stripe -> PaymentTransaction.SUCCESS -> Payment.CLOSED
PayPal -> PaymentTransaction.SUCCESS -> Payment.CLOSED
```

## When something goes wrong

| Symptom | Check |
|---|---|
| `401` | Generate `PG_TOKEN` again. Mock tokens expire after one hour. |
| `403` | Generate the token with all six scopes, and do not send `X-Auth-*` headers. |
| Creating a provider returns `400` | Check the config names. Stripe values start with `sk_` or `rk_` and `whsec_`, and the PayPal `environment` is `sandbox` or `live`. |
| `/pay` returns a validation error | Both `checkout.returnUrl` and `checkout.cancelUrl` are required and must be absolute. |
| The provider redirects to `localhost:8080` | Set `PAYMENT_GATEWAY_PUBLIC_BASE_URL` to the public address and redeploy the gateway. |
| The Stripe listener is silent | The CLI and the `secretKey` must use the same Stripe account, and you must complete the Checkout URL the gateway produced. |
| A Stripe webhook returns `400` | The provider holds the wrong `whsec_`. Copy the secret printed by the `stripe listen` that is running now. |
| PayPal sends no webhook | The URL is not publicly reachable, belongs to another application or environment, or `CHECKOUT.ORDER.APPROVED` is not selected. |
| A PayPal webhook returns `400` | Check the `webhookId`, the application credentials, the Sandbox or Live environment and the forwarding of the `Host` header by the tunnel. |
| The transaction stays `PENDING` | Query it again after a few seconds, then look at the Stripe CLI output or the Webhooks Events dashboard of PayPal. |
| The payment is already closed | Create a new payment and use a new `Idempotency-Key`. Do not call `/pay` again on a completed one-time payment. |

## After the demo

```bash
unset PG_TOKEN
unset STRIPE_SECRET_KEY STRIPE_WEBHOOK_SECRET
unset PAYPAL_CLIENT_ID PAYPAL_CLIENT_SECRET PAYPAL_WEBHOOK_ID
unset STRIPE_PROVIDER_RESPONSE STRIPE_PAYMENT_RESPONSE STRIPE_PAY_RESPONSE
unset PAYPAL_PROVIDER_RESPONSE PAYPAL_PAY_RESPONSE
```

Stop the Stripe CLI and the temporary tunnel. Delete the temporary tenant providers only when no payment refers to them: the API refuses to delete a provider that payments still reference.
