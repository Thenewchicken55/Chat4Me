# Chat4Me — Audit & Improvement Plan (2026-12-07)

## Scope
Local read-only audit of `Thenewchicken55/Chat4Me` (Python 3.13, Discord desktop automation via OCR + LLM). No code changes made.

## High-risk issues
- [ ] **Automation safety:** replies can be typed/clicked into the wrong focused window. Add active-window/title verification before click/type; abort on mismatch.
- [ ] **Prompt injection:** OCR text is untrusted but fed directly into prompts; add untrusted-data framing + strict output schema/validator.
- [ ] **Channel switching risk:** substring OCR matching can pick wrong channel; require stronger match + post-switch verification.

## Medium issues
- [ ] Message detection is fragile (set-based line diff, startup baseline ignores visible messages, no author/timestamp structure).
- [ ] LLM client lacks retries/backoff/response-schema validation; fixed long timeout.
- [ ] Config precedence unclear (`CHAT4ME_` env vs YAML) and some config fields appear unused.
- [ ] Sensitive content may be logged/screenshotted by default; add redaction/retention controls.
- [ ] Async loop runs blocking OCR/GUI calls; shutdown/signal handling could be tightened.

## Testing gaps
- [ ] Tests for `parse_action()` / `[switch:#channel]` parsing and malformed outputs.
- [ ] `_decide_reply()` / prompt composition / prompt-injection defenses.
- [ ] OpenAI/Anthropic response parsing + malformed API responses.
- [ ] Main loop/signal/hotkey/dry-run integration tests.
- [ ] Config env-vs-YAML precedence tests.

## CI/CD / packaging
- [ ] Add `ruff format --check` / type checking as appropriate.
- [ ] Add Linux/macOS CI matrix for non-Windows paths.
- [ ] Gate release workflow on tests/lint; add artifact checksum/signing/provenance.
- [ ] Pin/sync versions (tag vs `pyproject`) and verify PyInstaller bundle assumptions.

## Similar repos / patterns to study
- Desktop automation agents using Playwright/Accessibility APIs instead of blind OCR+click when possible.
- OCR/RPA frameworks with focus-guard + allowlisted actions (safety-first bot designs).
- LLM tool/agent projects with prompt-injection defenses and structured JSON outputs.

## Suggested agent skills/tooling
- Add repo `AGENTS.md` with safety rules (never send without focus check, dry-run default for new configs).
- Add “doctor” command/skill: verify Tesseract, target window match, LLM backend health, permissions.
- Add test fixtures for OCR snapshots and red-team prompt-injection cases.

## Implementation plan
1. Add focus/window guard + safe-mode default + action rate limits.
2. Harden prompt/output schema and disable unsafe channel switching by default.
3. Fix config precedence and document it; add redaction controls.
4. Add parser/LLM/main-loop tests; then CI/release gating.
