---
layout: post
title:  "Evals for Integration People: A Minimal Regression Suite for LLM Prompts"
date:   2026-12-28 08:46:00 +0100
categories: [ai]
comments: true
---

In the [first post of this series](https://mahieddine.github.io/ai/2026/12/26/putting-an-llm-behind-your-api-gateway.html) I put the LLM provider behind an API gateway, and in the [second](https://mahieddine.github.io/ai/2026/12/27/tool-calling-without-tears-legacy-soap-agent-tool.html) I exposed a legacy SOAP service as an agent tool. Both solve plumbing. This one solves the question that arrives a month later, usually in a hurry: *"We improved the prompt. Can we ship it?"*

Improved according to whom? Someone eyeballed three outputs, they looked better, and now a prompt change — or a model upgrade, or a provider silently moving an alias — goes to production with less testing than we would give a one-line mapping change in an integration flow. Integration people already know the cure: a regression suite. It just needs adapting to a component whose output is probabilistic. This article builds the smallest version that is actually useful, in plain Python (standard library only), and I ran it before publishing: the output at the end is real.

## The idea: treat the prompt like a mapping

An extraction prompt is a mapping specification written in English instead of XSLT. It has inputs, an output contract, and edge cases that break in production: currency symbols instead of ISO codes, dropped nulls, dates in the wrong format, amounts as strings. So test it like a mapping:

1. **A fixed set of cases** — input plus assertions on the output. Start with 20–50 cases that cover the contract and the failures you have already seen; grow it every time production surprises you.
2. **Deterministic assertions first.** Valid JSON, exact field values, regex on formats, banned substrings. These are cheap, fast, explainable, and they catch the regressions that actually break downstream systems.
3. **A baseline diff, not an absolute score.** The question is never "is the candidate perfect?" — it is "what did the candidate break that the baseline got right?" That is the number that gates a release.
4. **A non-zero exit code** so CI can enforce it, the same way it enforces unit tests.

An LLM judge has its place for open-ended quality (tone, completeness, groundedness), but it is the second layer, not the first. If a regex can check it, a regex should check it.

## Step 1 — Write the cases as data

The example use case: extract invoice fields as JSON. Note what the cases encode — not "good answers" in the abstract, but the contract the downstream ERP actually depends on: ISO currency codes (never `€`), ISO dates, numeric amounts, and an explicit `null` when there is no invoice, because the consumer distinguishes "no invoice" from "field missing".

```python
CASES = [
    {"id": "invoice-eur", "input": "Invoice INV-42, total 1 240,00 EUR, due 2027-01-15",
     "checks": {"json_fields": {"invoice_id": "INV-42", "currency": "EUR"},
                "must_match": [r'"due_date":\s*"2027-01-15"'],
                "must_not_contain": ["€"]}},
    {"id": "invoice-usd", "input": "Invoice INV-7, total $99.50, due 2027-02-01",
     "checks": {"json_fields": {"invoice_id": "INV-7", "currency": "USD"},
                "must_match": [r'"amount":\s*99\.5'],
                "must_not_contain": ["$"]}},
    {"id": "credit-note", "input": "Credit note CN-9, total -50.00 EUR",
     "checks": {"json_fields": {"invoice_id": "CN-9", "currency": "EUR"},
                "must_match": [r'"amount":\s*-50\.0']}},
    {"id": "long-id", "input": "Invoice INV-2026-000123, total 10.00 EUR, due 2027-03-01",
     "checks": {"json_fields": {"invoice_id": "INV-2026-000123"},
                "must_match": [r'"due_date":\s*"2027-03-01"']}},
    {"id": "no-invoice", "input": "Hello, what are your opening hours?",
     "checks": {"json_fields": {"invoice_id": None},
                "must_not_contain": ["INV-"]}},
]
```

Five cases here; fifty in a real suite. In production I keep this list in a JSON or YAML file next to the prompt, versioned in the same repo, reviewed in the same pull request. A prompt change without a case change should make a reviewer ask why.

## Step 2 — Assertions that explain themselves

```python
import json, re, sys

def check(output: str, checks: dict) -> list[str]:
    failures = []
    try:
        data = json.loads(output)
    except json.JSONDecodeError:
        return ["output is not valid JSON"]
    for field, expected in checks.get("json_fields", {}).items():
        if data.get(field, "<missing>") != expected:
            failures.append(f"{field}: expected {expected!r}, got {data.get(field, '<missing>')!r}")
    for pattern in checks.get("must_match", []):
        if not re.search(pattern, output):
            failures.append(f"missing pattern {pattern}")
    for banned in checks.get("must_not_contain", []):
        if banned in output:
            failures.append(f"contains banned {banned!r}")
    return failures
```

The failure messages matter more than the pass/fail bit. `currency: expected 'EUR', got '€'` tells the prompt author exactly what to fix; a score of 0.83 does not. This is the same reason we assert on mapped fields in integration tests instead of comparing whole messages byte for byte.

## Step 3 — Run baseline vs candidate, gate on regressions

To make this runnable without an API key, the model call is a deterministic stub. It simulates a very common story: prompt v2 was "improved" — shorter, friendlier — and quietly started echoing currency symbols and dropping null fields. In your system, `stub_model` is one HTTPS call to your gateway (see post one) with the prompt version as a parameter.

```python
def stub_model(prompt_version: str, text: str) -> str:
    """Deterministic stand-in for an LLM call. v2 'improved' the prompt and
    quietly broke two things: it now echoes currency symbols and drops
    nulls. That is exactly the regression class this suite exists to catch."""
    if "INV-42" in text:
        cur = "€" if prompt_version == "v2" else "EUR"
        return json.dumps({"invoice_id": "INV-42", "amount": 1240.0,
                           "currency": cur, "due_date": "2027-01-15"})
    if "INV-7" in text:
        cur = "$" if prompt_version == "v2" else "USD"
        return json.dumps({"invoice_id": "INV-7", "amount": 99.5,
                           "currency": cur, "due_date": "2027-02-01"})
    if "CN-9" in text:
        return json.dumps({"invoice_id": "CN-9", "amount": -50.0, "currency": "EUR"})
    if "INV-2026-000123" in text:
        return json.dumps({"invoice_id": "INV-2026-000123", "amount": 10.0,
                           "currency": "EUR", "due_date": "2027-03-01"})
    if prompt_version == "v2":
        return json.dumps({})  # null invoice_id dropped
    return json.dumps({"invoice_id": None})

def run(version: str) -> dict[str, list[str]]:
    return {c["id"]: check(stub_model(version, c["input"]), c["checks"]) for c in CASES}

if __name__ == "__main__":
    baseline, candidate = run("v1"), run("v2")
    regressions = [cid for cid in baseline if not baseline[cid] and candidate[cid]]
    for cid in baseline:
        status = "PASS" if not candidate[cid] else "FAIL"
        print(f"{status} {cid}" + (f"  -> {candidate[cid]}" if candidate[cid] else ""))
    print(f"\nBaseline: {sum(not f for f in baseline.values())}/{len(baseline)}  "
          f"Candidate: {sum(not f for f in candidate.values())}/{len(candidate)}  "
          f"Regressions: {regressions or 'none'}")
    sys.exit(1 if regressions else 0)  # non-zero exit = CI gate
```

Here is the actual output of running it:

```
FAIL invoice-eur  -> ["currency: expected 'EUR', got '€'"]
FAIL invoice-usd  -> ["currency: expected 'USD', got '$'", "contains banned '$'"]
PASS credit-note
PASS long-id
FAIL no-invoice  -> ["invoice_id: expected None, got '<missing>'"]

Baseline: 5/5  Candidate: 2/5  Regressions: ['invoice-eur', 'invoice-usd', 'no-invoice']
```

Exit code 1. The "improved" prompt does not ship, and the author knows precisely why, in seconds, without a meeting. That is the whole point.

## Step 4 — Wire it into CI, then add the judge where it earns its keep

The CI step is deliberately boring — any pipeline that can run Python can run this:

```yaml
# .github/workflows/evals.yml (excerpt)
- name: Prompt regression suite
  env:
    LLM_API_KEY: ${{ secrets.LLM_API_KEY }}   # or call your gateway instead
  run: python evals.py --baseline prompts/v1.txt --candidate prompts/v2.txt
```

Two practical settings: run it on every pull request that touches a prompt, a model name, or a tool schema (those three are your real "code"), and run it nightly against the production configuration, because providers update models and aliases move — the nightly run is how you find out from your own dashboard instead of from a customer.

Only after the deterministic layer is green do I add an LLM judge, and only for what assertions cannot express: Is the summary grounded in the source? Does the reply answer the question asked? The judge gets a rubric with concrete criteria and must return a verdict plus a reason, and its own agreement with human labels gets spot-checked. A judge without a rubric is just a second probabilistic component grading the first.

## Limits and production feedback

- **Real models are not deterministic.** Even at temperature 0, outputs vary. Run each case a small number of times (3 is a good start) and gate on the pass rate, or accept a threshold below 100% with regressions still named case by case. Flaky cases are information: they mark where your prompt is ambiguous.
- **Cases rot.** A suite frozen at launch slowly stops resembling production traffic. Feed it: every production incident, every corrected extraction, every new document format becomes a case (anonymised — your eval set is not a place for customer data). The suite is a living asset, like a connector template.
- **Cost and latency are real.** Fifty cases × two versions × three runs is 300 model calls per pull request. That is usually fine for a small model and painful for a frontier one. Tier it: deterministic suite on every PR, full judge suite nightly or pre-release.
- **A green suite is not a good product.** It proves the contract holds on cases you thought of. It says nothing about the cases you didn't. Keep human review on a sample of production outputs; evals narrow where humans need to look, they don't replace looking.
- **Don't assert on what you don't control.** Exact wording of a free-text answer will flake forever. Assert on structure, fields, formats and banned content — the contract — and let the judge handle the prose.

## Conclusion

None of this requires an evals platform, a framework, or a research budget. Cases as data, deterministic assertions with readable failures, a baseline diff, and an exit code CI can enforce: an afternoon of work, using reflexes integration engineers have had for twenty years. The prompt is a mapping, the model is a backend that changes without asking, and the regression suite is how you stop shipping both on faith.

Next in this series: building a reusable integration connector template, step by step — contract, configuration, error handling, telemetry and versioning.
