---
layout: post
title:  "Putting an LLM Behind Your API Gateway: Auth, Quotas, Retries and Observability"
date:   2026-12-26 21:15:00 +0100
categories: [ai]
comments: true
---

Every team I meet has the same first LLM integration: an API key in an environment variable, a direct call from the application to the provider, and a hope that nobody notices. It works in a demo. Then production asks the questions it always asks: Who is allowed to call this? How much is each team spending? What happens when the provider throttles us at 2 a.m.? Which request produced that answer a customer is complaining about?

If you have spent years in enterprise integration, you already know the answer pattern: **you don't let applications talk to backends directly. You put a gateway in front.** An LLM provider is just another backend — a very expensive, rate-limited, occasionally flaky one. This article shows how to front it with an API gateway (I'll use Azure API Management, but the policies translate to Kong, Apigee or AWS API Gateway), step by step.

## The target architecture

```
App A ─┐
App B ─┼─► API Gateway ─► LLM provider API
App C ─┘   (auth, quota,    (key stays here,
            retry, logging)  never in the apps)
```

Three rules drive everything below:

1. **The provider key exists in exactly one place**: the gateway's secret store.
2. **Every consumer is identified** and gets its own quota and its own bill.
3. **Every call is observable**: who, which model, how many tokens, how long, did it retry.

## Step 1 — Register the provider as a backend, key in a secret

In Azure API Management, store the provider key as a *named value* backed by Key Vault, then reference it in an inbound policy. Applications authenticate to the gateway with their own subscription key (or OAuth, if your platform already does that); the gateway swaps in the provider credential.

```xml
<inbound>
  <base />
  <!-- Strip anything the caller sent; the gateway owns the credential -->
  <set-header name="Authorization" exists-action="delete" />
  <set-header name="x-api-key" exists-action="override">
    <value>{% raw %}{{llm-provider-key}}{% endraw %}</value>  <!-- Key Vault-backed named value -->
  </set-header>
  <!-- Pin the API version centrally so upgrades are a gateway change,
       not a redeployment of every app -->
  <set-header name="anthropic-version" exists-action="override">
    <value>2023-06-01</value>
  </set-header>
</inbound>
```

Why pin the version here? Because the day the provider ships a breaking change, you want one place to test and flip — the same reason we centralised BizTalk bindings and WCF behaviours twenty years ago. The technology changes; the integration reflexes don't.

## Step 2 — Quotas per consumer, in tokens, not just calls

A call quota is meaningless for LLMs: one call can cost 200 tokens or 200,000. You need two limits: requests per minute (protects you from loops) and a token budget per period (protects the finance department). APIM gives you the first natively:

```xml
<inbound>
  <base />
  <rate-limit-by-key calls="60" renewal-period="60"
                     counter-key="@(context.Subscription.Id)" />
  <quota-by-key calls="10000" renewal-period="86400"
                counter-key="@(context.Subscription.Id)" />
</inbound>
```

For the token budget, read `usage` from the provider response in the outbound policy and accumulate it per subscription (a small backend function or the gateway's cache plus a nightly aggregation both work). When a consumer crosses 80% of its monthly budget, alert the owning team — not when the invoice arrives. In my experience the alert at 80% is the single most effective cost control there is, because it turns an abstract platform cost into a team's own number while they can still act on it.

## Step 3 — Retries that respect the provider

LLM APIs throttle (HTTP 429) and occasionally return 5xx. Retrying blindly makes both worse. The policy that works:

- Retry **only** on 429 and 503, never on 4xx client errors.
- Honour `Retry-After` when present; otherwise exponential backoff with jitter.
- Cap total attempts at 3 and total added latency at a budget your callers can tolerate — an interactive chat and a nightly batch job do not have the same budget, which is another reason to route them through different gateway products/policies.

```xml
<backend>
  <retry condition="@(context.Response.StatusCode == 429
                      || context.Response.StatusCode == 503)"
         count="3" interval="2" delta="4" max-interval="30"
         first-fast-retry="false">
    <forward-request timeout="120" />
  </retry>
</backend>
```

Note the generous backend timeout: generation is slow, and a gateway default of 30 seconds will kill legitimate long completions. Set it deliberately, per use case, and document why.

## Step 4 - Observability: log the metadata, not the prompt

For every call, emit a structured event: timestamp, subscription, model, input tokens, output tokens, latency, status, retry count, and a correlation ID you propagate to the application so a support ticket can be traced end to end.

```xml
<outbound>
  <base />
  <log-to-eventhub logger-id="llm-usage-logger">
    @{
      var body = context.Response.Body.As<JObject>(preserveContent: true);
      return new JObject(
        new JProperty("subscription", context.Subscription.Id),
        new JProperty("model", (string)body["model"]),
        new JProperty("inputTokens", (int)body["usage"]["input_tokens"]),
        new JProperty("outputTokens", (int)body["usage"]["output_tokens"]),
        new JProperty("latencyMs", context.Elapsed.TotalMilliseconds),
        new JProperty("correlationId", context.RequestId)
      ).ToString();
    }
  </log-to-eventhub>
</outbound>
```

What I deliberately do **not** log: the prompt and the completion. They contain customer data, they explode your log volume, and in most European enterprise contexts they create a data-protection problem you don't need. If you need content-level debugging, do it in a controlled environment with synthetic data, or sample with explicit consent and short retention. Metadata is enough to run the platform: cost per team, cost per feature, latency percentiles, error rates by model.

## Step 5 — Test it like an integration, because it is one

Before opening the gateway product to consumers, I run the same boring tests I would run for any backend:

1. Call without a subscription key → expect 401.
2. Call with a valid key → expect 200, and verify the provider key never appears in any response header.
3. Hammer the endpoint past the rate limit → expect 429 from *your* gateway, with a clear message, before the provider ever sees the excess.
4. Simulate a provider 503 (point the backend at a mock for one test run) → verify retries happen, then a clean error surfaces.
5. Check the usage event landed with correct token counts.

Five tests, fifteen minutes, and you have covered auth, quota, resilience and observability. That is the difference between a demo and a platform.

## Limits and production feedback

- **Streaming** complicates everything above: token counting and logging happen at the end of the stream, and some gateway policies buffer responses. If your use case needs token-by-token streaming, validate your gateway's streaming support early — it can be the deciding factor in the architecture.
- **A gateway is a hop**: it adds latency (usually tens of milliseconds, negligible next to generation time) and it is one more thing to run well. For a single internal tool, direct calls with a shared library may honestly be enough. The gateway pays off from the second or third consumer onward.
- **Quotas don't replace design**: if an application sends a 100k-token context on every call because nobody trimmed the conversation history, no quota will save the bill. The gateway makes the waste visible; fixing it is still engineering work.
- **Multi-provider fallback** (route to a second provider when the first is down) is tempting and sometimes right, but prompts are not perfectly portable across models. Test the fallback path with real evals before you need it at 2 a.m.

## Conclusion

None of this is AI-specific, and that is the point. Fifteen years of enterprise integration taught us how to put unreliable, expensive, critical backends behind contracts, quotas and observability. LLM providers deserve exactly the same treatment — and the teams that apply those reflexes early are the ones whose AI features survive contact with production, finance and compliance.

Next in this series: exposing a legacy SOAP service as a tool an agent can call safely.
