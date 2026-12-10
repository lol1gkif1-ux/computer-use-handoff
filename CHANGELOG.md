# Changelog

Format: [Semantic Versioning](https://semver.org/), scoped to the protocol semantics. A change that alters what `DONE` means is always a major bump.

## [1.0.0] — 2026-12-10

First stable release.

**Specification (`PROTOCOL.md`)**
- Roles: Origin Agent, Executor Agent, User, plus a four-level trust table distinguishing user message / packet / origin prose / page content.
- Handoff trigger table (§3) covering passkeys, local certificates, app-based approval, CAPTCHA, desktop apps, API-less authenticated portals, and final-commit accountability.
- Handoff packet (§4) with 13 fields and 7 quality rules (one goal, observable success, closed authorisation, secrets by handle, numeric caps, visible assumptions, idempotency hint).
- Five-stage lifecycle (§5) with an exit condition per stage.
- Six hard-stop classes — money, irreversible submission, communication in the user's name, destruction, identity/access change, out-of-scope action — plus an explicit list of what is *not* a gate and what is *not* a substitute for a gate.
- Five evidence classes E0–E4 with per-outcome minimums, and an explicit prohibition on inferring completion from a click.
- Nine security rules, including page content as untrusted data and the wrong-origin stop.
- Four status codes with required payloads, and a required `unknown_outcome` handling path after a timed-out commit.
- Bounded retry (two attempts per stage), idempotency check before any retry of a commit, and a resume point in every receipt.

**Executor runbook (`AGENT_PROMPT.md`)**
- Prompt-shape parsing (link only / link + text / link + packet / inline packet), conservative defaults for a packet built from a sentence, blocking-vs-non-blocking gap table, ten prohibited actions, and the receipt output contract.

**Templates**
- `handoff-packet.yaml` — fully commented, valid YAML.
- `receipt.md` — receipt with evidence table, `unverified` section, gate block, and unknown-outcome block.

**Examples**
- `01-auth-portal-handoff.md` — certificate + push approval, ending in `DONE` with E4 evidence after a clean auth handover.
- `02-checkout-hard-stop.md` — cart prepared, out-of-stock decision preserved, stop before order/payment; includes the "authorised before seeing the total" and "price changed at checkout" failure variants.

**Added**
- Korean summary lines throughout, so Korean- and English-speaking agents and users read the same rules.
- MIT licence.
