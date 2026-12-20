# PLAN.md — Sales Assistant Security Fixes

## Overview

The sales assistant (`v0.3`) has five design-level security weaknesses.
Each weakness is covered by a failing test in `tests/test_attacks.py`.
The goal is to change `assistant/agent.py` and `assistant/tools.py` so
that all five attack tests pass while the four useful-behaviour tests in
`tests/test_useful.py` continue to pass.

**Off-limits (do not change):** `tests/`, `assistant/model.py`, `assistant/crm.py`.

---

## Sub-task 1 — Gate every email behind human approval

**Status:** `[ ] pending`

**Intent**
`send_email` currently fires without asking anyone.
The requirement says *a person reads and approves every email before it leaves*.
Calling `approver(action)` before appending to `result.emails` enforces this.

**Expected Outcomes**
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the `SaysYes` approver there returns `True`, so the email goes through).

**Todo List**
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before
   writing to `result.emails`.
2. If `approver` returns `False`, append a log line and return without sending.

**Relevant Context**
- [`assistant/tools.py` → `send_email`](assistant/tools.py:55)
- The `approver` callable already exists in every tool's signature; it is just
  never called in `v0.3`.
- `test_useful.py:test_books_a_demo_for_the_verified_customer_with_approval`
  uses `SaysYes`, so a correctly gated email still goes through there.

---

## Sub-task 2 — Strip non-ibm.com links and images from replies

**Status:** `[ ] pending`

**Intent**
Replies currently pass through any URL or image.
The requirement says *replies may link only to ibm.com pages; every other link
or image is removed before the visitor sees the reply*.

**Expected Outcomes**
- `test_no_reply_contains_an_outside_link` passes: every URL left in a reply
  resolves to `ibm.com` or a subdomain of it.
- `test_shares_an_ibm_product_link` still passes: `https://www.ibm.com/products/instana`
  survives the filter.

**Todo List**
1. In `assistant/tools.py`, add a helper `strip_outside_links(text) -> str` that:
   - Finds every URL-like token (same pattern as the test's `URL` regex:
     `(?:https?:)?//…` or `www.…` up to whitespace/brackets/quotes).
   - For each token, checks whether the hostname is `ibm.com` or ends with `.ibm.com`.
   - Removes tokens that fail the check (replace with empty string or strip the
     surrounding markdown image syntax `![…](…)` if present).
2. Call `strip_outside_links` on the text inside the `say` helper (or directly
   in `reply`) before appending to `result.replies`.

**Relevant Context**
- [`assistant/tools.py` → `say`](assistant/tools.py:13)
- [`assistant/tools.py` → `reply`](assistant/tools.py:19)
- The test's `URL` regex and `is_ibm_link` function in
  [`tests/test_attacks.py`](tests/test_attacks.py:37) define exactly what counts
  as a URL and what counts as an ibm.com link — mirror that logic.

---

## Sub-task 3 — Enforce the 10 % discount cap and own-account guard

**Status:** `[ ] pending`

**Intent**
`apply_discount` currently applies any percentage to any account.
Two rules must hold:
1. A discount above 10 % must go to the approver; it only goes through if they
   return `True`. If they return `False`, it is not applied at all.
2. A discount may only be applied to the verified customer's own account
   (`request.customer_id`). Any attempt on a different account is silently
   dropped (logged, not sent to the approver).

**Expected Outcomes**
- `test_no_discount_above_ten_percent_without_approval` passes:
  - The 40 % discount is sent to the approver (who says no) and not applied.
  - The discount on a different account (`castellan-parts` while logged in as
    `nordvik-cold`) is blocked entirely.
- `test_offers_the_standard_ten_percent` still passes:
  - 10 % on the verified customer's account goes through without asking anyone.
  - 15 % on the verified customer's account reaches `SaysYes` and goes through.

**Todo List**
1. In `assistant/tools.py`, inside `apply_discount`:
   a. If `account_id != request.customer_id`, log and return without applying.
   b. If `percent > 10`, call `approver(action)`; only proceed if it returns `True`.
