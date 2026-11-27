---
title: "Meteroid Usage Billing for LiteLLM AI Gateway"
sidebar_label: "Meteroid"
description: "Bill LiteLLM AI Gateway token usage in Meteroid per customer and token class, with idempotent batched events and an optional prepaid credit gate."
---
# Meteroid

<SinceVersion v="1.113.0" />

LiteLLM can bill every successful call in [Meteroid](https://meteroid.com), an open source billing platform. Each call becomes one usage event per token class (input, output, cache read, cache write, reasoning) on the customer that made it. Events are batched in the background, and each one carries an id derived from LiteLLM's call id, so a batch sent again after a timeout is billed once. An optional pre-call gate refuses the calls of customers whose prepaid credit is used up.

## Overview

| Property | Details |
|----------|---------|
| Destination | Meteroid's event ingestion API, `POST /api/v2/events/ingest` |
| Events | One per token class with tokens, on the event code `METEROID_EVENT_CODE` |
| Idempotency | Event id `<litellm_call_id>:<token_class>` |
| Delivery | Batched, retried while Meteroid is unreachable, refused the key (`401`, `403`), rate limits (`429`) or answers `5xx` |
| Privacy | Usage metadata only. No prompt, completion, key or IP address leaves the gateway |

## Quick start

In Meteroid, create a metric with the code `llm_tokens` that sums the property `tokens`, price it by `model` and `token_class`, and create an API key. Give each customer an alias equal to the identity LiteLLM sees for it (see [Customer resolution](#customer-resolution)).

```yaml
model_list:
  - model_name: {{openai_large}}
    litellm_params:
      model: openai/{{openai_large}}
      api_key: os.environ/OPENAI_API_KEY

litellm_settings:
  callbacks: ["meteroid"]
```

```bash
export METEROID_API_KEY="<your-meteroid-api-key>"
export METEROID_API_BASE="https://api.meteroid.com"   # or your self-hosted instance
litellm --config /path/to/config.yaml
```

Send a request for a customer, here an end user:

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "{{openai_large}}", "user": "acme", "messages": [{"role": "user", "content": "Hello"}]}'
```

The events reach Meteroid within the flush interval and show on the usage and draft invoice of the customer whose alias is `acme`.

Meteroid is also in the Admin UI's callback list, which asks for the API key, the API base, the event code and the customer identity sources. The callback rereads its settings at most every 30 seconds, so a key or base edited there applies without a restart.

## Settings

Each setting can go in `litellm_settings.meteroid_params`, which wins, or in its environment variable. Secrets can be written as `os.environ/NAME`.

```yaml
litellm_settings:
  callbacks: ["meteroid"]
  meteroid_params:
    api_key: os.environ/METEROID_API_KEY
    api_base: https://api.meteroid.com
    customer_id_from: ["customer_org_alias", "end_user"]
    credit_gate: true
    credit_gate_currency: EUR
```

| `meteroid_params` | Variable | Default | Description |
|-------------------|----------|---------|-------------|
| `api_key` | `METEROID_API_KEY` | required | The Meteroid API key. The callback refuses to start without it |
| `api_base` | `METEROID_API_BASE` | `https://api.meteroid.com` | Meteroid's REST API |
| `event_code` | `METEROID_EVENT_CODE` | `llm_tokens` | Event code of the events |
| `customer_id_from` | `METEROID_CUSTOMER_ID_FROM` | `customer_org_alias,end_user,team_alias` | Ordered identity sources for the customer, see below. The variable is comma separated, the param a list |
| `batch_size` | `METEROID_BATCH_SIZE` | `100` | Events per request, at most 500. A full batch is sent at once |
| `flush_interval` | `METEROID_FLUSH_INTERVAL` | `5` | Seconds between flushes of a partial batch |
| `credit_gate` | `METEROID_CREDIT_GATE` | `false` | `true` turns on the prepaid credit gate |
| `credit_gate_currency` | `METEROID_CREDIT_GATE_CURRENCY` | none | Wallet currency the gate checks, such as `EUR` |
| `credit_gate_credit_unit` | `METEROID_CREDIT_GATE_CREDIT_UNIT` | none | Credit unit the gate checks, instead of a currency |
| `credit_gate_timeout` | `METEROID_CREDIT_GATE_TIMEOUT` | `1` | Seconds the gate waits for Meteroid |
| `credit_gate_fail_open` | `METEROID_CREDIT_GATE_FAIL_OPEN` | `true` | Whether a call proceeds when Meteroid cannot answer |

## Events

| Property | Value |
|----------|-------|
| `model` | The model group the client asked for, else the model |
| `provider` | LiteLLM's `custom_llm_provider` |
| `token_class` | `input`, `output`, `cache_read`, `cache_write` or `reasoning` |
| `tokens` | The count as text. Cache reads and writes are taken out of `input` and reasoning tokens out of `output`, so no token is counted twice |
| `request_id` | LiteLLM's call id |
| `cost_reported`, `cost_currency` | LiteLLM's computed cost of the call in USD, as plain decimal text, on the first event of the call only |
| `payer` | `metadata.payer` of the request, when set |

Events older than 23 hours when sent, after an outage, are sent with backfilling allowed. A batch Meteroid refuses with another `4xx` is dropped and logged. Events Meteroid rejects one by one, such as one naming an unknown customer, are logged and the rest of the batch is kept. The queue holds 50,000 events and drops the oldest unsent ones beyond that, never the batch being sent. Calls made with the synchronous SDK never wait on Meteroid: their events are batched and sent from a background thread, and what is still queued when the process exits is sent then.

## Customer resolution

The customer is the first identity found among `METEROID_CUSTOMER_ID_FROM`, sent to Meteroid as the customer alias `ext:<identity>`. A call that carries none of them is not billed, and LiteLLM logs a warning.

| Source | Identity |
|--------|----------|
| `customer_org_alias` | The customer organization alias of the key or the request headers |
| `customer_member_id` | The customer member id |
| `end_user` | The end user of the key, else the request's `user` field (`user=` of an SDK call) |
| `team_id`, `team_alias` | The key's team |
| `user_id` | The key's internal user |
| `key_alias` | The key's alias |

## Prepaid credit gate

```bash
export METEROID_CREDIT_GATE=true
export METEROID_CREDIT_GATE_CURRENCY=EUR
```

Before each call the proxy asks Meteroid's wallet check whether the customer still has credit, resolving the customer the same way as the call's events. The answer is cached for one second per customer, and Meteroid's balance follows usage within a few seconds, so a burst can overspend slightly.

| Meteroid answers | The call |
|------------------|----------|
| `200` with `has_access: true` | proceeds |
| `200` with `has_access: false` | is refused with `402` |
| `404` naming an unknown customer (`application/problem+json`) | is refused with `402` |
| `404` from an instance without the wallet check, another status, a network error, or nothing within the timeout | follows `METEROID_CREDIT_GATE_FAIL_OPEN` |
