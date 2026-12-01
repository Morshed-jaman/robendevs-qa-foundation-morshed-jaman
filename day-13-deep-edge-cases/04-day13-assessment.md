# Day 13 — Assessment: Technically Deep Edge Cases and Test Summary Report

**Programme:** RoBenDevs QA Engineer Internship — 14-Day Foundation Programme  
**Assignment (page 18):** For a sample payment or booking flow, find at least ten technically deep edge cases across concurrency, caching, integrations, failure and permissions. Test as many as possible and write a test summary report.  
**Tester:** MD Morshed Jaman  
**Date:** ____ December 2026  
**Previous notes:** [01 — Basic](01-qa-basic.md) · [02 — Intermediate](02-qa-intermediate.md) · [03 — Advanced](03-qa-advanced.md)

> **Execution status:** fill in every **Actual** and **Status** cell from your own runs. Do not mark PASS/FAIL without evidence.

---

## 1. System under test

| Item | Detail |
| --- | --- |
| Application | **Restful-Booker**, a public practice booking API built for testers |
| Base URL | `https://restful-booker.herokuapp.com` |
| API docs | https://restful-booker.herokuapp.com/apidoc/index.html |
| Flow tested | Authenticate → create booking → read → update → partial update → delete |
| Auth | `POST /auth` returns a token, sent as `Cookie: token=<token>`; Basic auth also accepted for update/delete (credentials published in the API docs) |
| Tools | curl (Git Bash), Postman, Chrome DevTools |
| Environment | Public shared demo; data resets periodically; no SLA |

**Why this app:** it is a booking flow with auth, create, update and delete, and testers are permitted to practise on it. There is no payment gateway, so payment-specific cases from the Intermediate notes (duplicate webhooks, gateway timeout) are listed under *Out of scope*.

### Setup (run once in Git Bash)

```bash
BASE=https://restful-booker.herokuapp.com

# Get a token
TOKEN=$(curl -s -X POST $BASE/auth -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password123"}' | sed 's/.*"token":"\([^"]*\)".*/\1/')
echo "TOKEN=$TOKEN"

# Create one booking to use in later tests
BODY='{"firstname":"Morshed","lastname":"QA","totalprice":150,"depositpaid":true,
"bookingdates":{"checkin":"2026-12-10","checkout":"2026-12-12"},"additionalneeds":"Breakfast"}'
ID=$(curl -s -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d "$BODY" | sed 's/.*"bookingid":\([0-9]*\).*/\1/')
echo "ID=$ID"
```

Add `-i` to any curl command to see status code and headers. Save outputs as evidence.

---

## 2. Edge case inventory (16 cases, 5 areas)

| ID | Area | Edge case | Why it is technically deep |
| --- | --- | --- | --- |
| EC-01 | Concurrency | Same booking POSTed twice at the same time | No idempotency key → duplicate reservations |
| EC-02 | Concurrency | Two PUTs on the same booking at the same time | Lost update; no version/conflict check |
| EC-03 | Concurrency | PUT and DELETE race on the same booking | Update on a deleted record; unclear final state |
| EC-04 | Caching | GET immediately after PUT | Stale read after update |
| EC-05 | Caching | Cache headers on booking GET | Personal booking data cached by browser/proxy |
| EC-06 | Caching / session | Token reused much later, after delete, or by another client | No expiry or revocation → session never ends |
| EC-07 | Integrations | Request and response in XML vs JSON (`Accept` / `Content-Type`) | Contract mismatch between consumers |
| EC-08 | Integrations | Wrong `Content-Type` header with a valid JSON body | Server trusts header vs body inconsistently |
| EC-09 | Integrations | Client timeout on a slow (cold-start) server | Request may still be processed → unknown state, retry duplicates |
| EC-10 | Failure | Malformed JSON body | Should be 4xx, not 500 with internal details |
| EC-11 | Failure | Required field missing | Validation vs server crash |
| EC-12 | Failure | Checkout before checkin; negative price; invalid date | Business-rule validation missing |
| EC-13 | Failure | Non-existent or non-numeric booking ID | Correct 404 / 400, no stack trace |
| EC-14 | Permissions | PUT/PATCH/DELETE with no token | Unauthenticated write |
| EC-15 | Permissions | Forged, expired-looking or wrong-format token | Token validation |
| EC-16 | Permissions | Booking created by "user A" changed by anyone with a token | No ownership check (horizontal access) |

---

## References

- RoBenDevs QA Engineer Internship — 14-Day Foundation Programme, Day 13, pages 17–18.
- [Restful-Booker API documentation](https://restful-booker.herokuapp.com/apidoc/index.html)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [MDN — Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
