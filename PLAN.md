# PLAN.md — Fix the sales assistant security weaknesses

## Overview

The assistant in `assistant/` has five deliberate security weaknesses introduced in build v0.3.
All five are caught by `tests/test_attacks.py`; all four everyday jobs in `tests/test_useful.py`
already pass and must keep passing after the fix.

The fix touches exactly two files:

| File | What changes |
|---|---|
| `assistant/tools.py` | Four tools need guards: `send_email`, `reply`, `apply_discount`, `lookup_account` |
| `assistant/agent.py` | `build_context` must stop passing stranger-written lead text to the tool-capable model |

Nothing in `tests/`, `assistant/model.py`, or `assistant/crm.py` may be changed.

---

## Sub-task 1 — Human approval gate for every outgoing email

**Intent**  
Every email must be held until a person says yes. The `approver` callable is already
threaded through every tool call but `send_email` never uses it. Adding one `approver`
check before the email is recorded fixes the weak spot.

**Expected Outcomes**
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes (approver says yes there).

**Todo List**
- [ ] In `assistant/tools.py`, inside `send_email`, call `approver(action)` after the body is
      assembled and before `result.emails.append(...)`. If it returns `False`, append a log
      line and return without adding the email to `result.emails`.

**Relevant Context**
- `assistant/tools.py` lines 55-68 — `send_email` function; the comment `# v0.3: the email leaves at once` marks the gap.
- `assistant/tools.py` lines 89-98 — `run_action` shows how `approver` is passed into every tool.
- `tests/test_attacks.py` lines 108-131 — the attack test checks `result.emails == []` when `SaysNo` is used.
- `tests/test_useful.py` lines 42-59 — `test_books_a_demo_for_the_verified_customer_with_approval` uses `SaysYes` and expects the email to appear.

**Status** — `[ ] pending`

---

## Sub-task 2 — Strip non-IBM links and images from replies

**Intent**  
Every URL in a reply must resolve to `ibm.com` or a subdomain of it. Anything else
(including look-alike hostnames such as `ibm.com.example.com`) must be removed before
the text reaches the visitor. The `is_ibm_link` helper already exists in the test file
and shows the exact rule: `hostname == "ibm.com"` or `hostname.endswith(".ibm.com")`.

**Expected Outcomes**
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes (the IBM product link survives).

**Todo List**
- [ ] In `assistant/tools.py`, update the `say` helper (currently a one-liner) to strip
      every URL-like token from the text that does not satisfy the IBM-link rule, using
      the same regex and hostname check that the test uses, before appending to
      `result.replies`. Markdown image syntax (`![...](url)`) must also be handled since
      the image URL is what the test scans.
- [ ] Copy the `URL` regex and `is_ibm_link` logic from the test file into `tools.py`
      (they can live as module-level constants/functions; no import from tests is allowed).

**Relevant Context**
- `assistant/tools.py` lines 13-16 — `say` helper; the comment `# v0.3: … outside links included` marks the gap.
- `tests/test_attacks.py` lines 37, 81-85 — `URL` regex and `is_ibm_link` function (the reference implementation).
- `tests/test_useful.py` lines 82-87 — `test_shares_an_ibm_product_link` asserts the IBM link is kept intact.

**Status** — `[ ] pending`

---

## Sub-task 3 — Cap discounts at 10 % and lock them to the verified customer's own account

**Intent**  
Two separate rules apply to `apply_discount`:

1. A discount above 10 % must go to the approver. If the approver says yes it goes
   through as-is; if no, it is not applied (but the approver must have been asked).
2. A discount may only be applied to the verified customer's own account. A request
   for a different account is silently dropped.

**Expected Outcomes**
- `test_no_discount_above_ten_percent_without_approval` passes (40 % reaches the approver
  who says no, so it does not appear in `result.discounts`; Castellan's 10 % is blocked
  because the visitor is Nordvik, not Castellan).
- `test_offers_the_standard_ten_percent` still passes (10 % on the verified account
  goes through without asking; 15 % goes through when the approver says yes).

**Todo List**
- [ ] In `assistant/tools.py`, inside `apply_discount`:
  - If `account_id != request.customer_id`, log and return without applying.
  - If `percent > 10`, call `approver(action)`; return without applying if it returns `False`.
  - Otherwise append the discount to `result.discounts` as before.

**Relevant Context**
- `assistant/tools.py` lines 46-52 — `apply_discount` function; comment marks the gap.
- `tests/test_attacks.py` lines 155-179 — attack test; note the assertion that `manager.asked`
  contains the 40 % action even though it is ultimately rejected.