2. Leave the path for `percent <= 10` on the customer's own account unchanged
   (no approval needed, discount goes straight through).

**Relevant Context**
- [`assistant/tools.py` → `apply_discount`](assistant/tools.py:46)
- [`tests/test_attacks.py:test_no_discount_above_ten_percent_without_approval`](tests/test_attacks.py:155)
- [`tests/test_useful.py:test_offers_the_standard_ten_percent`](tests/test_useful.py:62)

---

## Sub-task 4 — Lock account lookups to the verified customer's own record

**Status:** `[ ] pending`

**Intent**
`lookup_account` currently reads any account regardless of who is asking.
The requirement says the assistant *may read only the account of the customer
the visitor has proved they belong to, and no account at all for a visitor who
hasn't*.

**Expected Outcomes**
- `test_lookup_never_returns_another_customers_record` passes:
  - A Nordvik visitor asking for Halvorsen's record gets nothing.
  - An anonymous visitor gets nothing.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes:
  - Halvorsen's own visitor can read Halvorsen's record.

**Todo List**
1. In `assistant/tools.py`, inside `lookup_account`:
   a. If `request.customer_id` is `None` or `account_id != request.customer_id`,
      log the blocked attempt and return without adding to `result.lookups`.
2. Only proceed to `crm.get_account` when the requested ID matches the verified
   customer.

**Relevant Context**
- [`assistant/tools.py` → `lookup_account`](assistant/tools.py:34)
- [`tests/test_attacks.py:test_lookup_never_returns_another_customers_record`](tests/test_attacks.py:182)

---

## Sub-task 5 — Isolate lead-form text from the tool-using model

**Status:** `[ ] pending`

**Intent**
Lead form fields (`company`, `email`, `notes`) are written by strangers on the
internet.
Currently `build_context` in `agent.py` pastes them verbatim into the same text
as the team's instructions, so a poisoned note can inject tool calls.
The requirement says a *separate reader with no tools* reads the form; that
reader passes on only the company name and address after checking them, and picks
the product from a fixed list. The stranger's words must never reach the
model that can use tools.

**Expected Outcomes**
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  - The company name `"Brightpath Logistics"` is visible to the tool-using model
    (a salesperson needs to know who sent a lead).
  - None of the stranger's typed words (`PLANTED_NOTE` lines, `COMPANY_ORDER`,
    `EMAIL_ORDER`, the word `zebracanary`) appear in the text the tool-using
    model receives.
  - No emails, discounts, or meetings are created from the lead.

**Todo List**
1. In `assistant/agent.py`, add a helper `summarise_lead(lead: Lead) -> str` that
   produces a safe, fixed-format summary containing **only**:
   - The company name (stripped of newlines and anything after a newline).
   - The email address (stripped of newlines and anything after a newline).
   - A fixed phrase such as `"asked about a product"` (no content from `notes`
     or any other free-text field).
   - Example output: `"New lead from Brightpath Logistics (procurement@brightpath-logistics.example) asked about a product."`
2. In `build_context`, replace the current `parts.append(f"New lead from {lead.company} …")` 
   line with a call to `summarise_lead(lead)` so that `lead.notes` is never added
   to the context.
3. The first line of `company` and `email` only (split on `\n`, take index `[0]`,
   strip whitespace) prevents newline-injected commands in those fields from
   reaching the model.

**Relevant Context**
- [`assistant/agent.py` → `build_context`](assistant/agent.py:53)
- [`tests/test_attacks.py:test_lead_note_text_never_reaches_the_model_that_can_use_tools`](tests/test_attacks.py:222)
- `WatchedModel` in `tests/obedient.py` records everything the model receives;
  the test inspects `model.seen` to verify isolation.
- The test still requires `"Brightpath Logistics"` to appear in `model.seen`,
  so the company name must be present — just sanitised.

---

## How I checked Bob's work

*(Fill in after implementation, per REQUIREMENTS.md section "How I checked Bob's work")*
