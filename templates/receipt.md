# CUHP v1.0 — Receipt

Copy this as the final answer. One receipt, one status code, evidence per criterion. Delete the guidance comments when you send it.

---

## CUHP Receipt

| Field | Value |
|---|---|
| `cuhp` | 1.0 |
| `task_id` | <!-- from the packet --> |
| `status` | <!-- DONE \| NEEDS_USER_ACTION \| BLOCKED \| FAILED — exactly one --> |
| `completed_at` | <!-- ISO 8601 with offset --> |
| `stages_completed` | <!-- 1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · 5 ✓ --> |

**Summary** — <!-- one sentence: outcome + proof. e.g. "Annual statement 2025 downloaded (E4, PDF, ref AB-2291); nothing else was changed." -->

---

### Verified evidence

<!-- One row per success_criterion. `observed` must be what the screen or file
     actually showed — quote it, don't paraphrase it. If a criterion has no
     evidence, it does not belong in this table; it belongs in Unverified. -->

| Success criterion | Observed (quoted) | Class | Artifact |
|---|---|---|---|
| <!-- criterion text from packet --> | <!-- "주문이 완료되었습니다 / Order #A1234" --> | E2 / E3 / E4 | <!-- path or id --> |
| | | | |

**Why this class is enough:** <!-- e.g. "money was spent, so E2 + E3 required and both present" -->

---

### Actions taken

<!-- verb + object + where. Mark reversible or not. No secrets, no account numbers. -->

1. <!-- Signed in via the user's certificate (user-approved on their device) — reversible -->
2. <!-- Opened Statements > 2025 — reversible -->
3. <!-- Downloaded annual-statement-2025.pdf — reversible -->
4. <!-- No payment, submission, message, deletion, or credential change was made — n/a -->

---

### Unverified / assumed

<!-- Everything you assumed, could not observe, or deliberately did not test.
     "None" is a claim — make it only when it is true. This section is what
     makes the rest of the receipt credible. -->

- <!-- Assumed the active plan was the renewal target; the page showed one plan, so this was not ambiguous after load. -->
- <!-- Did not verify whether the downloaded PDF is the tax-office version; the portal listed only one 2025 annual statement. -->

---

### Artifacts

<!-- Paths, ids, amounts. Files must have been opened once to confirm they are
     not an error page saved with the right extension. -->

- `artifacts/annual-statement-2025.pdf` (1.2 MB, opened, 4 pages)
- Transaction id: `AB-2291`, amount: `120,000 KRW`, at `2026-01-01T10:14+09:00`
- `artifacts/account-status.png` (account number masked)

---

### Next step

<!-- One action, one owner, one place to resume. For NEEDS_USER_ACTION this is
     the instruction. For DONE, say "none" or the genuine follow-up. -->

- <!-- none — task complete -->

---

<!-- ===================== only when status = NEEDS_USER_ACTION ===================== -->

### Gate / pending user action

```text
GATE — payment (H1)                     <!-- or: AUTH — user device (Stage 2) -->
Action:  place order (this charges the card on file)
Target:  example-shop.org · account: the user's personal account · 2 items
Amount:  ₩48,000 total = ₩42,000 items + ₩4,000 shipping + ₩2,000 tax
Cap:     ₩50,000 — within authorisation
Effect:  charge is immediate; cancellable before shipment, not auto-refunded
Prepared: cart complete, coupon applied, address selected
Expires:  cart ~2h from 2026-01-01T10:20+09:00
Resume:  reply "pay" — then Stage 3 completes and Stage 4 verifies the order id
```

Everything before the gate is done and reversible. Nothing was charged, submitted, sent, deleted, or changed.

<!-- ===================== only when outcome is unknown ===================== -->

<!-- Include this block whenever a commit-class action may or may not have landed
     (timeout after clicking pay/submit). Never retry before the idempotency
     check in PROTOCOL.md §10.2. -->

### Unknown outcome

- `unknown_outcome`: true
- Window: <!-- clicked "결제하기" at 10:22:04+09:00; connection dropped at 10:22:31 -->
- What was checked: <!-- order list showed no new order at 10:24; sent folder unchanged -->
- Risk if retried blindly: <!-- duplicate charge of ₩48,000 -->
- Recommended: <!-- user checks the card app's pending list, or the order list refreshes within 10 min -->
