# AI And Model Gateway

Tepegoz uses a provider-agnostic model gateway. The user brings their own provider key, and model
calls go directly from the user's machine to the chosen provider.

## Provider Model

The gateway routes by capability tier:

- planning,
- execution,
- classification/summarization.

Provider adapters are registered behind a common gateway so the runtime does not branch through
provider-specific code everywhere.

## Current Provider Families

The codebase includes support or seams for:

- Anthropic,
- OpenAI,
- Gemini,
- Kimi,
- Amazon Nova,
- DeepSeek,
- xAI,
- Groq,
- local/on-device models.

Exact model IDs should be treated as code/configuration, not a wiki promise.

## BYO-Key Posture

Cloud provider keys are stored in the OS keychain and remain in the main process. There is no managed
Tepegoz backend in the current phase.

## Token Ledger

The model gateway records token usage by provider, model, and capability. Runs require max-token and
timeout limits, and quota warnings can be shown in the UI.

## Human Oversight

Model output is not trusted as permission. Tool calls are classified before execution, and risky
actions are gated through HITL approval.

## Known Limits

- Agent competence is measurement-owed.
- Some local model execution paths are future-facing.
- Provider model catalogs may change and should be checked against the code before release docs are
  updated.

## Sources

- `docs/ai-transparency.md`
- `packages/model-gateway`
- `packages/local-inference`
- `packages/security-policy`
- `packages/capability-plane`