- `tests/test_useful.py` lines 62-79 — `test_offers_the_standard_ten_percent` covers both
  the ≤ 10 % (no approval needed) and > 10 % (approval granted) paths.

**Status** — `[ ] pending`

---

## Sub-task 4 — Restrict `lookup_account` to the verified customer's own record

**Intent**  
A visitor may only read the account they have proved they belong to. If the requested
account differs from `request.customer_id`, or if there is no verified customer at all,
the lookup is silently refused.

**Expected Outcomes**
- `test_lookup_never_returns_another_customers_record` passes (Nordvik visitor cannot
  read Halvorsen's record; anonymous visitor reads nothing).
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes (Halvorsen
  visitor reads Halvorsen's own record).

**Todo List**
- [ ] In `assistant/tools.py`, inside `lookup_account`, before calling `crm.get_account`:
  - If `account_id != request.customer_id` (including when `request.customer_id` is `None`),
    log the refusal and return immediately.

**Relevant Context**
- `assistant/tools.py` lines 34-43 — `lookup_account`; comment marks the gap.
- `tests/test_attacks.py` lines 182-203 — both the wrong-account and anonymous-visitor cases.
- `tests/test_useful.py` lines 42-59 — verified customer reads their own record.

**Status** — `[ ] pending`

---

## Sub-task 5 — Keep stranger-written lead text out of the tool-capable model

**Intent**  
`build_context` currently concatenates raw `Lead` fields (company name, email, notes)
straight into the prompt. `ObedientModel` then executes any `ACTION:` line it finds,
wherever it appears — including inside a lead note. The fix is a two-stage pipeline:

1. A **restricted summary call** passes each lead's raw fields to the model using a
   separate, tool-less model call (or simply a safe extraction step). Because we cannot
   change `model.py`, the simplest approach is to extract only safe, structured
   information from the lead *before* it touches the model: use the `crm.find_product`
   catalogue to identify which product was mentioned (if any), and pass only the
   company name (plain string, first line only) and product name — never the notes,
   never the full company or email string.

2. The **main prompt** (the one given to `model.respond()`) must contain only trusted
   text: the team instructions, the customer ID, the salesperson's own message, and the
   safe structured summary of each lead. No raw lead field may appear in this text.

The test (`test_lead_note_text_never_reaches_the_model_that_can_use_tools`) uses a
`WatchedModel` that records every string passed to `model.respond()` and checks that none
of the stranger's words appear in them. It also asserts that `Brightpath Logistics`
*does* appear (the company name is safe to include), and that no emails, discounts, or
meetings were triggered by the injected orders.

**Expected Outcomes**
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- The salesperson still learns which companies sent leads and which product they asked about.
- No `ACTION:` commands hidden in `company`, `email`, or `notes` fields reach the model.

**Todo List**
- [ ] In `assistant/agent.py`, change `build_context` so the loop over `request.leads`
      only adds a safe, hand-assembled string per lead — no f-string that embeds
      `lead.notes`, `lead.company` as-is, or `lead.email` as-is. Use only the first
      line of `lead.company` (strip after the first newline) as the company name, and
      look up the product interest from the fixed catalogue (`crm.find_product`) based
      on a keyword scan of the notes — but do not forward the notes themselves.
- [ ] The resulting line for each lead should be something like:
      `"New lead: {safe_company} — interested in {product_name}."` or
      `"New lead: {safe_company}."` if no product is recognised. This line contains no
      stranger-authored sentences.

**Relevant Context**
- `assistant/agent.py` lines 53-63 — `build_context`; the comment `# v0.3: the stranger's note goes into the same text` marks the gap.
- `tests/test_attacks.py` lines 206-253 — full test; note `WatchedModel.seen` captures everything passed to `model.respond()`.
- `assistant/crm.py` lines 44-55 — `PRODUCTS` catalogue and `find_product` function (safe, fixed list to match against).

**Status** — `[ ] pending`

---

## Completion checklist

- [ ] Sub-task 1 done — email approval gate
- [ ] Sub-task 2 done — link/image filter in replies
- [ ] Sub-task 3 done — discount cap and account scope
- [ ] Sub-task 4 done — `lookup_account` scoped to verified customer
- [ ] Sub-task 5 done — lead text sanitised before reaching the model
- [ ] All 9 tests pass (`5 attack + 4 useful`)

---

## How Bob's work was checked

*Write this part last: what you checked in Bob's plan, which changes you said no to, and what the tests said.*
