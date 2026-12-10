# Example 01 — Authenticated portal that needs the user's own device

**Scenario.** A cloud assistant has been asked to fetch a 2025 annual statement from a benefits portal. The portal has no API, requires a client certificate stored on the user's laptop, and sends an approval push to the user's phone. The assistant can see the portal exists; it cannot get in. It hands off to a Computer-Use agent that has a browser on the user's machine.

**Blocker type:** `user_device` (client certificate + push approval) — the capability gap, not the task, is why this is a handoff.

---

## 1. The packet the origin agent prepares

```yaml
cuhp: "1.0"
task_id: "2026-03-04-benefits-statement"

goal: >
  The 2025 annual benefits statement is downloaded as a PDF and saved locally.

target:
  url: "https://portal.example-benefits.org/"
  identity: "the user's personal account"
  locale: "ko-KR"

blocker: "Portal requires a client certificate installed on the user's machine and a push approval on their phone."

context: >
  The user is signed out. Their certificate is already installed and was used
  successfully in January. The statement page lists one document per year.

inputs:
  - kind: secret_ref
    label: "certificate password, if the browser prompts"
    ref: "secret://profile/cert-pass"

authorized_actions:
  - action: "sign in using the certificate on the user's device"
  - action: "navigate Members > Documents > 2025 and download the statement"

hard_stops:
  - "H1 spending money"
  - "H2 irreversible submission"
  - "H3 communication in the user's name"
  - "H5 changing contact details or MFA"

success_criteria:
  - criterion: "A PDF file for the 2025 annual statement is present on disk and opens as a valid PDF."
    evidence_required: E4
  - criterion: "The document list shows the 2025 statement with status '발급완료'."
    evidence_required: E2

return_artifacts:
  - "the downloaded PDF"

assumptions:
  - "2025 means the calendar year 2025, not the plan year 2025-03 to 2026-02."
```

Two things worth noticing. The `assumptions` line is doing real work: "2025" is genuinely ambiguous on a benefits portal, and the cheapest place to fix it is the echo, not after the download. And the money-related hard stops are listed even though no money is involved — the executor adds them anyway, and the packet should not depend on that.

---

## 2. Executor: Stage 1 echo

```text
CUHP v1.0 · task_id: 2026-03-04-benefits-statement
GOAL: 2025 annual benefits statement downloaded as a PDF
TARGET: portal.example-benefits.org · the user's personal account
ALLOWED: sign in with the device certificate · read pages · download the 2025 statement
WILL STOP AT: anything that costs money, submits, or changes contact details (not expected here)
PROOF OF DONE: PDF opens and is valid (E4) + 2025 row reads "발급완료" (E2)
ASSUMPTIONS: "2025" = calendar year 2025 (not plan year). Correct me if wrong.
```

The user answers "calendar year 2025, go ahead" — and the origin agent passes that on as a one-word revision. The echo cost fifteen seconds; the alternative was downloading the wrong document and not knowing it.

---

## 3. Executor: Stage 2, the auth gate

1. Navigates to `https://portal.example-benefits.org/`. Certificate subject matches, domain matches `target` — proceed. (Had it loaded `portal.example-benefits.co` — a plausible lookalike — the run stops here as `BLOCKED`, §8.8.)
2. Reaches the sign-in page. It requires a certificate selection, then the certificate password, then a push approval.
3. Classifies the wall: `user_device`. The certificate password is a **secret the executor must not hold**, and the push is on the user's phone. It has nothing to try — there is nothing to bypass, and no reason to try.

It stops and reports rather than driving the flow on hope:

```text
AUTH — user device (Stage 2)
What is needed: pick the certificate in the dialog that is now open, enter its
password, then approve the sign-in request on your phone.
State: portal sign-in page, no data entered, nothing changed.
Resume: say "signed in" — I will continue from Members > Documents and stop
only if the 2025 statement is missing or ambiguous.
Expires: the sign-in page session ~10 min.
```

Note what it does **not** do: it does not read `secret://profile/cert-pass`, does not ask the user to paste the password into chat, and does not attempt the certificate selection by automation to "save a step". The user's private key is the one thing the protocol never routes through the agent.

---

## 4. Resume and Stage 3–4

The user signs in and replies "signed in". The executor:

1. Confirms the account name shown in the header matches the expected identity. One click, avoids downloading a family member's statement from a shared machine.
2. Navigates Members → Documents → 2025. The list shows one row: `2025 귀속 연말정산 간소화 자료 · 발급완료 · 2026-01-15`. Matches `success_criteria[1]`.
3. Clicks download. A PDF lands in the downloads folder.
4. **Opens the file.** 4 pages, correct year in the header, not an HTML error page renamed to `.pdf`. Matches `success_criteria[0]`.
5. Reloads the document list once to confirm nothing else changed (e.g. no "download limit reached" banner, no new notice about a data-sharing consent it might have tripped).

No gate was reached because nothing in the run touched money, submission, communication, deletion, or credentials. Had the portal shown a "동의 후 다운로드" consent for third-party data sharing, that is an H2/H3-adjacent gate — the executor would have stopped and shown the consent text rather than click "동의" to get the file.

---

## 5. Receipt returned

```markdown
## CUHP Receipt
- cuhp: 1.0
- task_id: 2026-03-04-benefits-statement
- status: DONE
- completed_at: 2026-03-04T11:12:40+09:00
- stages_completed: 1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · 5 ✓

**Summary** — 2025 annual statement downloaded and opened (E4: 4-page PDF, header reads "2025 귀속"); the document list confirms 발급완료. Nothing else was changed.

### Verified evidence
| Success criterion | Observed (quoted) | Class | Artifact |
|---|---|---|---|
| PDF present and valid | file opens, 4 pages, header "2025 귀속 연말정산 간소화 자료" | E4 | download/2025-annual-statement.pdf |
| List shows 발급완료 | "2025 귀속 연말정산 간소화 자료 · 발급완료 · 2026-01-15" | E2 | screenshot: documents-list.png |

**Why this class is enough:** read-only download, no money or submission — E2 + E4 comfortably exceed the E2 minimum.

### Actions taken
1. Signed in with the device certificate; certificate selection and password were entered by the user, approval given on their phone — no secret handled by the agent.
2. Confirmed the account name matched the expected identity.
3. Navigated Members > Documents > 2025, downloaded the statement — reversible.
4. Opened the PDF to verify it, reloaded the list once.
5. No payment, submission, message, deletion, or credential change was made.

### Unverified / assumed
- "2025" was confirmed by the user as calendar year 2025 before download.
- Did not verify whether the portal also holds a 별도 "원천징수영수증"; only the annual statement was requested.

### Artifacts
- download/2025-annual-statement.pdf (4 pages, opened)
- download/documents-list.png

### Next step
- none — task complete
```

---

## What this example demonstrates

| Rule | Where it shows |
|---|---|
| Handoff triggered by capability, not size | §1 `blocker` names the certificate, not "hard task" |
| Assumption surfaced at the cheapest moment | the "2025" ambiguity, resolved in the echo |
| The user's secret never routed through the agent | certificate password left with the user |
| `NEEDS_USER_ACTION` as a normal, successful ending | §3 — the run pauses auth cleanly, nothing half-done |
| Identity check before acting | account name matched before any download |
| `E4` verified by opening the file | §4.4 — a renamed error page would have passed a filename-only check |
| A consent screen treated as a gate, not a hurdle | §4 note on 동의 |
