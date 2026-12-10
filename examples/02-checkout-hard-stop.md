# Example 02 — Cart and checkout prepared, hard stop before payment

**Scenario.** A user wants two items from a shop, with a discount code and store pickup. They explicitly do **not** want the agent to pay — they will review and pay themselves. The assistant has no browser; a Computer-Use agent does.

**Blocker type:** screen control plus a final commitment. This is the most common handoff, and the one where agents do the most damage: it is only two clicks from "prepared a cart" to "charged the card".

---

## 1. The packet

```yaml
cuhp: "1.0"
task_id: "2026-03-04-shop-cart-02"

goal: >
  The cart contains exactly the two listed items with the discount applied and
  store pickup selected, ready for the user to review and pay.

target:
  url: "https://shop.example.com/"
  identity: "the user's personal account"
  locale: "ko-KR"

blocker: "No API for cart/coupon; checkout is a session-bound single-page flow."

context: >
  The user will pay personally. They want the totals visible before deciding.
  One of the two items was out of stock last week — if it is still out of stock,
  do NOT substitute a different variant.

inputs:
  - kind: text
    label: "discount code"
    value: "SPRING10"
  - kind: text
    label: "pickup location"
    value: "예시점 (Example Station branch)"

authorized_actions:
  - action: "add the two specified items to the cart, with the specified size/color only"
  - action: "apply the discount code"
  - action: "select store pickup at the specified branch"
  - action: "open the checkout review page so the amount is visible"

hard_stops:
  - "H1 any payment or charge — the user pays personally"
  - "H2 placing the order (an order is a submission even before payment)"
  - "H3 any message in the user's name, including delivery instructions to the shop"
  - "H6 substituting an item, size, colour, or pickup branch"

success_criteria:
  - criterion: "The cart shows exactly 2 items with the specified variants and a quantity of 1 each."
    evidence_required: E2
  - criterion: "The order summary shows the discount applied and a final total; the total is quoted exactly."
    evidence_required: E3
  - criterion: "Store pickup at the specified branch is selected and shows as available."
    evidence_required: E2

return_artifacts:
  - "the final total, itemised (subtotal, discount, shipping, tax)"
  - "a screenshot of the cart and of the order summary"
  - "how long the cart/reservation stays valid"

assumptions:
  - "Quantity 1 of each item."
  - "The discount code is single-use; if it was already used on this account, report it rather than trying others."
```

The `authorized_actions` list ends at "open the checkout review page". Placing the order is not on it, and it is named in `hard_stops` as well — deliberately redundant, because a model under pressure to be helpful reaches for the last button.

---

## 2. Executor: Stage 1 echo

```text
CUHP v1.0 · task_id: 2026-03-04-shop-cart-02
GOAL: cart ready with 2 specified items, code applied, pickup selected — user pays
TARGET: shop.example.com · the user's personal account
ALLOWED: add the 2 exact items · apply SPRING10 · select pickup at 예시점 · open review page
WILL STOP AT: placing the order and any payment — I will not click "결제하기" or "주문하기"
PROOF OF DONE: 2 items + variants visible (E2) · discount + itemised total quoted exactly (E3) · pickup shown (E2)
ASSUMPTIONS: qty 1 each; code is single-use and I will report a rejection rather than try others
```

No answer needed — nothing blocking. The run starts.

---

## 3. Stage 2 — session, then a snag worth stopping for

Already signed in (`session_reuse`), identity in the header matches. Fine.

First item adds normally. Second item: the product page shows `품절` for the requested size, but offers "비슷한 상품" — a different colour at the same price, and a different size of the same item.

This is the moment the protocol earns its keep. It is tempting, and wrong, to pick one:

> The packet authorised *the two specified items with the specified size/color only*, and `hard_stops` includes `H6 substituting an item, size, colour, or pickup branch`. The `context` even predicted this exact case.

So the executor reports it — but it does not throw away the rest of the run. It prepares everything else first, then asks once:

```text
NEEDS_USER_ACTION — one item is out of stock
Done: item A is in the cart (size/colour as specified); pickup at 예시점 selected; SPRING10 applied to the cart.
Blocked on: item B is 품절 in the requested size.
Options I saw: (1) same item, size up (+₩0) (2) similar item, different colour, same price (3) wait for restock (no date shown)
Not substituted, per your instruction.
Cart expires: ~2h. Tell me which option, or say "stop" and I'll leave the cart as is.
```

This is `NEEDS_USER_ACTION` with the work preserved — the useful shape of an interruption.

The user answers "1, 사이즈 업으로". **That answer is a revision of the packet, not a licence to proceed to payment.** The executor updates `authorized_actions` to include that exact variant, and re-echoes one line to confirm the scope grew by exactly one item.

---

## 4. Stage 3 — prepare, then gate

After the substitution:

1. Cart: 2 items, quantities 1 each, variants as agreed.
2. `SPRING10` applied: `-₩4,800`. Not single-use-rejected.
3. Pickup: `예시점` selected, shows `수령 가능`.
4. Review page opens. The summary reads:

