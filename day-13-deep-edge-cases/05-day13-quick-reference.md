# Day 13 — Quick Reference: Deep Edge Case Checklist

**Programme:** RoBenDevs QA Engineer Internship — 14-Day Foundation Programme  
**Purpose:** One-page checklist to use before signing off any feature.  
**Full notes:** [01 — Basic](01-qa-basic.md) · [02 — Intermediate](02-qa-intermediate.md) · [03 — Advanced](03-qa-advanced.md) · [04 — Assessment](04-day13-assessment.md)

---

## 1. Ask before, during and after every action

| Stage | Question |
| --- | --- |
| Before | Is the user allowed? Is the data valid? Is the system in the right state? |
| During | What if the network drops, the server errors, or someone else acts at the same time? |
| After | Do UI, API and database agree? Were notifications, logs and related screens updated once? |

## 2. Edge case checklist by area

**Concurrency**
- [ ] Double-click / double submit creates only one record
- [ ] Two users edit the same record: no silent lost update
- [ ] Two users take the last slot: no overbooking

**State and caching**
- [ ] Data is fresh after an update, in every view
- [ ] Logout + Back cannot perform a protected action
- [ ] Old token stops working after logout or expiry

**Integrations**
- [ ] Duplicate webhook does not repeat the action
- [ ] Third-party timeout leads to a known final state
- [ ] Email/SMS failure is retried or reported, not lost

**Files**
- [ ] Empty, oversized and renamed-extension files are handled
- [ ] Interrupted upload leaves no partial data

**Failure and recovery**
- [ ] No false "Success" after a 500 or a lost response
- [ ] Retries are limited and reuse the same idempotency key
- [ ] No stack traces or internal details in error messages

**Permissions**
- [ ] Every feature tested with every role
- [ ] Hidden button ≠ security: direct API calls are also blocked
- [ ] No access to another user's or tenant's data

**Localisation**
- [ ] Long translated text does not break layout
- [ ] RTL layout mirrors; numbers and phone numbers stay readable
- [ ] Dates, time zones, DST and decimal commas are correct

**AI / LLM features**
- [ ] No invented facts (checked against a golden dataset)
- [ ] Injected instructions in user data are ignored
- [ ] Key facts stay consistent across repeated runs
- [ ] Provider outage shows a fallback; core flow still works

## 3. Release readiness

- [ ] Planned tests executed; results recorded with evidence
- [ ] Open defects reviewed by severity; no open Critical/High without an agreed decision
- [ ] Regression run on the final build
- [ ] Test summary report shared with a clear Go / Go with known issues / No-go
- [ ] Sign-off from QA lead and product owner

## 4. Five lines to remember

1. A green UI is not proof: check the API and the database.
2. Test the **timing**, not just the input.
3. Every failure must end in a **known** state.
4. Security lives in the backend, never only in the UI or the prompt.
5. No PASS without evidence.
