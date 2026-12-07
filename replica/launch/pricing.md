# Pricing and zero-cost operating strategy

Checked: 2026-12-07
Official pricing page: https://jcode.sh/pricing

## Separate the product from inference

- JCode's software is $0, MIT/open source and has no feature gates, according to the official pricing page.
- The separately sold hosted-inference service is a compute product. Its published $10/month entry plan includes a usage credit, with additional inference billed when the credit is consumed.
- The cost of model inference cannot be eliminated by changing JCode's code. It can only be avoided by choosing a legitimately free provider allowance or a local/self-hosted model, or reduced by efficient routing and context/usage controls.

## Zero-inference-bill paths already supported

| Path | Inference billing | Constraints |
|---|---|---|
| Ollama local endpoint | No hosted API token bill | User owns hardware, download, RAM/VRAM, power and model quality |
| LM Studio local endpoint | No hosted API token bill | User owns hardware and model storage; API server must be running |
| User-owned compatible endpoint | Depends on endpoint | Could be free, self-hosted or paid; JCode must not infer price from endpoint name |
| Provider free allowance | $0 only within current eligibility/quota | Account-, model-, region- and date-specific; may change without JCode update |
| Paid hosted inference | Paid | Optional, not equivalent to JCode software licence |

## Implementation requirements

- Keep local routes visible in the provider/model setup UX.
- Provide a clear "local / no provider usage charge" classification only after checking endpoint type.
- Show context, tool-calling and multimodal capability limitations for a selected local model.
- Do not say zero-cost if a remote provider or cloud host is involved.
- Use existing model-pricing metadata; keep unknown prices unknown.
- Offer per-run/per-worker budgets and a warning before paid fallback, not after a large bill.
- Prefer caching, compaction and lower-cost route selection when quality requirements allow.
- Preserve explicit provider approval and existing routing safety; no background paid fallback or overage.

## Decision

Do not remove or tamper with the hosted-inference payment system. Improve zero-inference-cost alternatives and make optional costs clear.