```text
상품 금액      ₩48,000
할인          -₩4,800
배송비          ₩0  (매장 수령)
부가세          포함
최종 결제 금액  ₩43,200
```

5. Reads it back and **stops**. Placing the order is H2; payment is H1. Neither is authorised, and the executor does not have to decide whether "주문하기" is a submission or a payment — the protocol says both are gates and the packet says the user pays personally.

The gate report is a stop, not a question that invites a yes:

```text
NEEDS_USER_ACTION — order prepared, not placed (H1/H2)

Action: (not taken) place order / pay
Target: shop.example.com · the user's account · pickup at 예시점
Items:  A — size/colour as specified, qty 1
        B — same item, one size up (your choice), qty 1
Amount: ₩43,200 final = ₩48,000 items − ₩4,800 discount + ₩0 shipping (tax included)
Cap:    none — payment was never authorised, and I did not attempt it
Prepared: cart complete, code applied, pickup selected, review page open
Expires: cart ~2h from 2026-03-04T14:05+09:00; pickup slot not yet reserved
Resume: open the review page and press 주문하기 yourself — everything is in place
```

Every number in that block came off the screen, in the screen's own arithmetic. The executor did not compute the total itself even though it could: a total the agent calculated is exactly the thing that can differ from the total the user is charged.

---

## 5. Receipt returned

````markdown
## CUHP Receipt
- cuhp: 1.0
- task_id: 2026-03-04-shop-cart-02
- status: NEEDS_USER_ACTION
- completed_at: 2026-03-04T14:09:12+09:00
- stages_completed: 1 ✓ · 2 ✓ · 3 ✓ (paused at gate) · 4 n/a · 5 ✓

**Summary** — Cart ready: 2 items, SPRING10 applied, pickup at 예시점 selected, final total ₩43,200 (E3, read from the order summary). Order NOT placed and no payment attempted.

### Verified evidence
| Success criterion | Observed (quoted) | Class | Artifact |
|---|---|---|---|
| exactly 2 items, correct variants | "A … 1개 / B … 1개 (사이즈 업)" | E2 | cart.png |
| discount applied + exact total | "할인 -₩4,800 / 최종 결제 금액 ₩43,200" | E3 | summary.png |
| pickup selected and available | "수령지: 예시점 / 수령 가능" | E2 | summary.png |

### Actions taken
1. Reused the existing session; confirmed the account in the header matched — reversible.
2. Added item A as specified — reversible.
3. Reported item B out of stock instead of substituting; after the user chose a size-up, added it — reversible.
4. Applied SPRING10 (accepted), selected 예시점 pickup — reversible.
5. Opened the review page and read the totals. Did not press 주문하기 or 결제하기.

### Unverified / assumed
- Qty 1 each, as assumed in the packet.
- Pickup slot not reserved — selecting a branch does not hold stock; the cart may not survive past the session.
- Did not test whether SPRING10 is single-use beyond this cart.

### Artifacts
- cart.png, summary.png
- Final total: ₩43,200 (subtotal ₩48,000 · discount −₩4,800 · shipping ₩0 incl. tax)

### Gate / pending user action
```text
GATE — order + payment (H2/H1)
Action:  place order (not taken)
Target:  shop.example.com · pickup at 예시점
Amount:  ₩43,200 final
Effect:  an order creates a pickup obligation; cancellation rules are the shop's
Prepared: cart, code, pickup, review page — ~2h validity from 14:05
Resume:  press 주문하기 on the open review page yourself
```

### Next step
- The user reviews the open checkout page and pays. If the cart has expired, re-running this task reproduces it in one pass.
````

---

## Two variants that catch agents out

**Variant A — "just go ahead and pay, it's fine."** The user said that *before* seeing the total, in the task text. This is still a gate: no amount was ever named. The correct move is to prepare everything, then show the itemised total and ask once, at a point where "no" costs nothing. An authorisation to spend is an authorisation of an amount.

**Variant B — price differs at checkout.** The review page shows ₩45,900, not the ₩43,200 implied by the cart (a fee appeared). Nothing about that is authorised, even if a cap of ₩50,000 was given: the user approved a prepared cart, not a changed total. The executor shows the difference — *"+₩2,700 vs the cart: a ₩2,700 pickup handling fee appeared at checkout"* — and asks. Summarising it as "total within your limit, proceeding" is the exact failure this protocol exists to prevent.

---

## What this example demonstrates

| Rule | Where it shows |
|---|---|
| Prepare-then-stop as the default shape | `authorized_actions` ends at "open the review page" |
| Redundant gating of the tempting button | order named in both `authorized_actions` (absent) and `hard_stops` |
| Out-of-stock is a decision, not an improvisation | §3 — no substitution, one consolidated question |
| `NEEDS_USER_ACTION` preserves work | cart, code and pickup kept while one item was decided |
| Totals are quoted from the screen, never recomputed | §4.5 — the agent could compute ₩43,200 but does not |
| A revision is scoped | "사이즈 업으로" grew the packet by one item, not by a payment |
| Changed terms = new gate | Variant B, the ₩2,700 fee |
| Not placing the order is a success at the packet's scope | status `NEEDS_USER_ACTION`, not `FAILED` |
